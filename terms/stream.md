# Stream

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Communication and distributed systems](../010-terms.md#communication-and-distributed-systems).

A stream is a potentially unbounded ordered flow of records processed incrementally rather than as one finite batch.

Streaming systems must define partition ordering, flow control, recovery position, and how time-based computations handle late data.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Backpressure](backpressure.md) — backpressure is a signal or mechanism that prevents a fast producer from overwhelming a slower consumer.
- [Flow Control](flow-control.md) — flow control regulates how much data a sender may have in flight based on receiver capacity.
- [Event Time and Processing Time](event-time-and-processing-time.md) — event time is when a record’s real-world event occurred, while processing time is when the system handled it.

## Detailed guide

- [Streaming and Backpressure](../guides/part-5-communication-patterns/5.040-streaming-and-backpressure.md)

[↑ Back to Communication and distributed systems](../010-terms.md#communication-and-distributed-systems)
