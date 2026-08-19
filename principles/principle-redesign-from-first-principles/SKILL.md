---
name: principle-redesign-from-first-principles
description: "Apply when integrating a new requirement into an existing design. Redesign as if it had been foundational from day one."
---

# Redesign from First Principles

Redesign as if it had been foundational from day one.

## When to apply

- Integrating a new requirement into an existing design
- Refactoring to accommodate new features

## Rules

- **Don't bolt on.** When adding a new requirement, don't just add another case to existing logic.
- **Redesign from scratch.** Ask: "If I were building this today with this requirement, what would the design look like?"
- **Migrate to the new design.** Move from the old design to the new one, don't accumulate layers.
- **Delete the old.** Once migrated, remove the old code completely.

## OpenCode mapping

- Use `task(subagent_type="oracle")` for architecture consultation
- Use `skill(name="arena")` to explore design alternatives

## The tell

If you're adding "just one more if/else" to accommodate a new requirement, you're bolting on instead of redesigning.
