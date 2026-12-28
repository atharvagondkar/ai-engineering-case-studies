---
title: FDE: Agent Across Legacy CRM, ERP and ITSM With Messy Data
group: Forward Deployed Engineering
order: 42
---
# FDE: Agent Across Legacy CRM, ERP and ITSM With Messy Data

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A manufacturer wants an internal agent answering questions like "What's the status of Acme's order, and are there open incidents affecting it?" Data lives in a 12-year-old CRM (on-prem, SOAP APIs), an ERP (batch exports, no real-time API), and ITSM (modern REST). Customer names differ across systems ("Acme Corp" / "ACME CORPORATION LTD" / "Acme-Corp (old)"); 14% of ERP orders lack CRM account IDs. Objective: agent answering cross-system questions with citations, ≥90% answer correctness on a judged set, no write actions in v1, deployable in 8 weeks. Users: 600 account/sales-ops staff.

## Clarifying questions (answers I would proceed on)

- Read-only or actions? *Read-only v1; actions (ticket creation) phase 2 with approvals.*
- Freshness tolerance? *CRM/ITSM minutes; ERP batch is 4-hourly — answers must timestamp ERP data.*
- Identity resolution ownership? *No MDM system; we build a mapping with steward review.*
- Access control? *Users see only their accounts/regions; agent must inherit, never widen.*

## Structure

Entity resolution before agent cleverness; tool layer with typed, permission-checked queries per system; retrieval for documents, structured queries for records; answer composition with per-claim citations and data-freshness labels. The agent is the easy part; trustworthy joins are the product.

## Diagram

```text
CRM (SOAP) --+
ERP (CSV) ---+-> entity resolution (tax ID/fuzzy/steward)
ITSM (REST) -+        |
                      v
             resolved account IDs + ERP replica (as-of stamp)
Agent -> typed tools (user permissions) -> cited answer
Systems disagree -> surface conflict, never pick silently
```

## Quantified model solution

### Data reality exhibit (hypothetical profiling, week 1)

| System | Records | Access | Key problems |
|---|---|---|---|
| CRM | 48k accounts | SOAP, 5 req/s limit | Duplicate accounts ~6%, stale contacts |
| ERP | 1.9M orders | 4-hourly CSV export, 2.1GB | 14% orders missing CRM ID, name variants |
| ITSM | 320k tickets | REST, OAuth | Account field free-text in 22% of tickets |

### Entity resolution maths

```
Candidate matching: normalised name + tax ID / domain / postcode blocking
  48k CRM accounts vs 61k distinct ERP customer strings
  Deterministic match (tax ID/domain):        71% of ERP volume
  Fuzzy match (name similarity >=0.92 + postcode): +19% -> 90%
  Remainder 10%: steward review queue, prioritised by order value
  Top 500 accounts by revenue = 68% of order value -> resolve first,
  manually verified, before pilot
Match precision target >=99% (wrong-account answers are trust killers);
recall can grow over time, precision cannot be traded for it
```

### Agent architecture

- **Tools, not text-to-SQL free-for-all:** typed functions (`get_account`, `list_orders(account_id, status)`, `list_incidents(account_id)`) with server-side permission checks using the *user's* identity, parameter validation, and result caps. The model chooses tools; it never sees raw database credentials or unfiltered tables.
- **ERP replica:** 4-hourly export loaded into a queryable replica with load timestamp; answers state "ERP data as of 06:00". Attempting real-time ERP integration in 8 weeks is how FDE projects die.
- **Answer grounding:** every factual claim cites system + record ID + timestamp; if systems disagree (CRM says shipped, ERP says pending), the agent surfaces the conflict instead of picking one silently.
- **Eval:** 400 judged cross-system questions built with sales-ops (including trap questions: duplicate accounts, missing IDs, stale ERP); gate ≥90% correct, 100% citation presence, zero permission leaks in adversarial tests (user asks about another region's account).

Pilot: 40 sales-ops users, top-500 accounts fully resolved; success = correctness ≥90%, median answer time vs manual baseline (assumed 9 min → <1 min), weekly active usage ≥60% of pilot group.

**Recommendation:** weeks 1–2 profiling + entity resolution for top accounts, weeks 3–5 tool layer + agent + eval, weeks 6–8 pilot and steward workflow for the long tail. Sell phase 2 (actions, real-time ERP) only after read-only trust is earned.

## Two alternates, when each wins

- **Build an MDM/data platform first, agent later.** Wins when the enterprise will fund a multi-quarter data programme and many consumers need clean entities. Loses here: 8-week deadline, and the agent pilot itself reveals which entities matter.
- **RAG over exported documents only** (dump CRM/ERP/ITSM exports into a vector store). Wins for unstructured knowledge. Loses for structured status questions: embeddings cannot reliably join orders to accounts, respect permissions, or state freshness — it will confidently answer with another Acme's orders.

## Scaling

Accounts 48k→500k: entity resolution becomes a standing pipeline with steward SLAs; tool rate limits (CRM SOAP 5 req/s) force caching/replica for CRM too. Users 600→10k: per-user permission checks must be indexed, not per-query scans. The pattern that scales is typed tools + resolved IDs; prompt tricks do not.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| ERP replica | S3 + Athena/RDS | BigQuery/Cloud SQL | Data Lake + Synapse/SQL |
| Tool services | ECS/Lambda in VPC | Cloud Run | Container Apps |
| Agent/model | Bedrock | Vertex AI | Azure OpenAI |
| Identity | IAM Identity Center + app ACLs | Cloud Identity + IAM | Entra ID + app roles |

Keep tool services inside the customer network boundary near legacy systems; only model calls cross to the cloud endpoint.

## Traps

- Demoing on clean top-10 accounts, then discovering the long tail in production.
- Fuzzy matching tuned for recall; one wrong-account answer destroys trust programme-wide.
- Agent inheriting a service account's god-mode access instead of the user's permissions.
- Hiding ERP staleness; users act on 4-hour-old order status believing it is live.
- Text-to-SQL against production legacy DBs: performance, security and correctness roulette.
- No steward owner for match queue after FDE leaves; resolution quality decays.

## Follow-ups, with answers

**Two Acme accounts, agent picks wrong one?** Disambiguation UX: when match confidence is split, agent asks which Acme (shows city/tax ID suffix) rather than guessing; log as resolution feedback.
**ERP export fails one night?** Replica timestamp ages; answers banner "ERP data 11h old", ops alert; never silently serve stale as fresh.
**User asks agent to update CRM?** Out of scope v1; agent drafts the update for human entry, logs demand as phase-2 evidence.
**Correctness 84% at pilot gate?** Error-slice by cause (resolution vs tool vs reasoning); usually resolution dominates — invest there, delay expansion, keep pilot cohort.
**Security review demands data-flow diagram?** Produced from architecture: user identity → tool layer → systems; model sees only tool results for that user, logged per query.

## Deep dive — sensitivity, failure drills and operating plan

### Precision is the budget; recall is negotiable

Treat the resolution numbers as a trust budget. Deterministic matching covers $71\%$ of ERP volume, fuzzy matching at similarity $\geq 0.92$ adds $19$ points, and the remaining $10\%$ waits for stewards. Suppose lowering the fuzzy threshold to $0.88$ lifts coverage from $90\%$ to $94\%$. That looks like progress until precision is priced. If precision falls from $99\%$ to $97\%$, then among, say, $20{,}000$ agent answers a month that depend on a fuzzy join, expected wrong-account answers rise from roughly

$$20{,}000 \times (1-0.99)=200 \quad\text{to}\quad 20{,}000 \times (1-0.97)=600,$$

and those errors are not random typos; they attach another customer's orders and incidents to Acme. The recommendation flips well before that: I would trade coverage back down if audited fuzzy-match precision drops below $98.5\%$ on a $500$-pair steward-labelled sample, because the pilot gate is $\geq 90\%$ answer correctness and wrong joins poison otherwise perfect tool calls. Conversely, if deterministic coverage turns out to be only $55\%$ rather than $71\%$ — tax IDs missing more often than profiling suggested — fuzzy plus steward work must cover $35$ points to reach $90\%$, and the top-$500$ accounts carrying $68\%$ of order value become even more important: resolve those manually, launch narrower, and let long-tail recall grow. Freshness has its own flip point. A $4$-hourly ERP batch is tolerable for order status if answers are timestamped; if the business actually needs sub-hour status for, say, same-day shipping decisions, the replica architecture is wrong and no prompt fixes it — that requirement would justify the real-time ERP integration the plan deliberately avoids. Likewise, CRM's $5$ requests/second SOAP limit caps live lookups at $18{,}000$ per hour; $600$ users asking $10$ questions in a peak hour is fine, but $10{,}000$ users at that rate is $100{,}000$ calls and forces a CRM replica too. The sensitivity that matters most is therefore not model quality but join precision and the freshness tolerance sales-ops truly has.

### Drill: a steward approves a bad merge before quarter-end

Pre-mortem: under quarter-end pressure, a steward bulk-approves fuzzy matches for a region; two similarly named distributors merge, and account managers start quoting each other's order status. Detection: nightly reconciliation comparing resolved-ID order totals against ERP control totals, alerting on shifts above $1\%$ for any top-$500$ account; a canary set of $200$ known-answer cross-system questions run after every resolution-pipeline change, failing the release if correctness drops below $95\%$ on that set; and user feedback tagged "wrong account," where even $3$ confirmed reports in a day page the data steward lead. Rollback steps are ordered: freeze new match approvals, revert the resolution mapping to the previous versioned snapshot (mappings must be versioned, never edited in place), invalidate cached answers for affected account IDs, and notify the $40$ pilot users which accounts were touched and for how long. The agent keeps running on deterministic matches only until precision is re-audited. Post-incident, bulk approval above a value threshold requires a second steward, because the failure was process-shaped, not model-shaped.

### Operating plan, first ninety days

**Days 0–30 (owner: data steward lead).** Pilot with $40$ sales-ops users on top-$500$ accounts; gates are $\geq 90\%$ judged correctness on the $400$-question set, $100\%$ citation presence, zero permission leaks, and median answer time under $1$ minute versus the $9$-minute manual baseline. Steward queue SLA: high-value unmatched accounts reviewed within $5$ business days. **Days 31–60 (owner: FDE with CRM/ERP platform owners).** Expand account coverage by order value, not alphabetically; add disambiguation prompts where match confidence is split; gate expansion on fuzzy precision holding $\geq 98.5\%$ and weekly active usage $\geq 60\%$ of the pilot group. Decide, from logged demand, whether ticket creation is really the phase-2 action users want. **Days 61–90 (owner: sales-ops director).** Roll to the wider $600$ users region by region, each region gated on its own permission-leak tests. Publish a freshness and coverage dashboard — percentage of order value resolved, ERP replica age, steward backlog — so trust is inspectable. Success at day 90 is not "agent launched" but coverage of order value above $90\%$ with precision intact and a funded decision on real-time ERP based on measured staleness complaints, not anecdotes.

### Sources

- [A Critical Re-evaluation of Benchmark Datasets for (Deep) Learning-Based Matching Algorithms](https://arxiv.org/html/2307.01231v2)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/projects/top-10-for-large-language-model-applications?tab=example)

## Rubric

- Entity resolution quantified, precision-first — 25 pts
- Typed permission-checked tools, user-identity inheritance — 20 pts
- Freshness/conflict surfacing in answers — 15 pts
- Eval with trap questions and permission tests — 20 pts
- Phasing: read-only trust before actions — 20 pts

## 60–90 second closing

"The agent is the easy part; trustworthy joins are the product. Profiling shows 14% of ERP orders lack CRM IDs and names differ across all three systems, so weeks one and two build entity resolution — deterministic matches cover 71% of volume, fuzzy matching to 90%, stewards verify the top 500 accounts that carry 68% of order value, precision held at 99%. The agent calls typed, permission-checked tools under the user's own identity, cites system, record and timestamp for every claim, and labels ERP data with its batch time. Pilot gates at 90% judged correctness and zero permission leaks. Actions come in phase two, after read-only trust is earned."
