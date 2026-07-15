# Composite Data Structure

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Practical composition and selection](../010-terms.md#practical-composition-and-selection).

A composite data structure combines two or more ordinary structures so each supplies an operation the others cannot provide efficiently.

The design must maintain a cross-structure invariant so updates cannot leave the indexes or ordering views inconsistent.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [LRU Cache](lru-cache.md) — a least-recently-used cache evicts the entry that has gone unused for the longest time.
- [Ordered Map](ordered-map.md) — an ordered map combines key-based lookup with a defined iteration order.
- [Top-K](top-k.md) — a top-k problem asks for the k largest, smallest, or highest-priority items without necessarily sorting the full input.

## Detailed guide

- [Choosing the Right Structure](../guides/part-6-practice/6.010-choosing-the-right-structure.md)

[↑ Back to Practical composition and selection](../010-terms.md#practical-composition-and-selection)
