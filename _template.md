# <Topic>

## Mental model

One or two paragraphs: the smallest accurate picture of the structure or
algorithm. Add an ASCII diagram when the topic is about memory/pointer shape.

## Minimal example

One tiny Go snippet that makes the mental model observable. Prefer: one good
path, one trap, one fixed version if needed. One example — not five.

## Complexity

A short table: operation → time → space, with the *reason* in one phrase.
Complexity without the reason is trivia; the reason is the mental model.

| Operation | Time | Why |
| --------- | ---- | --- |
| ...       | O(…) | ... |

## How it works

The implementation model in prose: the invariant the structure maintains, or
the loop invariant the algorithm preserves. This is what lets you re-derive
the code instead of memorizing it.

## When to reach for it

What follows from the model in practice: workload shapes it wins on, shapes it
loses on, what you'd use instead. 3–7 bullets.

## Common traps

Real bugs people write because they hold the wrong model.
Prefer **bug → reason → fix** blocks over long bullet runs.

## What to remember

3–5 bullets a reader should retain after closing the chapter.

## Interview questions

Short questions with one-line strong answers — complete enough to say aloud.
