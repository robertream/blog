+++
title = "Review doesn't scale. Verification does."
description = "Reliable verification is what makes AI coding fast."
[taxonomies]
tags = [ "rust", "srt", "testing", "ai" ]
+++


Anthropic rewrote the API behind Claude in Rust, with Claude writing much of
the code. Katelyn Lesse, who leads platform engineering there, estimates that
for about 80% of the pull requests the agents opened, engineers didn't deeply
read the code. Does that scare you? It should. Unless review was never the
thing keeping it safe.

I don't think it was. Verification was always the hard problem, and it was
doing most of the work all along. Anthropic had something to validate against:
their existing Python service. A thin Python front door sent each request
through the old system and ran a shadow copy through the new Rust one, and the
team drove the share of mismatched responses down day after day until it was
near perfect. In Lesse's words: "As long as you can really boil something down
to like make it verifiable in some way, then you don't have to look at every
single line of [Rust] code that's getting written."

An existing system is one of the easiest things to validate against. It
already defines correct behavior, down to the quirks nobody wrote down, and you
can run the new code next to it and compare. If you're evolving an existing
system into Rust, using the old system as an oracle is one of the most
effective ways to build.

AI coding tools let us be far more thorough about testing than we could ever
afford before, and they pay off most when there's something like that to check
against: an existing implementation, or an open standard with a published spec
and a reference implementation. In those cases correct behavior is already
defined, and AI makes it cheap to turn that definition into tests that run.
Once those tests exist, rewriting code in a stricter language like Rust becomes
practical, and it can even be the cheaper option.

The expensive part of coding with AI is no longer writing the code. It's
checking it, and specifically the human attention that checking takes. Anyone
who has used these tools seriously has run into this. Machine checking can be
expensive in its own way. A long simulation run or a big model check burns real
CPU. But it doesn't spend tokens, and it doesn't spend anyone's attention, which
is why an AI can loop against it as many times as it needs to. The goal is to
limit how much human attention validation takes, because that's what lets
generation speed up.

This is the same thing that made test-driven development fast. Its loop is red,
green, refactor. Red means specifying the behavior you expect: the states the
system can reach, and the states it may never reach, which are its invariants.
Then you confirm the check fails when the code doesn't comply. Green means making it pass. Green used to be most of the work,
along with setting up the tests. Now AI writes much of the code, and much of the
tests too. What's left for people is red: deciding what correct means and
writing it down so a machine can check it. That means types, invariants, proofs,
models, and an oracle, the harness that defines correct behavior for a
simulation test.

Refactor is the step people ask about. You can have AI do it, and in one sense
it matters less than it used to, because you already have working code. But
internal quality still pays off, just for a new reason. Code with clear
separation of concerns helps the AI reason better. In a large code base, a well
factored module lets it focus on one area without taking in the whole system.
And refactoring has gotten easier too. Once the behaviors are written down and
validated, you can make larger, more dramatic changes, and make them faster,
than you would have dared even as a dedicated test-driven development
practitioner. Working this way in Rust over the past year, I've been able to add
features and fix problems in the code bases I work on with surprisingly little
friction.

Most people learned test-driven development in languages with loose type
systems and no proof tools, and unit testing was mostly about isolation:
testing one piece of the system on its own. Deterministic simulation testing
takes that isolation up to the whole system, with processes talking to each
other across network and other communication boundaries, all running under a
simulator you control. You can do that in any language. Rust makes it easier
to standardize, because its type system and its crates give you a consistent
way to build the harness, and its proof tools integrate with ordinary code.
Even when these specifications and harnesses are complicated, they are now
much cheaper to generate. And as the rest of this post shows, when code is
structured without side effects, the code itself can serve as the
specification the proof tools check.

None of these tools are new. Engineers at AWS have used TLA+ to check their
system designs
[since 2011](https://cacm.acm.org/magazines/2015/4/184701-how-amazon-web-services-uses-formal-methods/fulltext).
Most teams never adopted formal methods, because writing the specs and models
took more human effort than it seemed to save. Now that human attention is the
bottleneck for everything an AI produces, putting that attention into specs a
machine can check is the best use of it.

Rust comes with the best set of checking tools I know of: a type system that
can hold your invariants, deterministic simulation testing, and theorem provers
for the places where proof is practical. When checking is reliable, you can
trust each iteration with an AI. When you can trust each iteration, you move
fast.

Anthropic's own
[write-up of the migration](https://www.anthropic.com/research/migrating-api-to-rust)
fills in the numbers. Claude had a first working version of the core request
path in about a week. Making it production ready took months, and most of that
time went to checking. The payoff was about 70% less CPU per request. Along the
way they found that more than 100 of roughly 700 ported tests had weakened
assertions, so they checked less than the originals did. In the
[podcast interview](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)
([video](https://youtu.be/9oNvKMd7xJo)), Lesse said a relatively small core
team did the whole thing in about five or six months, and that she hadn't
written Rust before. Writing the code was fast. Trusting it was the real work.

This post is the same story at a smaller scale, and it shows what that checking
machinery looks like when you build it on purpose.

## The project

SRT (Secure Reliable Transport) is a protocol for sending live video over the
public internet. It runs on UDP and adds retransmission, encryption, and a fixed
latency budget, so a stream plays smoothly even over a lossy link. The reference
implementation, libsrt, is written in C++.
[srt-rs](https://github.com/rosalyntg/srt-rs) is an independent implementation
in pure Rust, which I worked on five years ago.

srt-rs is one public example of an approach I've taken across my work this
year. Most of that work is in private code I can't share. This is code anyone
can read and check for themselves.

It's also a side project, the kind a lot of engineers keep for years. Steve
Yegge has been working on his game
[Wyvern](https://en.wikipedia.org/wiki/Steve_Yegge) since 1995. srt-rs is
smaller and younger than that. I did most of my work on it in 2021, and since
then I've maintained it, responding when people raise issues or show interest,
without really improving it. This year I came back to it to demonstrate something specific: theorem proving and formal tools,
plus AI driving far more thorough deterministic simulation testing. The sans-IO
design had made that kind of testing possible years ago. What I lacked was the
capacity to apply it rigorously. With the groundwork already in place, it took
only minutes to get Claude generating test cases and setting up a simulation
harness.

That's the point of this series. We get to reliable validation faster by using
three tools together: deterministic simulation testing, which needs control
over every effect and is cheapest when effects are kept separate from state
transitions, along with types and formal proofs.

Why SRT? In 2021 I was working at a live connected TV company, where we relied
on libsrt, the reference implementation, to carry thousands of broadcast feeds
over the internet, 24/7. Like many long-lived
C and C++ code bases, it had grown over a decade, and its architecture showed
it. SRT itself
[started as a fork of UDT](https://github.com/Haivision/srt/blob/master/docs/misc/why-srt-was-created.md),
a protocol built for bulk file transfer, which Haivision reworked into a live
video protocol for broadcasters and
[open sourced in 2017](https://en.wikipedia.org/wiki/Secure_Reliable_Transport).

For srt-rs, libsrt is exactly the kind of existing system I described above. It
is the reference everyone else has to match, which made it a live oracle: we
could connect srt-rs to it and check that the two behaved the same way on the
wire.

Over a couple of weeks in September, I hardened srt-rs with an AI agent doing
most of the work. My own hands-on time came to about a day of work in total. The result was 33 commits, which fixed, among other things:

- a hole in AES-GCM authentication that let unauthenticated packets be accepted
  as genuine
- a denial of service from a single packet: one hostile 16-byte retransmission
  request could force about a billion loop iterations, tens of seconds of CPU
- a connection that could stall permanently
- several crashes that packets from the network could trigger
- arithmetic bugs that only show up after half an hour of uptime, or when the
  sequence number wraps around

None of these were found by reading code. Every one was found by a machine
comparing behavior against a definition of correct. The rest of this post is
how that machinery was built, and why AI made building it cheap.

## Make the code testable

Before any of the interesting testing could happen, the protocol code had to
stop touching the outside world directly. This style is called sans-IO, meaning
"without input/output." I converted srt-rs to this design back in 2021, to make
it easier to test and to speed up validation while doing test-driven
development. That investment, made years before AI coding tools, is what made
everything in this series possible. The protocol logic never reads the clock, opens a socket, or generates random numbers on its own.
Whoever calls it passes those things in, and the logic hands back actions
describing what should happen next, like sending a packet on the network or
passing data to the application. The caller carries those actions out.

```rust
// not: let now = Instant::now();
pub fn handle_packet(&mut self, packet: ReceivePacketResult, now: Instant) -> ConnectionResult
```

The code is still stateful. It updates its own state as packets arrive, so it
isn't pure in the functional programming sense. What it doesn't do is perform
IO. Its effects come back as values, and production code and the simulator are
just two different callers that carry them out.

What this work added was determinism. A few sources of randomness and timing
were still reaching in from outside, like the random number generator, so I
made them inputs too. After that, a connection's behavior was fully determined
by what you feed it. Give it the same seed and it does exactly the
same thing every time.

That one property makes three things possible.

**You control time.** One bug in the code that tracks timestamps only showed up
after about 36 minutes of uptime on a link with steady jitter. Catching that on
a real clock takes a 40-minute test. With time passed in as a parameter, the
test runs 71 minutes of protocol time in a couple of seconds, and it now runs on
every change. Sequence numbers work the same way. They wrap at 2³¹, which you
would almost never see on a real link. In a test you just start close to the
wrap.

**Proof tools can run at all.** [Kani](https://model-checking.github.io/kani/)
is a tool that checks Rust code mathematically, over every possible input
within some bound. It can't reason about a call to the system clock, or about
the randomized hashing Rust's `HashMap` uses by default, because their results
aren't defined by the program. Code that reaches for those inside its logic
can't be verified with it at all. Sans-IO code can.

**A model checker can drive the real code.** A model checker explores every
possible ordering of events in a system: which packet arrives first, which
timer fires before which message. Those orderings are where distributed systems
hide their worst bugs, the ones that show up once a month in production and
never on your laptop. Traditionally you write a separate, simplified model of
your system for the checker, in a language like TLA+. That model is a second
implementation to keep in sync with the first, and every place the two disagree
is either a bug or a false sense of safety. Because srt-rs was already sans-IO,
[Stateright](https://github.com/stateright/stateright), a model checker that
works directly on Rust code, could run the real connection code with only small changes. What it checks is what ships.

Compare that with working in libsrt. Its effects, like reading the clock,
touching sockets and coordinating threads, are scattered through the protocol's
logic and control flow. Testing it meant real networks, real time and real
luck, and a bug that took 36 minutes to show up took 36 minutes to reproduce,
if it reproduced at all. That difficulty is a big part of why I converted
srt-rs to sans-IO.

Code that isn't designed for deterministic simulation
is harder and more expensive to test in isolation. You have to take other
approaches, such as intercepting it at the operating system's ABI, or hooking
into the libraries it depends on. There are good tools for this.
[Shadow](https://shadow.github.io/docs/guide/print.html) runs real, unmodified
programs, intercepts their system calls, and simulates the network between
them. Meta's
[Hermit](https://developers.secure.facebook.com/blog/post/2022/11/22/hermit-deterministic-linux-testing/)
runs programs in a deterministic Linux sandbox the same way.
[Antithesis](https://antithesis.com/blog/deterministic_hypervisor/) goes a level
lower and runs the whole system inside a deterministic hypervisor. These work
on code you can't change, which is their great strength. But they're heavier
and coarser than a simulator built into the program's own design, which can
step through protocol events directly and cheaply.

Rust has a middle ground. Async code already runs on a runtime, and the runtime
is a natural place to take control. The Tokio project's
[Turmoil](https://github.com/tokio-rs/turmoil) simulates hosts and the network
between them inside a single process, and
[madsim](https://github.com/madsim-rs/madsim), which
[RisingWave uses](https://risingwave.com/blog/applying-deterministic-simulation-the-risingwave-story-part-2-of-2/),
swaps in a deterministic runtime in place of Tokio. They're useful, but more
complicated, and less reliable and less easy to use than designing the code for
simulation in the first place. Anything that reaches around the runtime, to the
real clock or a real thread, quietly escapes the simulation.

The main point is cost. Running simulation tests against plain state machine
code is far cheaper than running them through layers of indirection, whether
that's process isolation like Shadow and Hermit, a full system virtual machine
like Antithesis, or a framework layer like Turmoil and madsim. A sans-IO state
machine is just function calls. It doesn't need separate processes, a special
sandbox or a cloud service. I run the simulations on my own desktop, as
ordinary tests. That's why srt-rs can run 71 minutes of protocol time in a
couple of seconds, and why the simulator can afford to try so many seeds. If you
don't design your system to work this way, you can't test it nearly as easily.

## Write down what correct means

A test can tell you what happened. It can't tell you whether that was allowed.
For that you need an oracle: an independent definition of correct behavior that
results get compared against. This is where an open standard pays off. SRT has
an IETF draft spec and a reference implementation, so the oracle didn't have to
be invented. It had to be transcribed.

So the oracle became code. Each rule is a small function. Its doc comment states
the rule in plain language and cites its source: a section of the IETF draft, a
line of libsrt, and the line of srt-rs that implements it. The rules fall into
six groups:

- **integrity**: data arrives unaltered
- **ordering**: data is delivered in order
- **latency**: data is delivered within the latency budget
- **completeness**: nothing that should have been recovered is missing
- **quiescence**: a connection winds down promptly and announces that it is
  closing
- **conservation**: the connection's own statistics agree with a count of what
  actually crossed the wire

The oracle only watches from the outside. It keeps a ledger of everything the
simulation shows it: every send from the application, every packet on the wire
and what happened to it, every delivery and every close. It never looks inside
the connection's internals. Some rules run live. Each time data reaches the
receiving application, the oracle checks right away that it matches something
that was sent, isn't a duplicate, arrived in order, and wasn't early or late,
so a violation is flagged the moment it happens. The rules that need the whole
picture run once the simulation ends: whether every packet was accounted for,
whether the connection shut down properly, and whether the statistics match
what crossed the wire.

Each rule is marked as a hard requirement, a requirement that only holds under
certain network conditions, or a soft one worth flagging but not failing on.
Because the rule's text sits right above the check that enforces it, the two
can't drift apart without someone deliberately editing both. Here is one rule,
with its comment lightly trimmed:

```rust
/// ## QUI-2: The sender announces shutdown on the wire (HARD)
///
/// The sender must emit at least one Shutdown control packet when winding
/// down (libsrt sends UMSG_SHUTDOWN from close, core.cpp:6801). Emission is
/// what is checked, not arrival, which UDP can't guarantee.
pub(super) fn shutdown_is_announced(
    _params: &EnvelopeParams,
    ledger: &Ledger,
    report: &mut Report,
) {
    if ledger.send_closed_at.is_some() && ledger.wire.sender.shutdowns == 0 {
        report.violation(
            Grade::Hard,
            Clause::Qui2,
            None,
            "the sender never emitted a Shutdown control packet".to_string(),
        );
    }
}
```

The doc comment is the spec, with a citation into libsrt, and the function
under it enforces exactly that. The whole oracle is about 2,000 lines
of rules like this one.

Two habits made the oracle trustworthy:

1. **Testing the tests.** 26 tests each feed in a deliberately bad sequence of
   events that must break exactly one rule. An oracle nobody has tried to fool
   will pass almost anything.
2. **Writing down every known difference.** Every place srt-rs knowingly behaved
   differently from libsrt went into a table, numbered as they were found.
   Once a difference is written down it's hard to ignore, and fixing them
   accounts for most of the bugs listed above. Every difference in behavior is
   now fixed.

This is the part AI made affordable. Transcribing a spec into dozens of cited
rules, and writing a test that tries to break each one, is careful and tedious
work that a team rarely gets time for.

## What the AI did, and what it got wrong

An AI agent did most of the typing here. It was genuinely good at breadth and
tedium: writing the 26 tests that try to break the oracle, writing ten proof
harnesses, and reading the reference implementation's C++ source to find where
libsrt's docs and its actual behavior disagree. That let us decide, rather than assume, whether srt-rs should follow
the spec or match libsrt, and test either choice against libsrt automatically.
A tireless reader beats a human one at that kind of digging.

It also made mistakes worth remembering:

- One bug let a single bad early timing sample throw off the connection's clock.
  The AI's first fix anchored the clock on a running median of the first few
  samples. But a median of one or two samples is still just that sample. An
  existing test that allows the clock to shift by at most 5 milliseconds failed
  right away, because the fix moved it by about 21. The final design only
  anchors when a sample is plausible or three samples agree. The tests rejected
  the first fix, not the AI and not me.
- It started helper agents from a commit two days stale, and they built on code
  that no longer existed.
- Left alone, it will tell you the work is verified. Something has to make that
  claim checkable.

That last point is the same one Anthropic hit with their weakened assertions.
An AI can produce a convincing fix faster than you can read it. If review is
the only check, you are the bottleneck and the weak point. If the check is a
suite of tests, proofs, and simulations that runs on its own, the bottleneck is
CPU time.

Having an AI read code and compare it against a reference is useful, but it
only works when a reference exists. Rewriting an existing system is very
different from building a new one. With a new system there's no old
implementation to check against, so you have to specify the behavior you want
yourself: the states the system can reach, the states it must never reach, and
what correct output looks like. That's what I most wanted this project to
demonstrate. The bugs at the top of this post weren't caught by an AI reading
code. They were caught by deterministic simulation and formal methods checking
the code against behavior that had been written down.

In practice that means three things. Write down the invariants. Let deterministic simulation explore
the states the system can reach. And put the invariants into your types, then
prove that those types really enforce them, the way the sequence number type in
srt-rs is proven correct with Kani in part three. Proofs are much easier at a
local level. If you build your application's state up from small, strongly
typed pieces, you can prove the invariants of each piece on its own, instead of
trying to prove things about the whole system at once. That matters because
proof tools like Kani struggle with the huge, many-dimensional state that a
deterministic simulation covers. So build the foundation on strong types,
attach proofs to those types, and let simulation handle the whole system on
top of them. The oracle checks the
system's behavior from the outside. Proofs on the types check its building
blocks from the inside. That approach works whether or not you have an existing
implementation to lean on.

## Why this makes iteration faster

My own time on all of this came to about a day of work, roughly ten minutes
of attention per commit. For that, I got what would have been at least one
to two weeks of work done. The rest was the agent working and simulations running
unattended. That's the point of the whole
approach: human attention is the scarce resource, and this spent very little
of it.

Every pull request now runs the tests, the proofs and the model checker, in
under ten minutes.

That investment is worth it for a protocol that sits between a video encoder and
the public internet. It probably isn't for a simple CRUD endpoint. But the cost
of building it has dropped sharply, because AI does most of the tedious part.
Every change I make now gets checked against the spec, the reference
implementation, and every ordering of events the tools can reach, in minutes.
That costs CPU time, not tokens and not my attention. That's why I can move quickly on this code: verification is reliable, so I can
trust each iteration and go straight to the next one.

## Coming next

This post covered the foundation: code that can be tested, and a written-down
definition of correct. The rest of the series goes deeper, one part at a time:
deterministic simulation testing, then proofs and types, then where languages
and tooling are heading.
