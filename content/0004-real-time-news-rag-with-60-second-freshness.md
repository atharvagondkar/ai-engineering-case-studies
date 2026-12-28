---
title: Real-Time News RAG With 60-Second Freshness
group: AI Engineering Cases
order: 4
---
# Real-Time News RAG With 60-Second Freshness

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A news product answers questions over wire feeds, publisher RSS and transcripts: "What just happened with the rate decision?" Articles must be searchable within 60 seconds of publication, answers must distinguish developing stories from confirmed facts, and corrections/retractions must propagate. Hypothetical scale: 120k articles/day (peak 400/min during breaking events), 2M queries/day, p95 latency 2.5s. Copyright: summarise and cite, never reproduce >90 characters verbatim per source.

## Clarifying questions (with assumed answers)

- Sources licensed for full text or headlines only? Full text for wires, headline+snippet for some publishers — retrieval must respect per-source rights.
- Is recency always king? No: "explain the background" wants older authoritative pieces; intent decides time weighting.
- Languages/regions? English first, editions per region with source allowlists.
- What if sources conflict mid-event? Show the conflict with timestamps; do not average facts.

## Architecture

**Streaming ingestion:** Feed pollers/webhooks → Kafka → stream processor doing language ID, near-duplicate detection (SimHash over shingles; wire copy republished by 50 outlets collapses to one canonical with all attributions), entity/event extraction, chunking (headline+lede as one chunk, body in 300-token chunks), embedding, and upsert into a hot index. Budget: publish→searchable p95 ≤45s leaves 15s slack.

**Tiered index:** Hot tier (last 72h, in-memory HNSW + BM25, small: 360k articles ≈ 2.2M chunks) merged at query time with cold tier (archive, disk-based). Freshness is a ranking feature, not a filter: score = relevance × recency decay, decay half-life set by query intent (breaking: 3h; explainer: 90 days; evergreen: none).

**Answer layer:** Retrieve top-40, rerank with time-aware features, cluster by story, generate with per-claim citations including source + timestamp ("Reuters, 14:02"). Developing-story guardrail: if top sources are <30 min old and disagree on key numbers, answer states what is confirmed vs reported. Corrections: retraction events tombstone chunks and purge cached answers citing them within 60s.

**Caching:** Answer cache keyed by normalised query + story cluster version; breaking stories invalidate on new canonical article, TTL 60s during spikes, 15 min otherwise.

## Diagram

```text
Wires/RSS -> Kafka -> dedup(SimHash) -> chunk/embed
                                          |
                              +-----------+-----------+
                              v                       v
                        [Hot 72h index]        [Cold archive]
                              +-----------+-----------+
                                          v
Query -> retrieve -> recency-decay rerank -> story cluster
      -> cited answer (source+time)
Retraction event -> tombstone chunks + purge answer cache
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Ingest rate | 120k/day avg; breaking peak | 1.4/s avg, 6.7/s peak articles |
| Embedding load | 120k × 6 chunks × 300 tok = 216M tok/day | ~$4.30/day at $0.02/1M tok — trivial |
| Freshness budget | poll 10s + parse/dedup 5s + embed 3s + index upsert 5s + slack | p95 ≈ 23s typical, <45s worst |
| Query load | 2M/day, peak hour 15% | 83 QPS peak |
| Cost/query | retrieval+rerank $0.001 + LLM 4k in/300 out ~$0.013 | ~$0.014; cache hit rate 45% → effective $0.008 |
| Monthly cost | 60M queries × $0.008 + streaming infra | ~$480k LLM + ~$60k infra |
| Dedup value | 38% of wire items are republications | index and context tokens cut ~1/3; answers cite 3 distinct sources not 12 copies |

Key eval: freshness probe (synthetic article injected, time to answerable), citation timestamp accuracy, conflict-handling test set from historical breaking events, and a "stale answer rate": % answers citing superseded figures after a correction (target <0.5% after 5 min).

Latency p95: retrieval both tiers 200ms, rerank 250ms, generation streamed, first token <1s.

## Decision

Streaming ingestion into a hot/cold tiered index, intent-based recency decay, story clustering with timestamped citations and retraction tombstoning. The quantified core: freshness is cheap (embedding $4/day); the expensive part is generation, controlled by story-versioned caching at 45% hit rate.

## Alternates

- **Batch index every 15 min:** far simpler, fails the 60s requirement outright; wins for a daily-briefing product.
- **Long-context over today's front pages / feed stuffing:** works for top headlines only, no archive, no per-source rights control; wins for a prototype or single-publisher assistant.
- **Search-API grounding (Bing/Google grounding):** zero ingestion, but freshness, rights and retraction control are the vendor's; wins to launch in weeks, loses on differentiation and unit cost at 60M queries/mo.

## Scaling 10× / 100×

10× queries (20M/day): cache hit rate rises (head queries dominate), pre-generate answers for top-500 trending questions every 60s, small-model routing for simple factual queries. 10× sources: dedup and entity resolution become the bottleneck; move to GPU batch embedding and per-language hot indexes. 100×: regional editions with local source mixes, personalisation layer, and rights management per territory — a licensing system with a search engine attached.

## Deployment — AWS / GCP / Azure

AWS: MSK + Flink (Managed Service for Apache Flink), OpenSearch hot/cold, Bedrock generation, ElastiCache answer cache. GCP: Pub/Sub + Dataflow, Vertex AI Search with streaming ingestion, Memorystore. Azure: Event Hubs + Stream Analytics, AI Search, Azure OpenAI. All: multi-AZ hot index because breaking news is exactly when traffic spikes 5–10×.

## Traps

Recency filter instead of decay (background questions get only today's thin coverage); duplicate wire copy crowding out diverse sources; cached answers surviving retractions; timestamps in local time confusing "just now"; quoting beyond licence limits; treating a single unconfirmed report as fact because it is newest.

## Follow-ups

**Q: A false report spreads, then is corrected.** Tombstone + cache purge, answers during the window show "reported, unconfirmed"; post-correction answers cite the correction explicitly.
**Q: Query about an event from 2019.** Intent classifier sets decay to none; cold tier dominates; hot tier contributes only if genuinely relevant.
**Q: Peak election night, 10× traffic.** Pre-generated trending answers, cache TTL 30s, shed load by serving cached + retrieval-only snippets before failing.
**Q: Two wires report different death tolls.** Present both with attribution and timestamps, note figures are developing; never pick the larger for drama.

## Deep dive — sensitivity, failure drills and operating plan

### Freshness is cheap; attention is not

Recompute the bill under worse caching. At $60$M queries a month and $\$0.014$ uncached cost, generation-heavy serving would cost $\$840{,}000$ before infrastructure. The assumed $45\%$ cache hit rate lowers effective cost to about $\$0.008$ and monthly LLM spend to $\$480{,}000$. If breaking-news diversity cuts hit rate to $25\%$, effective cost becomes $0.75\times \$0.014=\$0.0105$, or $\$630{,}000$ monthly — an extra $\$150{,}000$ for the same product. If hit rate reaches $65\%$ through pre-generating trending answers, spend falls to roughly $\$294{,}000$. The flip is therefore not whether to stream ingestion; embedding $216$M tokens a day costs only about $\$4.30$. The flip is whether to keep a frontier generator for every uncached query. If cache hit rate stays under $30\%$ for two weeks and simple factual queries exceed half of traffic, route those to a small model at perhaps one fifth the generation cost, accepting slightly plainer prose. If hit rate exceeds $55\%$, keep the better model because caching already bought the margin.

$$
C_{\text{month}}=60\text{M}\times (1-h)\times \$0.014+\$60{,}000
$$

Recency decay has its own break point. With a three-hour half-life for breaking intent, a six-hour-old authoritative explainer is weighted by $(1/2)^{2}=0.25$ before relevance, so a thin twenty-minute update can outrank it. That is correct for “what just happened” and wrong for “why did rates move.” If intent classification accuracy falls under about $85\%$ on labelled queries, decay should be softened — for example half-life from three hours to eight — because misclassified explainers will otherwise cite fragments. Ingest sensitivity is gentler: peak $400$ articles a minute is $6.7$ per second; even a fivefold election surge is $33$ per second, still small beside $83$ peak QPS of queries. The scarce resource is trustworthy ranking during disagreement, not throughput.

### Drill: the retracted casualty figure

A wire alert reports a casualty number, fifty outlets republish it, dedup correctly collapses them, and the answer cache fills with the figure. Twenty minutes later the wire retracts it, but one regional publisher keeps the old copy and story-cluster versioning fails to invalidate answers citing that copy. Detection: stale-answer probes ask the top trending questions every minute after a correction and measure the share still citing superseded figures, with paging if that share exceeds $0.5\%$ five minutes after retraction. Also alert when a tombstoned chunk is retrieved even once, when cache entries cite a story version older than the latest canonical article by more than $60$ seconds during breaking coverage, or when publish-to-searchable p95 exceeds $45$ seconds. Rollback: purge the whole story cluster cache, tombstone every near-duplicate above the SimHash threshold rather than only the canonical item, force answers for that cluster into confirmed-versus-reported mode, and serve retrieval snippets with timestamps until two independent sources agree. The duty editor, not the model, clears the cluster for normal generation.

### Operating plan

Days 1–30, the streaming engineer proves publish-to-searchable p95 under $45$ seconds on wire feeds, while the newsroom product owner labels conflict cases from historical events; gate: freshness probe passes hourly and verbatim quotation never exceeds $90$ characters per source in sampled answers. Days 31–60, the ranking engineer tunes intent-based decay and story clustering, and the rights manager encodes per-source full-text versus snippet permissions; gate: stale-answer rate under $0.5\%$ after corrections and citation timestamp accuracy at least $98\%$. Days 61–90, the platform lead adds pre-generation for the top $500$ trending questions and election-night load shedding; gate: cache hit rate at least $40\%$ without stale answers rising, p95 latency under $2.5$s at five times normal traffic in a game day, and retraction purge completing within $60$ seconds end to end.

### Sources

- [Apache Kafka Streams documentation](https://kafka.apache.org/documentation/streams/)
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

## Rubric and 60–90s closing

Strong: streaming budget maths, dedup, intent-based decay, retractions, rights, cache invalidation by story version. Weak: nightly index with a "recent" filter. Closing: "Stream articles into a 72-hour hot index in under 45 seconds, collapse wire duplicates, rank by relevance times intent-aware recency, and cite every claim with source and timestamp. Freshness costs almost nothing; story-versioned caching controls the generation bill, and retractions tombstone within a minute — speed with a correction path."
