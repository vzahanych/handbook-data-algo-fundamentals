# Binary Search

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

Binary search repeatedly discards half of an ordered search interval.

Its invariant is that the answer remains inside the current interval, giving O(log n) search when the data or predicate is monotonic.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Monotonic Predicate](monotonic-predicate.md) — a monotonic predicate changes truth value in only one direction across an ordered domain.
- [Binary Search on the Answer](binary-search-on-the-answer.md) — binary search on the answer searches a numeric or ordered solution space using a monotonic feasibility test.
- [Counting Sort](counting-sort.md) — counting sort orders integer-like keys by counting how many times each key value occurs.

## Detailed guide

- [Binary Search](../guides/part-3-algorithms/3.020-binary-search.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
