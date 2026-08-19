---
name: principle-encode-lessons-in-structure
description: "Apply when you catch yourself writing the same instruction a second time. Encode it as a lint, metadata flag, runtime check, or script instead of more text."
---

# Encode Lessons in Structure

Encode it as a lint, metadata flag, runtime check, or script instead of more text.

## When to apply

- Writing the same instruction repeatedly
- Enforcing conventions
- Preventing recurring mistakes

## Rules

- **Automate, don't narrate.** If you're writing "don't do X" in comments, add a lint rule instead.
- **Use types for enforcement.** If a pattern should never occur, make it a type error.
- **Write scripts for repetition.** If you're doing the same manual steps, write a script.
- **Use metadata for conventions.** If a file should always have a header, enforce it with a tool.
- **Prevent, don't document.** Documentation is a fallback. Prevention is better.

## OpenCode mapping

- Use `bash` to create and run lint scripts
- Use `write` to create automation scripts
- Use `skill(name="tdd")` to add tests that enforce patterns

## The tell

If you're writing the same warning in comments for the third time, you should have automated it.
