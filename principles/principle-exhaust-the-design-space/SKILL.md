---
name: principle-exhaust-the-design-space
description: "Apply to novel interactions or architectural decisions with no precedent. Build 2-3 competing prototypes and compare before committing."
---

# Exhaust the Design Space

Build 2-3 competing prototypes and compare before committing.

## When to apply

- Novel interactions
- Architectural decisions with no precedent
- Design fork decisions

## Rules

- **Explore alternatives.** Before committing to a design, consider at least 2-3 alternatives.
- **Prototype quickly.** Build throwaway sketches to test ideas cheaply.
- **Compare on criteria.** Evaluate alternatives against concrete criteria, not gut feel.
- **Document the choice.** Record why you chose one alternative over others.
- **Don't over-explore.** 2-3 alternatives is usually enough. More than that is analysis paralysis.

## OpenCode mapping

- Use `skill(name="arena")` for parallel design exploration
- Use `task(subagent_type="oracle")` for architecture consultation

## The tell

If you committed to the first design without considering alternatives, you haven't exhausted the design space.
