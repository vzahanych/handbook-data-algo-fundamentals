# Backtracking

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

Backtracking performs depth-first search over partial solutions, choosing an option, exploring it, undoing the choice, and trying another.

It is the direct model for permutations and constraint satisfaction, but its exponential search must be controlled with pruning and deduplication.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Pruning](pruning.md) — pruning stops exploring a partial solution when it cannot lead to a valid or better complete solution.
- [Tabulation](tabulation.md) — tabulation is bottom-up dynamic programming that fills a table in an order where every dependency is already available.

## Detailed guide

- [Backtracking](../guides/part-3-algorithms/3.090-backtracking.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
