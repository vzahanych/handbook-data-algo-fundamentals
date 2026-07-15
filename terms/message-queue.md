# Message Queue

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A message queue stores work until a consumer is ready to process it.

It decouples producers and consumers in time and absorbs temporary rate differences, but introduces delivery semantics, lag, and operational state.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Competing Consumers](competing-consumers.md) — competing consumers are multiple workers reading from the same queue so each message is handled by one of them.
- [Acknowledgement](acknowledgement.md) — an acknowledgement tells a broker that a delivered message has been processed far enough to remove or advance it.
- [Redelivery](redelivery.md) — redelivery is the broker sending a message again because the earlier delivery was not acknowledged or its lease expired.

## Detailed guide

- [Messaging and Queues](../guides/part-5-communication-patterns/5.020-messaging-and-queues.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
