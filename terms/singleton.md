# Singleton

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Software design patterns](../010-terms.md#software-design-patterns).

A singleton enforces or exposes one process-wide instance of a component.

The lifetime requirement may be legitimate, but hidden global access creates coupling and test pollution; constructing once and injecting the instance is usually safer.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Dependency Injection](dependency-injection.md) — dependency injection supplies an object’s collaborators from the outside instead of constructing or locating them internally.
- [Factory](factory.md) — a factory centralizes the decision about which concrete implementation to construct and can return a shared interface.
- [Builder](builder.md) — a builder accumulates construction choices and creates a validated object once configuration is complete.

## Detailed guide

- [Creational Patterns](../guides/part-4-design-patterns/4.020-creational-patterns.md)

[↑ Back to Software design patterns](../010-terms.md#software-design-patterns)
