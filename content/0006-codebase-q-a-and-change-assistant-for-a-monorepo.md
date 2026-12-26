---
title: Codebase Q&A and Change Assistant for a Monorepo
group: AI Engineering Cases
order: 6
---
# Codebase Q&A and Change Assistant for a Monorepo

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A 40M-line monorepo (12 languages, 8,000 engineers) needs: "where is retry logic for payments?", "what breaks if I change this proto field?", and assisted changes (rename an API across callers, add a field end-to-end) delivered as reviewable PRs. Constraints: answers cite file:line at a specific commit, index freshness <5 min after merge, repo-level permissions, generated changes must pass existing CI and never auto-merge.

## Clarifying questions (with assumed answers)

- Q&A only or edits? Both, but edits are PRs with tests, not direct commits.
- Build graph available? Yes (Bazel-style targets) — dependency edges are gold for impact analysis.
- Generated/vendored code share? ~25% of lines; exclude from retrieval or label clearly.
- Latency: Q&A p95 <6s; change tasks async, minutes acceptable.

## Architecture

**Indexing:** Tree-sitter/AST parsing per language into symbols (functions, classes, types) with signatures, docstrings, call-graph and import edges, plus git blame/ownership (CODEOWNERS) and recent-change signals. Chunks are symbol-sized (not fixed tokens), embedded with a code embedding model, plus BM25 over identifiers (exact symbol names matter), plus a graph store for caller/callee traversal. Incremental: merge webhook → reparse changed files only, update symbols/edges, tombstone deleted symbols; commit SHA stamped on every chunk.

**Q&A path:** Query classification (locate / explain / impact / how-to). Locate: hybrid retrieval + rerank, answer with file:line citations. Explain: retrieve symbol + callees 1 hop + tests. Impact: graph traversal from the symbol (callers, proto consumers, build targets) summarised by owner team — retrieval alone cannot answer "what breaks".

**Change path:** Agent loop in a sandboxed checkout: plan → edit via AST-aware tools (rename symbol, add field) plus text edits → run targeted tests (affected targets from build graph) → lint/typecheck → open PR with summary, test evidence, and reviewers from CODEOWNERS. Hard caps: ≤50 files, ≤2,000 lines changed, no edits to auth/crypto paths without human co-author flag.

## Diagram

```text
Merge webhook -> AST parse changed files -> symbols/edges
                              |
              +---------------+---------------+
              v               v               v
        [BM25 identifiers] [Code vectors] [Call graph]
              +---------------+---------------+
                              v
Query -> locate/explain/impact -> file:line citations
Change -> sandbox edit -> targeted tests -> PR (no auto-merge)
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Symbols | 40M lines, avg symbol 25 lines, excl. generated | ~1.2M symbols |
| Index size | 1.2M × 1,024B int8 + graph edges ~18M | ~1.2GB vectors, ~2GB graph — fits one large node, shard for HA |
| Embedding backfill | 1.2M symbols × 220 tok = 264M tok | ~$5.30 at $0.02/1M tok |
| Freshness | 300 merges/day, avg 14 files each | reparse 4,200 files/day; webhook→indexed p95 ~90s |
| Q&A cost | 8k context tokens, mid model | ~$0.03/query; 60k queries/mo = $1.8k |
| Change task cost | ~25 agent steps × 12k tok, frontier model | ~$1.20/task; 3k tasks/mo = $3.6k |
| Value | Q&A saves 12 min × 60k × $75/hr; PRs save 2 hrs × 40% accepted × 3k | ~$900k + $180k/mo gross |

Eval: 600 questions with known file:line answers (locate recall@5 target ≥85%), 200 impact questions scored against actual PR blast radius, change tasks scored by CI pass + reviewer acceptance (target ≥40% merged with minor edits). Staleness test: question about code merged 10 min ago must cite new lines.

Latency: retrieval 300ms, graph hop 150ms, generation streamed; first useful token <2s.

## Decision

Symbol-level hybrid index + code graph + sandboxed PR agent. Quantified: the graph is what separates this from generic RAG — hypothetical impact-question accuracy 78% with graph traversal vs 41% retrieval-only — at trivial index cost (~4GB) because symbols, not lines, are the unit.

## Alternates

- **Fixed-token chunk RAG over raw files:** quick to build, breaks functions mid-body, no impact analysis, stale line numbers. Wins for a single small repo (<200k lines).
- **Long-context: stuff relevant directory:** works when the engineer already knows where to look — precisely what they don't. Wins inside an IDE for the open file's neighbourhood.
- **Fine-tune on the codebase:** memorises stale code, no citations, permissions impossible. Never wins for Q&A; may help autocomplete style.

## Scaling 10× / 100×

10× (400M lines, many repos): per-repo shards with federated query, symbol graph becomes a distributed service, embedding refresh prioritised by hot files (changed recently / queried often). 100× is a code-intelligence platform: cross-repo API usage graphs, security taint tracking, and change agents running fleet-wide migrations (e.g., library upgrade across 10k services) with per-service PRs and rollout waves.

## Deployment — AWS / GCP / Azure

AWS: OpenSearch + Neptune graph, Bedrock, CodeBuild sandboxes, EKS agent runners. GCP: Vertex AI, Spanner Graph / AlloyDB, Cloud Build. Azure: AI Search, Cosmos DB Gremlin, Azure DevOps pipelines. Wherever: code never leaves the VPC, sandbox egress denied, secrets scanning on generated PRs, audit log per query (code access is sensitive).

## Traps

Citing line numbers from a stale commit; retrieving generated code as if hand-written; identifier search failing because embeddings blur `retryPayment` vs `retryPayout`; agent edits that pass tests by weakening assertions; impact answers missing config/proto consumers outside the call graph; permission leak across restricted directories (security, M&A).

## Follow-ups

**Q: Monorepo has 12 languages, some without parsers.** Fallback to ctags/regex symbol extraction; coverage metric per language published; Q&A quality gated per language.
**Q: Agent PR passes CI but is subtly wrong.** Reviewer remains accountable; PR template forces test evidence and risk notes; acceptance rate tracked per task type, risky types disabled if acceptance <20%.
**Q: "Why was this code written?"** Retrieve linked PRs/commits/issues alongside code; answer distinguishes code fact from commit-message claim.
**Q: Rename touches 400 callers.** Exceeds cap → split into mechanical codemod PRs by owner team, agent coordinates; never one mega-PR.

## Additional exhibit

Freshness exhibit: a symbol renamed in a merge at 10:00 is answerable under its new name by about 10:02, while questions pinned to last week's commit still cite the old location. Commit-stamped chunks make both answers correct simultaneously, which matters during migrations when engineers compare old and new APIs side by side in the same conversation.

## Rubric and 60–90s closing

Strong: symbol chunking, graph for impact, commit-stamped citations, sandboxed PRs with caps, acceptance-rate eval. Weak: embed-the-repo RAG. Closing: "Index symbols, not text chunks; keep the call and build graph beside the vectors; answer locate questions with file-and-line citations at a named commit, impact questions by graph traversal, and changes as capped, CI-verified PRs. The index is only a few gigabytes — the value is engineers trusting the citation enough to act on it."
