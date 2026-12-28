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

## Deep dive — sensitivity, failure drills and operating plan

### When 38k usable corrections stop being an asset

The pipeline keeps about $38$k of $60$k monthly corrections, a $63\%$ yield. That yield is itself a sensitivity: if filtering tightens so only $20$k survive, weekly training sets shrink toward $5$k new pairs plus replay, and the observed edit-rate improvement — $6.0\%$ to $4.7\%$ over a quarter, roughly $0.43$ points monthly — would plausibly halve, missing the $+0.5$-point monthly quality ambition. Conversely, loosening filters to keep $55$k admits the wholesale rewrites and spam the pipeline exists to exclude. Poisoning arithmetic shows why per-category caps matter more than global percentages: $500$ coordinated corrections are only $1.3\%$ of $38$k usable pairs, negligible in aggregate, but if they concentrate in a niche category contributing $2{,}000$ pairs monthly they are $25\%$ of that category's signal, easily enough to teach a brand recommendation or a phrase. The relevant threshold is therefore share-of-category, and a sensible flip rule is:

$$\text{block promotion if any single source cluster} > 5\%\ \text{of a category's new pairs}$$

Review capacity has its own cliff: sampling $3\%$ plus flagged $1\%$ is about $1{,}500$ reviews monthly, roughly $50$ reviewer-hours. Raising sampling to $10\%$ for extra safety costs about $160$ hours monthly — two full-time reviewers — which flips the economics unless the feature is regulated. Canary statistics bound how fast safety can be proven: at $2\%$ of $1$M interactions, $20{,}000$ samples give a standard error near $0.17$ points on edit rate, so a $0.5$-point regression is detectable, but a $0.1$-point regression in a segment comprising $5\%$ of traffic rests on only $1{,}000$ canary samples and is essentially invisible; segment gates must therefore run offline on frozen suites, not rely on canary alone. Finally, if error analysis shows more than about $70\%$ of corrections are factual-knowledge fixes rather than behaviour, the recommendation flips to retrieval updates only, since daily RAG changes carry none of the training risk.

### Pre-mortem: the marketing influx that retrains tone

The worked incident generalises: a campaign brings $200$k new users whose corrections favour informal tone, aggregate quality rises $0.4$ points, and the enterprise segment quietly loses $2$ points. Detection thresholds are set before the influx: any segment slice in offline eval dropping more than $0.5$ points blocks promotion even if the aggregate improves; correction-source concentration alerts fire when new accounts supply more than $30\%$ of a week's pairs; and style metrics — formality classifier score on enterprise outputs — are tracked as a first-class signal with a $2$-point movement paging the on-call. Rollback in this design is boring by intent: the candidate never promotes, the previous adapter keeps serving, and the fix is segment-weighted sampling plus a per-segment tone adapter, re-evaluated through shadow and $2\%$ canary. If a bad version did reach $25\%$ canary, automatic rollback triggers on complaint rate or edit rate breaching control limits, restoring the prior version within the stated $15$ minutes, with the offending dataset snapshot quarantined for lineage review.

### 30-60-90 day operating plan

Days 1–30, the data platform engineer builds correction capture with consent flags, PII scrubbing and per-user caps, while the trust and safety lead defines anomaly rules; the gate is a staging poisoning test — $500$ coordinated bad corrections — being blocked, plus deletion propagation demonstrated on a synthetic user. Days 31–60, the ML engineer runs the first weekly adapter trainings with the $1{:}2$ replay mix, the evaluation lead owns frozen safety and segment-slice suites, and promotion beyond shadow requires old-category accuracy within $0.3$ points and no segment regression beyond $0.5$ points. Days 61–90, the product manager expands canary $2\% \to 25\% \to 100\%$ on edit-rate and complaint evidence, operations staffs the roughly $50$ reviewer-hours monthly, and the phase gate is edit rate trending down at least $0.3$ points monthly with zero safety-suite regressions and a rollback rehearsal completed inside $15$ minutes.

### Sources

- Kirkpatrick et al., “Overcoming catastrophic forgetting in neural networks” — https://arxiv.org/abs/1612.00796
- Hubinger et al., “Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training” — https://arxiv.org/abs/2401.05566

## Rubric and 60–90s closing

Strong: filtering/caps/anti-poisoning, replay against forgetting, slice gates, shadow/canary/rollback, knowledge-vs-behaviour distinction. Weak: "retrain nightly on user edits". Closing: "Corrections are valuable and untrusted: scrub, filter, cap per user, mix with replay data, train weekly, and promote only through frozen safety gates, segment slices and canary traffic with instant rollback. That converts sixty thousand monthly corrections into steady quality gains without letting the loudest users — or attackers — retrain your product."
