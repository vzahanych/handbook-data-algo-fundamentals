# Shortest Path

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

A shortest-path problem asks for the minimum-cost route between vertices under a defined edge-cost model.

The correct algorithm depends on the model: BFS for unweighted edges, Dijkstra for non-negative weights, Bellman-Ford when negative weights may occur.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Edge Relaxation](edge-relaxation.md) — edge relaxation tries to improve a known distance to one vertex by traveling through another vertex and an edge.
- [Dijkstra Algorithm](dijkstra-algorithm.md) — dijkstra’s algorithm repeatedly finalizes the unsettled vertex with the smallest known distance and relaxes its outgoing edges.
- [Bellman-Ford Algorithm](bellman-ford-algorithm.md) — bellman-Ford repeatedly relaxes every edge to compute shortest paths even when some edge weights are negative.

## Detailed guide

- [Shortest Paths and Topological Sort](../guides/part-3-algorithms/3.060-shortest-paths-and-topological-sort.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
