# Topological Sort

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

A topological sort orders the vertices of a DAG so every prerequisite appears before the vertices that depend on it.

It turns dependency constraints into a valid execution order and also reveals a cycle when no full ordering exists.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Shortest Path](shortest-path.md) — a shortest-path problem asks for the minimum-cost route between vertices under a defined edge-cost model.
- [Edge Relaxation](edge-relaxation.md) — edge relaxation tries to improve a known distance to one vertex by traveling through another vertex and an edge.
- [Dijkstra Algorithm](dijkstra-algorithm.md) — dijkstra’s algorithm repeatedly finalizes the unsettled vertex with the smallest known distance and relaxes its outgoing edges.

## Detailed guide

- [Shortest Paths and Topological Sort](../guides/part-3-algorithms/3.060-shortest-paths-and-topological-sort.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
