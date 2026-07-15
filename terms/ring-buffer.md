# Ring Buffer

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A ring buffer stores a bounded queue in an array and wraps read and write indexes back to the beginning.

It avoids shifting elements and repeated allocation, making it useful for bounded queues, streaming buffers, and recent-history windows.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Stack](stack.md) — a stack is a last-in, first-out structure: the newest item is removed first.
- [Queue](queue.md) — a queue is a first-in, first-out structure: the oldest item is removed first.
- [Deque](deque.md) — a deque is a double-ended queue that supports insertion and removal at both ends.

## Detailed guide

- [Stacks and Queues](../guides/part-2-data-structures/2.030-stacks-and-queues.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
