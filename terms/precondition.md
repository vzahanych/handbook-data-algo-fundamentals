# Precondition

Part of [Data Structures and Algorithms terms](../010-terms.md) → [The problem-solving model](../010-terms.md#the-problem-solving-model).

A precondition is an assumption that must already be true before an operation or algorithm can produce its promised result.

Binary search needs sorted data, Dijkstra needs non-negative edge weights, and a hash table needs stable equality and hashing; ignoring such assumptions creates plausible but wrong results.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Invariant](invariant.md) — an invariant is a property that remains true before and after every valid operation or loop iteration.
- [Correctness](correctness.md) — correctness means that an algorithm returns the required result for every input that satisfies its preconditions.

## Detailed guide

- [High-Value Mental Models and Essential Questions](../guides/part-6-practice/6.020-high-value-mental-models.md)

[↑ Back to The problem-solving model](../010-terms.md#the-problem-solving-model)
