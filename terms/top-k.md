# Top-K

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Practical composition and selection](../010-terms.md#practical-composition-and-selection).

A top-k problem asks for the k largest, smallest, or highest-priority items without necessarily sorting the full input.

A bounded heap reduces work and memory when k is much smaller than n, while full sorting is simpler when complete order is needed anyway.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Composite Data Structure](composite-data-structure.md) — a composite data structure combines two or more ordinary structures so each supplies an operation the others cannot provide efficiently.
- [LRU Cache](lru-cache.md) — a least-recently-used cache evicts the entry that has gone unused for the longest time.
- [Ordered Map](ordered-map.md) — an ordered map combines key-based lookup with a defined iteration order.

## Detailed guide

- [Choosing the Right Structure](../guides/part-6-practice/6.010-choosing-the-right-structure.md)

[↑ Back to Practical composition and selection](../010-terms.md#practical-composition-and-selection)
