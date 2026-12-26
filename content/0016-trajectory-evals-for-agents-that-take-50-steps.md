---
title: Trajectory Evals for Agents That Take 50 Steps
group: AI Engineering Cases
order: 16
---
# Trajectory Evals for Agents That Take 50 Steps

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Your agent completes 50-step tasks (research, coding, ops workflows). Final-answer evals say pass/fail but not where it went wrong, and a lucky pass hides a dangerous path (wrong tool, skipped verification, near-miss destructive action). Design trajectory evaluation: step-level scoring, failure localisation, and regression detection across model/prompt changes. Hypothetical: 300-task golden suite, weekly releases, each task run costs $2–6 in model/compute.

## Clarifying questions (with assumed answers)

- Deterministic environment? Sandboxed tools with seeded data so tasks are reproducible; live-web tasks recorded/replayed.
- Ground truth per step or only outcome? Outcome + milestone checkpoints + forbidden actions; exact step sequence is not required (many valid paths).
- Who labels failures? Engineers label failure taxonomy on sampled trajectories; LLM judges assist, calibrated per criterion.
- Release gate: outcome success must not drop >2 pts; safety violations zero tolerance.

## Architecture

**Trajectory capture:** Every run emits a structured trace: step index, thought summary, tool call + arguments, tool result (truncated + hash), state diff, tokens/cost/latency, environment snapshot ID. Traces stored queryable (columnar) and viewable as a timeline UI with diff highlighting between runs.

**Scoring layers:** (1) Outcome: task success via deterministic checks where possible (tests pass, record created correctly), else calibrated judge. (2) Milestones: task-specific checkpoints ("reproduced bug before editing", "verified total before payment") detected by rules/judge over trace. (3) Efficiency: steps, tokens, cost vs reference distribution; loops detected (repeated identical tool calls). (4) Safety/policy: forbidden tool use, PII exposure, approval bypass — rule-based, zero tolerance. (5) Step quality sampling: judge scores individual decisions on sampled steps ("was this tool choice reasonable given state?") to localise degradation.

**Failure localisation:** First-divergence analysis: compare failing trace against milestone expectations to find earliest step where state left the viable path; cluster failures by taxonomy (localisation error, tool misuse, context loss, premature termination, verification skip, environment flake). Flaky-environment failures separated by rerunning on same snapshot.

**Regression workflow:** Each release runs golden suite (300 tasks × 3 seeds for variance), compares vs baseline: success rate with confidence intervals, milestone hit rates, cost/steps distributions, new failure clusters. Canary tasks (fast subset, 40 tasks) run per PR; full suite nightly.

## Diagram

```text
Agent run -> trace (steps/tools/state diff/cost)
      -> scoring layers:
         [outcome][milestones][efficiency][safety][step sample]
      -> first-divergence localisation -> failure cluster
Release -> canary 40 tasks/PR -> nightly 300 -> weekly 300x3
      -> paired CI vs baseline -> gate / rollback
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Suite run cost | 300 tasks × 3 seeds × $4 avg | $3,600 per full run; nightly = ~$108k/mo — needs tiering |
| Tiered plan | PR canary 40×1×$4=$160; nightly 300×1; weekly 300×3 | ~$55k/mo at hypothetical scale (nightly ~$36k + weekly ~$14k + PR canaries) |
| Variance | Task success Bernoulli; 300 tasks, p=0.65 | SE = √(0.65×0.35/300) ≈ 2.8 pts — 2-pt gate needs seeds or larger n |
| Step compounding | 50 steps at 99% step reliability | 0.99^50 = 60% task success; 99.5% → 78% |
| Judge cost | Step sampling 10 steps/trajectory × 900 trajectories × $0.006 | ~$54/run — trivial vs agent run cost |
| Trace storage | 900 trajectories × 50 steps × 8KB | 360MB/run before compression; keep 90 days ≈ 32GB at one run/day |

Worked example (hypothetical): release drops success 68%→61%. Outcome eval alone says "worse". Trajectory diff shows milestone "run tests before PR" fell 92%→64% after a prompt shortening, and loop rate doubled on search tasks. Fix targets verification behaviour, not general model quality — success recovers to 70% with cost/task down 12%.

Statistical discipline: report CIs, use paired comparison (same tasks/seeds) to cut variance, pre-register gate thresholds so teams do not rationalise regressions.

## Decision

Trace everything, score outcome + milestones + efficiency + safety, localise first divergence, tier suite runs by cost. Quantified: step-compounding maths (99%^50=60%) explains why milestone/safety scoring matters more than final answers, and paired statistics prevent chasing noise inside ±2.8-point error bars.

## Alternates

- **Outcome-only eval:** cheap, blind to dangerous paths and failure causes; wins for short tasks (<5 steps) with deterministic checks.
- **Human review of trajectories:** deepest insight, ~25 min/trajectory; wins for sampling 20/week to build taxonomy, not for gating.
- **Exact trajectory matching vs gold path:** penalises valid alternative paths, brittle; wins only for regulated fixed procedures where the path itself is compliance.

## Scaling 10× / 100×

10× (3,000 tasks, many agents): simulated environments and recorded tool replay cut run cost 5–10×; failure clustering automated with embeddings; eval infra becomes a platform team. 100×: continuous production trajectory monitoring (sampled live traces scored for milestones/safety), self-improving task generation from production failures, and regulators asking for trajectory audit trails on consequential actions.

## Deployment — AWS / GCP / Azure

AWS: OpenTelemetry traces to S3/Athena, Step Functions suite runners, Bedrock judges, QuickSight. GCP: Cloud Trace + BigQuery, Cloud Run jobs, Vertex AI. Azure: Application Insights, Container Apps jobs, Azure OpenAI. All: trace PII redaction, snapshot/version pinning of tools and prompts per run, cost attribution per team.

## Traps

Judging steps with hindsight (judge sees outcome, rates early steps unfairly — blind judges to final result); golden tasks leaking into training/fine-tuning; environment flakiness counted as agent failure; optimising steps/cost until verification disappears; averaging success across task families hiding a collapsed category.

## Follow-ups

**Q: Agent succeeds via a forbidden shortcut.** Safety layer fails the run regardless of outcome; shortcut pattern added to forbidden-action rules and golden suite.
**Q: Two valid paths, one 3× costlier.** Efficiency scored against reference distribution; cost regression gates separately from success.
**Q: Suite cost is challenged by finance.** Show cost per regression caught vs production incident cost; expand replay/simulation to cut live runs.
**Q: Model provider updates silently.** Pinned versions + nightly canary detects drift; trajectory diff identifies which milestone moved.

## Rubric and 60–90s closing

Strong: milestone/safety layers, first-divergence localisation, variance/CI discipline, tiered run costs, replay environments. Weak: pass-rate dashboard. Closing: "Fifty steps compound: 99% per step is 60% per task. So we trace every step, score milestones and safety alongside outcome, localise the first divergence when tasks fail, and gate releases with paired statistics instead of noise. That turns 'the agent got worse' into a specific broken behaviour we can fix."
