# Sliding Window

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

A sliding window maintains incremental state for a contiguous region while its boundaries move forward.

It avoids recomputing each region from scratch and works when adding and removing boundary elements updates validity predictably.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Two Pointers](two-pointers.md) — the two-pointers technique moves two indexes through a sequence while maintaining a relationship between the regions they delimit.
- [Prefix Sum](prefix-sum.md) — a prefix sum stores cumulative values so that a range aggregate can be obtained from two prefix values.

## Detailed guide

- [Two Pointers and Sliding Window](../guides/part-3-algorithms/3.030-two-pointers-and-sliding-window.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
