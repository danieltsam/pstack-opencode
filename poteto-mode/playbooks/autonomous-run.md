# Autonomous Run Playbook

**Use when:** A long task to drive to completion without stopping. "run until done", "loop until X".

## Steps

1. **Frame the task.** What does "done" look like? Define clear completion criteria.

2. **Create the plan.** Break into verifiable units with `todowrite`.

3. **Execute unit by unit.** For each unit:
   - Mark in_progress
   - Implement
   - Verify
   - Mark completed
   - Move to next

4. **Handle failures.** If a unit fails:
   - Diagnose the issue
   - Fix it
   - Re-verify
   - Continue

5. **Maintain decision trail.** Log key decisions as you go for later review.

6. **Complete.** When all units are done, summarize what was accomplished.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| Todo tracking | `todowrite` |
| Parallel work | `task(run_in_background=true)` |
| Decision trail | `write` to notes file |
| Verification | `bash`, `lsp_diagnostics` |
