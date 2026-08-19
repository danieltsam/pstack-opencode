---
name: principle-boundary-discipline
description: "Apply when wiring validation, error handling, or framework adapters. Guards at system boundaries, trust internal types, keep business logic pure."
---

# Boundary Discipline

Guards at system boundaries, trust internal types, keep business logic pure.

## When to apply

- Wiring validation
- Error handling
- Framework adapters
- API boundaries

## Rules

- **Validate at boundaries.** Check external input (API requests, file reads, user input) at the point of entry. Don't pass invalid data inward.
- **Trust internal types.** Once past the boundary, trust the types. Don't re-validate internally.
- **Keep business logic pure.** Business rules should not depend on framework specifics (HTTP, database, file system).
- **Isolate adapters.** Framework code (Express routes, database queries) should be thin wrappers that translate to/from your domain types.
- **Fail fast at boundaries.** If external data is invalid, throw immediately. Don't accumulate errors.

## OpenCode mapping

When implementing boundaries:
- Validate input with `question` tool for user input
- Use `lsp_diagnostics` to verify type safety at boundaries
- Use `bash` to test boundary behavior

## The tell

If your business logic imports from `express` or `prisma`, your boundaries are leaking.
