# Retry

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A retry repeats an operation after a transient failure or uncertain result.

Retries improve availability only when the operation is safe to repeat, attempts are bounded, and backoff prevents added load from amplifying the original failure.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Request-Response](request-response.md) — request-response is an interaction in which one party sends a request and waits for a corresponding result or failure.
- [Remote Procedure Call](remote-procedure-call.md) — a remote procedure call, or RPC, presents a network interaction through a function-like interface.
- [Timeout](timeout.md) — a timeout is a local limit on how long an operation may wait before the caller stops waiting.

## Detailed guide

- [Request-Response and RPC](../guides/part-5-communication-patterns/5.010-request-response-and-rpc.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
