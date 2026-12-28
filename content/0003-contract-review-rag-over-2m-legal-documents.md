---
title: Contract Review RAG Over 2M Legal Documents
group: AI Engineering Cases
order: 3
---
# Contract Review RAG Over 2M Legal Documents

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A law firm / in-house legal team holds 2M contracts (avg 18 pages) and needs: clause extraction (termination, liability cap, auto-renewal, governing law), cross-contract Q&A ("which vendor contracts renew in Q3 with uncapped liability?"), and redline risk flags. Constraints: attorney-client privilege, matter-level access walls, every answer citable to page and clause, accuracy bar far above general RAG — a missed termination clause has seven-figure consequences. Latency tolerance is higher: 30s for Q&A, batch overnight for portfolio scans.

## Clarifying questions (with assumed answers)

- Born-digital or scanned? Hypothetical: 70% DOCX/PDF text, 30% scanned needing OCR with layout.
- Is extraction a fixed schema or open Q&A? Both: fixed 40-field schema for portfolio analytics, open Q&A per matter.
- Who validates? Associates review flags; system must show evidence spans, not just answers.
- Retention/privilege: documents never leave the firm's cloud tenant; no vendor training.

## Architecture

**Ingestion:** OCR with layout analysis (tables, signatures, exhibits preserved), document structure parsing into clauses with numbering hierarchy (Section 8.2(b) stays addressable). Each clause becomes a chunk (200–800 tokens) with metadata: contract ID, parties, dates, matter, clause type (classifier), page, character offsets. Defined terms resolved: "the Company" → party name, stored alongside clause text so retrieval matches real names.

**Two retrieval modes:** (1) Schema extraction runs once per contract at ingest: per-field retrieval (hybrid BM25+vector, clause-type filter) + extraction model returning value + verbatim evidence span + confidence; low-confidence fields queue for human review. Results land in a structured store (Postgres) so portfolio questions become SQL, not RAG. (2) Open Q&A: query decomposition, hybrid retrieval with matter ACL filter, rerank, answer with clause-level citations; if the question is aggregate ("how many…"), route to SQL over extracted fields and cite sample contracts.

**Verification:** Extracted values must be substrings/normalisations of the evidence span (dates, amounts, durations parsed deterministically). A second model checks entailment; disagreements go to humans. Amendments linked to master agreements; effective clause = latest amendment wins, with chain shown.

## Diagram

```text
Contracts -> OCR/layout -> clause chunks + metadata
                              |
              +---------------+---------------+
              v                               v
   [Schema extraction]              [Hybrid clause index]
   value+evidence span              matter ACL filter
              |                               |
              v                               v
   Postgres fields -> SQL answers   Q&A + clause citations
              |
   verifier: value in span? --no--> human review
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Corpus | 2M contracts × 18 pp × ~450 tok/page | ~16.2B tokens; ~36M clause chunks |
| OCR cost | 600k scanned × 18 pp × $0.0015/page | ~$16k one-off |
| Embedding | 36M chunks × 400 tok = 14.4B tok at $0.02/1M | ~$288; storage 36M×1,024B int8 ≈ 37GB |
| Schema extraction | 2M × 40 fields, batched 8 fields/call ≈ 10M calls × $0.01 | ~$100k one-off; new contracts ~2k/day ≈ $100/day |
| Human baseline | Associate review 45 min/contract × $150/hr | $112/contract → $225M for portfolio (never done) |
| AI + review | $0.05 extraction + 10% flagged × 6 min review ($15) | ~$1.55/contract average |
| Q&A cost/latency | 8k context tokens, frontier model | ~$0.04/query, 6–12s acceptable |

Accuracy targets (hypothetical eval on 500 attorney-labelled contracts): field extraction F1 ≥0.95 for dates/parties, ≥0.90 for liability caps; evidence-span correctness ≥98%; portfolio SQL answers audited by sampling 30 contracts per query class. Recall matters more than precision for risk flags: flag at confidence ≥0.5, let associates dismiss — a false flag costs 2 minutes, a missed uncapped-liability clause costs the deal.

## Decision

Extract-to-structured-store at ingest + RAG for open questions, evidence spans everywhere, humans on low-confidence fields. This converts the hardest questions (aggregates over 2M contracts) from impossible RAG into auditable SQL, at ~$1.55/contract vs $112 manual.

## Alternates

- **Pure RAG over chunks, no schema extraction:** cheaper to build, fine for single-contract Q&A; fails every portfolio question and cannot guarantee completeness ("all contracts that…"). Wins for a small matter room (<5k contracts).
- **Fine-tune a legal extraction model:** lower per-call cost at steady state and data stays in-tenant; needs 10–50k labelled clauses and retraining per schema change. Wins after year one when volume is predictable; start with prompted frontier model to generate labels.

## Scaling 10× / 100×

10× (20M contracts): extraction becomes a streaming pipeline with spot GPU batch inference for a fine-tuned 8B extractor (cost/contract →$0.01), index sharded by matter/client. 100× is a platform for many firms: strict per-tenant isolation, privilege walls as cryptographic boundaries, and schema versioning becomes the hard problem, not retrieval.

## Deployment — AWS / GCP / Azure

AWS: Textract OCR, Bedrock in-VPC, OpenSearch + Aurora Postgres, S3 with Object Lock for originals. GCP: Document AI, Vertex AI, AlloyDB, VPC Service Controls. Azure: Document Intelligence, Azure OpenAI, AI Search, Purview for matter walls — often the default in legal due to Microsoft 365 estates. All: customer-managed KMS keys, no-egress VPC, audit log per document access.

## Traps

Chunking that severs a clause from its defined terms or exceptions ("except as set out in Schedule 4"); treating amendments as independent contracts; OCR silently mangling numbers ($1,000,000 vs $100,000); aggregate questions answered by RAG sampling; confidence scores uncalibrated so review queues flood or starve; privilege leak via cross-matter retrieval.

## Follow-ups

**Q: Contract incorporates terms by reference to a website.** Flag as unresolvable reference, fetch-and-archive if permitted, never assume content.
**Q: Two clauses conflict within one contract.** Surface both with hierarchy analysis (specific over general, later amendment wins) and route to attorney; do not pick silently.
**Q: Extraction confidence is high but wrong on amounts.** Deterministic numeric parsing from evidence span + cross-check against spelled-out amounts ("one million dollars ($1,000,000)").
**Q: Client demands deletion of a matter.** Crypto-shredding per-matter keys plus index purge verified by canary queries.

## Additional exhibit

Worked extraction check: for a sample MSA, the system returns liability cap '12 months fees', evidence span from Section 11.2, confidence 0.93, plus amendment A3 raising the cap for data-breach claims. The associate sees original and amended values side by side; accepting takes one click, correcting feeds the labelled set. That interaction design is why review averages six minutes on flagged contracts instead of forty-five.

## Deep dive — sensitivity, failure drills and operating plan

### When extraction stops being obviously right

The base case is $\$0.05$ of extraction plus review on $10\%$ of contracts: $0.10\times 6$ minutes at $\$150$ per hour equals $\$1.50$, for $\$1.55$ per contract against $\$112$ manual. Stress the review rate first. If low-confidence flags rise from $10\%$ to $40\%$, average cost becomes $\$0.05+0.40\times \$15=\$6.05$, still eighteen times cheaper than associates reading everything. Even at a $100\%$ flag rate with six-minute evidence review, cost is $\$15.05$; the design only loses its point if review expands back toward the original $45$ minutes, meaning evidence spans are not actually helping. Extraction price is similarly forgiving: a tenfold model-price rise moves $\$0.05$ to $\$0.50$ and total cost to about $\$2.00$. The dangerous variable is silent error, not unit cost. Suppose liability-cap F1 slips from $0.90$ to $0.82$ and $2\%$ of $2$M contracts carry a missed uncapped-liability flag. That is $40{,}000$ false negatives in the structured store, and portfolio SQL will confidently undercount exposure. If only one in a thousand such misses contributes to a seven-figure dispute, expected loss dwarfs the roughly $\$221$M avoided manual-review cost comparison, which was never a real budget anyway.

$$
C_{\text{contract}}=\$0.05+r_{\text{flag}}\times \frac{6}{60}\times \$150
$$

The recommendation flips at the margins, not the core. For a matter room under $5{,}000$ contracts, one-off schema extraction at $\$0.05$ is trivial, but building OCR layout parsing, amendment linking and review queues is not; pure clause RAG wins until portfolio questions appear. At the other end, if new-contract volume rises from $2{,}000$ to $20{,}000$ a day, prompted extraction costs about $\$1{,}000$ daily and a fine-tuned extractor at $\$0.01$ per contract saves roughly $\$800$ a day, justifying labelled-data investment. If schema fields churn monthly, that fine-tune flips back to prompted extraction because retraining and revalidation dominate inference savings.

### Pre-mortem: amendment A3 never links

A master services agreement caps liability at twelve months of fees, but amendment A3 removes the cap for data-breach claims and is scanned as a separate exhibit with a faint header. OCR reads the amount correctly, extraction stores the old cap, and a Q3 renewal query omits the riskiest vendor. Detection needs structural alarms: contracts with amendment-like titles but no parent link, extracted values whose evidence span lacks a section number, numeric fields where digits and spelled-out amounts disagree, and matter-level sampling where attorneys audit $30$ contracts per query class. Alert if unlinked amendments exceed $1\%$ of ingest, evidence-span correctness falls under $98\%$, or verifier disagreement exceeds $5\%$ for liability fields. Rollback means freezing portfolio answers for the affected matter, marking extracted fields provisional, reprocessing the amendment chain with layout-aware OCR, and notifying users who ran saved queries touching those contracts. Q&A can continue with clause citations, but SQL aggregates stay disabled until a fresh $500$-contract labelled sample restores field F1 to at least $0.90$ for liability caps.

### Ninety-day rollout inside the walls

Days 1–30, the legal engineering lead and a senior associate label the $500$-contract gold set across the $40$ fields, while the security architect proves matter walls and customer-managed keys; gate: zero cross-matter retrieval in adversarial tests and evidence spans present on $100\%$ of extracted values. Days 31–60, the data engineer backfills born-digital contracts first, since they are $70\%$ of the corpus, and the review-queue owner tunes flagging at confidence $0.5$; gate: dates and parties F1 at least $0.95$, flagged share under $15\%$, median flagged review under six minutes. Days 61–90, scanned contracts and amendments enter, owned by the OCR pipeline engineer, with portfolio SQL opened to partners only after sampled audits match attorney counts on at least $29$ of $30$ contracts per query class.

### Sources

- [LayoutLM: Pre-training of Text and Layout for Document Image Understanding](https://arxiv.org/abs/1912.13318)
- [CUAD: An Expert-Annotated NLP Dataset for Legal Contract Review](https://arxiv.org/abs/2103.06268)

## Rubric and 60–90s closing

Strong: clause-aware chunking, schema extraction to SQL, evidence spans, amendment handling, recall-biased flagging. Weak: generic chunk-and-embed RAG for aggregate questions. Closing: "Parse contracts into addressable clauses, extract a 40-field schema once with verbatim evidence, answer portfolio questions in SQL and open questions with clause-cited RAG, humans only on low confidence. That's about $1.55 per contract against $112 manual, with every number traceable to a page an attorney can check."
