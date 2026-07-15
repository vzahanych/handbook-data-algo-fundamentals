# Facade

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Software design patterns](../010-terms.md#software-design-patterns).

A facade exposes a small, purpose-built interface over a larger subsystem.

It reduces caller knowledge and allows the subsystem to change, but can become a god object if every special case is added to the same wrapper.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Composition](composition.md) — composition builds behavior by arranging smaller objects or functions rather than inheriting from a large hierarchy.
- [Adapter](adapter.md) — an adapter translates one interface or data model into another while preserving the underlying behavior.
- [Decorator](decorator.md) — a decorator wraps an object with the same interface and adds behavior before, after, or around delegation.

## Detailed guide

- [Structural Patterns](../guides/part-4-design-patterns/4.030-structural-patterns.md)

[↑ Back to Software design patterns](../010-terms.md#software-design-patterns)
