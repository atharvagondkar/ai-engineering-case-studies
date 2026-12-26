---
title: FDE: Scope Creep and Stakeholder Conflict Mid-Deployment
group: Forward Deployed Engineering
order: 46
---
# FDE: Scope Creep and Stakeholder Conflict Mid-Deployment

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

Week 5 of an 8-week deployment (support agent for a logistics firm). The sponsor (VP Support) wants launch on date; the Head of Sales now demands the agent also handle quote generation; IT Security adds a new review requirement; the product manager at your vendor promised Sales' feature "should be easy". Your team: you + 1 engineer. Objective: deliver the committed scope on date, handle the new demands without destroying stakeholder relationships, and make trade-offs explicit with numbers. Constraints: contract SOW covers support intents only; quote generation touches pricing systems (new data, new risk); security review is genuinely required for the new data access.

## Clarifying questions (answers I would proceed on)

- What does the SOW actually commit? *Support agent, 12 intents, launch week 8, success = containment + CSAT gates.*
- Why does Sales want quotes now? *Quarter-end pressure; reps spend ~6 hrs/week on quotes. Real pain, wrong vehicle.*
- Security review scope? *New pricing-data access triggers review; support scope already approved.*
- Who can trade scope vs date? *Sponsor + vendor account lead jointly; FDE recommends with evidence.*

## Structure

Protect the committed launch; quantify each new demand (effort, risk, dependency); offer sequenced options (phase 2 with dates) rather than refusals; surface the vendor PM's promise and resolve it internally, not in front of the customer. Scope creep is a prioritisation conversation wearing a technical costume.

## Diagram

```text
Committed support launch (3 wks left, 6 eng-weeks)
      vs quote generation demand (4-6 wks + security review)
      -> sizing exhibit -> steering decision (minuted)
      -> protect launch date, gates intact
      -> phase 2: discovery sprint week 7,
         security review pre-registered
      -> interim: draft quote emails from rep numbers
```

## Quantified model solution

### Demand sizing exhibit

| Demand | Effort | Dependencies/risk | Impact if forced into week 8 |
|---|---|---|---|
| Quote generation | 4–6 weeks: pricing API integration, discount-authority rules, quote eval set | Security review for pricing data (3–4 wks), financial-error risk | Launch slips 4+ weeks OR support quality gates cut |
| Security re-review (support scope) | 1 week evidence pack | Already-approved data flows; new reviewer | Manageable in parallel |
| Committed support launch | 3 weeks remaining: eval, canary, training | None new | On date, gates intact |

```
Capacity: 2 engineers x 3 weeks = 6 engineer-weeks
Remaining committed work: eval hardening 2, canary/rollout 2,
  training/runbook 1, buffer 1 = 6. Zero slack for quote generation.
Quote value estimate: 140 reps x 6 hrs/week x $55/hr = $46k/week
  capacity; even 50% automation = $23k/week — worth a phase 2,
  not worth breaking the support launch and its $180k/month
  containment value (assumed from SOW business case).
```

### Negotiation plan

1. **Sponsor first (VP Support):** confirm launch protection; agree joint message that quote generation is phase 2 with a start date, not a rejection.
2. **Sales head:** validate pain with their numbers, show sizing exhibit, offer phase-2 discovery sprint in week 7 (pricing data audit, eval design) so momentum is real; interim win: agent drafts quote *emails* from rep-provided numbers (no pricing-system access, inside current approval).
3. **Security:** evidence pack for support scope within the week; register quote-generation review early so phase 2 is not blocked later.
4. **Vendor PM:** private alignment — promises to customer stakeholders route through FDE/account lead; repair by PM joining the phase-2 commitment call.

Decision forum: 45-min steering with sponsor, Sales, Security, account lead; one-page options exhibit (launch on date + phase 2 vs slip launch for quotes), recommendation stated, decision minuted. If Sales insists on slip, sponsor owns the trade explicitly — FDE does not silently absorb it.

**Recommendation:** protect week-8 support launch; phase-2 quote generation with discovery starting week 7 and security review pre-registered; interim email-drafting win for Sales.

## Two alternates, when each wins

- **Absorb quote generation, slip launch.** Wins if quote value dwarfs support value and sponsor agrees the date is soft. Loses here: board-visible launch date, SOW gates, and pricing-risk review cannot be compressed safely.
- **Hard refusal citing SOW.** Wins when demand is frivolous or bad-faith. Loses here: Sales pain is real ($46k/week), refusal without a path creates an internal opponent for renewal.

## Scaling

Multi-stakeholder scope pressure grows with deployment success — every adjacent team wants in. Standing mechanisms: phase roadmap with entry criteria, intake sizing template (effort/dependencies/risk/value), steering cadence, and a public "not now, because" list. FDE credibility compounds when dates are kept.

## Deployment — AWS / Google Cloud / Azure

| Concern | AWS | Google Cloud | Azure |
|---|---|---|---|
| Pricing-system access (phase 2) | PrivateLink, IAM-scoped tools | VPC-SC, IAM | Private Link, Entra ID |
| Feature flags for phased scope | AppConfig | Remote Config | App Configuration |
| Audit evidence | CloudTrail exports | Audit Logs | Azure Monitor/Purview |

Cloud is not the constraint; sequencing, approvals and stakeholder alignment are.

## Traps

- Saying yes in the room to keep harmony; the slip arrives later with interest.
- Letting the vendor PM's promise become your commitment without internal repair.
- Treating Security as obstruction; their review protects the launch too.
- No written decision; verbal agreements reinterpret themselves by week 7.
- Phase 2 promised without discovery/security pre-work; it becomes the next creep crisis.
- Sacrificing eval/canary buffer to absorb scope; quality gates are not slack.

## Follow-ups, with answers

**Sales head escalates to COO?** Steering exhibit goes up with sponsor; numbers ($180k/month support value vs slip) usually settle it; FDE stays factual, not political.
**Sponsor wavers on date?** Present options with consequences; if they choose slip, re-plan openly with new gates — owned trade, not silent creep.
**Security review expands to support scope re-approval?** Evidence pack + architecture walkthrough; escalate via sponsor if timeline threatens launch, with risk statement.
**Quote discovery reveals pricing data is a mess?** Phase-2 scope becomes data-readiness first; Sales gets honest timeline instead of a broken agent.
**Team morale under pressure?** Protect buffer, celebrate launch milestone, rotate stakeholder-facing load.

## Rubric

- Demands sized in effort/dependency/risk/value — 25 pts
- Committed launch protected with sequenced phase 2 — 20 pts
- Stakeholder plan per party incl. internal PM repair — 20 pts
- Written decision via steering forum — 15 pts
- Interim win offered instead of bare refusal — 20 pts

## 60–90 second closing

"Week five of eight, capacity is exactly six engineer-weeks and committed work is six — there is no slack to absorb quote generation, which needs pricing integration and a security review, four to six weeks on its own. Sales' pain is real, about $46k a week in rep time, so the answer is sequencing, not refusal: support launches on date protecting $180k a month in containment value, quote discovery starts week seven, security review is pre-registered, and Sales gets quote-email drafting inside current approvals as an interim win. One steering meeting, one options page, decision minuted."
