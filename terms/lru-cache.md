# LRU Cache

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Practical composition and selection](../010-terms.md#practical-composition-and-selection).

A least-recently-used cache evicts the entry that has gone unused for the longest time.

A hash table provides O(1) lookup while a doubly linked list provides O(1) recency updates and eviction; both must be updated atomically.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Composite Data Structure](composite-data-structure.md) — a composite data structure combines two or more ordinary structures so each supplies an operation the others cannot provide efficiently.
- [Ordered Map](ordered-map.md) — an ordered map combines key-based lookup with a defined iteration order.
- [Top-K](top-k.md) — a top-k problem asks for the k largest, smallest, or highest-priority items without necessarily sorting the full input.

## Detailed guide

- [Choosing the Right Structure](../guides/part-6-practice/6.010-choosing-the-right-structure.md)

[↑ Back to Practical composition and selection](../010-terms.md#practical-composition-and-selection)
