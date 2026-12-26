---
title: Latency Engineering for a Streaming AI Product
group: AI Engineering Cases
order: 29
---
# Latency Engineering for a Streaming AI Product

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A consumer AI writing assistant streams answers token-by-token. Users churn when the first token is slow: currently **TTFT (time to first token) p50 1.9s, p95 4.6s**; inter-token latency p95 90ms makes text stutter; full answer (avg 380 output tokens) takes ~9s p50. Targets: TTFT p95 <800ms, inter-token p95 <50ms, no quality drop >0.3 points, infra cost +≤25%. Traffic 6M sessions/day, peak:mean 4:1, users in 3 regions, prompt averages 2,400 input tokens including retrieval.

## Clarifying questions (answers I would proceed on)

- Where does TTFT time actually go today? *Assumed tracing: retrieval 420ms p95, prompt assembly/queueing 610ms, provider prefill 2,900ms, network/TLS 380ms, client render 290ms.*
- Is quality tied to the big model for all requests? *No — 55% are short rewrites where a small model tested equal.*
- Can we precompute anything per user? *Yes: profile/style context is stable per session.*
- Streaming transport? *SSE over HTTP/2 today; WebSocket possible but app release cycle is 3 weeks.*

## Structure

Budget TTFT by stage with p95 allocations that sum under 800ms; attack the largest stage first (prefill), then queueing, then retrieval; treat tail latency (p95/p99) as the product, since churn correlates with the worst sessions; verify with real-user monitoring by region, not synthetic pings.

## Diagram

```text
Client -> edge (conn. reuse) -> retrieval + auth (parallel)
      -> admission control (interactive pool reserved)
      -> prefill (cached static prefix; small model if easy)
      -> first token flush -> SSE stream (25ms render coalesce)
Decode: continuous batching + speculative decoding
TTFT spans reported by region x tier x cache hit/miss
```

## Quantified model solution

### Latency budget exhibit (p95, ms)

| Stage | Today | Budget | How |
|---|---|---|---|
| Client → edge (TLS, routing) | 380 | 90 | HTTP/2 connection reuse, regional anycast endpoints, TLS session resumption |
| Retrieval | 420 | 150 | Parallel vector+keyword, ANN index in-region, cache embeddings of frequent queries |
| Queueing/admission | 610 | 60 | Per-tenant concurrency pools, shed batch traffic at peak, no head-of-line blocking |
| Prefill (2,400 tok) | 2,900 | 380 | Prompt caching of 1,700 static tokens; small model for easy slice; speculative prefill |
| First-token return + render | 290 | 70 | Flush first token immediately, render incrementally, no markdown re-parse per token |
| **Total TTFT p95** | **4,600** | **750** | |

### Why prefill dominates, and the maths of fixing it

Prefill is compute-bound on input tokens. Caching the 1,700-token static prefix means only ~700 tokens are prefilled fresh: at an assumed 9,000 tok/s effective prefill for the large model under load, that is 700/9,000 ≈ 78ms of pure compute, versus 267ms uncached — the observed 2,900ms is mostly queueing inside the provider at peak plus uncached long prompts, which is why committed/provisioned capacity for the peak slice matters as much as caching. Routing the easy 55% to a small model (prefill ~25,000 tok/s, decode 90 tok/s vs 45) cuts their TTFT to ~250ms p95 and halves inter-token latency.

Decode: 380 tokens at 45 tok/s = 8.4s total, matching the observed 9s. Users tolerate total time if text flows; stutter comes from inter-token p95 90ms. Continuous batching with a max batch tuned for latency (not throughput) plus speculative decoding (draft model proposes 4 tokens, target verifies; ~1.8x decode speedup at 65% acceptance) brings effective decode to ~75 tok/s and inter-token p95 under 50ms. Cost check: speculative decoding adds a draft model on the same GPU (~15% capacity), provisioned capacity adds ~20% at peak — total within the +25% envelope because small-model routing saves ~35% of token spend.

### Architecture

Edge terminates in-region; retrieval and prompt assembly run concurrently with auth/profile fetch (they are independent — serialising them was costing ~300ms). Admission control: interactive traffic gets reserved concurrency; batch/enrichment traffic is preemptible. Streaming uses SSE with per-token flush and a 25ms client render coalesce window — coalescing below human perception (~30ms) without adding visible lag. Every stage emits timing spans; TTFT is reported by region × model tier × cache hit/miss, because a single global p95 hides a broken region.

**Recommendation:** ship in order — connection reuse + parallel retrieval (week 1, TTFT p95 → ~3.4s), prompt caching + small-model routing (weeks 2–3, → ~1.1s), provisioned peak capacity + speculative decoding (week 4, → ~750ms). Gate each step on quality eval and cost/session.

## Two alternates, when each wins

- **Self-host with a latency-tuned serving stack** (continuous batching, speculative decoding, prefix-cache reuse across requests). Wins at sustained high volume where you control batching policy — provider APIs optimise their throughput, not your tail. Loses on time-to-ship and if peak:mean stays 4:1, since idle GPUs eat the cost budget.
- **Precompute/speculative generation** (predict likely follow-ups, generate during user typing). Wins for constrained flows (autocomplete, suggested replies) where the next request is predictable. Loses for open-ended chat: wasted generation on wrong predictions can exceed savings, and stale precomputed answers create correctness bugs.

## Scaling

At 10x (60M sessions/day) retrieval fan-out and cache-hit rate dominate: shard the ANN index, replicate hot shards, and expect prefix-cache hit rate to *improve* with volume (more sharing). At 100x, regional capacity planning and provider quota negotiation are the work; TTFT becomes a capacity-reservation problem, and you need graceful degradation tiers (smaller model, shorter context) defined before the incident, not during it.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Edge/streaming | CloudFront + ALB, Lambda response streaming | Cloud CDN + Cloud Run streaming | Front Door + Container Apps |
| Model | Bedrock (prompt caching, provisioned throughput) | Vertex AI (context caching, provisioned throughput) | Azure OpenAI (prompt caching, PTUs) |
| Retrieval | OpenSearch in-region | Vertex AI Vector Search | Azure AI Search |
| Tracing/RUM | X-Ray + CloudWatch RUM | Cloud Trace + Web Vitals | App Insights |

Measure TTFT at the client (real-user monitoring); server-side timings systematically understate what users feel.

## Traps

- Optimising p50 while p95 churns users; report p95/p99 by region and tier.
- Buffering anywhere in the chain (proxy, framework, client markdown parser) silently kills streaming; test with a token-timestamp probe end to end.
- Max-batch-size tuning for throughput destroys inter-token latency; batch for latency, pay for capacity.
- Retrying a slow request doubles load during the exact peak that caused slowness; hedge only with admission control and a strict budget.
- Long system prompts re-sent uncached every turn; conversation history growth makes turn 10 slower than turn 1 unless summarised/cached.
- Synthetic monitoring from one region declaring victory while another region's retrieval is cross-continent.

## Follow-ups, with answers

**TTFT fixed but users still complain?** Check inter-token stutter and time-to-*useful*-token: a fast "Sure! Here's…" followed by a pause feels broken. Measure time to first substantive token and stall count per answer.
**Provider p95 degrades at peak despite caching?** That is shared-capacity queueing; provisioned throughput for the peak slice or multi-provider failover with health-based routing.
**Quality guardrail for small-model routing?** Stratified eval per task; easy slice defined by measured equality, not intuition; automatic escalation if verifier fails.
**Mobile on poor networks?** Adaptive: shorter answers, smaller first chunk, resumable streams with sequence numbers so a dropped connection does not restart generation (and re-billing).
**Cost of the latency programme?** +20% capacity, +15% draft-model capacity, −35% token spend from routing → net roughly −5% cost/session at target latency.

## Rubric

- Stage-by-stage p95 budget summing under target — 25 pts
- Prefill/caching/decode maths, not generic "optimise" — 25 pts
- Tail latency and per-region measurement — 15 pts
- Cost envelope respected with explicit trade-offs — 15 pts
- Streaming-specific traps (buffering, retries, stalls) — 20 pts

## 60–90 second closing

"TTFT p95 is 4.6 seconds and tracing says prefill and queueing are 3.5 of them. We budget every stage to sum under 800 milliseconds: connection reuse and in-region retrieval, parallelising what was serial, caching the 1,700-token static prefix so only 700 tokens prefill fresh, routing the easy 55% to a small model, and provisioned capacity so peak queueing stops eating the budget. Speculative decoding fixes inter-token stutter. Net cost per session is flat to slightly down because routing savings pay for the capacity. We verify at the client, per region, at p95 — not with server pings."
