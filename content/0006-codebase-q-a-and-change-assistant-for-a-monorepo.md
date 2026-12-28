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

## Deep dive — sensitivity, failure drills and operating plan

### The graph earns its keep only on impact questions

Split the value claim. Q&A at $60{,}000$ queries a month saving twelve minutes each is $12{,}000$ engineer-hours; at $\$75$ per hour that is $\$900{,}000$ gross, against about $\$1{,}800$ of query cost. Even if true saving is two minutes, value is $\$150{,}000$, still dwarfing inference. So Q&A economics cannot justify the graph; impact accuracy must. The hypothetical gap is $78\%$ with graph traversal versus $41\%$ retrieval-only on “what breaks” questions. If impact questions are only $5\%$ of traffic, that is $3{,}000$ questions monthly, and the graph prevents roughly $1{,}110$ materially incomplete answers. If each incomplete impact answer causes even thirty minutes of missed-caller rework, avoided cost is about $\$41{,}625$ monthly, comfortably paying for graph maintenance. The flip arrives if measured impact accuracy with retrieval plus build-target search reaches about $70\%$, or impact share falls under $1\%$; then a simpler symbol index wins and graph edges can be refreshed nightly rather than within five minutes.

$$
\text{Graph value}=Q\times s_{\text{impact}}\times (0.78-0.41)\times C_{\text{miss}}
$$

Change-agent sensitivity is acceptance, not token price. At $3{,}000$ tasks, $\$1.20$ each costs $\$3{,}600$. If $40\%$ are accepted and each saves two hours, gross saving is $2{,}400$ hours or $\$180{,}000$. If acceptance falls to $10\%$, saving drops to $\$45{,}000$, still positive financially, but reviewer burden changes the story: $3{,}000$ PRs at twenty-five minutes of review is $1{,}250$ hours, exceeding the $600$ hours saved. The operating flip is therefore acceptance under roughly $21\%$, where review time alone cancels author time saved, before counting CI. Below that, restrict the agent to mechanical renames and field additions with proven acceptance, and return open-ended changes to engineers.

### Drill: fresh index, wrong commit

A payments retry symbol is renamed at 10:00, the webhook reparses changed files, but a shard serving one language lags and answers cite the old file and line at a commit that no longer contains that symbol. Engineers follow the citation, find nothing, and trust collapses faster than from a slow answer. Detection: every citation carries commit SHA, and a verifier checks that cited lines exist at that SHA; alert if citation-resolution failure exceeds $0.1\%$ of answers or webhook-to-indexed p95 exceeds five minutes against the normal ninety seconds. Synthetic probes ask about symbols merged ten minutes earlier and require the new name. Rollback: pin answers to the last fully indexed commit, label freshness visibly in the UI, disable change tasks for the lagging language, and replay merge webhooks from the last known-good offset. The code-intelligence on-call re-enables only after probe questions cite new lines and stale-citation rate returns under $0.1\%$ for two hours.

### Rollout with owners

Days 1–30, the code-intelligence lead indexes symbols excluding generated code, publishes parser coverage per language, and builds the $600$-question locate set; gate: locate recall@5 at least $85\%$ and citation-resolution failure under $0.1\%$. Days 31–60, the build-systems engineer wires Bazel-style target edges and CODEOWNERS routing, while security reviews restricted-directory permissions; gate: impact accuracy at least $70\%$ on $200$ historical PR blast-radius questions and zero restricted-path leaks in adversarial queries. Days 61–90, the developer-experience product manager enables capped change PRs for two task types only; gate: reviewer acceptance at least $40\%$, CI pass without test weakening, no PR over $50$ files or $2{,}000$ lines, and median Q&A first token under two seconds.

### Sources

- [Tree-sitter documentation](https://tree-sitter.github.io/tree-sitter/)
- [CodeBERT: A Pre-Trained Model for Programming and Natural Languages](https://arxiv.org/abs/2002.08155)

## Rubric and 60–90s closing

Strong: symbol chunking, graph for impact, commit-stamped citations, sandboxed PRs with caps, acceptance-rate eval. Weak: embed-the-repo RAG. Closing: "Index symbols, not text chunks; keep the call and build graph beside the vectors; answer locate questions with file-and-line citations at a named commit, impact questions by graph traversal, and changes as capped, CI-verified PRs. The index is only a few gigabytes — the value is engineers trusting the citation enough to act on it."
