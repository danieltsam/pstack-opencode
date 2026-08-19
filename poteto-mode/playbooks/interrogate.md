# Interrogate Playbook

**Use when:** Adversarial multi-model review before shipping. "interrogate", "challenge this", "stress test this code", "find blind spots".

## Steps

1. **Determine scope.** Identify what to review (files, diff, recent work).

2. **State the intent.** What is this code trying to accomplish? One clear paragraph.

3. **Spawn reviewers.** Launch 3-4 reviewers in parallel with different models:
   ```
   task(subagent_type="oracle", run_in_background=true, prompt="Review this code...")
   task(subagent_type="oracle", run_in_background=true, prompt="Review this code...")
   task(subagent_type="oracle", run_in_background=true, prompt="Review this code...")
   ```

4. **Synthesize.** Build a unified picture:
   - Identify consensus (2+ models raised it)
   - Identify lone-model findings
   - Deduplicate
   - Note disagreements

5. **Lead judgment.** Categorize findings:
   - **Act on.** Real issues affecting correctness, security, or maintainability
   - **Consider.** Legitimate points, but unclear if they outweigh the cost
   - **Noted.** Technically valid but not actionable
   - **Dismissed.** Wrong, nitpicky, or missing context

## Output Format

### Intent
> [The stated intent]

### Reviewers
- Reviewer A: [model], [N findings]
- Reviewer B: [model], [N findings]
- Reviewer C: [model], [N findings]

### Act On
[Findings that should be addressed]

### Consider
[Findings worth thinking about]

### Noted
[Valid but low-priority]

### Dismissed
[Rejected findings with rationale]

### Agreement Map
[Where models agreed/diverged]

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| Multiple reviewer models | Multiple `task(subagent_type="oracle")` with different models |
| Diff gathering | `git diff` via `bash` |
