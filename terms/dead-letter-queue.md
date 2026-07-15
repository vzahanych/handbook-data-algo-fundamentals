# Dead-Letter Queue

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A dead-letter queue stores messages that repeatedly fail normal processing or violate a policy.

It isolates poison messages from the main flow, but it is useful only when monitored and paired with diagnosis, replay, or disposal procedures.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Message Queue](message-queue.md) — a message queue stores work until a consumer is ready to process it.
- [Competing Consumers](competing-consumers.md) — competing consumers are multiple workers reading from the same queue so each message is handled by one of them.
- [Acknowledgement](acknowledgement.md) — an acknowledgement tells a broker that a delivered message has been processed far enough to remove or advance it.

## Detailed guide

- [Messaging and Queues](../guides/part-5-communication-patterns/5.020-messaging-and-queues.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
