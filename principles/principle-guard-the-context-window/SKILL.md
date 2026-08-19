---
name: principle-guard-the-context-window
description: "Apply when context fills up. Route bulk to subagents, keep summaries in the main thread."
---

# Guard the Context Window

Route bulk to subagents, keep summaries in the main thread.

## When to apply

- Large outputs
- Long files
- Repeated reads
- Fan-out planning

## Rules

- **Route bulk to subagents.** Don't read entire large files in the main thread. Use subagents for exploration.
- **Keep summaries, not details.** In the main thread, keep summaries of what subagents found, not the full output.
- **Avoid repeated reads.** Read a file once, extract what you need, don't re-read.
- **Use targeted searches.** Use `grep` and `glob` instead of reading entire directories.
- **Plan fan-out in summaries.** When planning parallel work, use summaries of what needs to be done, not full specifications.

## OpenCode mapping

- Use `task(subagent_type="explore")` for codebase exploration
- Use `task(subagent_type="librarian")` for external research
- Use `grep` and `glob` for targeted searches

## The tell

If you're running out of context or responses are getting truncated, you're not guarding the context window.
