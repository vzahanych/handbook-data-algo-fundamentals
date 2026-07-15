# Builder

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Software design patterns](../010-terms.md#software-design-patterns).

A builder accumulates construction choices and creates a validated object once configuration is complete.

It is useful when construction has many optional or ordered steps, but partially built objects should not escape into normal use.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Dependency Injection](dependency-injection.md) — dependency injection supplies an object’s collaborators from the outside instead of constructing or locating them internally.
- [Factory](factory.md) — a factory centralizes the decision about which concrete implementation to construct and can return a shared interface.
- [Functional Options](functional-options.md) — functional options represent optional constructor settings as functions applied to an object during construction.

## Detailed guide

- [Creational Patterns](../guides/part-4-design-patterns/4.020-creational-patterns.md)

[↑ Back to Software design patterns](../010-terms.md#software-design-patterns)
