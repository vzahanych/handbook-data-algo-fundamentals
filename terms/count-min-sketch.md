# Count-Min Sketch

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A Count-Min Sketch estimates item frequencies in a stream using several small hash-indexed counters.

It overestimates rather than underestimates and trades exact counts for bounded memory at very large cardinality.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Bloom Filter](bloom-filter.md) — a Bloom filter is a compact probabilistic set that can prove an item is absent but may falsely report that it is present.
- [HyperLogLog](hyperloglog.md) — hyperLogLog estimates the number of distinct items by observing statistical patterns in hashed values.

## Detailed guide

- [Probabilistic Structures: Bloom Filters and Friends](../guides/part-2-data-structures/2.110-probabilistic-structures.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
