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

## Deep dive — sensitivity, failure drills and operating plan

### Scoring six customers without fooling yourself

The portfolio is $6$ customers from $\$300$k to $\$1.8$M ARR, two renewals this quarter totalling $\$2.1$M, and $3$ platform slots. The score — ARR at risk times churn-probability delta, plus reuse value and contractual weight, divided by engineer-weeks — is only as honest as its inputs. Customer A's approval chains: $\$1.8$M $\times 20\% = \$360$k expected value before reuse across $8$–$12$ customers. Customer B's audit-log export: $\$1.2$M $\times 10\% = \$120$k plus reuse across all regulated customers. Customer F's ERP sync: $\$300$k $\times 15\% = \$45$k plus adapter-pattern reuse. Sensitivity: if A's churn delta is really $5\%$, not $20\%$, its expected value falls to $\$90$k and B's audit export, with broader reuse, should rank first; the ranking is a churn-estimate contest disguised as arithmetic. If F's adapter pattern would actually be reused by $10$ manufacturers rather than a handful, F could displace the third slot's rivals comfortably. Effort sensitivity matters equally: quote generation for C is large value but $4$–$6$ weeks plus security review, so its score per engineer-week is poor this quarter even though its absolute value is high — sequencing it into discovery now and build next quarter is the score working as intended. A useful robustness check is to recompute rankings with every churn delta halved and doubled:

$$\text{rank stability} = \text{items in top 3 under both scenarios},$$

and to defend only the stable items fiercely in planning; unstable items get discovery to sharpen the estimate. Time allocation has its own sensitivity: baseline $40$ hours split A $9$, B $7$, C $5$, D $8$, E $2$, F $5$, synthesis $4$. If D's red health needs $14$ hours, the extra $6$ must come from somewhere named — E and F pauses agreed explicitly — or synthesis dies quietly and the feedback loop with it.

### Drill: the quiet account churns while you surge the loud ones

Pre-mortem: renewal surge for A and B consumes the quarter; F, amber health and undemanding, silently stops using the ERP sync workaround, and its sponsor concludes the product does not fit manufacturing. Detection is portfolio instrumentation, not intuition: weekly health review covering usage trend, support tickets, and sponsor engagement for all $6$ accounts, flagging any account with usage down $20\%$ over four weeks or no sponsor contact in $30$ days; field-log completeness checked every Friday, where a missing log for any customer is itself a signal; and a guardrail alert if any customer exceeds $40\%$ of FDE time for three consecutive weeks or synthesis falls below $4$ hours twice in a month. Rollback, in portfolio terms, means rebalancing before the renewal meeting: restore F's allocation, agree explicit pauses elsewhere, escalate F's health to the account team with a success plan, and tell A and B honestly what surge capacity remains. The drill is a monthly portfolio review where the FDE must present the quietest account first — a small ritual that counteracts loudest-voice gravity.

### 30-60-90: one quarter of the loop, run properly

**Days 0–30 (owner: FDE).** Score all asks, submit $3$ platform items with evidence packs — quotes, workaround cost, ARR at risk, reuse list, eval criteria — and start C's quote discovery and D's adoption work immediately because neither waits on engineering. Gates: every customer hears their sequencing and dates; no date promised before product commits. **Days 31–60 (owner: product manager receiving the loop).** Monthly synthesis ranks themes by ARR-weighted frequency; renewal surge for A and B funded by agreed E/F pauses. Gates: at least $2$ of $3$ submitted items accepted or explicitly rejected with reasons the FDE can relay; field logs complete for all $6$ customers. **Days 61–90 (owner: FDE with account leads).** Close the loop: customers told what shipped from their input, product told adoption of shipped items across accounts, renewals for A and B decided on evidence assembled all quarter. Gates: loop-health metrics reported — acceptance rate of FDE-submitted items, signal-to-decision time, reuse realised versus predicted. Next quarter's scoring starts from measured churn deltas, not fresh guesses.

### Sources

- [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)

## Rubric

- Portfolio scoring: ARR at risk, reuse, effort — 25 pts
- Renewal surge allocation with explicit trade-offs — 20 pts
- Evidence-backed product submissions — 20 pts
- Feedback loop closed with customers and product — 20 pts
- Not-now communication with sequencing — 15 pts

## 60–90 second closing

"Six customers, two renewals worth $2.1M this quarter, three platform slots. I score every ask by ARR at risk, reuse across customers and effort: approval chains, audit-log export and the ERP adapter pattern go to product with evidence packs; quote generation gets discovery now and build next quarter; the red-health healthcare account gets FDE adoption time, not engineering queue. My week is allocated by portfolio with renewal surge funded by agreed pauses, never by loudest voice. Weekly field logs turn customer pain into roadmap evidence, and customers hear back what their input changed — that loop is the FDE multiplier."
