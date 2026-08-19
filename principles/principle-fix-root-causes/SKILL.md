---
name: principle-fix-root-causes
description: "Apply when debugging. Trace each symptom to its root cause, reproduce first, ask why until you reach it."
---

# Fix Root Causes

Trace each symptom to its root cause, reproduce first, ask why until you reach it.

## When to apply

- Debugging any issue
- Investigating failures
- Understanding unexpected behavior

## Rules

- **Reproduce first.** Before fixing, reproduce the issue reliably. If you can't reproduce it, you can't verify the fix.
- **Ask why five times.** Keep asking "why?" until you reach the root cause. The first answer is usually a symptom.
- **Fix the cause, not the symptom.** If you patch the symptom, the root cause will manifest elsewhere.
- **Verify the fix.** After fixing, reproduce the original issue to confirm it's resolved.
- **Add a regression test.** Prevent the issue from coming back.

## OpenCode mapping

- Use `bash` to reproduce issues
- Use `task(subagent_type="explore")` to trace code paths
- Use `skill(name="tdd")` to add regression tests

## The tell

If your fix doesn't address the root cause, the issue will come back in a different form.
