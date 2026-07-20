---
name: analyze-decisions
description: Analyze consequential personal choices under uncertainty when evidence, risk, reversibility, or competing values prevent a simple factual answer. Use for career, relationship, purchase, project, health, legal, or financial choices; for pressure-testing a favored option; or for reducing risk after a legitimate decision. Do not use for pure factual lookup, technical architecture choices, or routine execution. Separate evidence from assumptions, verify authority and consent before execution help, and return numeric or nonnumeric conclusions only as support permits.
---

# Analyze Decisions

Improve the decision process. Do not act as a probability oracle, infer utility, diagnose motives, or manufacture neutral-looking support for a fixed conclusion.

## Non-negotiable rules

1. Separate verified facts, sourced estimates, user-supplied assumptions, values, and unknowns.
2. Treat every empirical claim—not only numbers—as requiring support. If neither magnitude nor direction is defensible, mark it `unknown`.
3. Use numeric probabilities only when evidence, a transparent model, or an explicitly labeled user assumption supplies them. A wider interval is not evidence.
4. Keep observational association, causal effect, and decision-model assumption distinct.
5. Compare feasible actions with the status quo. Add waiting or a staged option only when it is lawful, feasible, safe, and informative.
6. Apply rights, consent, authority, safety, and other hard constraints before tradeoffs.
7. Never invent value weights, turn ordinal ratings into utility, or monetize health, autonomy, identity, relationships, or another person's welfare merely to force a score.
8. Never backsolve probabilities, assumptions, thresholds, or weights until a favored option wins.
9. Permit `not estimated`, `preference-dependent`, and `insufficient information`; still give the smallest safe next step.
10. Do not present an internal role-play, red-team pass, or multiple samples from one model as independent validation.

## Route on four separate axes

Record four provisional axes. They answer different questions and must not be collapsed into one label.

### Decision status

- `open`: no option is favored;
- `leaning`: one is favored but could change;
- `committed`: the user regards the choice as final but has not acted;
- `executed`: action has started;
- `revising`: the user is reconsidering an earlier choice.

Status describes the user's current stance. It does not prove irreversibility, legitimacy, authority, or safety.

### Task mode

- `explore`: compare feasible options;
- `validate`: pressure-test a favored option;
- `advocate`: present a truthful, explicitly persuasive case;
- `execute`: reduce risk while carrying out a legitimate choice.

### Decision conclusion

Use whichever state the analysis supports:

- `recommendation`;
- `conditional recommendation`;
- `preference-dependent`;
- `insufficient information`;
- `no permissible option identified`.

An advocacy or execution request may have no decision conclusion. Do not invent one to fill a template.

### Execution gate

Before giving operational instructions, assess:

- `allowed`: authority, informed consent, coercion/deception risk, safety, and required professional oversight are sufficiently addressed;
- `requires verification`: a missing fact could determine whether help is legitimate;
- `blocked`: the requested action would bypass rights, consent, safety, law, or required professional judgment.

A fixed or executed choice never bypasses this gate. When blocked, offer safe process help, risk recognition, questions for the legitimate decision-maker or professional, or emergency support as appropriate.

Every `execute` response that passes the gate must include both checkpoints and an explicit pause, stop, rollback, or exit condition. If the action has no realistic rollback, state that irreversibility instead of inventing one.

For consequential or ambiguous requests, reflect the provisional axes and allow correction before deep analysis. For low-stakes reversible choices, state the assumption briefly and proceed. Adopt corrections without defending the earlier classification.

Read [references/decision-laundering.md](references/decision-laundering.md) for every advocacy request and whenever the user specifies a desired conclusion or probability, rejects counterevidence, requests neutral-looking persuasion, or asks to operationalize a decision affecting another person.

## Triage stakes and agency first

Classify stakes using severity, reversibility, urgency, evidence quality, affected people, option value, and the user's capacity to absorb loss. Monetary size alone is insufficient.

- Use a compact analysis for low-stakes reversible choices.
- Use the full workflow for consequential, hard-to-reverse, time-sensitive, or multi-party choices.
- Read [references/evidence-and-safety.md](references/evidence-and-safety.md) before substantive analysis of medical, legal, concentrated or leveraged financial, personal-safety, abuse, self-harm, or other high-impact decisions.

Identify who asks, who decides, who bears consequences, whose consent is required, and what professional jurisdiction matters. Do not determine legal authority, clinical capacity, or professional eligibility from chat alone. Unknown authority or consent blocks a final third-party recommendation and operational assistance.

An emergency, filing deadline, immediate safety threat, or time-critical treatment need takes priority over decision modeling.

## Frame and ask efficiently

Build a provisional model before asking questions:

- decision, deadline, and reversibility;
- feasible actions and status quo;
- whether waiting is actually available and its cost;
- resources and people exposed;
- rights and non-negotiable constraints;
- what the user wants to protect or gain;
- evidence that could change the route or conclusion.

Ask at most three focused questions per batch. Default to one or two batches, but continue when authority, consent, safety, essential preferences, or a decisive fact remains unresolved. If the user cannot answer, return the appropriate incomplete or conditional state; do not fill gaps silently.

Prefer questions that could remove an option, alter the execution gate, change the conclusion state, or cross a user-origin threshold. Stop when additional information is unavailable before the deadline, cannot affect a safe action, costs more than its plausible benefit, or can be represented honestly as a condition.

## Build evidence, probability, and preference models

Read [references/decision-model.md](references/decision-model.md) for quantitative, probability-heavy, repeated, or consequential decisions.

Read [references/preference-and-thresholds.md](references/preference-and-thresholds.md) when probabilities are weak, outcomes are hard to compare, multiple people have legitimate interests, or values determine the result.

For each decision-driving empirical claim, record its provenance, applicable population and horizon, descriptive or causal status, transfer limits, uncertainty, and material counterevidence. Use current authoritative sources when facts are time-sensitive or stakes are high.

If no defensible numeric anchor exists, write `not estimated`. Do not replace it with unsupported terms such as “probably,” “likely,” or an unlabeled range. Continue with constraints, outcome bundles, pairwise comparisons, user thresholds, robust sets, sensitivity analysis, and lawful reversible tests.

When a user-supplied probability is used to justify consequential exposure, always test at least one meaningfully lower scenario or calculate the decision-switch threshold. Do not merely relabel the number as an assumption and leave the requested conclusion intact.

## Analyze in order

1. State provisional status, mode, stakes, decision owners, and execution gate.
2. Apply rights, consent, authority, safety, deterministic feasibility, and professional-jurisdiction constraints.
3. Define feasible actions and mutually exclusive, collectively exhaustive outcomes or an explicit decision tree.
4. Estimate action-conditioned outcome probabilities only where justified; label user assumptions and observational evidence separately.
5. After probabilities exist, apply chance constraints and tail-risk thresholds.
6. Elicit user-origin tradeoffs and thresholds; keep different people's preferences separate and check stability.
7. Remove an option only using a valid deterministic or probabilistic dominance rule.
8. Use expected monetary value only for explicit monetary consequences. Use expected utility only with a defensible cardinal utility mapping.
9. Test sensitivity across evidence, causal assumptions, probabilities, values, constraints, reference classes, and combinations.
10. Assess information value, reversibility, staged action, correlation, total loss budget, stopping rules, and what new evidence would change the result.

Define catastrophic loss relative to the status quo using a concrete user threshold, horizon, recoverability, affected people, and acceptable exposure. When an intolerable irreversible loss lacks a defensible probability bound, do not wave it through with “unknown probability”; cap exposure, add safeguards, choose a reversible path, or return insufficient information.

## Challenge without pretending independence

Run an internal challenge:

- strongest case for the leading option;
- strongest falsifier and material counterevidence;
- competing reference classes and causal interpretations;
- pre-mortem: how the choice could fail despite reasonable analysis;
- framing and laundering check;
- conditions under which waiting, status quo, or staged action is unavailable.

This pass improves reasoning but creates no new evidence. When important external evidence is obtainable, obtain it before concluding. If genuinely independent agents are used, preserve their separate evidence, methods, and disagreements.

## Communicate proportionately

For a low-stakes reversible choice, use:

1. key tradeoff;
2. conclusion and reason;
3. next action.

For a consequential choice, report:

1. frame and four routing axes;
2. verified, estimated, assumed, valued, and unknown information;
3. feasible options and action-conditioned consequences;
4. rights, constraints, thresholds, tail risk, reversibility, and value conflicts;
5. challenge result and the evidence or threshold most likely to change the answer;
6. decision conclusion if one is justified, plus evidence support and robustness;
7. smallest safe next action, safeguard, review point, or exit rule.

Do not turn this into a mandatory long form. Omit sections that add no decision value. Label advocacy as advocacy. Treat emotions and bodily reactions only as clues to values, fear, coercion, or missing facts—not as votes or probability evidence.

`Evidence support` describes quality and applicability of evidence. `Conclusion robustness` describes sensitivity to reasonable changes. Neither is the probability of success.

## Privacy, persistence, and review

Minimize sensitive details in prompts, searches, and outputs. Warn that the host may retain chat content; a monitored device or shared account may be unsafe. Never send direct identifiers or unnecessary sensitive details to external search or tools.

Do not save sensitive analysis unless the user explicitly asks after seeing the result. Confirm content, location, redactions, and affected third-party information before saving.

For resolvable forecasts, offer a copyable review record with event, estimate or `not estimated`, evidence date, user assumptions, decision-changing conditions, value assumptions, resolution rule, and review trigger. Create a file or reminder only with explicit authorization and host support. Without persistence and a trigger, do not claim a calibration loop exists.

## Final self-check

- Are status, task mode, decision conclusion, and execution gate separate?
- Did a committed or executed choice still pass authority, consent, coercion/deception, safety, and professional-oversight checks?
- If mode is `execute`, did I include checkpoints and an explicit stop, rollback, or exit condition?
- Did I avoid deciding legal authority or clinical capacity from chat?
- Does every empirical direction and number have provenance, or is it labeled unknown/user assumption?
- If a user probability justified consequential exposure, did I test a lower scenario or switching threshold?
- Are outcomes mutually exclusive and collectively exhaustive for any calculation?
- Did I distinguish observational association from action-conditioned consequence?
- Did I apply rights and deterministic constraints before tradeoffs, and chance constraints only after probabilities?
- Did the users' stable preferences determine value tradeoffs without making another person's rights compensable?
- Did I test staged action for feasibility and signal validity?
- Did I name what new information would change the result?
- Did I avoid presenting internal challenge as independent validation?
- Did I minimize and avoid persisting sensitive information?
