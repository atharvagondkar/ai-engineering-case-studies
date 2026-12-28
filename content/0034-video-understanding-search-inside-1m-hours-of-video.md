---
title: Video Understanding: Search Inside 1M Hours of Video
group: AI Engineering Cases
order: 34
---
# Video Understanding: Search Inside 1M Hours of Video

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A media archive holds **1M hours of video** (news, sports, lectures) and adds 2,000 hours/day. Users want natural-language search to the exact moment: "the goalkeeper's save in the rain", "CEO mentions pricing". Objective: moment-level retrieval (start timestamp ±5s) with recall@10 ≥0.80 on a judged query set, query p95 <1.5s, indexing cost ≤$0.35/hour of video, backfill of the archive within 90 days. Constraints: much content is rights-restricted by region; speech in 22 languages; visual-only moments (no speech) must be findable.

## Clarifying questions (answers I would proceed on)

- Query mix? *Assumed 60% speech-driven ("mentions X"), 40% visual ("person does Y").*
- Segment granularity? *Shots average 6s; moments requested are 5–30s clips.*
- Metadata available? *Titles/descriptions for 80%, captions for 35%, none reliable at moment level.*
- Rights model? *Per-asset region/licence windows; search must filter before ranking.*

## Structure

Two retrieval channels — transcript (ASR + text embeddings) and visual (frame embeddings) — fused at query time; segment video into shots, embed at shot level, store timestamps as first-class metadata; tier the backfill by expected query value instead of processing chronologically.

## Diagram

```text
Video -> shot detection + keyframes -> frame embeddings
      -> ASR (22 langs) -> transcript chunk embeddings
      -> dual index (visual + text), rights-sharded
Query -> search both (rights pre-filter) -> RRF fuse
      -> merge shots into moments -> VLM rerank top-50
      -> timestamped moment (+/-5s)
```

## Quantified model solution

### Indexing pipeline and unit cost

```
Per hour of video:
  Shot detection + keyframes (1 frame/2s sampled, deduped)   ~1,400 frames
  ASR (streaming-grade model, 22 languages)                  $0.11
  Frame embedding (vision encoder, batched GPU)              $0.09
  Transcript chunk embedding + captioning of key shots       $0.06
  Storage/index amortised                                    $0.04
  Total                                                      ~$0.30/hour
Backfill 1M hours x $0.30 = $300k; throughput needed = 1M/90 days
  = 11,100 hrs/day = 463 video-hours per wall-clock hour
Daily ingest 2,000 hrs/day x $0.30 = $600/day steady state
```

Index size: shots average 6s → 600 shots/hour → 600M shots for the archive. One 768-dim fp16 embedding per shot = 1.5KB → 900GB raw; int8 quantised 450GB, plus HNSW overhead ~1.3x. That is a sharded index (by collection/date), not a single node — and a reason to embed shots, not frames: frame-level (1/2s) would be 1.8B vectors and triple cost for marginal recall gain, since adjacent frames are near-duplicates. Transcript chunks (30s windows, 10s stride) add ~360M text vectors (360/hour at 10s stride) — comparable to the visual index, and they carry the 60% speech-driven queries.

### Retrieval design

Query → embed text → search both indexes in parallel with rights/region filters applied *inside* the ANN query (pre-filtering via metadata-partitioned shards; post-filtering destroys recall when rights exclude 70% of results) → fuse ranked lists (reciprocal rank fusion) → merge adjacent shots into moments, expand ±1 shot for context → optional cross-encoder/VLM rerank of top 50 moments with keyframes for visual queries. Rerank budget: 50 moments × VLM scoring ≈ 300ms, inside the 1.5s p95 if ANN is <200ms.

Quality maths: judged set of 1,500 queries with pooled relevance. Target recall@10 0.80 decomposed: transcript channel alone 0.62, visual alone 0.55, fused 0.78, +rerank 0.82 (hypothetical pilot numbers). The fusion gain is the argument for paying for both channels; either alone fails the objective.

Backfill prioritisation: score archive segments by historical demand (views, licensing revenue, recency) — process top 20% of hours first (covers ~65% of expected queries), so search is useful in week 2, not day 90. New ingest is indexed within 1 hour (streaming ASR + embedding) because fresh content is queried most.

**Recommendation:** dual-channel shot-level index, rights-aware sharding, value-tiered backfill, VLM rerank only for visual-intent queries. Pilot on 20k hours across genres to validate recall decomposition before committing the $300k backfill.

## Two alternates, when each wins

- **Transcript-only search.** Wins when content is speech-dense (lectures, podcasts, news interviews) and budget is tight: ~$0.13/hour, simpler index. Loses the 40% visual queries entirely — "the save in the rain" has no transcript.
- **VLM caption-everything, then text search.** Dense captions per shot, single text index. Wins when queries are conceptual and caption quality is high; loses on cost (captioning 600 shots/hour with a VLM ≈ $1.80/hour, 6x budget) and on fine visual detail captions omit.

## Scaling

At 10x archive (10M hours): 6B shot vectors — binary quantisation with rescoring, tiered hot/cold indexes (recent/popular in RAM, archive on NVMe), and query routing by collection. Ingest 20k hours/day needs GPU fleet planning for ASR/embedding with spot capacity for backfill, reserved for fresh ingest. Rights filtering at that scale must be shard-level, not per-vector checks.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| ASR | Transcribe / SageMaker Whisper-class | Speech-to-Text / Vertex | Azure Speech |
| Frame embedding | SageMaker batch / EKS GPU | Vertex AI / GKE GPU | Azure ML / AKS GPU |
| Vector index | OpenSearch k-NN sharded | Vertex AI Vector Search | Azure AI Search |
| Media storage | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |
| Orchestration | Step Functions + Batch | Workflows + Batch | Durable Functions + Batch |

Keep shot metadata and embeddings in open formats; the index is rebuildable, the backfill spend is not.

## Traps

- Frame-level indexing without dedupe: 3x cost, near-duplicate results crowd top-10.
- Rights filtering after ranking: recall collapses in restricted regions and leaks metadata (titles/thumbnails) of unlicensed content.
- ASR errors on names/terms destroy speech search; bias ASR with asset metadata vocabulary, index phonetic variants for named entities.
- Timestamps drifting from shot boundaries; moment start must snap to shot start or clips begin mid-action.
- Backfilling chronologically: oldest, least-queried content first; search feels broken for months.
- Evaluating recall on easy speech queries only; judged set must match the 60/40 mix.
- Thumbnail/keyframe choice leaking restricted content in result previews.

## Follow-ups, with answers

**Query is a person ("find interviews with X")?** Face/person embeddings are a separate, consent-and-rights-gated channel; default off, enabled per collection with legal sign-off. Name-in-transcript covers most cases.
**Live content searchable?** Streaming ASR + shot detection with ~60s delay for news/sports; visual channel lags ~3 min. Label freshness in UI.
**Recall@10 stuck at 0.72?** Error-analyse judged failures by channel: ASR vocabulary, shot granularity, fusion weights, rerank depth. Usually fusion/rerank tuning is cheaper than re-indexing.
**Cost overrun on backfill?** Tier by value stops the bleed: pause cold tiers, keep fresh ingest; unit cost per hour is metered per stage.
**Multilingual queries against English content?** Multilingual text embeddings for transcript channel; visual channel is language-agnostic. Evaluate per language pair.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: ASR price and shot length carry the whole budget

The $\$0.30$/hour unit cost has only $\$0.05$ of headroom against the $\$0.35$ ceiling, so single line items can flip it. ASR at $\$0.11$ is the largest component: if the 22-language reality forces a pricier model and ASR doubles to $\$0.22$, total cost becomes $\$0.41$/hour and the backfill rises from $\$300$k to $\$410$k — at that point transcript-only indexing for speech-dense collections (lectures, interviews) plus visual indexing only where query logs show visual demand beats uniform dual-channel processing. Frame embedding is the second lever: sampling $1$ frame/2s gives $\sim 1,400$ frames/hour after dedupe; if fast-cut sports content defeats dedupe and frames rise to $1,800$/hour, embedding cost climbs proportionally and shot-boundary keyframing becomes mandatory rather than an optimisation. Shot granularity drives index size quadratically in effect: halving average shot length from $6$s to $3$s doubles shots to $1.2$B, int8 storage from $\sim 450$GB to $\sim 900$GB before HNSW overhead, and ANN latency with it — recall might gain a point while p95 breaks $1.5$s. Recall decomposition is equally fragile: fused $0.78$ plus rerank $0.82$ assumes the two channels fail independently. If ASR errors correlate with visual difficulty (noisy live events are both hard to transcribe and hard to embed), fusion gain shrinks and recall@10 could sit at $0.74$; the flip then is spending on rerank depth (top-50 to top-100, adding $\sim 300$ms) or on ASR vocabulary biasing, not on more vectors. Rights mix matters too: if a region excludes $70\%$ of the archive, post-filtering would need to retrieve $\sim 3.3\times$ deeper for the same recall, which is exactly why pre-filtered shards are structural. Finally, backfill throughput of $463$ video-hours per wall-clock hour assumes spot GPU availability; a $30\%$ shortfall stretches 90 days to $\sim 129$ days unless cold tiers are deferred — acceptable only because value-tiering front-loads demand.

$$
C_{\text{hour}} = C_{\text{ASR}} + C_{\text{frame}} + C_{\text{text}} + C_{\text{store}} = 0.11+0.09+0.06+0.04 = \$0.30 \le \$0.35
$$

### Failure drill: rights leak through thumbnails

Pre-mortem: a licensing window expires for a sports collection, the rights shard updates, but cached keyframe thumbnails and moment previews keep surfacing in search results for a restricted region — a contractual breach visible to the rights holder. Detection: synthetic probe queries per region×collection running hourly, asserting zero results from expired licences (any hit pages immediately); result-preview cache hit rate for assets whose rights changed in the last 24h; and recall@10 by region, where a sudden jump in a restricted region signals filtering failure rather than improvement. Rollback: purge preview/CDN caches for the collection, flip the collection to dark (unsearchable) while the shard rebuilds, and only re-enable after probes pass in every region. The drill is rehearsed with a deliberately expiring test licence, because the failure mode is cache invalidation, not the ANN index itself.

### 30-60-90 operating plan

Days 0–30 (Search lead + Media Ops): pilot on $20$k hours across genres; gates are recall@10 $\ge 0.78$ on the $1,500$-query judged set with the real $60/40$ speech/visual mix, and measured unit cost $\le \$0.33$/hour. Days 31–60 (Platform engineer + Rights/Legal): backfill top $20\%$ by demand, fresh ingest searchable within 1 hour; gates are query p95 $<1.5$s under production-like load, zero rights-probe failures, and timestamp accuracy within $\pm 5$s on judged moments. Days 61–90 (Data/ML lead + Product): complete backfill tiers in value order, tune fusion weights per genre; gates are recall@10 $\ge 0.80$, backfill spend within $10\%$ of the $\$300$k model, and a documented decision on cold tiers if unit cost has drifted above $\$0.35$/hour. Pausing cold tiers is a success outcome if the numbers say so, not a schedule failure.

### Sources

- [CLIP: learning transferable visual models from natural language supervision](https://arxiv.org/abs/2103.00020)
- [Whisper: robust speech recognition via large-scale weak supervision](https://arxiv.org/abs/2212.04356)

## Rubric

- Dual-channel design with fusion gain quantified — 25 pts
- Shot-level indexing maths: vectors, storage, unit cost — 25 pts
- Rights filtering inside retrieval, not after — 15 pts
- Value-tiered backfill and freshness for new ingest — 15 pts
- Judged evaluation matching real query mix — 20 pts

## 60–90 second closing

"One million hours becomes 600M shots. We index two channels — transcripts for the 60% of queries that are speech-driven, frame embeddings for the visual 40% — because neither alone reaches 0.80 recall@10 and fusion plus reranking does. Shot-level, int8-quantised vectors keep the index near half a terabyte and indexing near $0.30 an hour, so the backfill is $300k over 90 days, sequenced by demand so search is useful in week two. Rights filters live inside the ANN query, fresh content is searchable within the hour, and a judged query set matching the real mix gates every change."
