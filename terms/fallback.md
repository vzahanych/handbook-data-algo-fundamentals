# Fallback

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A fallback returns an alternative result or reduced capability when the preferred dependency is unavailable.

It is safe only when stale, cached, partial, or default data is acceptable and does not silently violate business correctness.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Circuit Breaker](circuit-breaker.md) — a circuit breaker stops calling a dependency after failures cross a threshold and later allows controlled probes for recovery.
- [Bulkhead](bulkhead.md) — a bulkhead isolates resource pools so overload or failure in one dependency or workload cannot consume all shared capacity.
- [Exponential Backoff and Jitter](exponential-backoff-and-jitter.md) — exponential backoff increases delay between retries, while jitter randomizes the delay across clients.

## Detailed guide

- [Resilience Patterns](../guides/part-5-communication-patterns/5.050-resilience-patterns.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
