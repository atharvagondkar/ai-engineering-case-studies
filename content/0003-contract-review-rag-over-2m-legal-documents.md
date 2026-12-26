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

## Rubric and 60–90s closing

Strong: clause-aware chunking, schema extraction to SQL, evidence spans, amendment handling, recall-biased flagging. Weak: generic chunk-and-embed RAG for aggregate questions. Closing: "Parse contracts into addressable clauses, extract a 40-field schema once with verbatim evidence, answer portfolio questions in SQL and open questions with clause-cited RAG, humans only on low confidence. That's about $1.55 per contract against $112 manual, with every number traceable to a page an attorney can check."
