# Purpose and Reading Model

Navigation: [Canonical terms](../010-terms.md) · [Detailed guides](README.md) · [Handbook home](../README.md)

## Goal

A compact handbook of the data structures, algorithms, design patterns, and
communication patterns every working developer needs — as **mental models**,
not as a textbook. For each topic:

- **Mental model** — the smallest accurate picture you can reason from.
- **Invariant** — the one property the structure/algorithm maintains; knowing
  it lets you re-derive the code instead of memorizing it.
- **Complexity with reasons** — Big-O plus *why*, because the "why" is the model.
- **Practical consequences** — when to reach for it, when it loses, what bugs
  the wrong model produces.

The reader is a working developer who wants to *recall* and *choose*
correctly — not to pass an algorithms course. Code examples are in Go and
cross-link the companion [Go handbook](../../golang/README.md) where the language
itself implements the structure (slices, maps).

## What this handbook deliberately avoids

- Proofs and asymptotic formalism beyond what changes a decision.
- Exotic structures you will never deploy (we stop at the ones libraries and
  databases are actually built from).
- Full implementations — snippets show the model, not production code.
- Language-API listings; the model transfers across languages.

## Standard section format

Every chapter follows the shape in [_template.md](../_template.md):

```text
Mental model        — the smallest accurate picture (+ diagram where shape matters)
Minimal example     — one tiny Go snippet that makes the model observable
Complexity          — operation → cost → *why* (the why is the model)
How it works        — the invariant; enough to re-derive the code
When to reach for it— workload shapes it wins/loses on
Common traps        — bugs caused by wrong models (bug → reason → fix)
What to remember    — 3–5 closing bullets
Interview questions — recall checks with strong answers
```

## Compression policy

The reading outcome each chapter optimizes for: *after one read, you can state
the mental model in a sentence, name the invariant, and predict the complexity
of any operation from it.* Compact, but not compressed:

- Prefer one tiny example over five extra bullets.
- Prefer one diagram over a paragraph of pointer-shape prose.
- Complexity is always paired with its reason — a Big-O table you can't
  re-derive is trivia, not knowledge.
- Spend words on the *transition from invariant to consequence*; that's what
  humans retain.

Example of the intended density:

```text
Hash table
- Mental model: array indexed by a function of the key.
- Invariant: load factor bounded → expected O(1) per operation.
- Consequences: order is meaningless, resize moves everything, bad hash = O(n).
- Traps: mutating keys, relying on iteration order, hashing untrusted input.
```

## Reading order

Part I gives the two lenses everything else is read through: cost models
(Big-O) and the memory hierarchy (why "O(1) but cache-hostile" loses to
"O(n) but sequential" more often than the math suggests). Part II is the
structures, ordered from contiguous memory outwards. Part III is the
algorithms and algorithmic patterns. Part IV widens the frame from code to
design: design patterns as named trade-offs (and what modern languages
dissolve). Part V widens it again to systems: how services talk —
request-response, queues, events, streams, and the resilience valves around
them. Part VI compresses everything into decision tables and
interview-ready answers. Chapters cross-link; each is self-contained enough
to be read alone when refreshing a single topic.

For the pattern chapters (Parts IV–V) the template bends slightly: the
**Complexity** table becomes a **Trade-offs** table — the cost of a pattern
is measured in coupling, indirection, and failure modes rather than in
Big-O, but the rule stands: every entry carries its *why*.

---

[↑ Back to handbook terms](../010-terms.md)
