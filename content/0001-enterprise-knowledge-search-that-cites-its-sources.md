---
title: Enterprise Knowledge Search That Cites Its Sources
group: AI Engineering Cases
order: 1
---
# Enterprise Knowledge Search That Cites Its Sources

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Design search over Confluence, Drive, SharePoint, Slack and tickets for 20,000 employees. Every factual claim must cite a passage the asker is authorised to see; if evidence is weak, say "not found" rather than guess. Constraints: ACLs differ per source and change hourly, p95 answer latency under 4s, corpus 4M documents / 60M chunks, freshness under 15 minutes, no training on employee data.

Success metric: answer acceptance (thumbs-up or no reformulation within 5 min) ≥70% on answerable queries, with citation precision ≥95% and zero ACL leaks as guardrails.

## Clarifying questions (with assumed answers)

- Read-only or actions too? Read-only v1; actions multiply injection risk.
- Which sources hold the answers employees actually seek? Hypothetical audit: 55% wiki/docs, 25% tickets, 20% chat — so chat indexing can wait.
- Are permission groups mirrored in an IdP? Yes, Okta groups; source ACLs map to group IDs.
- What does "not found" cost vs a wrong answer? Wrong HR/policy answer costs far more; abstention is acceptable at ~15%.

## Architecture

**Ingestion:** Source connectors emit change events (webhooks + hourly reconciliation crawl) into Kafka. A normaliser strips boilerplate, extracts title/owner/updated-at/ACL group list, and chunks by heading hierarchy: 512-token chunks, 64-token overlap, parent section retained for context expansion. Near-duplicates collapsed by MinHash (Jaccard >0.85) keeping the newest canonical copy. Chunks are embedded (1,024-dim model) and indexed twice: BM25 inverted index and HNSW vector index, both carrying ACL group IDs as filterable payload.

**Query path:** Query rewrite (expand acronyms from a company glossary, split multi-part questions) → hybrid retrieval: BM25 top-100 + vector top-100, ACL pre-filter applied *inside* both indexes (post-filtering leaks via counts and starves results) → reciprocal rank fusion → cross-encoder rerank top-30 to top-8 → parent-section expansion capped at 6,000 context tokens → generation with forced citation format `[doc_id:chunk_id]` per sentence → verifier: each cited span must entail its sentence (small NLI model); unsupported sentences are deleted or the answer abstains. If top rerank score <0.35 (calibrated), return "not found" plus the 3 closest documents.

**ACL safety:** Permission check repeated at citation-render time against live IdP groups, because index ACLs can be up to 15 min stale; a revoked doc renders as "source unavailable", never its title.

## Diagram

```text
Sources -> connectors -> Kafka -> normalise/chunk/embed
                                      |
                    +-----------------+-----------------+
                    v                                   v
            [BM25 index]                        [HNSW vectors]
            ACL pre-filter                      ACL pre-filter
                    +-----------------+-----------------+
                                      v
Query -> rewrite -> hybrid top-100+100 -> RRF -> rerank top-8
      -> generate cited answer -> NLI verifier -> answer
                                      | unsupported
                                      v
                              delete / abstain
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Index size | 60M chunks × 1,024 dims × 1 byte (int8 quantised) | 61 GB vectors; ~180 GB with HNSW graph + BM25 |
| Embedding backfill | 60M × 512 tok = 30.7B tok at $0.02/1M tok | ~$614 one-off; incremental ~40k docs/day ≈ $6/day |
| Query load | 20k staff × 6 queries/day = 120k/day; peak hour 18% | 6 QPS average peak, ~20 QPS burst |
| Cost/query | rerank 30 pairs $0.0004 + LLM 6k in/400 out at $2.50/$10 per 1M | $0.0004+$0.015+$0.004 ≈ $0.02 |
| Monthly run cost | 2.6M queries × $0.02 + search cluster + ingestion | ~$52k LLM + ~$18k infra = ~$70k/mo |
| Value | 2.6M × 70% accepted × 4 min saved × $60/hr loaded | ~$7.3M/mo gross time value; even at 10% realisation, 10× cost |

Latency budget (p95): rewrite 150ms + hybrid retrieval 250ms + rerank 300ms + generation first token 900ms, full answer streamed by 3.5s. Reranking 30 not 100 is what keeps this inside 4s; measured recall@8 drops only 91%→90% (hypothetical eval).

Eval set: 800 real queries labelled by doc owners; gate releases on recall@8 ≥88%, citation precision ≥95%, abstention correctness ≥90%, and a red-team ACL suite (500 queries from accounts lacking access; required leaks = 0).

## Decision

Ship hybrid retrieval + rerank + entailment-verified citations with abstention. The quantified trade: verification adds 250ms and ~8% abstentions, but citation precision rises 87%→96% in the hypothetical pilot — the difference between a demo employees distrust and a tool policy owners endorse.

## Alternates

- **Vector-only RAG, no rerank/verifier:** ~40% cheaper per query ($0.012), 1s faster. Wins for a <500-person company with a clean wiki; loses here because exact-match terms (error codes, policy IDs) need BM25 and unverified citations fail the trust requirement.
- **Fine-tuned / long-context "stuff the wiki":** impossible at 60M chunks and ACLs cannot be enforced inside weights. Wins only for a static, public corpus under ~2M tokens.

## Scaling 10× / 100×

10× (200k employees, 600M chunks): shard indexes by source/tenant, int8→binary quantisation with rescoring (61GB→~8GB per 60M), cache embeddings of unchanged chunks by content hash, route simple definitional queries to a small model (60% of traffic, cost/query →$0.008). 100× is a multi-tenant SaaS problem: per-tenant index isolation, regional data residency, and ACL filtering becomes the bottleneck — precompute group-bitsets and intersect at shard level rather than per-document checks.

## Deployment — AWS / GCP / Azure

AWS: OpenSearch (BM25 + k-NN) or S3 Vectors, Bedrock embeddings/LLM, MSK, ECS Fargate connectors, IAM Identity Center groups. GCP: Vertex AI Search / AlloyDB pgvector, Pub/Sub, Cloud Run, Workspace ACL sync. Azure: AI Search (hybrid + semantic ranker built in), Azure OpenAI, Event Hubs, Entra ID — Azure wins when SharePoint/Teams dominate because ACLs sync natively.

## Traps

Post-filtering ACLs (leaks existence, empty results); chunking tables/code into prose soup; citing the retrieved chunk that merely shares keywords; stale copies outranking the canonical policy; evaluating only on questions the corpus can answer, hiding abstention failures; logging queries containing secrets into the eval set without redaction.

## Follow-ups

**Q: A doc is deleted but still cited from cache.** Cache key includes doc version; deletion events purge answer cache entries citing it within 60s, and render-time ACL/existence check is the backstop.
**Q: Two sources contradict (old vs new policy).** Prefer newest owner-verified source, surface the conflict explicitly with both citations and dates; never silently merge.
**Q: Reranker is your latency bottleneck at peak.** Distil it, batch pairs, or rerank top-15 for definitional queries; keep top-30 for multi-hop.
**Q: How do you prove no ACL leak to security?** Adversarial eval accounts, canary documents planted per group queried from outside it, and audit logs joining every citation to the asker's groups at render time.

## Deep dive — sensitivity, failure drills and operating plan

### Where the economics and trust trade actually flip

The headline value is so lopsided that ordinary usage error cannot kill this design, but it can kill the verifier. At $0.02$ per query plus roughly $\$18{,}000$ of monthly infrastructure, the all-in unit cost is $\$70{,}000/2.6\text{M}=\$0.027$. An accepted answer saving four minutes at $\$60$ per loaded hour is worth $4/60\times 60=\$4$, so break-even acceptance is only $0.027/4=0.67\%$, far below the $70\%$ target. Even if real saving is thirty seconds, not four minutes, value per accepted answer falls to $\$0.50$ and break-even acceptance rises merely to $5.4\%$. Usage would have to collapse below about $17{,}500$ accepted answers a month before the platform stopped paying for itself. That robustness is precisely why spending on citation checking is rational: vector-only retrieval saves about $\$0.008$ per query, or $\$20{,}800$ monthly, while the pilot precision gain from $87\%$ to $96\%$ removes roughly nine unsupported citations per hundred answers. If a bad policy citation creates even $\$0.09$ of expected rework, escalation or HR correction — nine cents, since $0.09\times C_{\text{harm}}$ must merely beat the $\$0.008$ saving — the verifier already pays. Conversely, if a future corpus is mostly low-stakes engineering notes and measured harm per bad citation genuinely falls under about nine cents, while precision without verification reaches $94\%$, the cheaper path wins and the NLI stage should become sampling rather than a blocking gate.

$$
\text{Verifier value}=Q\times \Delta p_{\text{bad}}\times C_{\text{harm}}-Q\times \$0.008
$$

Latency is the sharper constraint. Reranking $30$ pairs costs $300$ms in the budget; reranking all $100$ fused candidates at the same per-pair rate adds about $700$ms and pushes generation start from roughly $1.6$s to $2.3$s, threatening the $4$s p95 once streaming variance is included. If recall@8 from top-30 falls below the $88\%$ release gate while top-100 restores it above $90\%$, flip the decision: pay for a distilled reranker or GPU batching rather than accept missed policies. Likewise, raising the abstention threshold from $0.35$ to $0.45$ might lift precision, but if abstentions move from $15\%$ to $25\%$ of $120{,}000$ daily queries, another $12{,}000$ employees a day get no answer; that trade flips when acceptance drops under $70\%$, even if citations look cleaner.

### Pre-mortem: the revoked acquisition folder

Imagine a SharePoint connector silently stops receiving deletion and ACL-change webhooks during a reorganisation. Index ACLs age beyond the promised $15$ minutes, a restricted acquisition folder remains retrievable by a broad engineering group, and the render-time check passes because Okta group membership itself was expanded by mistake. Detection cannot rely on user complaints. Plant canary documents per sensitive group and query them hourly from outside accounts; any hit is a severity-one alert because the required leak count is $0$. Track connector lag p95 with warning at $10$ minutes and paging at $15$, ACL payload age per source, render-time denial rate, and citation clicks returning “source unavailable.” A denial-rate jump above $2\%$ of citations, versus a normal baseline under $0.3\%$, signals stale permissions before employees report it. Rollback is surgical: disable the affected source connector, purge its chunks and cached answers citing its document IDs, force live ACL checks for every citation, and switch generation to abstain when source freshness cannot be proven. Re-enable only after reconciliation crawl diff is zero and the $500$-query red-team suite passes again.

### First ninety days

Days 1–30, the search platform lead ships wiki and tickets only, covering the audited $80\%$ of demand, with the identity engineer owning Okta group mapping and the security reviewer owning canary documents. Gate: recall@8 at least $88\%$ on the $800$-query set, citation precision at least $95\%$, p95 under $4$s, zero canary leaks for fourteen consecutive days. Days 31–60, the content operations owner adds Drive and SharePoint, deduplicates stale policy copies, and tunes the $0.35$ abstention threshold by department; gate on acceptance at least $65\%$ in a $2{,}000$-employee pilot and abstention correctness at least $90\%$. Days 61–90, the product manager expands to all $20{,}000$ staff only if acceptance reaches $70\%$, connector lag p95 stays under $15$ minutes, and cost per accepted answer remains under $\$0.05$; otherwise chat indexing waits and effort goes to the failing source.

### Sources

- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320)
- [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/abs/2004.04906)

## Rubric and 60–90s closing

Strong: ACL pre-filtering, hybrid+rerank, citation verification/abstention, quantified cost/latency, eval gates incl. leak tests. Weak: vector-only diagram, no permissions story, citations as decoration. Closing: "Hybrid retrieval with ACLs inside the index, rerank to eight passages, generate only with entailment-checked citations and abstain below threshold. At 120k queries a day that's ~$70k a month against millions in search time, p95 under four seconds, and zero-leak as a release gate — trust is the product, and citations are how we earn it."
