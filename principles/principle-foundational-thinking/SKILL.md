---
name: principle-foundational-thinking
description: "Apply before writing logic: core types and data structures, scaffold-vs-feature sequencing, what concurrent actors share."
---

# Foundational Thinking

Before writing logic, establish the foundation: core types and data structures, scaffold-vs-feature sequencing, what concurrent actors share.

## When to apply

- Before writing any non-trivial logic
- Starting a new feature
- Modifying core data structures

## Rules

- **Define types first.** Before writing functions, define the data shapes they operate on. Types are the contract.
- **Choose data structures intentionally.** Array vs Map vs Set vs Tree. The choice affects algorithm complexity and code clarity.
- **Consider concurrency.** What state is shared? What can be parallelized? What needs synchronization?
- **Sequence scaffold vs feature.** Build the skeleton first, then fill in features. Don't build features without a skeleton.
- **Map the flow.** Before coding, trace the data flow from input to output. Where are the decision points? Where does state change?

## OpenCode mapping

Use `task(subagent_type="explore")` to understand existing foundations before modifying them.

## The tell

If you're writing a function and can't clearly state what types it takes and returns, you haven't thought foundationally enough.
