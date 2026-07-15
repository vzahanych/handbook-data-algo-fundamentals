# Heap

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A heap is an array-backed tree with a weak order invariant, such as every parent being no greater than its children in a min-heap.

The invariant exposes the minimum or maximum in O(1) and supports insertion and removal in O(log n), but does not keep all elements sorted.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Priority Queue](priority-queue.md) — a priority queue removes the item with the highest or lowest priority rather than the oldest item.
- [Skip List](skip-list.md) — a skip list maintains several probabilistic levels of forward links above an ordered linked list.

## Detailed guide

- [Heaps and Priority Queues](../guides/part-2-data-structures/2.070-heaps-and-priority-queues.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
