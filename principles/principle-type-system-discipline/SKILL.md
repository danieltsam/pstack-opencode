---
name: principle-type-system-discipline
description: "Apply when designing types or a signature in any typed language. Make illegal states unrepresentable, brand primitives, parse external data at boundaries."
---

# Type System Discipline

Make illegal states unrepresentable, brand primitives, parse external data at boundaries.

## When to apply

- Designing types or interfaces
- Defining function signatures
- Working with external data

## Rules

- **Make illegal states unrepresentable.** Use the type system to prevent invalid combinations. If a user can't be both active and deleted, the types should prevent it.
- **Brand primitives.** Don't pass raw strings or numbers around. Create branded types: `type UserId = string & { __brand: 'UserId' }`.
- **Parse at boundaries.** External data (API responses, file contents) should be parsed into typed structures at the boundary. Use Zod, io-ts, or similar.
- **Use discriminated unions.** Instead of optional fields, use tagged unions. The tag tells you which fields are valid.
- **Prefer composition over inheritance.** Types should be composed from smaller, focused types.

## OpenCode mapping

- Use `lsp_diagnostics` to verify type correctness
- Use `lsp_find_references` to understand type usage across the codebase

## The tell

If you're using `as` casts or `!` non-null assertions frequently, your types aren't disciplined enough.
