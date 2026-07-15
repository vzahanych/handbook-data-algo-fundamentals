# Dynamic Array

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A dynamic array is an array-backed sequence that allocates a larger backing array when its capacity is exhausted.

Geometric growth keeps append amortized O(1), but growth copies elements and slices may alias the same backing storage.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Array](array.md) — an array is a contiguous block of same-sized elements addressed by numeric position.
- [Linked List](linked-list.md) — a linked list stores elements in separate nodes connected by references rather than in one contiguous block.

## Detailed guide

- [Arrays and Dynamic Arrays](../guides/part-2-data-structures/2.010-arrays-and-dynamic-arrays.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
