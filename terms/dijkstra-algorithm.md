# Dijkstra Algorithm

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

Dijkstra’s algorithm repeatedly finalizes the unsettled vertex with the smallest known distance and relaxes its outgoing edges.

A priority queue makes it efficient, but correctness requires non-negative edge weights so finalized distances cannot later improve.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Shortest Path](shortest-path.md) — a shortest-path problem asks for the minimum-cost route between vertices under a defined edge-cost model.
- [Edge Relaxation](edge-relaxation.md) — edge relaxation tries to improve a known distance to one vertex by traveling through another vertex and an edge.
- [Bellman-Ford Algorithm](bellman-ford-algorithm.md) — bellman-Ford repeatedly relaxes every edge to compute shortest paths even when some edge weights are negative.

## Detailed guide

- [Shortest Paths and Topological Sort](../guides/part-3-algorithms/3.060-shortest-paths-and-topological-sort.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
