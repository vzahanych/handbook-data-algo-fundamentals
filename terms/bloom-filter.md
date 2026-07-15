# Bloom Filter

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A Bloom filter is a compact probabilistic set that can prove an item is absent but may falsely report that it is present.

It is useful as a cheap gate before expensive storage or network lookups when false positives are acceptable and false negatives are not.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Count-Min Sketch](count-min-sketch.md) — a Count-Min Sketch estimates item frequencies in a stream using several small hash-indexed counters.
- [HyperLogLog](hyperloglog.md) — hyperLogLog estimates the number of distinct items by observing statistical patterns in hashed values.
- [Path Compression](path-compression.md) — path compression rewrites parent links during a Union-Find lookup so visited elements point closer to the set root.

## Detailed guide

- [Probabilistic Structures: Bloom Filters and Friends](../guides/part-2-data-structures/2.110-probabilistic-structures.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
