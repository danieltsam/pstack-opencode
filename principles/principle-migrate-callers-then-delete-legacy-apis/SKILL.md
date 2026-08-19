---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Apply when introducing a new internal API while old callers exist. Migrate and delete in one wave."
---

# Migrate Callers Then Delete Legacy APIs

Migrate and delete in one wave.

## When to apply

- Introducing a new internal API
- Replacing deprecated functions
- Refactoring module boundaries

## Rules

- **Introduce and migrate together.** Don't introduce a new API and leave the old one around "for now."
- **Migrate all callers.** Find every usage of the old API and migrate it.
- **Delete the old API.** Once all callers are migrated, delete the old API completely.
- **One wave.** Don't migrate some callers now and some later. Do it all at once.
- **Verify after migration.** Run tests to ensure nothing broke.

## OpenCode mapping

- Use `lsp_find_references` to find all callers of the old API
- Use `grep` to search for usages across the codebase

## The tell

If you've introduced a new API but the old one still exists with some callers, you're in a half-migrated state.
