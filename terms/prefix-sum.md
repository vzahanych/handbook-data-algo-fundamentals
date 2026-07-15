# Prefix Sum

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

A prefix sum stores cumulative values so that a range aggregate can be obtained from two prefix values.

It trades O(n) preprocessing and memory for O(1) range-sum queries and often handles cases where a sliding window cannot shrink monotonically.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Two Pointers](two-pointers.md) — the two-pointers technique moves two indexes through a sequence while maintaining a relationship between the regions they delimit.
- [Sliding Window](sliding-window.md) — a sliding window maintains incremental state for a contiguous region while its boundaries move forward.
- [Recursion](recursion.md) — recursion solves a problem by calling the same procedure on a strictly smaller instance until a base case is reached.

## Detailed guide

- [Two Pointers and Sliding Window](../guides/part-3-algorithms/3.030-two-pointers-and-sliding-window.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
