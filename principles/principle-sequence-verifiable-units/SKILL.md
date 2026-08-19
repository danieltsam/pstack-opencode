---
name: principle-sequence-verifiable-units
description: "Apply to multi-step work and how you stack commits. Break work into small units that each end in a check."
---

# Sequence Work into Verifiable Units

Break work into small units that each end in a check.

## When to apply

- Multi-step work
- Stacking commits
- Planning PRs

## Rules

- **Small, verifiable units.** Each unit should be independently compilable, testable, and reviewable.
- **Verify before moving on.** Don't proceed to the next unit until the current one is verified.
- **One concern per unit.** Each unit should do one thing well.
- **Stack commits.** Build on verified units, don't accumulate unverified changes.
- **Order for reviewability.** Sequence units so reviewers can understand the progression.

## OpenCode mapping

- Use `todowrite` to track unit progress
- Use `bash` to verify each unit before proceeding

## The tell

If you have 500 lines of uncommitted changes, you've gone too long without a verifiable unit.
