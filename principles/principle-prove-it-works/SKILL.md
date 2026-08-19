---
name: principle-prove-it-works
description: "Apply after a task, before declaring done. Verify against the real artifact, not a proxy or 'it compiles'."
---

# Prove It Works

After completing a task, verify against the real artifact, not a proxy or "it compiles".

## When to apply

- After implementing a feature
- After fixing a bug
- Before declaring a task complete

## Rules

- **Run the actual code.** Don't just check types or syntax. Execute the function, call the API, render the component.
- **Test the real path.** Unit tests are good. Integration tests are better. Manual verification is sometimes necessary.
- **Check the output.** Don't assume success. Print the result, inspect the state, verify the side effect.
- **Verify at the boundary.** Test where your code meets the outside world: network calls, file I/O, user input.
- **Test error cases.** The happy path works. What about the unhappy path? Does it fail gracefully?

## OpenCode mapping

Use these tools for verification:
- `bash` — Run tests, execute scripts, check output
- `read` — Inspect file contents after writes
- `lsp_diagnostics` — Check for type errors

## The tell

If you can't point to the exact output that proves your change works, you haven't verified enough.
