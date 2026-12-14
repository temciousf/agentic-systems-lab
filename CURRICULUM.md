# 30-day curriculum: agent architecture, evaluation and deployment

Start 2026-12-14, end 2027-01-12. Budget 2.5 h/day, about 75 h total.
Two research papers are the exit criterion, released as arXiv preprints with code in this repo.

## Daily format (150 min)

| Block | Minutes | Output |
|---|---|---|
| Lesson + reading | 50 | notes in `journal/dayNN.md` |
| Lab | 60 | code in `labs/dayNN/` |
| Paper work (from Day 8) | 30 | commits in `papers/` |
| Quiz | 10 | answers sent to the supervisor, pass at 4 of 5 |

Days 1 to 7 have no paper block, so the lab gets 90 minutes.
A failed quiz repeats the weakest topic the next day before new material.

## Week 1: the agent, formally (Days 1 to 7)

| Day | Topic | Lab |
|---|---|---|
| 1 | Agent as a POMDP policy, harness vs model, architecture taxonomy, error compounding | framework-free agent loop with JSONL traces |
| 2 | Tool calling and structured output: schemas, validation, failure modes | strict tool schemas, retry on invalid arguments |
| 3 | Context engineering: what enters the window, compaction, caching | measure cost and accuracy against context size |
| 4 | Memory: episodic, semantic, retrieval vs summarisation | add a memory store, ablate it |
| 5 | Planning: ReAct, plan-and-execute, reflection, search | same tasks under three control loops |
| 6 | Protocols: MCP and agent-to-agent | expose your tools as an MCP server |
| 7 | Review, paper selection, experiment design docs | `papers/*/DESIGN.md` signed off |

## Week 2: evaluation as a science (Days 8 to 14)

| Day | Topic |
|---|---|
| 8 | Benchmarks and what they measure: task suites, simulators, contamination |
| 9 | pass@k, pass^k, unbiased estimators, variance |
| 10 | Confidence intervals and hypothesis tests for agent comparisons |
| 11 | Sequential testing (SPRT) and early stopping |
| 12 | LLM-as-judge: bias, calibration, agreement statistics |
| 13 | Trajectory evaluation vs outcome evaluation |
| 14 | Review; P1 pilot results |

## Week 3: production (Days 15 to 21)

| Day | Topic |
|---|---|
| 15 | Durable execution, retries, idempotent tool effects |
| 16 | Observability: tracing agent runs, OpenTelemetry GenAI conventions |
| 17 | Cost and latency engineering: routing, caching, model tiers |
| 18 | Security: prompt injection, tool permissions, sandboxing |
| 19 | Multi-agent orchestration: when it pays, when it does not |
| 20 | Deployment: serving, rate limits, rollout and rollback |
| 21 | Review; P2 pilot results |

## Week 4 and Days 29 to 30: research output (Days 22 to 30)

Paper block grows to 90 minutes, lessons shrink to one research-method topic a day
(threats to validity, ablations, figures, related work, writing, reviewing).

| Day | Milestone |
|---|---|
| 24 | P1 full results frozen |
| 26 | P1 draft complete |
| 27 | P2 full results frozen |
| 29 | P2 draft complete |
| 30 | Both preprints and code released |

Versions of every framework and SDK are looked up on the day they are used, not fixed here.
