# Feature Playbook

**Use when:** New or changed behavior, built from a named data shape.

## Steps

1. **Investigate.** Run `how` over the affected subsystem.
   - Use `task(subagent_type="explore")` to understand the existing code

2. **Architect.** Run `architect` for parallel design exploration.
   - Use `task(subagent_type="oracle")` for architecture consultation
   - Skipping stays as `architect skipped: <reason>`

3. **Write the throughput checkpoint** as four todo items:
   - **Blocking first steps.** Gates run before fan-out.
   - **Independent workstreams.** Disjoint files, services, or layers parallelize.
   - **Shared mutable state.** Default to splitting the target.
   - **Smallest safe decomposition.** If one worker is best, name why.

4. **Delegate implementation.** Use `task(subagent_type="general", run_in_background=true)` with:
   - Specific scope (file paths, named data shape)
   - Success criteria
   - Review its diff yourself

5. **Verify.** Run on the matching surface. "Inconclusive" or wrong-surface is not a pass.

6. **Rebase into small, ordered commits.** Stack follow-ups.

7. **Interrogate if contested.** Use `skill(name="interrogate")` before shipping.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| `how` skill | `task(subagent_type="explore")` |
| `architect` skill | `task(subagent_type="oracle")` |
| `interrogate` skill | Multiple `task(subagent_type="oracle")` in parallel |
| Code delegation | `task(subagent_type="general", run_in_background=true)` |
