# Composition

Part of [Data Structures and Algorithms terms](../010-terms.md) → [Software design patterns](../010-terms.md#software-design-patterns).

Composition builds behavior by arranging smaller objects or functions rather than inheriting from a large hierarchy.

It keeps responsibilities local and lets combinations vary per instance, which is why it is the dominant pattern mechanism in Go.

The term page gives the compact mental model. The linked guide develops the invariant, complexity or trade-offs, implementation consequences, examples, common traps, and recall questions.

## Related terms

- [Adapter](adapter.md) — an adapter translates one interface or data model into another while preserving the underlying behavior.
- [Decorator](decorator.md) — a decorator wraps an object with the same interface and adds behavior before, after, or around delegation.
- [Proxy](proxy.md) — a proxy preserves an interface while controlling access to the real object.

## Detailed guide

- [Structural Patterns](../guides/part-4-design-patterns/4.030-structural-patterns.md)

[↑ Back to Software design patterns](../010-terms.md#software-design-patterns)
