# Amortized Analysis

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Cost and memory](../010-terms.md#cost-and-memory).

Amortized analysis spreads occasional expensive operations across a longer sequence of cheap operations.

Dynamic-array growth is the classic example: an individual append may copy O(n) elements, but geometric growth makes the average cost per append O(1).

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Time Complexity](time-complexity.md) — time complexity models how the amount of work grows with the size of the input.
- [Space Complexity](space-complexity.md) — space complexity models how much additional memory an algorithm needs as the input grows.
- [Big-O Notation](big-o-notation.md) — big-O notation gives an asymptotic upper bound on growth, such as O(1), O(log n), O(n), or O(n log n).

## Detailed guide

- [Complexity and Big-O](../guides/part-1-foundations/1.010-complexity-and-big-o.md)

[↑ Back to Cost and memory](../010-terms.md#cost-and-memory)
