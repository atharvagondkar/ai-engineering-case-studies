---
title: Data Pipeline for a RAG Corpus That Stays Clean
group: AI Engineering Cases
order: 26
---
# Data Pipeline for a RAG Corpus That Stays Clean

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A 9,000-employee insurer runs internal RAG over **4.2M documents** from 38 sources (SharePoint, Confluence, policy PDFs, claims SOPs, email archives). Answers cite superseded policy versions, deleted documents still surface, and recall fell after a bulk migration. Objectives: p95 freshness lag <15 minutes for tier-1 policy sources, <4 hours elsewhere; deleted or ACL-revoked content unretrievable within 60 minutes; recall@10 on a 2,000-query golden set back to ≥0.87 from 0.79; every chunk traceable to a document version and hash. Constraints: 2 engineers, 10 weeks, vector store stays, sources stay authoritative.

## Clarifying questions (answers I would proceed on)

- Which sources cause *wrong* answers? *The 6 policy/SOP sources — tier-1; the other 32 are tier-2.*
- ACL granularity? *Per-space plus ~140k individually restricted documents, so ACL travels with each chunk.*
- Deletion SLA from Legal? *60 minutes, with audit proof of purge from index, cache, and backups-on-restore.*
- Change events or polling? *11 sources support webhooks/CDC; 27 are poll-only, some capped at 5 req/s.*

## Structure

Classify sources by freshness tier and ACL granularity first; make raw storage immutable so any index state is reproducible; gate quality *before* embedding; treat deletes/revocations as first-class events with their own SLA; ship index changes behind an alias swap gated on golden-set recall.

## Diagram

```text
38 sources -> webhook/CDC or poll -> immutable landing
      (SHA-256 manifest) -> parse -> dedupe/version
      -> quality+ACL gates --fail--> quarantine (owner)
      -> chunk/embed -> blue/green index -> alias swap
Deletes/revocations -> tombstone stream -> verifier (0 hits)
Nightly manifest diff -> drift alert
```

## Quantified model solution

### Architecture exhibit

| Stage | Design | Key parameter |
|---|---|---|
| Connectors | Webhook/CDC where available; polling with rate limiter, `updated_at` watermark + 10-min overlap | 5-min poll tier-1, 60-min tier-2 |
| Landing zone | Immutable object storage, content-addressed by SHA-256; manifest records source, version, ACL snapshot | Unchanged hash = no-op |
| Parse | Layout-aware; tables as Markdown with repeated header; OCR only if text yield <50 chars/page | Parse-confidence per page |
| Dedupe/version | Exact hash, then MinHash near-dup (Jaccard ≥0.9); newest version wins, older tombstoned | 12% of corpus is duplicate |
| Quality gates | Quarantine if parse confidence <0.85, language mismatch, ACL missing (fail closed), zero chunks | Owner per source |
| Chunk/embed | Structure-aware, 512 tokens, 64 overlap, heading path prepended; embedding version pinned per chunk | ~18 chunks/doc |
| Index | Blue/green behind alias; ACL group IDs in metadata filter; tombstone stream applied continuously | Swap only after eval gate |
| Reconciliation | Nightly manifest diff: source IDs vs indexed IDs; drift >0.1% pages owner | Catches silent connector death |

### Sizing and cost

```
Chunks            4.2M docs x 18 chunks        = 75.6M; after dedupe ~66.5M
Vector storage    66.5M x 1024 dims x 2B fp16 = 136 GB; x1.4 HNSW = ~190 GB
                  int8 quantised               = ~68 GB vectors (~95 GB with graph)
Daily churn 1.8%  75,600 docs = 1.36M chunks re-embedded
Embedding cost    1.36M x 350 tok = 476M tok/day at $0.02/1M = ~$10/day
Parse cost        75,600 x 6 pages = 454k pages/day at $0.0015 = ~$680/day
```

Parsing, not embedding, is the bill. The hash no-op check (skip parse when SHA-256 unchanged) cuts parse spend to ~$240/day, since only ~35% of "changed" documents change bytes. Int8 vectors are acceptable if golden-set recall@10 drops <0.3 points, and avoid a second index node.

### Freshness and deletion

Tier-1 budget of 15 minutes splits as event delivery 2, parse+embed 6, index commit 3, buffer 4. Poll-only tier-1 sources poll every 5 minutes; duplicate delivery is harmless because hashing makes processing idempotent. Deletes ride a separate high-priority tombstone stream, applied within 5 minutes; a verifier samples 500 tombstoned IDs hourly and asserts zero retrieval hits. ACL revocation is a metadata-update event on the same stream, never a re-crawl.

**Recommendation:** tier-1 sources first (6 sources, ~40% of query volume, nearly all wrong-answer complaints) in weeks 1–4, remaining 32 by week 10. Cutover gate per source: recall@10 ≥0.87, stale-citation rate <1% on a 400-answer audit, tombstone verifier green 7 straight days.

## Two alternates, when each wins

- **Managed enterprise search/RAG connector layer.** Wins under ~500k documents with standard SaaS sources and space-level ACLs. Loses here on 140k per-document ACLs, 60-minute purge proof, and per-chunk lineage — all need control of the indexing path.
- **Nightly batch rebuild** (re-parse/re-embed everything, alias swap at 06:00). Wins when freshness tolerance exceeds 24 hours and the corpus is static; simple and self-healing. Loses here: superseded policies answer for up to a day, and full re-parse is 25.2M pages ≈ $38k/night at the rate above.

## Scaling

At 10x (42M docs, ~665M chunks): shard by source family/tenant, hot index for tier-1 and cold index for archives queried only on low-confidence hot results, parsing on spot capacity, int8 storage ~680 GB so binary quantisation with rescoring enters. At 100x, connector rate limits and ACL evaluation bind first — precompute per-user group closures, negotiate bulk-export APIs. The manifest/reconciliation core does not change; that is why it is built first.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Landing/manifest | S3 Object Lock + DynamoDB | Cloud Storage + Firestore | Immutable Blob + Cosmos DB |
| Change capture | EventBridge + SQS FIFO | Pub/Sub + Dataflow | Event Grid + Service Bus |
| Parse workers | ECS Fargate/Batch Spot | Cloud Run jobs | Container Apps jobs |
| Index | OpenSearch k-NN int8 | Vertex AI Vector Search | Azure AI Search |

Choose by document/identity gravity; keep chunk schema and manifest cloud-neutral so the index stays replaceable.

## Traps

- Chunking before deduping: near-duplicates crowd top-10; recall looks fine, answer diversity collapses.
- Embedding-model upgrade in place: old/new vectors are incomparable; dual-index, alias-swap, budget 2x storage.
- ACL checked only in the prompt: unauthorised text in context is already leaked; filter inside the index query.
- Trusting `updated_at`: clock skew and migrations rewrite it; content hash is truth, timestamp is a hint.
- Silent connector death: expired OAuth looks like "no changes"; nightly manifest diff exists to catch it.
- OCR-ing everything: ~6x parse cost on pages that already have a text layer.

## Follow-ups, with answers

**Recall drops 4 points after re-index — debug?** Slice golden results by source and chunk age; check dedupe collapsing distinct versions (threshold too low), heading-path changes, querying before HNSW build finished. Manifest lets me replay the prior corpus into a shadow index and bisect by stage.
**Prove a deleted document is gone?** Tombstone → index delete → verifier asserts zero hits → audit entry with hash and timestamps. Restores re-apply the tombstone log before the alias goes live.
**Poisoned document tells the assistant to ignore policy?** Allow-list/sign tier-1 sources, quarantine instruction-like content, treat document text as data in the prompt, require ≥2 independent sources for high-stakes answers.
**Embedding vendor raises prices 5x?** Re-embedding 66.5M chunks is 23B tokens ≈ $2,300 at $0.10/1M — trivial. Real cost is dual-index storage and re-validation; hence version pinning.
**Where do humans sit?** Quarantine queue plus weekly stale-citation audit, ~3 hrs/week, owned by source owners.

## Rubric

- Freshness/deletion SLAs per tier with a verifier — 25 pts
- Maths identifying parse, not embedding, as cost driver — 20 pts
- Per-chunk ACL/lineage, fail-closed — 20 pts
- Dedupe/versioning, blue-green discipline — 15 pts
- Alternates with win conditions; pipeline-specific traps — 20 pts

## 60–90 second closing

"We rebuild ingestion on three commitments: immutable raw storage with content hashes so nothing is parsed twice, quality and ACL gates before embedding so bad content never reaches the index, and tombstones as a first-class stream so deletes land in minutes with proof. Tier-1 policy sources go first because they cause the wrong answers. Parsing is the bill — $680 a day before hash-skipping, $240 after. Cutover is source-by-source behind a 0.87 recall gate and under-1% stale citations. A small standard corpus should buy the connector layer; at 4.2M documents with per-document ACLs, owning the pipeline is the cheaper risk."
