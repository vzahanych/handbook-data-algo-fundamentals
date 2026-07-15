# Path Compression

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

Path compression rewrites parent links during a Union-Find lookup so visited elements point closer to the set root.

Repeated finds flatten the forest and are the main reason Union-Find approaches constant-time behavior.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Union-Find](union-find.md) — union-Find maintains a collection of disjoint sets under two operations: find an element’s representative and merge two sets.
- [Bloom Filter](bloom-filter.md) — a Bloom filter is a compact probabilistic set that can prove an item is absent but may falsely report that it is present.

## Detailed guide

- [Union-Find (Disjoint Sets)](../guides/part-2-data-structures/2.100-union-find.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
