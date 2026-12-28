---
title: Multi-Agent Deep Research System
group: AI Engineering Cases
order: 11
---
# Multi-Agent Deep Research System

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Build a "deep research" product: user asks a complex question ("should we enter the Indonesian EV charging market?"), system spends 5–20 minutes browsing 50–200 sources and returns a structured, cited report with tables and a recommendation. Hypothetical scale: 30k reports/day, willingness-to-pay implies cost/report must stay under $1.50, citation accuracy is the brand — one fabricated reference is a public failure.

## Clarifying questions (with assumed answers)

- Sources: public web only, or user documents too? Web + uploaded docs + licensed databases (filings, patents) via connectors.
- Depth tiers? Quick (2 min), Standard (8 min), Deep (20 min) with explicit budgets.
- Output: report with citations, plus source list and confidence notes; exportable.
- Freshness: search index minutes old; pages fetched live for citation fidelity.

## Architecture

**Orchestrator–worker design:** A lead planner decomposes the question into 6–12 sub-questions with a research plan the user can see/edit. Parallel worker agents each own a sub-question: iterative search → fetch → extract claims with source spans → return a compact evidence brief (claims, citations, contradictions, gaps), not raw pages. The lead synthesises briefs into the report; a verifier agent checks every cited claim against its fetched source span (entailment), flags unsupported sentences for rewrite or removal. A gap-check loop: synthesis identifies unanswered sub-questions → one more worker round, budget permitting.

**Why workers return briefs:** Context economics. 150 pages × 4k tokens = 600k tokens if stuffed into one context, with attention diluted; briefs compress ~20:1 while preserving citation pointers to exact spans stored in an evidence store. Workers run in parallel, so wall-clock is set by the slowest sub-question, not the sum.

**Search/fetch layer:** Multiple search providers for coverage, fetcher with readability extraction, PDF/table parsing, paywall/robots respect, per-domain rate limits, cache of fetched pages (TTL by source type). Source quality scoring: primary/official > reputable media > blogs/forums; scoring shown in report appendix, and low-quality sources cannot be sole support for a key claim.

**Budget controller:** Token, search-call, fetch and time budgets per tier enforced in code; workers degrade gracefully (fewer sources, shallower iteration) rather than dying mid-report. Progress streamed to UI (plan, sources found, sections drafting).

## Diagram

```text
Question -> lead planner -> 6-12 sub-questions
                  |
      +-----------+-----------+-----------+
      v           v           v           v
  [Worker]    [Worker]    [Worker]    [Worker]  (parallel)
  search/fetch/extract claims+spans -> evidence briefs
      +-----------+-----------+-----------+
                  v
      synthesis -> verifier (claim vs span)
                  | unsupported / gaps
                  v
            rewrite / one more worker round
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Worker cost | 10 workers × 12 steps × 9k tok avg, mid model $1.25/$5 per 1M blended ~$2 | ~$2.16 → too high; route workers to small model, lead/verifier frontier |
| Optimised cost | Workers small model ($0.40 blended): $0.43 + lead synthesis 60k tok frontier $0.35 + verifier $0.20 + search/fetch APIs $0.25 | ~$1.23/report Standard |
| Daily cost | 30k × $1.23 | ~$37k/day ≈ $1.1M/mo |
| Latency | Workers parallel: p50 worker 3.5 min + synthesis/verify 2 min | ~6 min Standard p50, 11 min p95 |
| Citation check | ~120 claims/report, verifier entailment per claim batched | Unsupported-claim rate target <2% post-verify |
| Cache value | Fetched-page cache hit 35% on popular topics | Search/fetch spend cut ~1/3 |

Eval: 200 research questions with expert-written reference reports; scoring rubric (coverage, factual accuracy via claim sampling, citation precision, synthesis quality) by human graders monthly + automated claim-check on every report. Adversarial set: questions where top search results are SEO spam or contradictory; system must surface disagreement, not pick the loudest source.

Quality lever quantified (hypothetical A/B): verifier pass cuts unsupported claims 7.8%→1.6% for +$0.20/report and +40s — clearly worth it; a second gap-fill round adds coverage +4 points for +$0.35 — worth it only on Deep tier.

## Decision

Planner + parallel evidence workers + synthesis + claim verifier, tiered budgets, model routing by role. Quantified: ~$1.23/report and ~6 minutes at Standard tier, with verification buying a 5× reduction in unsupported claims.

## Alternates

- **Single agent, long context, sequential browsing:** simpler, 3–4× slower, context pollution degrades synthesis; wins for Quick tier / simple questions — route by complexity classifier.
- **RAG over a pre-indexed web corpus:** fast and cheap, stale and coverage-limited, citations to snippets not fetched pages; wins for news-style Q&A, not research reports.
- **Human analyst marketplace:** highest quality, $200–2,000/report and days of latency; wins for board-level decisions — offer as escalation tier.

## Scaling 10× / 100×

10× (300k reports/day): search/fetch infrastructure and provider rate limits dominate; negotiate bulk APIs, expand page cache, precompute research on trending topics. Worker fleet is embarrassingly parallel. 100×: personalised research agents running continuously (monitoring competitors/markets), proprietary data connectors become the moat, and cost/report must fall 10× via distilled worker models — research becomes a subscription utility.

## Deployment — AWS / GCP / Azure

AWS: Step Functions/ECS worker fleet, Bedrock model routing, OpenSearch evidence store, S3 report artefacts. GCP: Cloud Run jobs, Vertex AI, BigQuery usage analytics. Azure: Container Apps jobs, Azure OpenAI, AI Search. All: egress controls for fetcher (SSRF protection), per-user data isolation for uploaded docs, audit trail of sources per report.

## Traps

Fabricated or misattributed citations; workers echoing the same underlying wire article as "independent" confirmation; SEO/content-farm sources treated as evidence; synthesis smoothing over genuine expert disagreement; budget blowout on vague questions (clarify scope first); stale pages cited for current facts without dates.

## Follow-ups

**Q: Sources fundamentally disagree on market size.** Report range with methodologies compared, recommend which to trust and why; never average incompatible numbers.
**Q: User uploads confidential docs.** Evidence store tenant-isolated; web workers never see doc content; synthesis cites docs and web separately labelled.
**Q: Report needed in 90 seconds.** Quick tier: 3 workers, small models, fewer sources, explicit "preliminary" labelling with upgrade path.
**Q: A cited page changes after report delivery.** Store fetched snapshot hash + excerpt; citations resolve to the snapshot, with live link secondary.

## Deep dive — sensitivity, failure drills and operating plan

### What would have to change to break the economics?

The Standard report is not comfortably inside its ceiling; it is one extra loop away from breaching it. At USD $1.23$ against a USD $1.50$ cap, headroom is only USD $0.27$, or $18\%$. The optional second gap-fill round costs USD $0.35$, so enabling it by default gives USD $1.23+0.35=1.58$ and flips the recommendation: gap-filling belongs on Deep, or on Standard only when the first synthesis leaves a named sub-question unanswered. Worker arithmetic is equally tight. Ten workers taking $12$ steps each cost USD $0.43$, hence about USD $0.0036$ per worker-step. Moving from $10$ to $12$ workers adds roughly USD $0.09$, taking the report to USD $1.32$; that is affordable, but $16$ workers would consume almost all remaining headroom before synthesis. Likewise, the small-worker blended price can rise from USD $0.40$ to about USD $0.65$ per million tokens before workers alone push the total through USD $1.50$.

$$C_{\mathrm{report}}=0.43+0.35+0.20+0.25=1.23,\qquad C_{\mathrm{flip}}=1.50$$

Cache performance is less decisive than it first looks. If the USD $0.25$ search-and-fetch line already reflects a $35\%$ hit rate, losing the cache entirely raises that line to $0.25/(1-0.35)\approx0.38$ dollars, for a total near USD $1.36$. Painful at $30{,}000$ reports daily — roughly USD $4{,}000$ extra per day — but not a design flip. Citation quality flips sooner. With about $120$ claims per report, the verified unsupported rate of $1.6\%$ still means $1.9$ unsupported claims in an average report; at the $2\%$ target it is $2.4$. Removing the verifier returns the rate to $7.8\%$, or $9.4$ claims. So the verifier is not an optional USD $0.20$ garnish: if its measured rate exceeds $2\%$ on audited reports, Standard should lose its “cited” promise until fixed, even if cost and latency look excellent.

### Pre-mortem: one wire story wearing five costumes

Imagine an Indonesian EV-charging report whose market-size section cites five apparently independent pages. Four syndicate the same press release, and an SEO farm has paraphrased it with a larger number. Workers return mutually reinforcing briefs, synthesis sounds confident, and entailment checking passes because each sentence really is supported by its span. The failure is provenance collapse, not fabrication. Detection therefore cannot stop at claim-versus-span checks. Alert when more than $30\%$ of key claims trace to one registrable domain or one near-duplicate text cluster, when the share of primary sources for key claims falls below $40\%$, or when audited unsupported claims exceed $2\%$ over a rolling $500$ reports. A weekly human citation audit samples $100$ claims, stratified toward recommendations and tables.

Rollback is staged. First, quarantine the implicated domains and duplicate clusters from sole support, forcing workers to find primary filings or regulator data. Second, disable the extra gap-fill round if it is amplifying the same sources. Third, revert the verifier or source-scoring version named in the report audit trail and regenerate affected reports free. If unsupported claims exceed $4\%$, pause Deep-tier sales claims, keep Quick clearly labelled preliminary, and do not restore marketing language until two consecutive audits pass.

### 30-60-90 days

**Days 1–30 — Research Platform Lead, with the Evaluation Lead.** Ship budget enforcement, snapshot hashes, source-cluster deduplication and per-report cost attribution. Gate: at least $95\%$ of Standard reports finish under USD $1.50$, p95 latency stays under $11$ minutes, and every delivered claim resolves to a stored span.

**Days 31–60 — Search Infrastructure Engineer and Trust Lead.** Tune cache TTLs by source type, add domain-concentration dashboards, and run the $200$-question expert set plus SEO-spam adversarial set. Gate: unsupported claims below $2\%$, no key claim supported only by a low-quality source in audit, and cache hit rate at or above $30\%$ without stale-current-fact incidents.

**Days 61–90 — Product Manager and Finance Partner.** Test whether users pay for Deep gap-filling, precompute only proven trending topics, and negotiate search volume from observed query mix. Gate: Deep attach rate covers its USD $0.35$ incremental loop, gross cost per retained user falls, and citation complaints remain below one per $10{,}000$ reports.

### Sources

- [Anthropic, “How we built our multi-agent research system”](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models”](https://arxiv.org/abs/2210.03629)

## Rubric and 60–90s closing

Strong: evidence-brief compression, parallel workers, claim-level verification, budget tiers, source-quality scoring. Weak: one agent browsing sequentially into a giant context. Closing: "Plan the research, fan out parallel workers that return cited evidence briefs instead of raw pages, synthesise centrally, then verify every claim against its source before delivery. Model routing by role keeps a standard report near $1.20 and six minutes, and the verifier is what makes the citations trustworthy enough to act on."
