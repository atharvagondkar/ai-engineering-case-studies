---
title: Self-Hosting LLMs: Quantisation, Batching, GPU Economics
group: AI Engineering Cases
order: 30
---
# Self-Hosting LLMs: Quantisation, Batching, GPU Economics

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A fintech processes **900M tokens/day** (document extraction + support drafts) on a hosted API at a blended $1.10/1M tokens ≈ **$990/day**. Leadership asks: self-host an open 32B model instead? Constraints: data must stay in-region (API already complies via regional endpoint), p95 latency <2.5s for interactive slice (30% of tokens), batch slice tolerates 1-hour completion, team has one ML platform engineer, quality must stay within 0.5 points of current extraction F1 0.93.

## Clarifying questions (answers I would proceed on)

- Traffic shape? *Peak:mean 2.2:1; nights run at 35% of peak. Batch slice is deferrable to fill valleys.*
- Sequence lengths? *Avg 1,600 in / 300 out; p95 context 6k tokens.*
- Quality sensitivity to quantisation? *Extraction is format-sensitive; needs measured eval, not assumptions.*
- GPU availability/pricing? *H100-class at $2.40/GPU-hr on-demand, $1.55 reserved 1-yr, spot $0.95 with interruptions.*

## Structure

Size memory first (weights + KV cache decide GPU count), then throughput per GPU under realistic batching, then utilisation — the variable that actually decides self-host vs API — then total cost including the engineer. Compare cost per *successful task*, not per token.

## Diagram

```text
32B model FP8 weights 32GB + FP8 KV ~40GB -> 1x H100
Demand 900M tok/day, peak 22.9k tok/s
      -> 6 GPUs for peak + 1 redundant = 7
Interactive slice (30%) -> reserved GPUs, latency target
Batch slice -> valley-filling queue (utilisation 35%->55%)
API kept as overflow/failover
```

## Quantified model solution

### Memory exhibit: 32B model

```
Weights fp16        32B x 2B = 64 GB   -> needs 1x H100 80GB, no room for KV
Weights FP8/INT8    32B x 1B = 32 GB   -> 1x H100, ~40 GB left for KV cache
Weights INT4        32B x 0.5B = 16 GB -> fits L40S/A10G class, quality risk
KV cache/token      2 (K+V) x 64 layers x 8 KV heads x 128 dim x 2B = 256 KB
                    FP8 KV -> 128 KB/token
Concurrency         40 GB / (128 KB x 1,900 avg tokens) = ~165 concurrent seqs
```

FP8 weights + FP8 KV on one H100 is the sweet spot *if* eval confirms quality: assume measured extraction F1 0.928 vs 0.930 fp16 (within guardrail), INT4 drops to 0.901 — rejected. Quantisation is an eval decision, not a compression contest.

### Throughput and fleet sizing

Assume benchmarked (hypothetical) sustained throughput per H100 at p95 latency target: **4,200 tok/s** blended in+out with continuous batching, prefix caching on the shared extraction prompt. Daily capacity per GPU at 100% = 4,200 × 86,400 = 363M tok/day. Demand 900M tok/day needs 2.5 GPUs at perfect utilisation — but interactive peak requires headroom: but peak demand, not daily volume, sizes the fleet:

```
Mean demand     900M tok/day = 10,400 tok/s
Peak demand     10,400 x 2.2 = 22,900 tok/s (interactive-weighted)
GPUs for peak   22,900 / 4,200 = 5.5 -> 6 GPUs (+1 for redundancy = 7)
Utilisation     mean load on 7 GPUs = 10,400 / (7 x 4,200) = 35%
```

Filling valleys with the deferrable batch slice lifts effective utilisation to ~55%, because batch work queues into night hours. That single operational choice is worth more than any kernel optimisation.

### Cost comparison (per day)

| Option | Maths | $/day |
|---|---|---|
| Hosted API | 900M tok × $1.10/1M | $990 |
| Self-host reserved | 7 GPU × $1.55/hr × 24 | $260 |
| + platform overhead | Load balancers, storage, monitoring, on-call share | ~$70 |
| + engineer time | 0.5 FTE ML platform, fully loaded $180k/yr ÷ 365 | ~$247 |
| **Self-host total** | | **~$577** |

Self-hosting saves ~42% *if* the half-engineer is honestly counted; excluding people it looks like 67%, which is how these projects get mis-sold internally. Break-even utilisation: self-host fixed cost $577/day vs API variable $1.10/1M → break-even at ~525M tok/day sustained. Below that, API wins; the current 900M is comfortably above, but a 45% volume drop flips the answer.

**Recommendation:** self-host FP8 32B on 7 reserved H100s with batch valley-filling, keep the API as overflow/failover (also caps peak GPU count), re-evaluate quarterly against API price cuts — hosted prices have historically fallen faster than GPU rental.

## Two alternates, when each wins

- **Stay on API, negotiate committed-use + batch discounts.** Wins if volume growth is uncertain, the engineer is better spent on product, or API prices drop >40%. Zero operational burden; loses on margin at current scale and on batch-scheduling control.
- **Smaller distilled model (8B) self-hosted.** Wins if extraction quality holds after distillation on your own labelled data: 8B FP8 fits one L40S (~$0.80/hr), throughput/GPU roughly triples, fleet cost falls ~70%. Loses if the long tail of document types needs 32B reasoning — measure per-document-type F1 before believing the average.

## Scaling

At 10x (9B tok/day): ~55–70 GPUs, multi-node serving, disaggregated prefill/decode starts to pay, and you negotiate GPU capacity like a cloud customer — reserved/spot mix with batch on spot. At 0.1x the answer flips to API. The dangerous zone is the middle: enough volume to tempt self-hosting, not enough utilisation to pay for the engineer.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| GPU compute | EC2 P5 (H100), Capacity Blocks | A3 VMs (H100), committed use | ND H100 v5 series |
| Serving | SageMaker endpoints / EKS + vLLM | GKE + vLLM / Vertex AI | AKS + vLLM / AI Foundry |
| Batch queue | SQS + Batch | Pub/Sub + Batch | Service Bus + Batch |
| Observability | CloudWatch GPU metrics | Cloud Monitoring + DCGM | Azure Monitor + DCGM |

Serving stack (vLLM/SGLang-class: continuous batching, prefix caching, FP8) matters more than cloud choice; keep it portable.

## Traps

- Quoting peak tok/s from a benchmark with huge batches; latency-constrained throughput is 40–60% of that.
- Forgetting KV cache in memory sizing; weights fit, concurrency does not.
- INT4 quality collapse on format-sensitive tasks while perplexity looks fine; eval the actual task.
- Utilisation optimism: sizing for peak, billing for 24h, ignoring nights/weekends.
- Excluding engineer/on-call cost, then discovering the "savings" were a salary.
- Spot GPUs for interactive traffic; interruptions become user-facing errors. Spot is for the batch slice.
- No failover path when a GPU node dies mid-peak; API overflow is the insurance premium.

## Follow-ups, with answers

**API vendor cuts price 50%?** New API cost $495/day < self-host $577 — flip back or renegotiate GPU reservations at renewal. Hence 1-year, not 3-year, GPU commitments.
**Quality drops after FP8 on one document type?** Route that type (say 6% of volume) to API/fp16 pool; blended cost rises ~$35/day, F1 restored. Per-segment routing beats global precision choices.
**Latency p95 breaches at peak?** Shed batch first, then overflow interactive to API, then admit queue with honest wait estimates. Never let batch starve interactive.
**Why not tensor-parallel across 2 GPUs for speed?** Single-GPU FP8 already meets latency; TP adds interconnect overhead and halves fleet efficiency for this model size. Revisit at 70B+.
**Carbon/compliance ask?** Reserved in-region GPUs plus valley-filling raise utilisation, the main lever; report tok/kWh alongside $/token.

## Rubric

- Memory sizing incl. KV cache and concurrency — 20 pts
- Utilisation-driven fleet maths with peak:mean — 25 pts
- Honest TCO incl. engineer; break-even volume stated — 25 pts
- Quantisation decided by task eval per segment — 15 pts
- Failover/overflow and price-cut sensitivity — 15 pts

## 60–90 second closing

"At 900M tokens a day the API costs $990 daily. A 32B model in FP8 fits one H100 with room for KV cache and holds extraction F1 within two-tenths of a point; INT4 does not. Peak demand needs seven GPUs, mean utilisation is only 35%, and filling night valleys with batch work lifts it to about 55% — that scheduling choice matters more than kernels. Honest total cost including half an engineer is $577 a day, a 42% saving, with break-even near 525M tokens a day. We self-host, keep the API as overflow, and re-check quarterly because API prices fall fast."
