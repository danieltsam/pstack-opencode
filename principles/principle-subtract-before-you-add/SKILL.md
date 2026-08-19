---
name: principle-subtract-before-you-add
description: "Apply when sequencing an addition, refactor, or rewrite. Remove dead weight first, then build on the simpler base."
---

# Subtract Before You Add

Remove dead weight first, then build on the simpler base.

## When to apply

- Sequencing an addition
- Refactoring existing code
- Planning a rewrite

## Rules

- **Delete before adding.** Remove dead code, unused imports, commented-out blocks, and redundant logic before introducing new features.
- **Simplify before extending.** If the code is complex, simplify it first. New features on a simple base are easier to maintain.
- **Remove layers before adding them.** If there are unnecessary abstractions, remove them before adding new ones.
- **Clean the canvas.** A messy codebase makes new work harder. Clean it up, then build.

## OpenCode mapping

- Use `grep` to find dead code and unused references
- Use `lsp_find_references` to verify code is actually unused before removing

## The tell

If you're adding a feature and the codebase already has 5 layers of abstraction, you're adding to complexity instead of reducing it.
