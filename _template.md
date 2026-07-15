# Handbook Pattern

This handbook follows the same term-first structure used by the Bitcoin handbook.

## `010-terms.md`

```markdown
# Mental Model: <Subject> as a System

One paragraph explaining the scope and top-down reading order.

## Contents

- [System layer](#system-layer) — [Term A](terms/term-a.md) · [Term B](terms/term-b.md)

## System layer

**[Term A](terms/term-a.md)** is a direct, human-readable working definition followed by the consequence that makes the term useful.
```

## `terms/<term>.md`

```markdown
# Term

Part of [Subject terms](../010-terms.md) → [System layer](../010-terms.md#system-layer).

A direct definition in ordinary language.

A second paragraph placing the term inside the larger mechanism and explaining why it matters.

A third paragraph connects the concise term page to the detailed guide.

## Related terms

- [Neighboring term](neighboring-term.md) — why it is related

## Detailed guide

- [Guide title](../guides/path/to/guide.md)
```

## `guides/`

Long-form guides retain examples, complexity or trade-off tables, implementation invariants, usage guidance, traps, recall points, and interview questions. Every guide links back to the canonical term map and lists its key term pages.

## Navigation rules

- `010-terms.md` is the canonical entry point.
- Every term listed in the map has exactly one dedicated file.
- Every term file links back to the parent map and names its category.
- Related-term links remain inside `terms/`.
- Detailed material belongs in `guides/` rather than competing with the term map.
- `README.md` points to the term map instead of duplicating a second table of contents.
