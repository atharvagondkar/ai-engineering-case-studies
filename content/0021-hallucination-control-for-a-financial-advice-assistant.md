---
title: Hallucination Control for a Financial Advice Assistant
group: AI Engineering Cases
order: 21
---
# Hallucination Control for a Financial Advice Assistant

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Assistant for a retail investing platform: explains products, answers "what is the exit load / expense ratio / tax treatment", helps users understand their portfolio. It must not invent figures, must not give personalised regulated advice unless licensed flow, must show sources and as-of dates. Hypothetical: 800k queries/month, wrong-figure rate target <0.2% of factual claims, regulator-auditable logs, latency p95 <3s.

## Clarifying questions (with assumed answers)

- Advice boundary: general education + factual product data in scope; personalised recommendation routed to licensed adviser flow / suitability questionnaire.
- Source of truth: product master database (fees, NAV, holdings), regulatory circulars, tax rules with effective dates — not web search.
- User data: portfolio values via authenticated APIs; never estimated by model.
- Languages/jurisdictions: one jurisdiction v1; tax rules jurisdiction-pinned.

## Architecture

**Numbers never come from the model.** Intent router separates: (a) factual product/portfolio queries → structured tools/SQL over product master + user holdings; model narrates returned values with citations to field + as-of timestamp; (b) educational explanations → RAG over approved content library (compliance-reviewed articles, circulars) with passage citations; (c) advice-seeking → boundary response + adviser handoff / suitability flow; (d) calculations (SIP projection, tax estimate) → deterministic calculators with stated assumptions; model explains inputs/outputs, never does arithmetic in prose.

**Claim verification:** Post-generation checker extracts numeric/date claims and matches them against tool outputs/retrieved passages; unmatched numbers block or regenerate the response. Dates checked for effective-period validity (tax rule cited must be current for the queried year).

**Uncertainty behaviour:** If retrieval confidence low or sources conflict, answer states what is known, what is not, and where to verify; abstention preferred over plausible invention. Confidence calibrated per intent on labelled eval.

**Compliance layer:** Disclaimers by intent (not blanket fine print), audit log per answer (sources, tool outputs, model/prompt versions), content library versioning with compliance sign-off workflow, periodic sampling review by compliance team with authority to disable intents.

**Personalisation guardrail:** Portfolio-aware explanations allowed ("your fund X has exit load Y"); recommendations ("you should sell X") blocked outside licensed flow; language classifier checks output for recommendation phrasing.

## Diagram

```text
Query -> intent router
   +-----------+------------+-------------+-----------+
   v           v            v             v
[Factual]  [Education]  [Calculation]  [Advice]
tools/SQL  approved RAG  deterministic  boundary +
+as-of     +citations    calculator     adviser handoff
   +-----------+------------+
               v
   numeric claim verifier -> match? --no--> block/regen
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Query mix (hypothetical) | Factual 45%, education 30%, calculation 15%, advice-seeking 10% | Tools/RAG/calculator cover 90% deterministically-grounded |
| Cost/query | Router small model $0.001 + generation 4k tok $0.012 + verifier $0.003 | ~$0.016; 800k/mo ≈ $12.8k/mo |
| Wrong-figure rate | Baseline pure-LLM (hypothetical eval): 3.8% claims wrong | Tools+verifier: 0.15% — 25× reduction |
| Verifier catch rate | Numeric claims extracted and matched | 96% of seeded wrong numbers blocked in test |
| Abstention rate | Low-confidence/conflict cases | 6% of queries; user satisfaction on abstentions 3.9/5 vs 2.1/5 for wrong answers |
| Latency | Router 150ms + tool 200ms + generation stream + verifier on complete draft for numeric intents | p95 2.6s; verifier adds ~400ms on factual path |

Eval: 1,200-case golden set (factual with known values, tax-year edge cases, advice-boundary probes, stale-data traps where product master changed); metrics: claim accuracy, citation correctness, boundary compliance (must be 100% on advice probes), abstention appropriateness. Production: sampled human audit 400 answers/week, complaint tagging, regulator-ready evidence pack per release.

Worked example: "What's the exit load on my fund if I redeem today?" → authenticate, holdings tool identifies fund + purchase dates, product master returns exit-load schedule, calculator applies holding period, answer states rate, amount, source fields and date — every number traceable; model contributes only explanation.

## Decision

Tools-for-numbers, RAG-for-education, calculators-for-arithmetic, verifier-for-claims, hard advice boundary. Quantified: wrong-figure rate 3.8%→0.15% in hypothetical eval at ~$0.016/query; abstention on 6% is a feature users rate far above confident errors.

## Alternates

- **Pure LLM with disclaimer:** cheap, hallucinated fees/tax rules, regulatory exposure; disclaimer does not cure wrong figures.
- **RAG over everything incl. product PDFs:** numbers in PDFs go stale, tables misread; wins for education content, loses for master data.
- **Template-only responses (no generation):** safest, rigid, cannot explain; wins for statements/confirmations, loses for education.

## Scaling 10× / 100×

10× (8M queries/mo, more products/jurisdictions): content library governance and tax-rule versioning per jurisdiction dominate; verifier distilled for cost. 100×: licensed advice at scale with suitability engines, real-time portfolio coaching, multi-country regulation — compliance architecture is the product, model is a component.

## Deployment — AWS / GCP / Azure

AWS: Bedrock, OpenSearch content RAG, Aurora product master, Lambda calculators, audit to S3 Object Lock. GCP: Vertex AI, AlloyDB, Cloud Run calculators. Azure: Azure OpenAI, AI Search, Cosmos DB. All: VPC isolation for holdings data, KMS, immutable audit logs, region pinning per jurisdiction.

## Traps

Model rounding/converting units wrongly (bps vs %); citing last year's tax slab; portfolio values cached stale during market hours without timestamp; recommendation language slipping into education answers; verifier matching numbers that appear coincidentally in sources; disclaimer fatigue hiding material risks.

## Follow-ups

**Q: Product master and factsheet PDF disagree.** Master wins, discrepancy flagged to data ops, answer notes as-of date; never average.
**Q: User pressures for a stock tip.** Boundary response with educational alternative + adviser route; log probe patterns.
**Q: Tax rule changed mid-year.** Effective-date logic in calculator; answer states which regime applied and why.
**Q: Verifier blocks a correct answer (formatting mismatch).** Normalisation layer (₹1.5 lakh = 150,000) and human-audit feedback; block rate monitored as quality metric.

## Additional exhibit

Abstention exhibit: asked about a newly launched fund whose data has not reached the product master, the assistant says the fee data is not yet verified, links the official factsheet, and offers a callback — rather than quoting a similar fund's expense ratio. Logged abstentions become the data-ops queue, so each honest 'not yet' shortens future ones.

## Deep dive — sensitivity, failure drills and operating plan

### Where the 0.15% figure breaks

The headline wrong-figure rate is fragile to verifier recall, not to model eloquence. If the pre-verification error rate stays near the pure-LLM baseline of $3.8\%$ and the checker catches a fraction $c$ of bad numeric claims, residual error is approximately:

$$r_{\mathrm{residual}} = 3.8\% \times (1-c)$$

At the tested $c=96\%$, that gives $0.152\%$, matching the exhibit. The compliance target $r<0.2\%$ therefore needs $c>94.7\%$; a seemingly modest slip to $c=90\%$ — say a new factsheet format writes expense ratios as “85 bps” while the extractor expects percentages — lifts residual error to $0.38\%$, nearly double the limit. Volume converts that into harm: factual plus calculation intents are $60\%$ of $800{,}000$ monthly queries, and at two numeric claims per answer there are roughly $960{,}000$ claims, so $0.15\%$ is about $1{,}440$ wrong figures monthly, while $0.38\%$ is about $3{,}650$. Abstention has the opposite sensitivity. Raising abstention from $6\%$ to $12\%$ would presumably cut residual errors, but it sends another $48{,}000$ users monthly to factsheets or callbacks; if callback handling costs even $\$2$ each, that is $\$96{,}000$, dwarfing the $\$12.8$k inference bill. The flip point is therefore not “abstain more” but “abstain selectively”: if the extra abstentions are concentrated in tax-year and newly launched fund queries, they are cheap insurance; if they spread into plain exit-load lookups, the product has traded a compliance problem for a usefulness problem and template answers for the top factual intents become the better design. Cost sensitivity is comparatively dull: doubling verifier cost from $\$0.003$ to $\$0.006$ adds only $\$2{,}400$ monthly, so spending on a second, differently normalised checker is justified long before spending on a larger generator.

### Pre-mortem: the stale tax slab that passes verification

Imagine a mid-year tax change takes effect, the approved content library is updated, but the deterministic calculator still carries last year's slab table because its release train is monthly. The model narrates the calculator output faithfully, the verifier matches every number against tool output, and the system confidently gives wrong tax estimates for eleven days. Detection cannot rely on claim matching, because the source itself is wrong. The guardrails are therefore freshness alarms: calculator rule-table age $>7$ days after a gazette notification pages the tax-content owner; sampled audit disagreement between calculator output and independently maintained expected values above $0.5\%$ freezes the calculation intent; and a spike in user follow-ups containing “but the circular says” above twice the trailing median triggers review. Rollback here means disabling the tax-estimate intent to an abstention-plus-adviser route within one hour, reverting the calculator to the last signed rule version, then replaying audit logs to enumerate every affected answer for proactive correction. The same drill covers a product-master feed silently freezing NAVs: as-of timestamps older than one trading day on more than $1\%$ of factual answers should block those answers rather than merely footnote them.

### 30-60-90 day operating plan

Days 1–30, the AI engineering lead ships the router, tools and verifier for factual and calculation intents only, with Compliance owning the advice-boundary probe set; the gate is $100\%$ boundary compliance on probes, verifier recall at least $96\%$ on seeded errors, and p95 latency under $3$s at $10\%$ traffic. Days 31–60, the content operations manager brings education RAG and the abstention queue live, Data Ops owns product-master discrepancy triage, and the gate widens to wrong-figure rate below $0.2\%$ in the $400$-answer weekly audit with abstention held between $4\%$ and $8\%$. Days 61–90, the product manager and compliance officer jointly run a regulator-evidence rehearsal — reconstructing fifty sampled answers end to end from logs — while engineering adds bps/percentage and lakh/crore normalisation tests; full rollout requires audit reconstruction under one business day, zero unresolved stale-source alarms, and complaint tagging showing no intent above twice its baseline wrong-figure share.

### Sources

- Lewis et al., “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks” — https://arxiv.org/abs/2005.11401
- Min et al., “FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation” — https://arxiv.org/abs/2305.14251

## Rubric and 60–90s closing

Strong: numbers-from-tools, claim verification, advice boundary, effective-date handling, auditability. Weak: RAG + disclaimer. Closing: "The model explains; systems of record supply every number. Factual queries hit tools, education hits approved content, arithmetic hits calculators, and a verifier blocks any numeric claim it cannot trace — with personalised advice routed to the licensed flow. That cuts wrong figures roughly twenty-five-fold and gives compliance an audit trail for every answer."
