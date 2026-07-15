# Tabulation

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core algorithms](../010-terms.md#core-algorithms).

Tabulation is bottom-up dynamic programming that fills a table in an order where every dependency is already available.

It avoids recursion overhead and can enable memory compression, but requires a correct fill order and explicit base states.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Dynamic Programming](dynamic-programming.md) — dynamic programming solves overlapping subproblems once and reuses their answers.
- [Memoization](memoization.md) — memoization is top-down dynamic programming that caches results of recursive subproblems on demand.
- [Backtracking](backtracking.md) — backtracking performs depth-first search over partial solutions, choosing an option, exploring it, undoing the choice, and trying another.

## Detailed guide

- [Dynamic Programming](../guides/part-3-algorithms/3.080-dynamic-programming.md)

[↑ Back to Core algorithms](../010-terms.md#core-algorithms)
