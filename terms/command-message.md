# Command Message

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A command message asks a specific capability or owner to perform an action.

Unlike an event, it expresses intent and may be accepted or rejected, so ownership, idempotency, and result handling must be clear.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Publish-Subscribe](publish-subscribe.md) — publish-subscribe delivers each published message to multiple interested subscribers rather than to one competing worker.
- [Event](event.md) — an event is a statement that something already happened in a domain or system.
- [Event-Driven Architecture](event-driven-architecture.md) — event-driven architecture coordinates components through emitted facts and asynchronous reactions.

## Detailed guide

- [Pub/Sub and Event-Driven Architecture](../guides/part-5-communication-patterns/5.030-pub-sub-and-event-driven.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
