---
name: principle-make-operations-idempotent
description: "Apply when designing commands, lifecycle steps, or loops that run amid crashes and retries. Converge to the same end state."
---

# Make Operations Idempotent

Converge to the same end state regardless of how many times the operation runs.

## When to apply

- Designing commands
- Lifecycle steps
- Loops that run amid crashes and retries

## Rules

- **Same input, same output.** Running the operation twice should produce the same result as running it once.
- **Handle duplicates gracefully.** If a request comes in twice, don't create duplicates.
- **Use natural keys.** Don't rely on auto-increment IDs for uniqueness. Use natural keys that are inherently unique.
- **Check before creating.** Before creating a resource, check if it already exists.
- **Use upserts.** Insert or update, don't fail on duplicates.

## OpenCode mapping

- Use `bash` to test idempotency by running operations multiple times

## The tell

If running a script twice creates duplicates or errors, it's not idempotent.
