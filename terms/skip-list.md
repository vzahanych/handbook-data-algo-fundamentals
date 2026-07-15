# Skip List

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A skip list maintains several probabilistic levels of forward links above an ordered linked list.

The higher levels skip large ranges, producing expected O(log n) search and update with simpler concurrency behavior than many balanced trees.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Balanced Search Tree](balanced-search-tree.md) — a balanced search tree maintains a height bound while keys are inserted and removed.
- [AVL Tree](avl-tree.md) — an AVL tree is a balanced binary search tree that tightly limits the height difference between child subtrees.
- [Red-Black Tree](red-black-tree.md) — a red-black tree is a balanced binary search tree whose coloring rules keep height logarithmic.

## Detailed guide

- [Balanced Trees and B-Trees](../guides/part-2-data-structures/2.060-balanced-trees-and-b-trees.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
