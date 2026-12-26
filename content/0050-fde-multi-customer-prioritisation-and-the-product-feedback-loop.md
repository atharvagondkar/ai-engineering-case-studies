---
title: FDE: Multi-Customer Prioritisation and the Product Feedback Loop
group: Forward Deployed Engineering
order: 50
---
# FDE: Multi-Customer Prioritisation and the Product Feedback Loop

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

You are FDE across **6 enterprise customers** simultaneously. Each has a backlog of asks; two renewals land this quarter; product engineering can take 3 platform items next quarter. Customers range $300k–$1.8M ARR. Your week is finite: deep work for one customer starves another, and every customer believes they are the priority. Objective: a prioritisation system that is defensible to customers and product, renewals protected, and field learnings converted into platform roadmap — the FDE feedback loop that makes the product better for everyone.

## Clarifying questions (answers I would proceed on)

- Renewal dates/ARR/health per customer? *Assumed known; two renewals this quarter totalling $2.1M ARR.*
- Which asks are blockers vs enhancements? *To classify with evidence: usage data, workaround cost, contractual commitments.*
- Product intake process? *Quarterly planning; FDE submits ranked, evidence-backed items.*
- Your capacity allocation rules? *No customer >40% of FDE time sustained; renewal-quarter customers get surge.*

## Structure

Score asks on customer value, renewal risk, reuse across customers, and effort; allocate FDE time by portfolio, not loudest voice; run a weekly feedback loop into product with quantified field evidence; communicate "not now" with reasons and dates.

## Diagram

```text
6 customers scored: (ARR at risk + reuse + obligation)
                    / engineer-weeks
  -> 3 platform items with evidence packs to product
  -> FDE-led items (adoption) handled immediately
  -> sequenced items get dates, not silent rejection
Weekly field logs -> monthly ARR-weighted synthesis
  -> quarterly planning -> close loop with customers
```

## Quantified model solution

### Portfolio exhibit (hypothetical)

| Customer | ARR | Renewal | Health | Top ask | Class |
|---|---|---|---|---|---|
| A Insurer | $1.8M | This Q | Amber | Approval chains | Platform (reuse 8–12) |
| B Bank | $1.2M | This Q | Green | Audit-log export | Platform (reuse all regulated) |
| C Logistics | $900k | Next Q | Amber | Quote generation | Phase-2 workflow |
| D Healthcare | $700k | Next Q | Red | Adoption/embedding | FDE-led, no eng |
| E Retail | $450k | +2Q | Green | Image variants | Enhancement |
| F Manufacturer | $300k | +2Q | Amber | ERP real-time sync | Adapter pattern |

### Prioritisation scoring

```
Score = (ARR at risk x churn-probability delta) + reuse value
        + contractual obligation weight, divided by engineer-weeks

A approval chains: $1.8M x 20% + reuse 10 customers -> top platform item
B audit export:    $1.2M x 10% + all regulated customers -> platform item
F ERP sync:        $300k x 15% + adapter pattern reuse -> platform item 3
C quote generation: large value but 4-6 wks + security review ->
  discovery now, build next quarter (sequenced, not rejected)
D adoption:        FDE time, not engineering queue -> immediate
E image variants:  enhancement, no renewal risk -> roadmap backlog
```

Three platform items submitted with evidence packs: customer quotes, usage/workaround data, ARR at risk, reuse list, eval criteria. Product gets decisions it can defend; customers get honest sequencing.

### FDE time allocation

```
Baseline week (40h): A 9h, B 7h, C 5h, D 8h (red health), E 2h, F 5h, synthesis 4h
Renewal surge: A/B +50% in final month, funded by pausing E/F
  enhancements with explicit customer agreement
Guardrails: no customer >40% sustained; the 4h synthesis
  block is protected (field notes -> product evidence)
```

Feedback loop mechanics: weekly field log per customer (asks, workarounds, failures, quotes); monthly synthesis ranking themes by ARR-weighted frequency; quarterly planning input with scored items; close the loop with customers ("your audit-export ask shipped; here is the release") and with product (adoption of shipped items across accounts). Track loop health: % of FDE-submitted items accepted, time from field signal to roadmap decision, reuse realised vs predicted.

**Recommendation:** scored portfolio, three evidence-backed platform items, renewal surge allocation, weekly field-log discipline, explicit not-now communication with dates.

## Two alternates, when each wins

- **Largest-customer-first always.** Wins when one customer dominates ARR (>50%). Loses here: D (red health, $700k) churns while A gets gold-plating; portfolio value destroyed quietly.
- **Equal time per customer.** Wins for fairness optics in early-stage portfolios. Loses on renewal maths: $2.1M renewing this quarter deserves surge over green, distant renewals.

## Scaling

At 20+ customers per FDE pod, scoring and field logs must be systemised (CRM-linked asks, ARR/health feeds, theme clustering) and FDE specialisation emerges (industry pods). The feedback loop becomes a product-management input channel with its own metrics, not one person's memory.

## Deployment — AWS / Google Cloud / Azure

| Capability | AWS | Google Cloud | Azure |
|---|---|---|---|
| Customer health/usage data | QuickSight on product telemetry | Looker/BigQuery | Power BI/Azure Monitor |
| Feature flags per customer | AppConfig | Remote Config | App Configuration |
| Feedback/ask tracking | Internal tools on ECS | Cloud Run internal tools | Container Apps internal tools |

Cloud choice is incidental; portfolio data quality and disciplined field logs drive decisions.

## Traps

- Loudest customer wins; quiet red-health account churns unnoticed.
- FDE as hero bottleneck: knowledge in one head, no field logs, product learns nothing.
- Submitting asks to product without ARR/reuse/effort evidence; they die in planning.
- Promising dates to customers before product commits.
- Renewal surge funded by silently neglecting others; agree pauses explicitly.
- Feedback loop one-way: customers never hear what their input changed.

## Follow-ups, with answers

**Customer A demands exclusivity on approval chains?** Platform feature with their configuration; exclusivity priced commercially if insisted, time-boxed, with product leadership approval.
**Product rejects all three items?** Escalate with ARR-at-risk evidence to product leadership; negotiate one item + discovery on others; inform customers honestly with revised sequencing.
**D health worsens despite adoption work?** Executive sponsor engagement, success plan with milestones, renewal-risk flag to account team early — no surprises.
**Two customers need you same week for launches?** Surge rules + pod backup; launch dates negotiated at planning stage to avoid collisions.
**How prove FDE loop value internally?** Renewal rate, platform items sourced from field, reuse realised, time-to-value per deployment — reported quarterly.

## Rubric

- Portfolio scoring: ARR at risk, reuse, effort — 25 pts
- Renewal surge allocation with explicit trade-offs — 20 pts
- Evidence-backed product submissions — 20 pts
- Feedback loop closed with customers and product — 20 pts
- Not-now communication with sequencing — 15 pts

## 60–90 second closing

"Six customers, two renewals worth $2.1M this quarter, three platform slots. I score every ask by ARR at risk, reuse across customers and effort: approval chains, audit-log export and the ERP adapter pattern go to product with evidence packs; quote generation gets discovery now and build next quarter; the red-health healthcare account gets FDE adoption time, not engineering queue. My week is allocated by portfolio with renewal surge funded by agreed pauses, never by loudest voice. Weekly field logs turn customer pain into roadmap evidence, and customers hear back what their input changed — that loop is the FDE multiplier."
