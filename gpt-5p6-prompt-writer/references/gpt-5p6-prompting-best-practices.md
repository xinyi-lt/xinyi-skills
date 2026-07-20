# GPT-5.6 prompting reference

Use this reference for the conditional features that should not make every generated prompt longer.

Source: [OpenAI model guidance: GPT-5.6 Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.6#prompting-best-practices), accessed 2026-07-20.

## Lean prompts

- Begin from a working prompt and remove one group of instructions, examples, or tools at a time.
- Rerun the same representative evaluations after each meaningful reduction.
- State each instruction once and expose only tools relevant to the current task.
- Keep examples and style guidance only when they encode a product requirement or correct a measured failure.
- Recheck growing conversations because repeated prompt and tool content accumulates over time.

OpenAI reports directional improvements from leaner prompts in internal coding-agent evaluations, but the result is workload-dependent. Never promise the same gains. Validate with the user's own representative tasks.

## Autonomy and approval

Separate request types:

- answer, explain, review, diagnose, or plan: inspect and report; do not implement unless asked;
- change, build, or fix: make requested in-scope local changes and run relevant non-destructive checks;
- external writes, destructive actions, purchases, or material scope expansion: require confirmation.

Name safe local actions once. Repeating approval warnings can make the model pause unnecessarily.

## Response length and tone

GPT-5.6 is concise by default. Do not automatically add broad brevity instructions. When the API is under the user's control, use `text.verbosity` for the default detail level and keep task-specific content requirements in the prompt.

For a short answer, specify what must remain and what should be removed. For tone, specify observable writing behavior instead of adjectives.

## Pro mode

Pro mode is an API execution setting, not a prompting phrase. Keep the same outcome-focused prompt used in standard mode: goal, context, constraints, evidence, success criteria, and output format. Do not tell the model to “use pro mode” or “think harder.”

Recommend testing standard and Pro modes on the same representative tasks. Compare task success, completeness, required evidence, total tokens, latency, and cost. Use Pro selectively when a measured reliability improvement justifies the added work.

## Programmatic Tool Calling

Use Programmatic Tool Calling for bounded processing such as filtering, joining, ranking, deduplication, aggregation, or validation when code can reduce large intermediate results to a smaller structured output.

Prefer direct tool calls when one call is enough, intermediate outputs are small, each result changes the next semantic decision, approval may be required, or the final answer must preserve native citations or artifacts.

When both routes exist, specify:

- the bounded stage that uses Programmatic Tool Calling;
- eligible tools and documented return fields;
- exact output schema and required evidence;
- concurrency, retry, and stopping limits;
- the work that remains direct;
- one handoff between the routes, with no repeated completed work.

Validate both the structured `program_output` and the final assistant message. Reduced calls, turns, tokens, latency, or cost count as improvements only if the final answer still meets the existing quality bar.
