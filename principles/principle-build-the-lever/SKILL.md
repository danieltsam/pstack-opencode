---
name: principle-build-the-lever
description: "Apply to any non-trivial work. Build the tool that does or proves it, not by hand; the tool is the artifact a reviewer reruns."
---

# Build the Lever

Build the tool that does or proves it, not by hand; the tool is the artifact a reviewer reruns.

## When to apply

- Any non-trivial work
- Repetitive tasks
- Verification tasks

## Rules

- **Build tools, not manual processes.** If you're doing something more than twice, build a script or tool.
- **The tool is the artifact.** When reviewing code, the tool you built to verify it is as important as the code itself.
- **Automate verification.** Don't manually check things. Write tests, scripts, or checks that can be rerun.
- **Make it reproducible.** Anyone should be able to rerun your tool and get the same result.

## OpenCode mapping

- Use `bash` to create and run verification scripts
- Use `write` to create tool scripts

## The tell

If you're manually repeating steps, you should have built a tool.
