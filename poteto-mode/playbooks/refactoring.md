# Refactoring Playbook

**Use when:** A behavior-preserving change to structure or shape (rename, extract, inline, dedupe, move).

## Steps

1. **Verify current behavior.** Before refactoring, ensure tests pass and you understand the current behavior.
   - Use `bash` to run tests
   - Document the current behavior

2. **Apply Laziness Protocol.** Ask: can I delete instead of refactor?
   - Use `skill(name="principle-laziness-protocol")`

3. **Plan the refactoring.** Break into small, verifiable units.
   - Each unit should be independently compilable and testable
   - Use `skill(name="principle-sequence-verifiable-units")`

4. **Execute unit by unit.** For each unit:
   - Make the change
   - Run tests
   - Commit if tests pass

5. **Verify.** Run the full test suite after all units are complete.

6. **Clean up.** Remove any dead code left behind.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| `apply_patch` | `write` / `edit` |
| Test verification | `bash` |
| Dead code detection | `grep`, `lsp_find_references` |
