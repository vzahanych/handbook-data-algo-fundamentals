# Visited Set

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

A visited set records graph states that have already been discovered or fully processed.

It prevents infinite revisits in cyclic graphs and determines whether traversal work stays O(V + E) instead of exploding through duplicate paths.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Breadth-First Search](breadth-first-search.md) — breadth-first search explores a graph in layers using a queue.
- [Depth-First Search](depth-first-search.md) — depth-first search follows one path as far as possible before backtracking.
- [Shortest Path](shortest-path.md) — a shortest-path problem asks for the minimum-cost route between vertices under a defined edge-cost model.

## Detailed guide

- [Graph Traversal: BFS and DFS](../guides/part-3-algorithms/3.050-bfs-and-dfs.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
