---
title: Continuous Learning From User Corrections — Safely
group: AI Engineering Cases
order: 25
---
# Continuous Learning From User Corrections — Safely

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Your AI feature (drafting, extraction, classification) receives user corrections daily: edited drafts, fixed fields, thumbs-down with comments. Leadership wants "the model learns from every correction". Naively training on raw corrections invites poisoning, privacy leaks, feedback loops and silent regressions. Hypothetical: 1M interactions/month, 6% corrected, quality target +0.5 pt/month improvement with zero safety regressions and full rollback capability.

## Clarifying questions (with assumed answers)

- Correction types: explicit edits (gold-ish), implicit signals (regeneration, abandonment — noisy), ratings.
- Consent/privacy: users consented to product improvement; PII must be scrubbed; enterprise tenants opt-out honoured.
- Update cadence: weekly batch retraining acceptable; true online learning not required.
- Model: fine-tunable model or adapter; API-only model limits us to prompt/retrieval updates.

## Architecture

**Correction pipeline:** Capture correction with full context (input, model output, user edit, diff, user segment, consent flag) → PII/secret scrubbing → quality filtering: edit distance sanity (wholesale rewrites may signal different intent), duplicate/spam detection, per-user contribution caps (one user cannot dominate), language/category tagging → labelling: edit becomes preference pair (user version preferred over model version) and/or SFT target where edit is authoritative → human review queue for sampled and suspicious corrections.

**Anti-poisoning:** Anomaly detection on correction patterns (coordinated accounts pushing a phrase/behaviour, sudden category spikes), canary evaluation: candidate model must pass frozen safety/factuality suites + golden quality set before promotion; corrections from new/untrusted accounts weighted lower; enterprise opt-out and deletion requests propagate to training sets (dataset versioning with lineage).

**Training loop:** Weekly: dataset snapshot (corrections + replay buffer of historical gold data to prevent catastrophic forgetting, ratio ~1:2) → fine-tune adapter/DPO on preference pairs → offline eval gates (golden set, safety, per-segment slices) → shadow mode (score live traffic without serving) → canary 2% → 25% → 100% with automatic rollback on quality/complaint triggers. Every model version reproducible from dataset snapshot + config.

**Feedback-loop guard:** Corrections reflect current model errors and user mix; monitor segment coverage so power users' style does not become everyone's default; hold out a never-trained-on evaluation stream from production to measure true improvement; periodically refresh gold data with fresh human labelling independent of corrections.

**Faster, safer channels first:** Retrieval/knowledge updates (new facts into RAG) daily; prompt/config tweaks weekly; weight updates only where behaviour change is needed — many "learning" requests are actually knowledge updates.

## Diagram

```text
User corrections -> scrub PII -> quality/poison filters
      -> preference pairs + replay buffer (gold history)
      -> weekly adapter/DPO -> frozen safety/quality gates
      -> shadow -> canary 2% -> 25% -> 100%
      regression -> automatic rollback (<15 min)
Knowledge fixes -> RAG update daily (no weight change)
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Corrections volume | 1M × 6% | 60k/month; after filtering ~38k usable |
| Review cost | Sample 3% + flagged 1% ≈ 1,500/mo × 2 min | ~50 reviewer-hours/mo |
| Training cost | Weekly adapter/DPO run on ~50k pairs | ~$150/week compute |
| Improvement (hypothetical) | Edit rate 6.0% → 4.7% over 3 months | ~22% fewer corrections; thumbs-up +3 pts |
| Poisoning test | Inject 500 coordinated bad corrections in staging | Anomaly filter + canary gate blocks promotion |
| Rollback time | Versioned model + config | <15 min to previous version |
| Forgetting check | Replay buffer + frozen suites | Old-category accuracy within 0.3 pt across versions |

Worked incident (hypothetical): a marketing campaign brings 200k new users whose corrections push informal tone; segment slice eval shows enterprise-segment quality −2 pts in candidate model. Gate blocks promotion; fix: segment-weighted sampling + tone adapter per segment. Without slice gates, aggregate score (+0.4) would have shipped a regression to the highest-value segment.

Statistical gate: canary 2% of 1M = 20k interactions; edit-rate difference of 0.5 pt detectable (SE ~0.17 pt) within days; safety suites are deterministic pass/fail, not sampled.

## Decision

Batch weekly learning through a filtered, capped, audited correction pipeline with replay, frozen gates, shadow/canary promotion and instant rollback; knowledge updates via retrieval daily. Quantified: ~38k usable corrections/month drive edit rate down ~22% over a quarter in hypothetical results, at ~50 reviewer-hours and ~$600 compute monthly — safety comes from gates, not from trusting corrections.

## Alternates

- **True online learning (update per correction):** fastest adaptation, un-auditable, poisonable, catastrophic forgetting; wins almost nowhere in production consumer/enterprise.
- **Prompt/RAG updates only, no weight training:** safest, handles knowledge but not behaviour/style; wins when model is API-only or corrections are mostly factual.
- **Periodic manual fine-tune (quarterly) on curated data:** controlled, slower improvement; wins for regulated features where change control is heavy.

## Scaling 10× / 100×

10× (10M interactions/mo): correction mining and filtering automated further, per-segment adapters, continuous shadow evaluation. 100×: personalisation per user (private adapters/memory) with federated/privacy-preserving learning; governance of what the fleet learns from whom becomes a regulatory and trust centrepiece.

## Deployment — AWS / GCP / Azure

AWS: Kinesis correction ingestion, S3 versioned datasets, SageMaker training, Bedrock/model registry. GCP: Pub/Sub, BigQuery lineage, Vertex AI pipelines. Azure: Event Hubs, Azure ML pipelines, Cosmos DB. All: consent/opt-out enforcement in pipeline, PII scrubbing, dataset lineage for deletion propagation, immutable model/dataset version registry.

## Traps

Training on raw edits containing PII/secrets; power-user style capture; coordinated poisoning; feedback loop narrowing output diversity; catastrophic forgetting without replay; aggregate gates hiding segment regressions; deletion requests not propagating to trained models' datasets.

## Follow-ups

**Q: Competitor floods corrections to make model recommend them.** Per-user caps, anomaly detection, preference pairs cannot inject brand recommendations without passing golden/safety gates; source reputation weighting.
**Q: Corrections contradict each other across segments.** Segment adapters or context-conditioned behaviour; do not average into mush.
**Q: User demands their corrections be deleted.** Dataset lineage identifies affected snapshots; next weekly model excludes them; document policy for already-trained versions.
**Q: Improvement stalls despite corrections.** Error analysis: remaining errors may need knowledge (RAG), capability (bigger model) or UX fixes — corrections diagnose, not only train.

## Rubric and 60–90s closing

Strong: filtering/caps/anti-poisoning, replay against forgetting, slice gates, shadow/canary/rollback, knowledge-vs-behaviour distinction. Weak: "retrain nightly on user edits". Closing: "Corrections are valuable and untrusted: scrub, filter, cap per user, mix with replay data, train weekly, and promote only through frozen safety gates, segment slices and canary traffic with instant rollback. That converts sixty thousand monthly corrections into steady quality gains without letting the loudest users — or attackers — retrain your product."
