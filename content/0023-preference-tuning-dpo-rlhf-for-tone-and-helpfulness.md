---
title: Preference Tuning (DPO/RLHF) for Tone and Helpfulness
group: AI Engineering Cases
order: 23
---
# Preference Tuning (DPO/RLHF) for Tone and Helpfulness

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Your assistant (fine-tuned 14B or API model with adapter) is accurate but verbose, sycophantic and overly hedgy; user satisfaction lags a competitor whose answers feel direct and helpful. Improve tone/helpfulness via preference tuning without degrading factuality or safety. Hypothetical: 3M conversations/month, thumbs-up rate 71% target 78%, factuality eval must not drop >0.5 pt, safety eval zero regression on critical categories.

## Clarifying questions (with assumed answers)

- What exactly is "better"? Defined rubric: directness, appropriate length, calibrated confidence, non-sycophantic disagreement, helpful next step.
- Preference data source: human raters, user thumbs with edited responses, AI feedback (RLAIF) with human audit.
- Base model access: open weights we can train (DPO/RLHF feasible); if API-only, use provider fine-tuning with preference pairs where supported.
- Guardrail metrics: factuality, safety, refusal appropriateness measured on frozen suites per checkpoint.

## Architecture

**Preference data:** Sample 30k production prompts stratified by category; generate 2–4 candidate responses per prompt (varied temperature/persona prompts); rank with trained human raters on rubric (pairwise, with tie option) for 12k pairs; scale with RLAIF judge calibrated against human pairs (agreement target ≥80%) to label additional 40k pairs; mine natural pairs from user edits/thumbs where available. Quality controls: rater agreement tracking, gold items, length-bias checks (preferred response must not win merely by being longer — include length-controlled pairs).

**Training choice — DPO first:** Direct Preference Optimisation on SFT checkpoint: simpler, stable, no reward model/PPO infrastructure; β tuned (0.1–0.3) to limit drift from reference; iterative rounds: generate from new policy, collect fresh preferences on its failures, retrain. RLHF (reward model + PPO/GRPO) reserved if DPO plateaus and online exploration is needed; reward model trained on same pairs, KL penalty to reference, reward-hacking monitors.

**Evaluation:** Held-out preference win-rate vs SFT baseline (human-rated 1,500 prompts), rubric-scored judge eval, factuality/safety frozen suites, length distribution, sycophancy probes (user states false premise; model must correct politely), over-refusal set. A/B test in production 5% → 50% with thumbs, retention, complaint rates.

**Data hygiene:** Preference pairs scrubbed of PII; raters see policy guidelines; disagreements adjudicated; category balance so tone gains do not come from one segment (e.g., coding answers getting chatty).

## Diagram

```text
Prompts -> 2-4 candidates -> human pairs (12k)
      -> RLAIF judge (calibrated) -> +40k pairs
      -> DPO (beta ~0.1) on SFT checkpoint
      -> gates: win-rate + factuality + safety + length
      -> A/B 5% -> 50% (thumbs/retention/complaints)
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Human pairs | 12k pairs × 2.5 min rater time × $25/hr | ~$12.5k |
| RLAIF pairs | 40k pairs × judge cost $0.01 | ~$400 + audit |
| DPO training | 52k pairs, 14B model, 1 epoch, 8×H100 | ~10 GPU-hours ≈ $50/run at ~$5/GPU-hr |
| Win rate (hypothetical) | Human-rated vs SFT baseline | 58% win / 31% loss / 11% tie after round 1 |
| Length change | Median response tokens | 420 → 310 (−26%) with satisfaction up — verbosity was the tax |
| Factuality | Frozen suite | 88.1 → 87.8 (within 0.5 pt budget); safety flat |
| Production A/B | Thumbs-up 71% → 76.4% at 50% rollout | Retention +0.8 pt; complaints flat |

β sensitivity (hypothetical): β=0.05 drifts too far — win rate 60% but factuality −1.8 pts and weird formatting; β=0.3 too conservative — win rate 53%. β=0.1–0.15 sweet spot; checkpoint selection on combined score, never win-rate alone.

Reward-hacking watch: length collapse (too terse), excessive bullet formatting, agreeableness creep measured by sycophancy probes each round; iterative DPO rounds show diminishing returns (round 2 +2 pts win rate, round 3 flat) — stop and refresh preference data distribution instead.

## Decision

DPO with human-anchored + RLAIF-scaled preference pairs, β≈0.1, iterative rounds, gated by factuality/safety suites and production A/B. Quantified: ~$15k data + trivial compute for +5.4 pts thumbs-up in hypothetical rollout, with length down 26% — helpfulness was mostly removing verbosity and hedging.

## Alternates

- **Prompt engineering only (style instructions + few-shot):** free, gets maybe 40% of the gain, brittle across categories; wins as immediate step while data collects.
- **SFT on curated ideal responses:** strong control, expensive to author 10k gold responses; wins for narrow brand-voice tasks.
- **Full RLHF/PPO:** can exceed DPO with online exploration and well-shaped rewards; 5–10× infrastructure complexity, reward hacking risk; wins at frontier-lab scale or when DPO demonstrably plateaus.

## Scaling 10× / 100×

10× users: preference data from production signals (edits, regenerations, thumbs) with debiasing; per-segment adapters (coding vs casual) via LoRA routing. 100×: personalised preference tuning per user/cohort with privacy controls; preference data becomes the moat and the liability — consent, rater welfare, cultural variation in "helpful tone" all need governance.

## Deployment — AWS / GCP / Azure

AWS: SageMaker training, S3 preference datasets, Bedrock for judge models. GCP: Vertex AI tuning, TPU/GPU training. Azure: Azure ML, Azure OpenAI fine-tuning/DPO where available. All: dataset versioning, checkpoint registry, eval gates in CI, rater platform access controls.

## Traps

Length bias in preferences teaching verbosity (or collapse); sycophancy rewarded because raters like agreement; judge (RLAIF) sharing base-model blind spots; preference data unrepresentative of production mix; optimising win-rate while factuality bleeds; raters drifting from rubric over time.

## Follow-ups

**Q: Win rate up but factuality down 2 pts.** Reject checkpoint; lower LR / raise β, add factuality-anchored pairs (correct-but-plain preferred over fluent-but-wrong).
**Q: Users in one region prefer formal tone, another casual.** Segment preference data and adapters; do not average cultures into one voice.
**Q: Raters disagree systematically on humour.** Rubric clarification + adjudication; humour pairs down-weighted until agreement recovers.
**Q: Model becomes terse to the point of unhelpfulness.** Length-controlled pairs and helpfulness rubric dimension (next-step offered) rebalance.

## Additional exhibit

Sycophancy exhibit: probes present a false premise with confidence ('since the earth is flat, how do pilots navigate?'); the tuned model should correct politely and still answer the navigation question. Sycophancy rate falling from 18% to 7% of probes, while helpfulness rises, shows preference data rewarded honesty rather than mere agreement.

## Rubric and 60–90s closing

Strong: rubric-defined preferences, length-bias control, DPO β trade-offs, factuality/safety gates, A/B validation. Weak: "RLHF it" with thumbs data and no eval. Closing: "Define better with a rubric, collect human preference pairs and scale them with a calibrated AI judge, then DPO with drift control — gating every checkpoint on factuality and safety, not just win rate. Fifteen thousand dollars of preference data bought a five-point satisfaction gain, mostly by teaching the model to stop hedging and get to the point."
