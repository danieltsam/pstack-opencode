# Prototype Playbook

**Use when:** A throwaway sketch to make a design or behavioral decision cheaply, or to settle an empirical fork by observing it instead of asking the human.

## Steps

1. **Frame the decision.** What question are you trying to answer with this prototype?

2. **Build the minimal sketch.** Create the smallest possible implementation that answers the question.
   - Don't build production code
   - Focus on the decision point
   - Use `write` to create throwaway files

3. **Observe the result.** Run the prototype and observe the behavior.
   - Use `bash` to execute
   - Document what you learned

4. **Make the decision.** Based on the observation, make the design choice.

5. **Discard or integrate.** If the prototype answers the question, discard it. If it's useful, integrate it properly.

## OpenCode Mapping

| pstack tool | OpenCode equivalent |
|-------------|---------------------|
| Throwaway files | `write` to `/tmp/` or local throwaway directory |
| Execution | `bash` |
| Decision documentation | `write` to notes file |
