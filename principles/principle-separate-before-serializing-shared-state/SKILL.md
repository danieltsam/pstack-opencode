---
name: principle-separate-before-serializing-shared-state
description: "Apply when concurrent actors might write the same file, branch, key, or object. Eliminate the sharing first."
---

# Separate Before Serializing Shared State

Eliminate the sharing first.

## When to apply

- Concurrent actors writing to the same resource
- Shared mutable state
- Parallel work on shared files

## Rules

- **Eliminate sharing first.** Before adding locks or serialization, ask: can we separate the state so it's not shared?
- **Partition by ownership.** Give each actor its own state. Merge at the end if needed.
- **Use immutable data.** Immutable data can be shared safely without serialization.
- **Serialize only when necessary.** If sharing is unavoidable, serialize access explicitly.
- **Document the sharing.** If state must be shared, document why and how it's synchronized.

## OpenCode mapping

- Use `task(run_in_background=true)` for parallel work, but ensure agents work on separate files
- Use git worktrees for isolated workspaces

## The tell

If you're adding locks to fix race conditions, ask whether you could eliminate the sharing instead.
