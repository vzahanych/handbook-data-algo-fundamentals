# Dependency Injection

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Software design patterns](../010-terms.md#software-design-patterns).

Dependency injection supplies an object’s collaborators from the outside instead of constructing or locating them internally.

Dependencies become visible in signatures, tests can substitute implementations, and lifetime ownership moves to the composition root.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Factory](factory.md) — a factory centralizes the decision about which concrete implementation to construct and can return a shared interface.
- [Builder](builder.md) — a builder accumulates construction choices and creates a validated object once configuration is complete.
- [Functional Options](functional-options.md) — functional options represent optional constructor settings as functions applied to an object during construction.

## Detailed guide

- [Creational Patterns](../guides/part-4-design-patterns/4.020-creational-patterns.md)

[↑ Back to Software design patterns](../010-terms.md#software-design-patterns)
