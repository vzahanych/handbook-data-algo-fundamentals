# Idempotency Key

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

An idempotency key is a stable identifier that lets a service recognize repeated attempts of the same logical request.

The service stores or reconstructs the first outcome so later attempts do not repeat side effects.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Request-Response](request-response.md) — request-response is an interaction in which one party sends a request and waits for a corresponding result or failure.
- [Remote Procedure Call](remote-procedure-call.md) — a remote procedure call, or RPC, presents a network interaction through a function-like interface.
- [Timeout](timeout.md) — a timeout is a local limit on how long an operation may wait before the caller stops waiting.

## Detailed guide

- [Request-Response and RPC](../guides/part-5-communication-patterns/5.010-request-response-and-rpc.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
