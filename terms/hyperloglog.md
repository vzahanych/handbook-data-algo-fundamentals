# HyperLogLog

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

HyperLogLog estimates the number of distinct items by observing statistical patterns in hashed values.

It provides useful cardinality estimates with tiny fixed memory, making it common in large-scale analytics.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Bloom Filter](bloom-filter.md) — a Bloom filter is a compact probabilistic set that can prove an item is absent but may falsely report that it is present.
- [Count-Min Sketch](count-min-sketch.md) — a Count-Min Sketch estimates item frequencies in a stream using several small hash-indexed counters.

## Detailed guide

- [Probabilistic Structures: Bloom Filters and Friends](../guides/part-2-data-structures/2.110-probabilistic-structures.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
