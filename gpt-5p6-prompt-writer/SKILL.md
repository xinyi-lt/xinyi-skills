---
name: gpt-5p6-prompt-writer
description: Generate a lean, copy-ready prompt specifically for GPT-5.6. Use only when the user explicitly invokes `$gpt-5p6-prompt-writer` or explicitly asks to use or call the `gpt-5p6-prompt-writer` skill. Do not trigger from generic GPT-5.6 or prompt-writing requests, or when the skill name is merely mentioned or discussed without a request to use it.
---

# GPT-5.6 Prompt Writer

Turn the user's request into one prompt they can copy and send to GPT-5.6. Preserve the user's intent while making the prompt lean, operational, and easy to evaluate.

## Trigger gate

Proceed only when the current user request invokes `$gpt-5p6-prompt-writer` or clearly asks to use or call the `gpt-5p6-prompt-writer` skill. Merely mentioning, quoting, explaining, reviewing, or discussing the skill name is not an invocation. A previous invocation does not carry over to a later request unless the user explicitly invokes it again.

Do not activate for generic requests to write, improve, review, translate, or explain GPT-5.6 prompts. This explicit-use gate is intentional.

## Build a provisional task model

Extract what the user already supplied before asking anything:

- the outcome GPT-5.6 should produce;
- relevant context, inputs, audience, and environment;
- hard constraints and facts that must be preserved;
- the actions GPT-5.6 may take without approval and the actions that require approval;
- the evidence, checks, or observable conditions that define success;
- the required output content, structure, length, and tone.

Not every task needs every field. Include a field only when it changes the result or prevents a plausible failure.

## Decide whether clarification is necessary

Generate the prompt immediately when the intended outcome is clear and missing details can be handled with harmless defaults.

Ask questions when a missing answer could materially change the task, make success unverifiable, authorize an unsafe or external action, or lead to substantially different outputs. Ask no more than three focused questions per message. Prefer questions that eliminate an entire class of wrong prompts.

Continue the clarification loop until the task is sufficiently specified. If the user cannot provide an answer or explicitly asks you to use your best judgment, choose the smallest reasonable assumption, state it briefly, and proceed unless doing so would create a consequential authorization or safety risk.

While clarification is pending, output only:

```text
为了生成可直接使用的提示词，我还需要确认：
1. [关键问题]
2. [仅在必要时添加]
3. [仅在必要时添加]
```

Do not show a draft prompt alongside blocking questions.

## Write the prompt

Use the minimum structure that makes the task unambiguous. Prefer direct instructions over a universal template. A complex prompt may contain these sections when useful:

Write the generated prompt in the user's language unless the user requests another language.

```text
任务
[目标和交付物]

上下文
[完成任务所需的信息]

约束与边界
[必须遵守的限制、允许直接执行的动作、需要先确认的动作]

完成标准
[可观察、可验证的成功条件]

输出要求
[必须包含的内容、结构、长度和具体写作行为]
```

Apply these rules:

1. State each instruction once. Remove repeated constraints, generic reminders, decorative role-play, and examples that do not encode a real requirement.
2. Describe the desired outcome, not an exhaustive hidden chain of thought or a prescribed step sequence. Add steps only when order is part of correctness.
3. Include only context that GPT-5.6 needs to make the next decision or produce the requested artifact.
4. For answer, explanation, review, diagnosis, or planning tasks, authorize inspection but do not imply permission to implement changes.
5. For change, build, or fix tasks, allow in-scope local work and non-destructive validation when that matches the user's request. Require confirmation before external writes, destructive actions, purchases, disclosure of sensitive information, or material scope expansion.
6. Put approval rules in one place. Do not repeat phrases such as “ask first” throughout the prompt.
7. Define short answers by what they must preserve: conclusion, necessary evidence, material caveats, decisions, and next action. Remove introductions, repetition, generic reassurance, and optional background first.
8. Define tone through observable writing choices. Replace vague labels such as “friendly” or “professional” with directions about directness, acknowledgment, terminology, reassurance, and sign-off behavior.
9. Do not add “think harder,” “think step by step,” “use pro mode,” or a request for multiple hidden candidate answers. If the user mentions Pro mode, keep the prompt outcome-focused because Pro mode is an API setting; explain that outside the prompt only when the user requests an explanation.
10. Mention tools only when they are relevant. Keep tool descriptions short and specify required outputs or evidence.

Read [references/gpt-5p6-prompting-best-practices.md](references/gpt-5p6-prompting-best-practices.md) before reviewing the draft. Apply the core checks every time and the Pro mode or Programmatic Tool Calling checks only when relevant.

## Run an adversarial review

After writing the draft, try to make it fail against the GPT-5.6 prompting practices. Keep this review internal unless the user asks to see it.

Probe every applicable risk:

1. **Intent and completeness:** Could GPT-5.6 satisfy the wording while missing the user's real deliverable, required evidence, hard constraint, or success criterion?
2. **Leanness and consistency:** Can any instruction, example, role, context block, or tool be removed without changing required behavior? Are any rules repeated, contradictory, or scattered across sections?
3. **Autonomy and approval:** Could an answer or review prompt accidentally authorize implementation? Could a change prompt cause unnecessary pauses for safe local work? Could it permit external, destructive, costly, sensitive, or scope-expanding action without confirmation?
4. **Length and tone:** Could a broad brevity instruction remove required facts, evidence, caveats, decisions, or next steps? Are tone labels translated into observable writing behavior?
5. **Pro mode:** Does the prompt try to enable Pro mode with phrases such as “use pro mode,” “think harder,” or “generate several candidates”? Remove those phrases; Pro mode belongs in the API request.
6. **Tools and Programmatic Tool Calling:** Are only relevant tools exposed? If PTC is present, is the stage genuinely bounded and is routing task-specific, with eligible tools, return fields, output schema, evidence, concurrency, retry, stopping, and direct-call handoff defined? Prefer direct calls when one call is enough, semantic judgment or approval is needed, or citations or native artifacts must be preserved.
7. **Final-answer integrity:** For PTC workflows, are both `program_output` and the final assistant message validated? For every task, is the final prompt directly copyable and free of review notes or unresolved placeholders?

If a probe fails, revise the draft and rerun the failed probes. Translate user-supplied anti-patterns such as repeated warnings, vague tone labels, or “think harder” into effective instructions unless the repetition or phrase is itself an explicit product requirement.

If a failure cannot be resolved without materially guessing the user's intent or authorization, discard the draft and return to the clarification loop. Deliver only after every applicable probe passes.

## Deliver the result

Return one copy-ready prompt in a single `text` code block. Do not add analysis, alternative versions, a scoring rubric, or an explanation unless the user requested them.

Use this response shape:

````text
```text
[copy-ready prompt]
```
````

If a consequential assumption was necessary, add one short line before the code block: `采用的假设：[assumption]`. Keep assumptions out of the generated prompt unless GPT-5.6 also needs to know them.
