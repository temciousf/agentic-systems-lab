# Day 1: the agent, formally

**Date** 2026-12-14. **Budget** 150 min: lesson 50, lab 90, quiz 10.
**Goal** Define an agent precisely enough that every later claim about one can be measured.

## 1. Definition (15 min)

Model the world the agent acts in as a POMDP: states S, actions A, observations O,
transition T(s′ | s, a), observation model Ω(o | s′, a), reward R.

An LLM agent never sees s. It sees a history

  h_t = (x, a_1, o_1, …, a_t, o_t)

where x is the instruction. The agent is a policy π(a_{t+1} | h_t) implemented as
**model + harness**:

- **Model.** A next-token distribution over strings. It knows nothing about tools,
  loops or stopping.
- **Harness.** Everything else: it renders h_t into a context window, parses the
  model's output into an action in A, executes it, appends o_t, and decides when to stop.

Three consequences to keep for the whole course:

1. **The context window is a lossy state estimator.** Once h_t exceeds the window, the
   harness chooses what to drop or summarise, and that choice changes the policy.
   Context engineering (Day 3) is policy design.
2. **The action space is whatever the harness can parse.** A tool schema defines A. A
   bad schema makes valid actions unreachable (Day 2).
3. **Most production failures live in the harness**, not the model: parsing, retries,
   timeouts, stopping rules. Debug there first.

**Workflow vs agent.** In a workflow the harness fixes the control flow (a DAG of LLM
calls). In an agent the model chooses the next step. This is a spectrum, and the right
point on it is an engineering decision with a measurable cost.

## 2. Architecture taxonomy (10 min)

| Pattern | Who decides control flow | Use when |
|---|---|---|
| Prompt chain | harness, fixed | steps known in advance |
| Router | model picks one branch, once | distinct input classes |
| Orchestrator-workers | model splits, workers execute | subtasks not known in advance |
| Evaluator-optimizer | loop until a judge accepts | a clear acceptance check exists |
| Single-loop agent (ReAct) | model, every step | open-ended tool use |
| Multi-agent | several policies exchange messages | separable contexts or roles |

Rule of thumb: pick the leftmost pattern that solves the task. Each step right buys
flexibility and costs reliability, latency and tokens.

## 3. Why reliability compounds (10 min)

Suppose each step succeeds independently with probability q and a task needs n steps.
Task success is q^n.

  0.99^50 = e^{50 ln 0.99} ≈ e^{−0.5025} ≈ 0.605

So a 99%-reliable step gives a 60% task on a 50-step horizon. Independence is false in
practice (errors correlate, agents also recover), which is why we measure rather than
multiply. Measurement needs two metrics:

- **pass@k**: probability that at least one of k attempts succeeds. Used for
  "can it ever do it". For one task with per-attempt success p, pass@k = 1 − (1 − p)^k.
- **pass^k**: probability that all k attempts succeed, p^k. Used for "can I deploy it".

Production cares about pass^k. A model with p = 0.8 has pass@8 ≈ 1.0 and pass^8 ≈ 0.17.

Given c successes in n ≥ k trials, the unbiased estimators are

  pass@k ≈ 1 − C(n−c, k) / C(n, k)    pass^k ≈ C(c, k) / C(n, k)

averaged over tasks. You will implement both today; Paper 1 starts from them.

## 4. The 2026 stack, as a map (5 min)

| Layer | Examples | Day |
|---|---|---|
| Model APIs | Claude, Qwen, open-weight models | 1 |
| Tool protocols | MCP, agent-to-agent protocols | 6 |
| Orchestration frameworks | LangGraph, Claude Agent SDK, OpenAI Agents SDK, Pydantic AI | 5, 19 |
| Durable execution | Temporal and similar workflow engines | 15 |
| Observability | OpenTelemetry GenAI conventions, tracing platforms | 16 |
| Evaluation | task suites, simulators, LLM judges | 8 to 13 |
| Security | sandboxes, permission models, injection defences | 18 |

You build the harness by hand first (today) so every framework later reads as a set of
choices you already understand.

## 5. Reading (10 min skim, finish over the week)

- Anthropic, *Building effective agents* (Dec 2024). The taxonomy in section 2.
- Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* (2022).
- Yao et al., *τ-bench* (2024). Source of pass^k as a reliability metric.
- Chen et al., *Evaluating Large Language Models Trained on Code* (2021). The unbiased
  pass@k estimator.

## 6. Lab (90 min): a framework-free agent loop

Write it yourself in `labs/day01/`. No framework, only the provider SDK.

1. `uv init` in `labs/day01/`, then `uv add anthropic openai` (Qwen through its
   OpenAI-compatible endpoint). Keys go in `.env`, which is gitignored.
2. `agent.py`: a loop with
   - two tools: `calculator(expression)` and `read_file(path)` restricted to a
     `data/` folder,
   - a step limit and a stop condition when the model returns no tool call,
   - one JSONL line per step to `runs/` with: run id, step, model, action, observation,
     input tokens, output tokens, latency.
3. `tasks.jsonl`: 10 tasks with a programmatically checkable answer (arithmetic over
   numbers stored in files in `data/`). Make 3 of them need more than 4 steps.
4. `metrics.py`: `pass_at_k(n, c, k)` and `pass_hat_k(n, c, k)` from section 3.
   Check by hand: n = 5, c = 4, k = 2 gives pass^2 = 6/10 = 0.6.
5. Run every task 5 times on one Claude model and one Qwen model. Report per model:
   success rate, pass@1, pass^5, mean cost per success, mean steps.

Commit the code, keep `runs/` out of git, and paste the results table in
`journal/day01.md`. This task suite becomes the P1 testbed.

## 7. Quiz (10 min, pass at 4 of 5)

1. Name two harness decisions that change the policy π without touching the model.
2. Per-step reliability is 0.98. What horizon n drops task success below 50%? Show the
   computation.
3. Agent A has p = 0.9 on every task, agent B has p = 0.6. Compute pass@3 and pass^3 for
   both. Which metric would you gate a deployment on, and why?
4. Why is C(c,k)/C(n,k) used instead of (c/n)^k to estimate p^k? (Hint: Jensen, or
   compute E[(c/n)^2] for a binomial.)
5. A support team wants an "agent" that classifies a ticket and calls one of three fixed
   APIs. Which pattern from section 2 do you choose, and what do you measure to justify
   not choosing a single-loop agent?

Send answers and the lab table in your next message. I grade them before Day 2.
