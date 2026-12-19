# Writing — Ansh Saxena

> Technical writing by Ansh Saxena, a Backend & ML Infrastructure Engineer at Cyware Labs in Bengaluru, India, on backend and AI architecture and cybersecurity.

Canonical page: https://anshsaxena05.github.io/writing/
Author: [Ansh Saxena](https://anshsaxena05.github.io/) (GitHub: AnshSaxena05, Medium: @anshs5103)

## Articles

### [What If Your CyberSecurity System Knew the Attack Was Coming?](https://medium.com/@anshs5103/what-if-your-cybersecurity-system-knew-the-attack-was-coming-f97b82da327d)

Also titled "IoC → IoB: How AI Is Transforming Cybersecurity". Medium · 18 Mar 2026 · 16-minute read.

A technical essay on behavioural threat-intelligence architecture: how AI and automation move cybersecurity from static indicators of compromise (IoC) to indicators of behaviour (IoB).

### [Three Ways to Hand Off an Event in Go: Mutex, Channel and a Lock-Free Ring](https://anshsaxena05.github.io/writing/go-event-handoff-mutex-channel-ring.html)

Go gives you a slogan instead of an answer: do not communicate by sharing memory, share memory by communicating. That is good advice about ownership and a poor substitute for a measurement. A channel is a lock with a nicer accent, and if the thing you are moving is 50,000 events a second between two goroutines, the accent is not what you are paying for.

Go · Concurrency · Benchmarks · Dec 2026 · 6-minute read. Originally published on [Medium](https://medium.com/@anshs5103/three-ways-to-hand-off-an-event-in-go-mutex-channel-and-a-lock-free-ring-be2e0b7263df).

### [46 Pull Requests in 10 Days: What an Automated Reviewer Actually Did](https://anshsaxena05.github.io/writing/46-pull-requests-in-10-days.html)

Ten days, 33 repositories, 99 review rounds: the numbers behind a scheduled first-pass reviewer, and the limits I would not remove.

Code Review · Automation · Engineering · Dec 2026 · 6-minute read. Originally published on [Medium](https://medium.com/@anshs5103/46-pull-requests-in-10-days-what-an-automated-reviewer-actually-did-ea559b9f817c).

### [Zero GC by Construction: A Java 17 A/B Multicast Arbitrator and an Off-Heap Order Book](https://anshsaxena05.github.io/writing/java17-ab-multicast-arbitrator-zero-gc.html)

Two feed lines, one truth, no collector: 7.22 M events a second at 77 ns p50, with zero pauses across a million events.

Java · Low Latency · Market Data · Dec 2026 · 6-minute read. Originally published on [Medium](https://medium.com/@anshs5103/zero-gc-by-construction-a-java-17-a-b-multicast-arbitrator-and-an-off-heap-order-book-d9c58017c3a7).

### [A Limit Order Book That Never Allocates: C++20, Lock-Free SPSC and 53 ns Matching](https://anshsaxena05.github.io/writing/cpp20-limit-order-book-53ns-matching.html)

How a price-time book, a 40-byte ITCH wire and two pinned cores turn a million events into a latency histogram, and why the kernel still costs 245 times more than the match.

C++20 · Low Latency · Order Book · Dec 2026 · 7-minute read. Originally published on [Medium](https://medium.com/@anshs5103/a-limit-order-book-that-never-allocates-c-20-lock-free-spsc-and-53-ns-matching-1170beff46c9).

## Also

- Contributor, OCA IoB Working Group: open event-schema standards for distributed AI platforms.
- More write-ups on backend and ML infrastructure are coming. Follow along on [Medium](https://medium.com/@anshs5103) or [GitHub](https://github.com/AnshSaxena05).
