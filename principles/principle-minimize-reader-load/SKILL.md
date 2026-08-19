---
name: principle-minimize-reader-load
description: "Apply when reviewing or shaping code that's hard to trace. Count layers and hidden state, collapse one-caller wrappers, shrink mutable scope."
---

# Minimize Reader Load

Count layers and hidden state, collapse one-caller wrappers, shrink mutable scope.

## When to apply

- Reviewing code that's hard to trace
- Shaping code for maintainability
- Onboarding new developers

## Rules

- **Count layers.** If understanding a function requires tracing through 3+ layers, flatten it.
- **Identify hidden state.** Global variables, singletons, implicit context — make them explicit.
- **Collapse one-caller wrappers.** If a function is called only once, inline it.
- **Shrink mutable scope.** Variables should be declared as close to their use as possible.
- **Name things clearly.** If you need a comment to explain what a variable means, rename it.
- **Prefer linear flow.** Avoid deep nesting, complex conditionals, and recursive calls when loops suffice.

## OpenCode mapping

- Use `lsp_symbols` to understand code structure
- Use `lsp_find_references` to check if functions are called multiple times

## The tell

If reading a function requires scrolling back and forth to understand what's happening, the reader load is too high.
