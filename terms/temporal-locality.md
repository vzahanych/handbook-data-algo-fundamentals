# Temporal Locality

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Cost and memory](../010-terms.md#cost-and-memory).

Temporal locality is the tendency to reuse the same data or instructions within a short period.

Frequently reused working sets remain in fast caches, while data revisited only after a long delay is more likely to be fetched again from slower memory.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Memory Hierarchy](memory-hierarchy.md) — the memory hierarchy is the layered path from CPU registers and caches through RAM to persistent storage, with larger layers becoming progressively slower.
- [Cache Line](cache-line.md) — a cache line is the fixed-size block of adjacent memory transferred between main memory and a CPU cache.
- [Spatial Locality](spatial-locality.md) — spatial locality is the tendency to access memory addresses close to addresses accessed recently.

## Detailed guide

- [Memory Hierarchy and Locality](../guides/part-1-foundations/1.020-memory-hierarchy-and-locality.md)

[↑ Back to Cost and memory](../010-terms.md#cost-and-memory)
