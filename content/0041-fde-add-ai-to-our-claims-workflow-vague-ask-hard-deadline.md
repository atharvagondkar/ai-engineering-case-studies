---
title: FDE: 'Add AI to Our Claims Workflow' — Vague Ask, Hard Deadline
group: Forward Deployed Engineering
order: 41
---
# FDE: 'Add AI to Our Claims Workflow' — Vague Ask, Hard Deadline

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

You are the forward deployed engineer at a mid-size insurer. The COO says: "Add AI to our claims workflow — board demo in **6 weeks**, renewal depends on it." No scope, no metric. Discovery access: claims ops lead, 2 adjusters, read-only data warehouse. Known facts: 18,000 claims/month, average handling time 11 days, adjuster cost $46/hr loaded, customer complaints centre on silence during assessment. Objective: convert a vague ask into a scoped, measurable deployment that demos honestly at week 6 and survives contact with production after.

## Clarifying questions (answers I would proceed on)

- Where do adjuster hours actually go? *To measure in week 1: shadowing + warehouse timestamps. Assumption to test: document chasing and status updates dominate, not assessment judgement.*
- What must never be automated? *Coverage denial decisions and payment release — human-owned, regulator-sensitive.*
- What data can we touch? *Claims documents, emails, policy system read APIs; no training on customer data.*
- What does the board need to see? *A working slice on real (anonymised) claims with measured impact, not a mockup.*

## Structure

Week 1 discovery with numbers, week 2 scope decision with the COO using an opportunity sizing exhibit, weeks 3–5 build one narrow slice end-to-end, week 6 demo + rollout plan. The FDE skill is refusing to build "AI for claims" and instead selling a specific workflow with a metric, while keeping the sponsor's board moment intact.

## Diagram

```text
Claims 18k/mo -> week-1 measurement (80 min/claim)
      -> target slice: intake + status updates (25 min)
      -> v1: classify/extract docs, draft updates,
             evidence summary (adjuster approves)
      -> pilot 12 adjusters vs control, minutes/claim
      -> board demo week 6: pilot metrics, guardrails
Out of scope: coverage decisions, payments, autonomous chat
```

## Quantified model solution

### Opportunity sizing (hypothetical, from week-1 measurement)

| Workflow step | Adjuster min/claim | Volume driver | Automation potential | Risk |
|---|---|---|---|---|
| Document intake/classification | 14 | 5.2 docs/claim | High — classify, extract, chase missing | Low |
| Status updates to customers | 11 | 3.1 contacts/claim | High — drafted, adjuster-approved | Low |
| Coverage assessment | 38 | Judgement | Assist only — summarise evidence | High |
| Reserve/payment processing | 17 | System work | Medium — pre-fill, human release | Medium |
| **Total** | **80 min** | 18,000 claims/mo | | |

```
Adjuster capacity   18,000 claims x 80 min = 24,000 hrs/month
                    at $46/hr = $1.10M/month handling cost
Target slice        intake + status updates = 25 min/claim
                    automate/deflect 60% -> save 15 min/claim
                    = 4,500 hrs/month = $207k/month capacity value
Cycle time          document-chasing delays add ~3.5 days of the 11;
                    same-day missing-doc requests cut ~2 days
```

### Scoped v1 (weeks 3–5)

1. **Intake copilot:** classify incoming documents (accuracy target ≥95% on 8 doc types), extract key fields, auto-generate missing-document request drafts. Adjuster approves sends in v1.
2. **Status-update drafting:** from claim timeline, draft customer update in approved tone; adjuster edits/sends. Measure edit distance and send rate.
3. **Evidence summary for assessment:** one-page claim summary with citations to documents — assistive only, no recommendation on coverage.

Explicitly out of scope for v1: coverage decisions, payment, customer-facing autonomous chat. Each in-scope item has an eval: classification accuracy on 1,000 labelled docs, extraction field accuracy ≥98% for amounts/dates, draft acceptance rate ≥60% with minor edits, handling-time delta on pilot team vs control.

Pilot design: 12 adjusters (one team, ~1,200 claims/month) vs matched control team, 3 weeks, primary metric minutes/claim from system timestamps, guardrails complaint rate and reopen rate. Demo at week 6 shows pilot metrics, not cherry-picked examples: "15 minutes saved per claim on intake+updates, 2 days cycle-time reduction on pilot cohort, denial decisions untouched."

**Recommendation to COO (week 2):** approve the narrow slice with the sizing exhibit; board story is capacity + cycle time with guardrails, expansion path to assessment assistance in phase 2 contingent on pilot gates.

## Two alternates, when each wins

- **Customer-facing claims chatbot first.** Wins if contact-centre cost is the burning platform and intents are simple (status, document upload). Loses here: root cause is internal document chasing; a chatbot over a slow back office answers "still processing" faster, and board demo risk is high.
- **Full assessment automation.** Wins only with years of labelled outcomes, regulator engagement, and tolerance for denial-error risk. Loses catastrophically as a 6-week v1: unmeasurable, unapprovable, and one wrong denial in the demo ends the renewal.

## Scaling

Pilot 12 adjusters → 180 adjusters: intake classification scales with document volume (93,600 docs/month; extraction cost ~$0.04/doc ≈ $3.7k/month), but adjuster trust and exception queues scale with people — train team leads, publish accuracy by doc type, keep approval step until acceptance >80% for 4 straight weeks. Phase 2 (assessment evidence, reserve pre-fill) reuses intake extractions; do not rebuild.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Document AI | Textract + Bedrock | Document AI + Vertex AI | Document Intelligence + Azure OpenAI |
| Workflow | Step Functions | Workflows | Durable Functions |
| Integration | PrivateLink to claims system | VPC-SC/interconnect | ExpressRoute |
| Eval/logging | S3 + Athena, CloudWatch | BigQuery, Cloud Monitoring | Log Analytics |

Deploy inside the customer's cloud boundary from day one; FDE prototypes that live on vendor laptops die in security review.

## Traps

- Accepting the vague ask and building a demo that cannot become production.
- Automating the highest-risk step (denials) because it demos dramatically.
- Measuring demo applause instead of minutes/claim against a control team.
- Skipping adjuster shadowing; the workflow in the SOP is not the workflow in reality.
- Promising board numbers before week-1 measurement; sizing exhibit must carry assumption labels.
- No named customer owner for eval data and approval queues after you leave.

## Follow-ups, with answers

**COO insists on the chatbot for the board?** Show sizing: chatbot deflects contacts but cycle time and adjuster minutes do not move; offer status-drafting demo with real metrics plus a chatbot roadmap phase. Trade demo theatre for renewal substance.
**Adjusters resist, fearing replacement?** Pilot volunteers, approval step retained, savings framed as backlog/cycle-time, publish acceptance metrics with adjuster feedback loop into prompts.
**Classification accuracy 88%, below 95% target?** Narrow doc types to top 5 (82% of volume), human review queue for low confidence, re-measure; scope cut beats quality fudge.
**Data access delayed by security?** Week-1 fallback: anonymised sample extracts + synthetic docs for build, contract clause for pilot data; escalate via sponsor with demo-date impact stated plainly.
**Board asks ROI?** $207k/month capacity value at full rollout vs build/run cost; pilot-measured minutes, not vendor benchmarks.

## Deep dive — sensitivity, failure drills and operating plan

### What would have to be wrong for the narrow slice to be the wrong bet?

The recommendation rests on three measured quantities, not on enthusiasm for intake automation: the $25$ minutes per claim in intake plus status updates, the $60\%$ deflection rate, and the $46$/hour loaded adjuster cost. Monthly capacity value is

$$V = 18{,}000 \times \frac{25 \times d}{60} \times 46,$$

where $d$ is the fraction of that slice actually removed after adjuster review. At $d=0.60$, $V=\$207{,}000$, matching the sizing exhibit. Halve deflection to $d=0.30$ and value falls to $\$103{,}500$ per month — still material, but the board story changes from capacity release to backlog relief, because $2{,}250$ hours spread across $180$ adjusters is only about $12.5$ hours each. The flip point is lower still: if pilot minutes saved fall below $5$ per claim ($d<0.20$), monthly value drops under $\$69{,}000$ and, after exception-queue supervision and vendor run costs, the chatbot alternate deserves reopening, since contact deflection would then dominate. Volume sensitivity cuts the other way. At $12{,}000$ claims a month rather than $18{,}000$, the same $15$ minutes yields $\$138{,}000$; at a storm-driven $30{,}000$, it yields $\$345{,}000$ but classification queues and low-confidence review become the constraint, so savings per claim would probably decay exactly when volume spikes. Cost sensitivity is linear and boring: at $\$35$/hour the headline becomes $\$157{,}500$, which changes payback, not scope. The dangerous assumption is therefore deflection net of review. If adjusters re-read every extraction because amount/date accuracy is $94\%$ instead of the $\geq 98\%$ target, effective $d$ collapses toward $0.25$ even if the model looks accurate in aggregate. That is why the pilot gate should be minutes per claim against control, with draft acceptance $\geq 60\%$ as a leading indicator, rather than classification accuracy alone. Cycle time is similarly conditional: cutting $2$ of the $3.5$ document-chasing days assumes customers respond to earlier missing-document requests; if response latency is unchanged, handling minutes still fall but the $11$-day cycle barely moves, and the demo must not promise both.

### Pre-mortem: the evidence summary quietly becomes a coverage recommendation

Imagine week 9, after a successful demo. An adjuster, pressed for time, copies a one-page evidence summary into a denial letter; the summary had paraphrased an exclusion in stronger language than the policy, and the customer appeals with the letter attached. Detection cannot rely on complaints alone. Instrument three signals: citation coverage, requiring every factual sentence in a summary to link to a document span, alerting if coverage falls below $98\%$ of sentences; denial-letter text similarity to generated summaries, sampled daily by claims QA, with any week above $5\%$ verbatim reuse triggering review; and reopen/appeal rate on pilot claims versus control, paging the claims ops lead if the gap exceeds $2$ percentage points over a rolling $500$ claims. Rollback is surgical, not theatrical: disable evidence summaries via feature flag within one hour, keep intake classification and status drafting running, identify summaries generated since the last prompt/model change from logs, and have QA re-check open claims that received one. Re-enable only after the summariser is constrained to extractive, cited statements, exclusion language is quoted rather than paraphrased, and a $300$-claim shadow sample shows zero unsupported coverage statements. The COO and compliance owner get the incident note before customers do.

### 30-60-90 after the board demo

**Days 0–30 (owner: claims ops lead, FDE supporting).** Extend from $12$ pilot adjusters to two more teams only if minutes per claim beat control by at least $10$ and complaint rate is non-inferior within $1$ point. Publish accuracy by the $8$ document types weekly; any type below $92\%$ routes to human-first handling. **Days 31–60 (owner: product manager for claims platform).** Attack the largest exception queue — likely the document type driving low-confidence review — and test removing adjuster approval for missing-document requests only where extraction accuracy has held $\geq 98\%$ for four weeks. Gate: acceptance above $80\%$ and zero wrong-recipient sends in audit. **Days 61–90 (owner: COO's delegate with compliance).** Decide phase 2 scope from evidence: reserve pre-fill if extraction is trusted, assessment assistance only if citation coverage and appeal rates stayed clean. Report realised capacity as backlog and cycle-time movement, not just $V$, because $4{,}500$ theoretical hours that nobody redeploys are not savings. Renewal gate: at least $\$100{,}000$ per month in measured capacity value at the observed $d$, or an explicit decision that cycle-time improvement alone justifies expansion.

### Sources

- [LayoutLM: Pre-training of Text and Layout for Document Image Understanding](https://arxiv.org/abs/1912.13318)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- Vague ask converted to scoped slice with sizing exhibit — 25 pts
- Risk boundary: denials/payments human-owned — 20 pts
- Pilot vs control with minutes/claim primary metric — 20 pts
- Demo honesty: measured pilot metrics — 15 pts
- Stakeholder handling (COO, adjusters, security) — 20 pts

## 60–90 second closing

"'Add AI to claims' is not a scope, so week one measures where adjuster time goes: 80 minutes a claim, of which intake and status updates are 25 minutes and low-risk. Automating 60% of that slice saves about 15 minutes a claim — $207k a month in capacity at full rollout — and cuts two days of document-chasing from an 11-day cycle. V1 is intake classification, missing-document drafts, status-update drafting and evidence summaries, all adjuster-approved; coverage denials stay human. Twelve adjusters pilot against a control team, and the board sees measured minutes saved, not a mockup. That is a demo that renews."
