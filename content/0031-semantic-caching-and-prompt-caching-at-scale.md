---
title: Semantic Caching and Prompt Caching at Scale
group: AI Engineering Cases
order: 31
---
# Semantic Caching and Prompt Caching at Scale

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A support-answering product handles **8M queries/day**. Analysis shows heavy repetition: the top 1,000 distinct intents cover 41% of volume, and every request carries a 1,800-token static system/policy prompt. Spend is $14,200/day; p50 latency 1.6s. Objective: cut cost ≥45% and p50 latency below 700ms via caching, with **zero tolerance for serving a stale policy answer** (refunds, pricing) and no cross-tenant leakage. Constraints: answers personalised by account tier and language (14 languages); policy content updates ~3x/week.

## Clarifying questions (answers I would proceed on)

- How identical are "repeated" queries? *Exact-string repeats 18%; paraphrases of same intent another ~25%.*
- Which answers are volatile? *Pricing/refund/order-status: must be fresh or explicitly timestamped. How-to content: stable for weeks.*
- Personalisation dimensions? *Tier (3) × language (14) = 42 variants per intent; account-specific data must never enter a shared cache.*
- Freshness mechanism today? *Policy docs versioned in CMS with publish events.*

## Structure

Separate the two caches: **prompt caching** (provider-side KV reuse of the static prefix — exact, safe, no staleness risk) and **semantic caching** (our side, reuse of whole answers for similar queries — powerful, dangerous). Apply prompt caching everywhere first; apply semantic caching only to intents classified stable, keyed by tenant-safe dimensions, invalidated by content version.

## Diagram

```text
Query -> strip account entities -> semantic cache lookup
      partition: intent x tier x language x policy version
      cosine >= 0.96 + intent agree? --yes--> cached answer
      | no
      v
Static prefix (prompt cache) + query -> model -> answer
      -> cache only allow-listed stable intents, TTL 24h
Policy publish -> version key changes -> stale entries orphaned
```

## Quantified model solution

### Layer 1: prompt (prefix) caching

```
Static prefix        1,800 of 2,300 avg input tokens
Cache hit rate       85% (prefix identical; misses after deploys/TTL expiry)
Cached price         10% of normal input price (assumed provider terms)
Input cost factor    (500 + 1,800x(0.15 + 0.85x0.10))/2,300 = 923/2,300 = 0.40
TTFT benefit         prefill of 1,800 tok skipped on hits: ~-280ms p50
```

Input spend falls 60% with zero quality risk — this layer is not a trade-off, just engineering hygiene: static content first, variables after the breakpoint, one canonical prefix per (tier, language) so variants do not fragment the cache.

### Layer 2: semantic answer cache

Design: embed the normalised query (strip account IDs, order numbers — or refuse caching if present), ANN lookup within the (intent-class, tier, language, policy-version) partition, serve cached answer if cosine similarity ≥ threshold τ. Threshold is the whole game:

| τ | Hit rate on stable intents | Wrong-answer rate (audited, hypothetical) | Verdict |
|---|---|---|---|
| 0.90 | 52% | 2.8% | Too loose — near-miss intents collide ("cancel order" vs "cancel subscription") |
| 0.94 | 41% | 0.7% | Still above 0.5% guardrail |
| **0.96** | **34%** | **0.3%** | **Chosen; plus intent classifier must agree** |
| 0.98 | 19% | 0.1% | Safe but leaves money behind |

Belt and braces: cache only allow-listed stable intents (~55% of volume), require intent-classifier agreement with the cached entry, embed the policy version in the key so a CMS publish instantly orphans stale entries, TTL 24h regardless, and never cache answers containing account-specific entities (detected pre-cache; those requests bypass entirely).

### Combined economics

```
Baseline            $14,200/day, p50 1,600ms
Semantic hits       55% stable x 34% hit = 18.7% of queries served from cache
                    at ~$0.0002 lookup vs $0.0018 full cost; p50 ~90ms
Remaining 81.3%     prompt caching cuts their input cost 60%
Blended spend       ~$14,200 x (0.187x0.11 + 0.813x0.58) = ~$6,980/day  (-51%)
Blended p50         cache hits 90ms pull median to ~640ms
```

Cache storage is trivial: 1,000 intents × 42 variants × ~2KB = 84MB hot set; even 5M entries with embeddings (384-dim fp16 = 768B + payload) ≈ 10GB in a vector-capable Redis-class store.

**Recommendation:** prompt caching in week 1 (no risk), semantic cache behind allow-list + τ=0.96 + version-keyed invalidation in weeks 2–3, audited weekly on 1,000 sampled cache hits with automatic τ tightening if wrong-answer rate exceeds 0.5%.

## Two alternates, when each wins

- **Exact-match cache only** (normalised string hash). Wins when queries come from UI buttons/templates (high exact-repeat) or risk tolerance is zero. Here exact repeats are 18%, so it caps savings near 15% — safe but leaves the paraphrase majority uncached.
- **Precompute top-intent answers offline** (generate/approve 1,000×42 variants on each policy publish, serve statically). Wins when intent set is small and content changes are batched; answers get human review before serving. Loses when long-tail phrasing needs generated nuance or variants explode (tiers × languages × regions).

## Scaling

At 10x (80M queries/day) semantic-cache lookup itself needs care: partition by language/intent, keep hot set in memory, ANN p99 <20ms or the cache adds latency instead of removing it. Hit rate improves with volume (more repeats per intent) while prompt-cache economics stay flat — caching is one of the few levers that gets *better* at scale. At 100x, invalidation fan-out and cross-region consistency of the version key become the design centre.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Prompt caching | Bedrock prompt caching | Vertex AI context caching | Azure OpenAI prompt caching |
| Semantic cache store | ElastiCache Valkey (vector) / OpenSearch | Memorystore Redis / Vertex Vector Search | Azure Cache for Redis / AI Search |
| Embeddings | Bedrock Titan Embeddings | Vertex text embeddings | Azure OpenAI embeddings |
| Invalidation events | EventBridge from CMS | Pub/Sub | Event Grid |

Keep the semantic cache in-region with the serving tier; a cross-region lookup eats the latency win.

## Traps

- Caching volatile intents (price/refund/status) — the first stale refund answer costs more than a year of savings.
- Similarity threshold tuned on hit rate instead of audited wrong-answer rate.
- Personal data in cache keys or payloads: one tenant's answer served to another is a breach, not a bug.
- Policy update without invalidation path; version-in-key makes publish atomic.
- Embedding model change silently invalidates similarity geometry; version the cache by embedding model too.
- Cache stampede after TTL expiry on a hot intent; jitter TTLs, single-flight regeneration.
- Measuring savings on cache-hit requests only, ignoring lookup cost on misses.

## Follow-ups, with answers

**Wrong cached answer served — response?** Kill-switch per intent (bypass cache), purge partition, audit how it passed τ and intent agreement, tighten τ for that intent family before re-enabling.
**Hit rate far below simulation?** Usually query normalisation (IDs, dates, names inflate distance) or prefix fragmentation. Inspect near-miss similarity distribution before lowering τ.
**Multilingual quality of embeddings?** Evaluate τ per language; low-resource languages often need lower τ or language-specific models — never assume one threshold fits 14 languages.
**Personalised-but-stable answers?** Cache the template with slots, fill account data at serve time from source systems; never cache the filled version.
**When is semantic caching wrong entirely?** High-stakes, low-repeat, fast-changing domains (medical, legal advice); prompt caching still applies there.

## Deep dive — sensitivity, failure drills and operating plan

### Where the $6,980/day answer breaks

The blended factor $0.187 \times 0.11 + 0.813 \times 0.58 \approx 0.49$ hides two very different fragilities. Prompt caching is robust: if the prefix hit rate falls from $85\%$ to $50\%$ because tier/language variants fragment the 1,800-token prefix, the input factor becomes $(500+1800(0.50+0.50 \times 0.10))/2300 = 0.65$, not $0.40$, yet the day still lands near $8,300$ once output tokens are included — the $45\%$ saving target survives. It flips only if the cached-token price rises above roughly $55\%$ of normal input price, at which point renegotiating provider terms or shortening the static prompt matters more than any semantic-cache tuning. The semantic layer is the brittle one. Writing overall hit share as $h$, spend factor is $0.58-0.47h$, so meeting a $45\%$ cut needs $h \ge 6.4\%$ of all queries. At $\tau=0.98$ the stable-intent hit rate drops to $19\%$, giving $h=0.55 \times 0.19=10.5\%$ and about $7,540$/day: still passing, which means safety can be bought cheaply. Conversely, if allow-listing shrinks stable intents from $55\%$ to $30\%$ of volume after a policy scare, $h$ falls to $10.2\%$ at $\tau=0.96$ — again passing. The recommendation genuinely flips on quality, not cost: at $\tau=0.94$ the audited wrong-answer rate is $0.7\%$, above the $0.5\%$ guardrail, so those extra $7$ points of hit rate (worth roughly $460$/day) must be refused. Latency is similarly threshold-like: cache hits at $90$ms are only $18.7\%$ of traffic, so the median is set by the non-hit distribution; if prompt-cache TTFT savings shrink from $280$ms to under $120$ms, p50 misses $700$ms even though mean latency looks fine.

$$
C_{\text{day}} \approx 14200 \times \left(0.58 - 0.47 \times s \times r(\tau)\right), \quad s=0.55,\ r(0.96)=0.34
$$

### Pre-mortem: the refund answer that outlived the policy

It is a Tuesday; refunds policy changed Monday, CMS published, but one language partition kept serving the old answer because that locale's policy version string was not bumped by the localisation workflow. Detection cannot rely on complaints. Watch: cache-hit answers whose embedded policy version differs from current CMS version (alert if $>0$ for volatile-adjacent intents, $>0.1\%$ overall for 10 minutes); wrong-answer audit on $1,000$ sampled hits/day with a hard page at $>0.5\%$; hit-rate jumps $>8$ points hour-over-hour in one language, which signals a keying bug rather than demand; and ANN p99 above $20$ms, where lookup starts eating the latency win. Rollback is per-partition, not global: flip the kill-switch for the affected (intent, language) cell, purge that partition, force regeneration under the new version key, then re-enable at $\tau=0.98$ for 48 hours before returning to $0.96$. Because entries are version-keyed, purge is an orphaning operation, so rollback should complete in minutes and be rehearsed with a synthetic policy publish monthly.

### 30-60-90 operating plan

Days 0–30 (Platform lead, with Support Ops): ship prompt caching only; canonicalise one prefix per tier×language; gate is prefix hit rate $\ge 80\%$ and p50 trending below $900$ms with zero answer-quality change on the golden set. Days 31–60 (ML engineer + Policy owner): semantic cache in shadow on allow-listed intents, logging would-hit decisions without serving; gate is audited wrong-answer rate $\le 0.3\%$ at $\tau=0.96$ in each of the top five languages separately, not pooled. Days 61–90 (On-call SRE + Support QA): serve at $10\%$, then $50\%$, then full; gates are spend $\le \$7,500$/day, p50 $<700$ms, audit error $\le 0.5\%$, and a passed invalidation drill where a test policy publish orphans stale entries within 5 minutes in all 14 languages. Any gate failure holds the ramp; it does not get averaged away across languages.

### Sources

- [Anthropic prompt caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [GPTCache: semantic cache for LLM applications](https://arxiv.org/abs/2305.19403)

## Rubric

- Prompt vs semantic cache separated, risk profiles distinct — 20 pts
- Threshold chosen from wrong-answer audit, not hit rate — 25 pts
- Version-keyed invalidation, tenant-safe partitioning — 20 pts
- Combined economics with lookup costs included — 20 pts
- Alternates (exact-match, precompute) with win conditions — 15 pts

## 60–90 second closing

"Two caches, two risk profiles. Prompt caching reuses the 1,800-token static prefix at 85% hit rate and cuts input cost 60% with zero quality risk — ship that first. Semantic caching serves whole answers for paraphrased repeats, but only for allow-listed stable intents, at a similarity threshold of 0.96 chosen from audited wrong-answer rate, keyed by tier, language and policy version so a publish invalidates instantly and tenants never share entries. Combined: $14,200 to about $7,000 a day, p50 from 1.6 seconds to roughly 640 milliseconds, with a weekly audit that tightens the threshold if errors creep past half a percent."
