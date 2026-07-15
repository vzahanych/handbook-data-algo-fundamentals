# Circuit Breaker

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A circuit breaker stops calling a dependency after failures cross a threshold and later allows controlled probes for recovery.

It converts repeated slow failure into fast failure, protects resources, and gives the dependency time to recover.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Bulkhead](bulkhead.md) — a bulkhead isolates resource pools so overload or failure in one dependency or workload cannot consume all shared capacity.
- [Exponential Backoff and Jitter](exponential-backoff-and-jitter.md) — exponential backoff increases delay between retries, while jitter randomizes the delay across clients.
- [Rate Limiting](rate-limiting.md) — rate limiting enforces how much traffic a caller, tenant, or workload may submit over time.

## Detailed guide

- [Resilience Patterns](../guides/part-5-communication-patterns/5.050-resilience-patterns.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
