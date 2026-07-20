# Decision model

Use this protocol when a choice requires probabilities, repeated exposure, expected value, tail-risk analysis, or an explicit quantitative comparison.

## 1. Define the decision object

Specify:

- feasible actions `a` before a deadline;
- outcomes `x` with event, horizon, and resolution rule;
- current information `I`;
- rights and deterministic feasibility constraints;
- user thresholds or a declared partial ordering;
- probabilities only where their provenance supports them.

For calculation, outcomes must be mutually exclusive, collectively exhaustive, and comparable at the stated horizon. Add a residual `other` outcome when necessary; do not hide omitted states in prose.

## 2. Keep intervention, observation, and assumption distinct

A decision needs a distribution over consequences under each action. Write it conceptually as:

`P(X(a) = x | I)`

This is not automatically the same as the observational quantity:

`P(X = x | A = a, I)`

Using an observational rate as an action consequence requires a causal identification argument or an explicitly labeled modeling assumption. Selection effects, confounding, treatment eligibility, survivorship, and behavior after choosing can break the transfer.

Assign every probability one provenance class:

- `evidence-backed estimate`: source and applicability documented;
- `model-derived estimate`: transparent inputs and method documented;
- `user assumption`: supplied by the user and not independently validated;
- `scenario value`: used only for sensitivity, not asserted as belief;
- `not estimated`.

Never upgrade a user assumption into an evidence-backed estimate because it is precise or confidently stated.

## 3. Validate probability structures

- Point probabilities over an enumerated outcome set must each lie in `[0,1]` and sum to `1` apart from stated rounding.
- Simple marginal intervals require each lower and upper bound in `[0,1]` and `Σ lower ≤ 1 ≤ Σ upper`.
- Passing that interval test proves only basic feasibility. Dependencies, nested events, shared parameters, and tree constraints require a joint model or reliable solver.
- Do not use interval midpoints as if they formed the expected distribution.
- If coherent bounds on expected value matter, optimize over the feasible probability set or report that the bound was not calculated.

For a finite outcome set and fixed numeric consequences `v_i`, the descriptive expected monetary value is:

`EMV(a) = Σ p_i(a) × v_i(a)`

Use this only when `v_i` are explicit monetary consequences on a common horizon and relevant fees, taxes, liquidity, and path effects are addressed.

Expected utility is:

`EU(a) = Σ p_i(a) × U(x_i)`

Use it only when `U` is a defensible cardinal utility representation. Rankings, Likert scores, “importance out of 10,” and arbitrary points are ordinal unless a cardinal interpretation has been established; multiplying them by probability does not create valid expected utility.

## 4. Use base rates carefully

For each reference class, record:

- inclusion rule, population, geography, and time period;
- outcome definition and horizon;
- how the user's case enters or differs;
- whether the rate is observational or causal;
- selection, censoring, and survivorship limits.

Compare plausible competing reference classes. If there is no principled choice or migration argument, use them as scenarios or write `not estimated`; do not average them for cosmetic precision.

## 5. Apply constraints in the right order

Apply deterministic constraints before tradeoffs: legality, authority, consent, budget ceilings, physical feasibility, and guaranteed deadline requirements.

Apply probabilistic constraints only after a supported probability model exists, for example:

`P(loss > user threshold | action, I) ≤ user tolerance`

Do not treat an unknown chance of intolerable irreversible harm as permission. If no defensible upper bound exists, reduce or cap exposure, add a safeguard, choose a reversible path, seek qualified review, or return insufficient information.

Compare action risk with status-quo and delay risk. A severe imaginable outcome alone is not a veto; neither is an unquantified benefit a waiver of safeguards.

## 6. Dominance and robust comparison

Use deterministic Pareto dominance only when one option is no worse on every relevant, consistently defined dimension and strictly better on at least one.

For uncertain consequences, do not compare means and call it dominance. Use a stated probabilistic rule such as first-order stochastic dominance, a user chance constraint, or robustness over a predeclared set of plausible models.

Define plausible sets before seeing which assumption makes the favored option win. State their empirical or user-supplied basis.

Sensitivity analysis should test:

- probability thresholds;
- value and constraint thresholds;
- competing causal interpretations and reference classes;
- correlated inputs and combinations;
- omitted residual outcomes;
- status quo, delay, and option value.

Name the smallest change that reverses the conclusion.

## 7. Value additional information by consequences

Ask:

- which decision or gate it could change;
- chance that the information changes the action;
- magnitude of loss avoided or value gained if it does;
- time, money, privacy, and opportunity cost;
- risk of false reassurance or false alarm;
- whether it arrives before the deadline.

“Unlikely to change the decision” is not enough when the tail loss is large. Stop only when the information cannot change a safe action in time, its plausible benefit is below its total cost, or the unresolved point can be represented as a condition with an adequate safeguard.

## 8. Treat staged action as an experiment

A trial is useful only if all are addressed:

- it is lawful, authorized, feasible, and safe;
- total downside and repeated-exposure correlation are capped;
- the observed signal is relevant to the full decision;
- false-positive and false-negative risks are considered;
- success, failure, spending, and stopping rules are predeclared;
- a specified later action follows each result;
- the test does not consume the option it claims to preserve.

If the signal would not distinguish the key hypotheses or no later action changes, the trial has no decision value.

## 9. Review without hindsight laundering

For resolvable forecasts, offer a copyable record containing:

- event and resolution rule;
- probability provenance or `not estimated`;
- evidence date and assumptions;
- chosen action and decision-changing conditions;
- relevant rights, constraints, and value assumptions;
- review date or trigger;
- whether saving was explicitly authorized.

At review, assess framing, causal model, evidence, calibration, constraints, preferences, and process. Do not declare a sound process wrong because of one bad outcome, or a weak process sound because it got lucky.
