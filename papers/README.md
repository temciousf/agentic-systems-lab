# Papers

Both are chosen to run on Qwen and Claude APIs at small cost, so a 30-minute daily
block is enough. Final scope is fixed on Day 7 in each `DESIGN.md`.

## P1: How many trials does an agent CI gate need?

Let an agent solve task *i* with unknown probability p_i. Reliability over k
independent attempts is pass^k = mean over tasks of p_i^k. Given c successes in n
trials, C(c,k)/C(n,k) is an unbiased estimator of p_i^k.

**Question.** For a release gate "pass^k ≥ τ", how many trials does a fixed-n test
need, and how many does a sequential test (SPRT) need at the same error rates?

**Claim to test.** The sequential gate reaches the same type I and type II error with
fewer expected trials. The size of the saving is the result.

**Experiments.** Two models (Qwen, Claude), one task suite built in Week 1 labs,
n up to 20 trials per task. Directory: `p1-passk-gates/`.

## P2: Do trajectory judges read the reasoning?

An LLM judge scores an agent trajectory (reasoning plus actions). Define judge
sensitivity S to a perturbation δ as the mean absolute score change E|J(x) − J(δ(x))|.

**Question.** Is S large for perturbations that should matter (wrong action, wrong
result) and small for ones that should not (paraphrased reasoning)? Or does the judge
reward fluent reasoning over correct actions?

**Experiments.** Perturbation families: reasoning shuffle, plausible but false
rationale with correct actions, correct rationale with a wrong action. Judges: Qwen and
Claude at two tiers each. Directory: `p2-judge-audit/`.
