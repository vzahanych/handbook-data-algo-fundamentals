# Event Time and Processing Time

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

Event time is when a record’s real-world event occurred, while processing time is when the system handled it.

Out-of-order and delayed records make the distinction essential for correct windows, alerts, and analytics.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Stream](stream.md) — a stream is a potentially unbounded ordered flow of records processed incrementally rather than as one finite batch.
- [Backpressure](backpressure.md) — backpressure is a signal or mechanism that prevents a fast producer from overwhelming a slower consumer.
- [Flow Control](flow-control.md) — flow control regulates how much data a sender may have in flight based on receiver capacity.

## Detailed guide

- [Streaming and Backpressure](../guides/part-5-communication-patterns/5.040-streaming-and-backpressure.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
