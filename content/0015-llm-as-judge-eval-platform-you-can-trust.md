---
title: LLM-as-Judge Eval Platform You Can Trust
group: AI Engineering Cases
order: 15
---
# LLM-as-Judge Eval Platform You Can Trust

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Ten product teams ship LLM features; each grades quality differently, mostly by vibes and spot checks. Build an eval platform with LLM-as-judge scoring that teams trust for release gates. Hypothetical: 60 eval suites, 400k judged items/month, judges must correlate with human experts (target Cohen's κ ≥0.7 on binary pass/fail), cost per judgement < $0.02, results reproducible and auditable.

## Clarifying questions (with assumed answers)

- What is judged? RAG answers, agent trajectories, summaries, tone/safety — rubric per use case, not one universal score.
- Human labels available? Each suite needs 200–500 expert-labelled items for calibration; platform helps collect them.
- Release gating or monitoring? Both: CI gates on suites, sampled production judging for drift.
- Judge model choice: frontier model for calibration, smaller distilled judges for volume where validated.

## Architecture

**Rubric-first design:** Each suite defines criteria with anchored scales (e.g., groundedness 1–5 with examples per level), pass thresholds, and reference answers where applicable. Judge prompts are versioned artefacts, reviewed like code; changes require recalibration against the human-labelled set before deployment.

**Bias controls:** Position bias (pairwise comparisons run both orders, inconsistent = tie/flag), verbosity bias (rubric explicitly penalises padding; length-normalised checks), self-preference (judge model family differs from generator where feasible, or bias measured on calibration set), formatting bias (strip markdown styling variants in A/B). Pointwise rubric scoring preferred over pairwise for gating (stable thresholds); pairwise for model selection.

**Calibration pipeline:** Human labels → judge agreement report (κ, confusion matrix, per-criterion error analysis) → rubric/prompt iteration until κ≥0.7 → judge frozen for the suite version. Ongoing: 2% of production judgements human-audited; agreement drift alerts; judge model upgrades treated as new judge requiring recalibration (silent provider model updates pinned by version where possible).

**Platform mechanics:** Dataset registry (versioned, deduplicated, PII-scrubbed), eval runner (parallel judging, caching by item+judge version, cost tracking), results store with item-level drill-down, CI integration (gate fails if score drops >1.5 pts or safety criterion regresses), production sampling pipeline with drift dashboards.

**Ensemble option for high stakes:** 3 judges (different models/prompts) with majority vote on safety-critical suites; disagreement routes to human.

## Diagram

```text
Suite rubric (anchored) -> calibration set (human labels)
      -> judge agreement kappa >= 0.7? --no--> fix rubric
      -> frozen judge -> CI eval runner -> gate
Production sample 2% -> human audit -> drift alert
Bias controls: order swap, length check, judge != generator
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Judging volume | 400k items/mo × 1.3 criteria avg | 520k judgements |
| Cost/judgement | 2.5k tok in / 300 out, mid model | ~$0.006; ensemble suites ~$0.018 |
| Monthly cost | 520k × $0.007 blended + human audit 2% × 8k × $1.50 | ~$3.6k model + $12k human audit |
| Human-only alternative | 400k × 3 min × $30/hr | $600k/mo — judging is 40× cheaper even with audit |
| Calibration set | 300 items × 2 human raters × 3 min | ~30 expert-hours per suite, one-off |
| Statistical power | Suite n=500, score SD 18 pts | SE ≈ 0.8 pt; detect ≥2 pt regressions reliably |
| Agreement target | κ≥0.7 binary; Spearman ≥0.8 ordinal | Below this, judge is advisory only, no gating |

Worked calibration example (hypothetical): judge v1 κ=0.52; error analysis shows verbosity bias (long wrong answers scored high) and rubric ambiguity on "partially grounded". Fix: anchored examples + explicit penalty + claim-level checking instruction → κ=0.74. The lesson the platform encodes: judge quality comes from rubric + calibration loop, not model size alone; a frontier judge with a vague rubric underperforms a mid judge with anchors.

Latency: CI suite 500 items judged in parallel <4 min; production sampling near-real-time with 15-min aggregation.

## Decision

Rubric-anchored, calibration-gated LLM judges with bias controls, human audit sampling, and CI release gates. Quantified: ~$16k/mo all-in vs $600k human-only at hypothetical volume, with κ≥0.7 as the licence to gate releases — below that, scores are dashboards, not gates.

## Alternates

- **Human eval only:** gold standard, slow/expensive, inconsistent across raters without rubric discipline anyway; wins for small high-stakes suites.
- **Reference-based metrics (exact match, ROUGE, embedding similarity):** cheap and objective, blind to correctness nuances; wins for extraction/classification tasks with deterministic answers — use them there instead of judges.
- **User feedback as eval (thumbs, retention):** real but sparse, biased, lagging; wins as production guardrail complement, not pre-release gate.

## Scaling 10× / 100×

10× (4M items/mo): distilled judge models fine-tuned on calibrated judgements (cost/judgement →$0.001), active learning to select human-audit items where judges disagree. 100×: eval becomes continuous production assurance — every response judged by cheap models, frontier judges on samples, regulators/auditors consuming eval evidence; judge gaming (models optimising rubric quirks) becomes a first-order risk requiring held-out rotating rubrics.

## Deployment — AWS / GCP / Azure

AWS: Bedrock judge models, Step Functions eval runners, S3 dataset registry, QuickSight dashboards. GCP: Vertex AI, Cloud Run jobs, BigQuery results. Azure: Azure OpenAI, Container Apps jobs, Fabric analytics. All: dataset access controls (eval data contains production PII), judge prompts/data residency per policy, immutable results log for audit.

## Traps

Gating releases on an uncalibrated judge; rubric that rewards length/confidence; judge and generator same model family inflating scores; eval set leakage into training data; averaging criteria so safety failures hide inside a good mean; provider silently updating judge model and shifting scores.

## Follow-ups

**Q: Teams dispute a failing gate.** Item-level drill-down with judge rationale + human audit appeal path; if audit overturns >10%, judge recalibration triggered.
**Q: Judge scores drift up while users complain.** Production audit agreement + user-feedback correlation monitored; divergence freezes gating until recalibrated.
**Q: New use case has no human labels.** Platform bootstraps: expert labels 200 items via labelling UI before judge is trusted; interim metrics are reference-based only.
**Q: Generator team optimises to the rubric.** Rotating held-out items, periodic rubric refresh, human spot audits weighted to top-scoring outputs.

## Rubric and 60–90s closing

Strong: calibration κ gates, bias controls, anchored rubrics, human audit loop, statistical power. Weak: "GPT-4 scores answers 1–10" with no validation. Closing: "A judge earns trust the same way a human rater does: anchored rubric, measured agreement with experts, bias checks, and ongoing audit. Platformise that loop — versioned rubrics, calibration sets, CI gates only above κ 0.7 — and evals become cheap enough to run on everything while staying honest enough to block a release."
