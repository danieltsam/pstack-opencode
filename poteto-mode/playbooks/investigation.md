# Investigation Playbook

**Use when:** Read-only question: how does X work, why was Y built this way, are we sure about Z, should we do X or Y.

## Steps

1. **Understand the question.** Parse what the user is asking about. Identify the scope. If ambiguous, state your best-guess interpretation before exploring.

2. **Assess complexity.**
   - **Simple** (single module, small utility): explore and explain in a single pass.
   - **Complex** (subsystem spanning multiple files/services): spawn parallel explorers first.

3. **Explore.**
   - For complex questions: Decompose into 2-4 parallel exploration angles. Use `task(subagent_type="explore", run_in_background=true)` for each angle.
   - For simple questions: Use `task(subagent_type="explore")` to investigate and explain in one pass.

4. **Synthesize.** Reconcile findings into one coherent explanation.

5. **Present.** Follow the output format below.

## Output Format

**Overview.** 1-2 paragraphs. What it is, what it does, why it exists.

**Key Concepts.** The important types, services, or abstractions. Brief definition of each.

**How It Works.** Walk through the flow: what triggers it, what happens step by step, where data goes.

**Where Things Live.** A brief map of the relevant files/directories.

**Gotchas.** Non-obvious or surprising things that would trip someone up.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| `subagent_type: "generalPurpose"` | `task(subagent_type="explore")` |
| `subagent_type: "generalPurpose"` (explainer) | `task(subagent_type="oracle")` |
| File reads | `read`, `grep`, `glob` |
