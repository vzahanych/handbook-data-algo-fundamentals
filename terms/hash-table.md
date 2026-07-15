# Hash Table

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Core data structures](../010-terms.md#core-data-structures).

A hash table maps a key to an array location using a hash function and resolves collisions when multiple keys choose the same area.

It provides O(1) expected exact lookup when the load factor is controlled, but it does not preserve key order.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Hash Function](hash-function.md) — a hash function deterministically converts a key into a fixed-size value used to choose a table location.
- [Hash Collision](hash-collision.md) — a hash collision occurs when different keys map to the same table location or hash value.
- [Load Factor](load-factor.md) — load factor is the ratio of stored entries to available hash-table slots.

## Detailed guide

- [Hash Tables](../guides/part-2-data-structures/2.040-hash-tables.md)

[↑ Back to Core data structures](../010-terms.md#core-data-structures)
