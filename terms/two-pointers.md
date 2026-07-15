# Two Pointers

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

The two-pointers technique moves two indexes through a sequence while maintaining a relationship between the regions they delimit.

When movement is monotonic, it often reduces nested O(n²) scans to O(n), especially on sorted data.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Sliding Window](sliding-window.md) — a sliding window maintains incremental state for a contiguous region while its boundaries move forward.
- [Prefix Sum](prefix-sum.md) — a prefix sum stores cumulative values so that a range aggregate can be obtained from two prefix values.
- [Binary Search on the Answer](binary-search-on-the-answer.md) — binary search on the answer searches a numeric or ordered solution space using a monotonic feasibility test.

## Detailed guide

- [Two Pointers and Sliding Window](../guides/part-3-algorithms/3.030-two-pointers-and-sliding-window.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
