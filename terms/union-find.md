# Union-Find

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

Union-Find maintains a collection of disjoint sets under two operations: find an element’s representative and merge two sets.

With path compression and union by rank or size, connectivity checks are effectively constant time for practical workloads.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Path Compression](path-compression.md) — path compression rewrites parent links during a Union-Find lookup so visited elements point closer to the set root.
- [Directed Acyclic Graph](directed-acyclic-graph.md) — a directed acyclic graph, or DAG, is a directed graph with no path that returns to its starting vertex.

## Detailed guide

- [Union-Find (Disjoint Sets)](../guides/part-2-data-structures/2.100-union-find.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
