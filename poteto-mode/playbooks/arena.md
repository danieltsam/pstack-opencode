# Arena Playbook

**Use when:** N parallel attempts at the same task, then grab the best parts of each.

## Steps

1. **Frame.**
   - State the artifact each candidate is producing
   - Derive the rubric: 3-6 concrete gradeable criteria
   - Assign output paths (each candidate writes to its own location)

2. **Fan out.** Spawn N subagents in parallel:
   ```
   task(subagent_type="general", run_in_background=true, prompt="...")
   ```
   Each gets the same prompt but writes to its own path.

3. **Cross-judge.** After all candidates complete, spawn a judge:
   ```
   task(subagent_type="oracle", run_in_background=true, prompt="Judge these candidates...")
   ```

4. **Pick a base.** Read every candidate. Score against the rubric. Pick the strongest.

5. **Graft.** Fold the best ideas from losing candidates into the base.

6. **Verify.** The synthesized artifact must pass the same verification as any other output.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| Parallel subagents | `task(run_in_background=true)` × N |
| Judge subagent | `task(subagent_type="oracle")` |
| File isolation | Different output paths per candidate |
