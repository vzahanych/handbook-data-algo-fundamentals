# Load Shedding

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

Load shedding deliberately rejects or degrades work when the system lacks capacity to complete it reliably.

Rejecting early preserves latency and recovery for admitted requests; accepting everything creates longer queues and broader failure.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Circuit Breaker](circuit-breaker.md) — a circuit breaker stops calling a dependency after failures cross a threshold and later allows controlled probes for recovery.
- [Bulkhead](bulkhead.md) — a bulkhead isolates resource pools so overload or failure in one dependency or workload cannot consume all shared capacity.
- [Exponential Backoff and Jitter](exponential-backoff-and-jitter.md) — exponential backoff increases delay between retries, while jitter randomizes the delay across clients.

## Detailed guide

- [Resilience Patterns](../guides/part-5-communication-patterns/5.050-resilience-patterns.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
