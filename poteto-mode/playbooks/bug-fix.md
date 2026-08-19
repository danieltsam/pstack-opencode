# Bug Fix Playbook

**Use when:** A reported defect to reproduce, root-cause, and fix with runtime evidence.

## Steps

1. **Reproduce.** Get a reliable reproduction of the bug. If you can't reproduce it, you can't verify the fix.
   - Use `bash` to run the failing test or command
   - Document the exact steps to reproduce
   - Capture the error output

2. **Root-cause.** Trace the symptom to its root cause.
   - Use `task(subagent_type="explore")` to trace code paths
   - Ask "why?" five times until you reach the root cause
   - Don't stop at the first explanation

3. **Fix.** Implement the minimal fix that addresses the root cause.
   - Use `skill(name="tdd")` to write a failing test first
   - Fix the root cause, not the symptom
   - Keep the fix minimal

4. **Verify.** Prove the fix works.
   - Run the reproduction steps again
   - Run the full test suite
   - Check for regressions

5. **Commit.** Create a focused commit with the fix and test.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| `apply_patch` | `write` / `edit` |
| `AskQuestion` | `question` |
| `subagent_type: "poteto-agent"` | `task(subagent_type="general")` |
| Runtime verification | `bash` |
