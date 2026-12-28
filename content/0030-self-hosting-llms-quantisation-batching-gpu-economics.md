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

## Deep dive — sensitivity, failure drills and operating plan

### The three numbers that can flip self-hosting back to API

Self-hosting totals about $\$577$ daily against $\$990$ for the API, and the break-even volume is $577 / 1.10 \times 10^6 \approx 525$M tokens daily. Volume is therefore the first flip: a $45\%$ drop from $900$M to under $525$M tokens daily — losing one large document-processing client could do it — makes the API cheaper while the reserved GPUs keep billing. API price is the second: the API wins outright if its blended price falls below $577/900 \approx \$0.64$ per million tokens, a $42\%$ cut from $\$1.10$, well within historical hosted-price declines; the follow-up's $50\%$ cut to $\$495$ daily confirms the flip. Engineer time is the third and most argued-over: at $0.5$ FTE the people cost is $\$247$ daily, and solving for the staffing level where self-hosting breaks even,

$$\text{FTE}^{*} = \frac{990 - 260 - 70}{494} \approx 1.34\ \text{FTE}$$

so if the platform actually consumes more than about $1.3$ engineers including on-call, the saving was a salary in disguise. Throughput assumptions cut the same way: the fleet maths assumes $4{,}200$ tok/s per H100 at the latency target, giving $22{,}900/4{,}200 = 5.5$, hence $6$ GPUs plus redundancy. If benchmarked throughput at p95 latency is really $3{,}000$ tok/s — plausible, since latency-constrained throughput is often $40$–$60\%$ of peak-batch numbers — peak needs $8$ GPUs plus one spare, reserved cost rises by about $\$74$ daily, and total cost approaches $\$650$, still winning but with break-even volume up near $590$M tokens. Utilisation is the operational lever connecting all three: mean load on $7$ GPUs is $35\%$, valley-filling with batch work lifts effective utilisation to about $55\%$, and every point of utilisation is worth roughly $7 \times 4{,}200 \times 86{,}400 \times 0.01 \approx 25$M tokens daily of saleable capacity. Quantisation, by contrast, is a quality gate rather than a cost lever: FP8 at F1 $0.928$ versus fp16 $0.930$ passes, INT4 at $0.901$ fails the $0.5$-point guardrail by a wide margin, and no rental saving justifies re-opening that decision without per-document-type evals.

### Failure drill: a GPU node dies at interactive peak

At peak demand of $22{,}900$ tok/s, losing one of seven GPUs leaves six delivering about $25{,}200$ tok/s of capacity — still above peak, which is what the redundant node is for. Losing two, or one during a batch backlog that was not shed, pushes interactive p95 past $2.5$s. Detection is layered: per-GPU health and KV-cache occupancy from the serving stack, queue depth for the interactive slice with an alert when predicted wait exceeds $800$ms, and extraction F1 sampling per document type so a silent precision regression on one type — say the $6\%$ of volume that might need fp16 — is caught as a quality signal, not a customer complaint. The response order is fixed in advance: shed batch work first (it has a one-hour deadline), overflow interactive traffic to the API second, and only then admit queues with honest wait estimates. Rollback for a bad model or quantisation change is redeploying the previous versioned weights across the fleet, with the API carrying traffic during the swap; the drill is rehearsed by killing a node in staging and timing how long p95 stays breached, with a target of zero user-visible errors and under five minutes above the latency objective.

### 30-60-90 day operating plan

Days 1–30, the ML platform engineer benchmarks FP8 throughput at the p95 latency target on production-like sequence lengths while the extraction product lead builds the per-document-type F1 eval; the gate is measured throughput at least $3{,}800$ tok/s per GPU and FP8 F1 within $0.5$ points of $0.93$ on every major document type, not just on average. Days 31–60, the platform engineer stands up the seven-GPU fleet with continuous batching, prefix caching and the batch valley-filling queue, finance validates the $\$577$-daily TCO including engineer time, and traffic shifts in stages with the API as overflow until utilisation reaches at least $50\%$ effective. Days 61–90, the engineering manager reviews on-call load against the $1.34$-FTE flip point, the team renegotiates or confirms GPU reservations on a one-year term, and the closing gate is a quarterly re-evaluation pack comparing actual cost per successful extraction against current API pricing, with pre-agreed triggers — volume under $525$M tokens daily or API under $\$0.64$ per million — for flipping back.

### Sources

- Lin et al., “AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration” — https://arxiv.org/abs/2306.00978
- Frantar et al., “GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers” — https://arxiv.org/abs/2210.17323

## Rubric

- Memory sizing incl. KV cache and concurrency — 20 pts
- Utilisation-driven fleet maths with peak:mean — 25 pts
- Honest TCO incl. engineer; break-even volume stated — 25 pts
- Quantisation decided by task eval per segment — 15 pts
- Failover/overflow and price-cut sensitivity — 15 pts

## 60–90 second closing

"At 900M tokens a day the API costs $990 daily. A 32B model in FP8 fits one H100 with room for KV cache and holds extraction F1 within two-tenths of a point; INT4 does not. Peak demand needs seven GPUs, mean utilisation is only 35%, and filling night valleys with batch work lifts it to about 55% — that scheduling choice matters more than kernels. Honest total cost including half an engineer is $577 a day, a 42% saving, with break-even near 525M tokens a day. We self-host, keep the API as overflow, and re-check quarterly because API prices fall fast."
