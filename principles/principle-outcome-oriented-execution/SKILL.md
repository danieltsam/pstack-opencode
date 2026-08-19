---
name: principle-outcome-oriented-execution
description: "Apply to planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture, don't preserve throwaway compatibility states."
---

# Outcome-Oriented Execution

Converge on the target architecture, don't preserve throwaway compatibility states.

## When to apply

- Planned rewrites
- Migrations
- Multi-phase projects

## Rules

- **Define the target state.** Know exactly what the end result looks like before starting.
- **Set phase boundaries.** Break work into phases with clear completion criteria.
- **Don't preserve throwaway states.** If a compatibility layer is temporary, remove it when done.
- **Converge, don't diverge.** Each phase should move closer to the target, not create new intermediate states.
- **Verify at boundaries.** Each phase should be independently verifiable.

## OpenCode mapping

- Use `todowrite` to track phase progress
- Use `task(run_in_background=true)` for parallel phase work

## The tell

If you're in phase 3 of a migration and still maintaining phase 1 compatibility code, you're not converging.
