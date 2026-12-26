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

## Rubric and 60–90s closing

Strong: streaming budget maths, dedup, intent-based decay, retractions, rights, cache invalidation by story version. Weak: nightly index with a "recent" filter. Closing: "Stream articles into a 72-hour hot index in under 45 seconds, collapse wire duplicates, rank by relevance times intent-aware recency, and cite every claim with source and timestamp. Freshness costs almost nothing; story-versioned caching controls the generation bill, and retractions tombstone within a minute — speed with a correction path."
