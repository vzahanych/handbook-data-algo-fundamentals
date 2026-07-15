# Bulkhead

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A bulkhead isolates resource pools so overload or failure in one dependency or workload cannot consume all shared capacity.

Separate worker pools, connection pools, and concurrency limits contain blast radius even when the failing path remains active.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Circuit Breaker](circuit-breaker.md) — a circuit breaker stops calling a dependency after failures cross a threshold and later allows controlled probes for recovery.
- [Exponential Backoff and Jitter](exponential-backoff-and-jitter.md) — exponential backoff increases delay between retries, while jitter randomizes the delay across clients.
- [Rate Limiting](rate-limiting.md) — rate limiting enforces how much traffic a caller, tenant, or workload may submit over time.

## Detailed guide

- [Resilience Patterns](../guides/part-5-communication-patterns/5.050-resilience-patterns.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
