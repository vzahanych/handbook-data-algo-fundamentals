# Workload Shape

Part of [Data Structures and Algorithms terms](../010-terms.md) → [The problem-solving model](../010-terms.md#the-problem-solving-model).

Workload shape is the combination of data size, operation mix, ordering, update rate, key distribution, concurrency, and latency requirements a design must serve.

A structure is only good relative to this shape: a sorted slice may beat a hash table for tiny static data, while a B-tree wins when range scans and storage locality dominate.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Data Structure](data-structure.md) — a data structure is a deliberate arrangement of data that makes selected operations cheap while making other operations more expensive.
- [Complexity](complexity.md) — complexity describes how an algorithm’s resource consumption grows as one or more input dimensions grow.
- [Trade-off](trade-off.md) — a trade-off is an intentional exchange of one desirable property for another, such as memory for speed, ordering for constant-time lookup, or decoupling for operational complexity.

## Detailed guide

- [Choosing the Right Structure](../guides/part-6-practice/6.010-choosing-the-right-structure.md)

[↑ Back to The problem-solving model](../010-terms.md#the-problem-solving-model)
