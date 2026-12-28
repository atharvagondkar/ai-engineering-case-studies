---
title: Fine-Tune a Small Model to Replace a Frontier API
group: AI Engineering Cases
order: 22
---
# Fine-Tune a Small Model to Replace a Frontier API

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A classification/extraction feature (support ticket tagging + entity extraction) runs 8M requests/month on a frontier API at $0.045/request = $360k/month. Quality is good but margin is not. Proposal: fine-tune an open 8B model, self-host, match quality within 1 point. Constraints: p95 latency <800ms, data cannot leave VPC for training, quality gate on golden set, fallback path if small model degrades.

## Clarifying questions (with assumed answers)

- Task stability: label taxonomy changes quarterly, not weekly — fine-tuning cadence feasible.
- Training data: 2 years of frontier outputs + human corrections; licence allows distillation from outputs? (Check provider terms — assumed permitted for own data; otherwise use human labels.)
- Traffic shape: steady with 3× daytime peak; batching possible (async tagging for 70%).
- Quality bar: macro-F1 within 1 pt of frontier on golden set; per-class floors for rare critical labels.

## Architecture

**Data pipeline:** Mine production logs: inputs + frontier outputs + human corrections (gold where available). Clean: dedupe, PII scrub, class-balance (oversample rare critical classes), split train/val/golden with time-based split (train on past, test on future) to detect drift. Dataset v1: 180k examples, formatted as instruction→structured JSON output with schema.

**Training:** Full fine-tune or LoRA on 8B base (LoRA first: cheaper, faster iteration; merge for serving). Sequence packing, 2–3 epochs, cosine LR, eval checkpoint selection on val F1 + JSON validity. Constrained decoding / JSON schema enforcement at serving to eliminate parse failures.

**Serving:** vLLM/TensorRT-LLM on GPU fleet, continuous batching, int8/FP8 quantisation validated against quality gate, autoscaling by queue depth; async path for batch tagging, sync path for interactive. Router: small model default; low-confidence or out-of-distribution inputs (confidence from logprobs/classifier head) escalate to frontier API — hybrid keeps quality tail covered.

**Lifecycle:** Monthly retrain on fresh corrections + drift samples; champion/challenger shadow evaluation; canary 5% traffic with quality/cost dashboards; automatic rollback if F1 proxy or escalation rate breaches thresholds.

## Diagram

```text
Prod logs -> clean/balance/time-split -> 180k examples
      -> LoRA/full fine-tune 8B -> quality gate (F1+JSON)
      -> vLLM serving (FP8, continuous batching)
Request -> small model -> low confidence/OOD?
                              | yes
                              v
                        frontier API escalation
Monthly retrain -> shadow -> canary 5% -> rollback armed
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Current cost | 8M × $0.045 | $360k/mo |
| Small-model throughput | 8B FP8 on H100, ~450 tok in/120 out, batched | ~55 req/s/GPU sustained |
| Fleet sizing | 8M/mo = 3.1 req/s avg; peak 3× ≈ 9.3 req/s; HA + headroom | 2 GPUs active + 1 spare; even 4 GPUs is over-provisioned |
| Serving cost | 3 × H100 cloud ~$2.20/hr × 730h + platform | ~$4.8k + $3k = ~$8k/mo |
| Escalation cost | 6% routed to frontier × $0.045 × 8M | ~$21.6k/mo |
| Total vs current | $8k + $21.6k vs $360k | ~$330k/mo saving (92%) |
| Training cost | 180k examples × 570 tok ≈ 103M tok/epoch × 3 epochs, 8×H100 | ~45 GPU-hours (8×H100, ~6h wall) ≈ $100/run — negligible |
| Latency | Batched small model, short outputs | p95 ~350ms vs frontier API ~900ms |

Quality (hypothetical): frontier macro-F1 91.2; fine-tuned 8B 90.6 overall, rare-class F1 improved by oversampling (+3 pts on critical class); with 6% escalation, blended 91.0. JSON validity 99.97% with constrained decoding vs 99.1% frontier free-form.

Break-even logic: fine-tuning wins when volume × per-request saving exceeds platform + retraining overhead; here break-even is ~250k requests/month — 30× below actual volume. Below that, API simplicity wins.

Risks priced in: taxonomy change requires relabel/retrain cycle (~2 weeks); model licence/compliance review; GPU capacity management; quality drift monitoring (weekly golden-set scoring on sampled production inputs labelled by frontier/human).

## Decision

Fine-tune 8B, self-host with constrained decoding, escalate low-confidence 6% to frontier. Quantified: ~$30k/mo all-in vs $360k, latency halved, quality within 0.2 pts blended — at 8M requests/month this is not close; the engineering effort goes into data pipeline and drift monitoring, not training.

## Alternates

- **Prompt-engineer frontier + caching:** cache hits maybe 15% on repeated tickets; cost →$306k/mo. Wins at low volume or rapidly changing task.
- **Smaller API model (mini tier):** $0.008/req = $64k/mo, quality −2.5 pts hypothetical; wins if team cannot operate GPUs — respectable middle path.
- **Classical ML (logistic regression / gradient boosting on embeddings):** $500/mo serving, F1 −6 pts, brittle to phrasing; wins for pure classification with stable taxonomy and no extraction.

## Scaling 10× / 100×

10× (80M req/mo): fleet ~20 GPUs, still ~$60k/mo serving; multi-task fine-tunes share fleet; distillation pipeline becomes a platform. 100×: custom silicon/quantisation research, regional fleets; per-request cost approaches $0.0002 and the frontier API is only for novel-task bootstrapping.

## Deployment — AWS / GCP / Azure

AWS: SageMaker training + EKS vLLM serving, or Bedrock custom model import. GCP: Vertex AI training/tuning, GKE with L4/H100. Azure: Azure ML fine-tuning, AKS serving, or Azure OpenAI fine-tuned mini as managed alternative. All: VPC-only data, model registry with versioned datasets, GPU capacity reservations for peak.

## Traps

Training on frontier outputs including its errors without human-correction weighting; random split leaking near-duplicates inflating val scores; ignoring rare-class floors behind macro averages; quantisation silently dropping quality (validate post-quantisation); no escalation path for OOD inputs; licence terms prohibiting distillation.

## Follow-ups

**Q: Taxonomy adds 5 labels next quarter.** Collect frontier/human labels for new classes (2 weeks), retrain, shadow-eval; router escalates new-label-like inputs meanwhile.
**Q: Quality drifts as product changes.** Weekly drift scoring; escalation rate rising is early warning; retrain trigger at −1 pt.
**Q: GPU outage in region.** Failover to frontier API automatically; cost spike bounded, quality maintained.
**Q: Team wants to fine-tune everything now.** Apply break-even test per feature: volume, task stability, quality gap; most low-volume features stay on APIs.

## Additional exhibit

Shadow exhibit: before cutover, the fine-tuned model scores two weeks of live traffic in shadow; disagreements with the frontier model are sampled for human labelling. In the hypothetical run, humans sided with the small model in 46% of disagreements, confirming blended quality parity and identifying two rare classes needing oversampling before launch.

## Deep dive — sensitivity, failure drills and operating plan

### Recomputing the break-even and the escalation flip

Write monthly cost as fixed serving plus escalation: $C(N,e)=\$8{,}000 + N \times e \times \$0.045$, where $N$ is requests and $e$ the escalation share. At $N=8$M and $e=6\%$ this is $\$8{,}000+\$21{,}600=\$29{,}600$, as in the exhibit. Against the all-frontier bill $\$0.045N$, break-even solves $\$8{,}000 = N \times 0.045 \times (1-e)$, giving $N \approx 189{,}000$ requests monthly at $e=6\%$; adding retraining, on-call and drift-labelling overhead of roughly $\$2{,}600$ monthly reconciles this with the stated $\sim250$k break-even. The more decision-relevant comparison is against the mini API tier at $\$0.008$ per request. Per request the hybrid costs $\$8{,}000/8\mathrm{M} + 0.045e = \$0.001 + 0.045e$, which equals $\$0.008$ when:

$$e^{*} = \frac{0.008-0.001}{0.045} \approx 15.6\%$$

So if taxonomy churn or drift pushes escalation from $6\%$ past about $16\%$, the mini tier — dismissed in the alternates — becomes cheaper than self-hosting, before counting GPU operations effort. GPU price is a weak lever by contrast: doubling H100 rental from $\$2.20$ to $\$4.40$ per hour raises serving from roughly $\$8$k to $\$13$k monthly and barely dents a $\$330$k saving. Volume is the strong lever in the other direction: at $1$M requests monthly the hybrid costs about $\$10{,}700$ versus $\$45{,}000$ frontier and $\$8{,}000$ mini, so the mini tier already wins; the fine-tune recommendation flips somewhere near $1.4$M requests monthly once overhead is included, far below today's $8$M but well within a product pivot's reach. Quality sensitivity is sharper still: blended F1 of $91.0$ assumes escalated cases are exactly the hard ones, so if confidence ranking degrades and escalation captures easy cases instead, the same $6\%$ spend buys perhaps $90.7$ rather than $91.0$, breaching the one-point gate against $91.2$.

### Failure drill: silent taxonomy drift after a product launch

Suppose a new product line launches and ticket phrasing shifts; the small model's confidence stays high because the new tickets resemble an old class, so escalation remains $6\%$ while true F1 on the new slice falls to the low eighties. Detection relies on instruments independent of confidence: weekly frontier-labelled sampling of $2{,}000$ production inputs, with an alert if sampled macro-F1 drops more than $1$ point or any critical class drops more than $3$ points; disagreement rate between small and frontier models on a $1\%$ shadow slice rising above its baseline by $2$ points; and downstream signals such as agent re-tagging rate per class. Rollback is a router change, not a redeploy: raise the escalation threshold so $e$ moves to $25\%$ within minutes, pin the affected classes to frontier entirely, then retrain with fresh labels for the new phrasing and re-enter through shadow and $5\%$ canary. The cost of that emergency posture is bounded — $8\mathrm{M} \times 25\% \times \$0.045 = \$90$k monthly — still a quarter of the original bill, which is precisely why the escalation path must be load-tested before it is needed.

### 30-60-90 day operating plan

Days 1–30, the ML engineer builds the time-split dataset and LoRA run while the data engineer owns PII scrubbing and licence confirmation for distillation; the gate is val macro-F1 within $1$ point of $91.2$, per-class floors met, and JSON validity at least $99.9\%$ under constrained decoding. Days 31–60, the platform engineer stands up vLLM serving with autoscaling on queue depth, the product manager runs the two-week shadow comparison, and promotion to $5\%$ canary requires p95 under $800$ms at $3\times$ peak replay plus escalation between $4\%$ and $9\%$. Days 61–90, the support operations lead owns agent re-tagging feedback, engineering automates monthly retraining with champion/challenger evaluation, and full cutover requires four consecutive weekly drift scores within $0.5$ points, a rehearsed frontier failover completing in under $15$ minutes, and a finance-verified run rate below $\$40$k monthly including escalation.

### Sources

- Hu et al., “LoRA: Low-Rank Adaptation of Large Language Models” — https://arxiv.org/abs/2106.09685
- Kwon et al., “Efficient Memory Management for Large Language Model Serving with PagedAttention” — https://arxiv.org/abs/2309.06180

## Rubric and 60–90s closing

Strong: break-even maths, time-split eval, escalation hybrid, constrained decoding, drift lifecycle. Weak: "fine-tune and save money" without quality gates. Closing: "At eight million requests a month, a fine-tuned 8B model on three GPUs plus six percent frontier escalation costs about thirty thousand against three-sixty — with lower latency and quality held by golden-set gates. Training is the cheap part; the data pipeline, escalation router and drift monitoring are the product."
