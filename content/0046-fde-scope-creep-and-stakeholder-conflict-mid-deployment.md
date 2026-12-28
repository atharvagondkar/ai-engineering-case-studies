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

## Deep dive — sensitivity, failure drills and operating plan

### Where the sequencing argument breaks

Capacity is the hard wall: $2$ engineers $\times 3$ weeks $=6$ engineer-weeks, committed work is exactly $6$, and quote generation needs $4$–$6$ weeks plus a $3$–$4$ week security review for pricing data. Sensitivity analysis should attack each number the steering group will challenge. If quote generation were genuinely $2$ weeks — pricing API already documented, discount rules simple — and security review could run in parallel inside existing approvals, absorbing it by trimming the $1$-week buffer and deferring training polish becomes arguable. The exhibit must show why that is not the case: discount-authority rules and a quote eval set are not optional extras, because a wrong quote is a financial commitment. Value sensitivity runs the other way. Sales pain is $140$ reps $\times 6$ hours/week $\times \$55 = \$46{,}200$/week; even $50\%$ automation is about $\$23{,}000$/week. Support containment is worth an assumed $\$180{,}000$/month, roughly $\$41{,}500$/week. If quote automation could credibly capture $80\%$ of rep time — $\$37{,}000$/week — and the support launch date were soft, slipping starts to win on arithmetic. The flip condition can be stated cleanly:

$$\text{slip if } V_{\text{quote}} \times \Delta t > V_{\text{support}} \times \Delta t + C_{\text{credibility}},$$

where $\Delta t$ is the delay and $C_{\text{credibility}}$ prices a missed board-visible date and SOW gates. With the case numbers, four weeks of delay forgoes about $\$166{,}000$ of support value to gain earlier quote value that phase-2 sequencing only postpones, not destroys — that asymmetry is the argument. If reps actually spend $2$ hours a week on quotes, not $6$, quote value falls to about $\$15{,}400$/week gross and even phase 2 should be re-scoped. Measuring rep time in the week-7 discovery sprint is therefore not bureaucracy; it is the number the whole trade rests on.

### Drill: the interim email drafter starts inventing prices

Pre-mortem: the interim win — drafting quote emails from rep-provided numbers — drifts. A rep pastes partial numbers, the agent helpfully completes a total, and a customer receives a price nobody approved. Detection: numeric-consistency checking that every figure in a drafted email appears verbatim in the rep's input, blocking send on mismatch; sampling of $50$ drafts weekly by sales operations, with any invented figure treated as a severity-two incident; and a hard product rule that the drafter has no pricing-system access, verified by tool-permission tests in CI. Rollback: disable the drafting feature flag, notify affected reps, identify sent emails containing unverifiable figures from logs, and let Sales leadership decide customer corrections. Re-enable only with the numeric verifier enforced server-side, not as a prompt instruction. This drill matters because interim wins are where scope creep re-enters wearing a helpful disguise; the boundary — rep numbers in, formatting out, no pricing access — is exactly what security approved.

### 30-60-90 across the launch boundary

**Days 0–30 (owner: FDE).** Protect the week-8 launch: eval hardening, canary, training, runbook, with the $1$-week buffer defended in steering. In parallel, week-7 quote discovery sprint measures actual rep quote time, audits pricing data quality, and pre-registers the security review. Gate: launch gates — containment and CSAT — met without borrowing buffer silently; any buffer consumption reported weekly. **Days 31–60 (owner: sponsor, VP Support, with Head of Sales).** Support agent in production; quote phase 2 scoped from discovery evidence, with eval design for discount rules and a security review already in flight rather than starting cold. Gate: written phase-2 scope, date, and success metric signed by both executives, so the earlier conflict does not replay. **Days 61–90 (owner: vendor account lead).** Build quote generation behind feature flags with pricing-tool permissions scoped per rep authority; canary to one sales region. Gate: quote accuracy on a judged set, zero unauthorised-discount quotes in shadow, and support metrics holding while attention shifts. The quarter ends with both launches owned, sequenced, and measured — and a steering cadence that makes the next demand a sizing exercise instead of a crisis.

### Sources

- [The Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- Demands sized in effort/dependency/risk/value — 25 pts
- Committed launch protected with sequenced phase 2 — 20 pts
- Stakeholder plan per party incl. internal PM repair — 20 pts
- Written decision via steering forum — 15 pts
- Interim win offered instead of bare refusal — 20 pts

## 60–90 second closing

"Week five of eight, capacity is exactly six engineer-weeks and committed work is six — there is no slack to absorb quote generation, which needs pricing integration and a security review, four to six weeks on its own. Sales' pain is real, about $46k a week in rep time, so the answer is sequencing, not refusal: support launches on date protecting $180k a month in containment value, quote discovery starts week seven, security review is pre-registered, and Sales gets quote-email drafting inside current approvals as an interim win. One steering meeting, one options page, decision minuted."
