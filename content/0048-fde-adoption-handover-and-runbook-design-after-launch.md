---
title: FDE: Adoption, Handover and Runbook Design After Launch
group: Forward Deployed Engineering
order: 48
---
# FDE: Adoption, Handover and Runbook Design After Launch

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

Your agent launched 6 weeks ago at a healthcare-services customer (scheduling + intake assistant, 800 staff users). Technical metrics are green, but **weekly active usage is 31%** of target users, the customer team has one part-time admin, and your FDE engagement ends in 4 weeks. Renewal review is in 90 days. Objective: lift adoption to ≥65% WAU, hand over operations the customer can actually run, and leave runbooks/evals that survive your departure. Constraints: no new features promised; customer team capacity ~0.5 FTE; change management is the customer's, influence is yours.

## Clarifying questions (answers I would proceed on)

- Why are non-users not using it? *To segment: unaware, tried-and-failed, workflow mismatch, manager discouragement. Assume mixed; measure before acting.*
- Who owns it after handover? *Named customer owner + admin; if unnamed, that is the first fix.*
- What breaks most often? *Assumed: intake-form template changes, EHR integration token expiry, prompt tweaks by well-meaning staff.*
- Renewal success criteria? *WAU, handling-time saved, quality gates — agree numbers now.*

## Structure

Diagnose adoption by segment, fix the top friction in workflow (not features), build operational muscle through paired runbook drills, and transfer ownership with evidence (customer runs an incident drill and a release without you). Handover is a capability transfer, not a document dump.

## Diagram

```text
800 staff, WAU 31% -> funnel diagnosis
  never tried 38% | churned 19% | occasional 12% | active 31%
Fixes: EHR sidebar embed, top-2 form extraction, peak latency
      manager cascade + champions + feedback loop
Handover: runbooks + drills (customer runs unaided)
  wks1-2 FDE leads -> wk3 customer leads -> wk4 solo
Target WAU >=65% before renewal review (90 days)
```

## Quantified model solution

### Adoption diagnosis (hypothetical funnel)

```
Target users 800; WAU 31% = 248
  Never tried            38% (304) — awareness/manager cascade gap
  Tried once, churned    19% (152) — first-task failure or slow response
  Occasional             12% (96)
  Weekly active          31% (248)
Top friction from interviews/logs:
  - Agent lives in separate tab; intake workflow is in EHR (context switch)
  - First-task success 74%; failures cluster on 2 intake form types
  - Response p95 6.8s during clinic peak
Value at stake: handling-time saving measured 4.2 min/task for actives;
  at 65% WAU (520 users x 18 tasks/week) = 655 hrs/week saved
  vs current 313 hrs/week; renewal case doubles on adoption alone
```

### Adoption plan (4 weeks)

1. **Embed in workflow:** EHR sidebar launch with patient context pre-filled (integration already scoped; prioritise over features). Removes the context switch cited by 61% of churned users.
2. **Fix first-task failure:** top-2 intake form types get template-specific extraction + eval cases; first-task success target ≥88%.
3. **Peak latency:** concurrency pool for clinic hours, cache form templates; p95 target <3.5s.
4. **Manager cascade:** team-lead dashboard (usage, time saved by team), 15-min huddles, champion users per clinic (12 champions, office hours).
5. **Feedback loop in-product:** thumbs + reason codes, weekly triage with customer owner; visible "you asked, we fixed" notes.

### Handover package

| Artifact | Content | Acceptance test |
|---|---|---|
| Runbook: incidents | Safe-mode flags, rollback, escalation contacts, comms templates | Customer admin runs drill unaided |
| Runbook: weekly ops | Eval run, quality sampling, cost/usage report, template-change procedure | Two consecutive weeks run by customer |
| Release procedure | Prompt/model change via eval gate + canary | Customer ships one minor change solo |
| Access/ownership | Named owner, admin, on-call rota, vendor escalation path | Signed RACI |
| Metrics dashboard | WAU, success, latency, cost, quality by segment | Reviewed in renewal prep |

Paired operations: weeks 1–2 FDE leads, customer shadows; week 3 customer leads, FDE shadows; week 4 customer solo, FDE on call. Knowledge gaps found in drills become runbook edits same day.

**Recommendation:** adoption fixes (embed, first-task, latency) plus paired-operations handover with drill-based acceptance; renewal narrative built on WAU and hours saved trend.

## Two alternates, when each wins

- **Extended FDE embed (another quarter).** Wins if customer cannot staff ownership and renewal value justifies cost. Loses as default: dependency deepens, adoption problems get masked by your presence.
- **Documentation-only handover.** Wins for simple, stable deployments with a strong customer team. Loses here: 0.5 FTE admin, adoption fragile, untested runbooks fail at first incident.

## Scaling

Adoption playbook (funnel segmentation, champion network, workflow embedding) and handover drills become reusable FDE assets across customers; per-customer tailoring stays in workflow specifics. At portfolio scale, WAU and handover-readiness scores predict renewal better than technical SLOs — track them.

## Deployment — AWS / Google Cloud / Azure

| Capability | AWS | Google Cloud | Azure |
|---|---|---|---|
| Usage/quality dashboards | QuickSight/CloudWatch | Looker Studio/BigQuery | Power BI/Azure Monitor |
| Flags/rollback | AppConfig | Remote Config | App Configuration |
| EHR integration | HealthLake/FHIR APIs | Healthcare API | Health Data Services |
| Alerting | CloudWatch → PagerDuty | Cloud Monitoring | Azure Monitor |

Tooling is secondary; named ownership, drills and adoption metrics are the deliverables.

## Traps

- Declaring success on technical SLOs while WAU flatlines; renewal follows usage.
- Training sessions as adoption strategy; workflow embedding beats webinars.
- Runbooks written but never drilled; first incident exposes every gap.
- Handover to a team, not a named owner; diffusion of responsibility.
- FDE keeps fixing things in final weeks, hiding customer's capability gaps.
- No agreed renewal metrics; 90-day review becomes opinion contest.

## Follow-ups, with answers

**WAU rises to 52%, short of 65%?** Segment remaining non-users; if workflow mismatch dominates, scope phase-2 integration; renewal case uses trend + hours saved, honestly.
**Customer owner leaves mid-handover?** RACI backup named from day one; drills recorded; sponsor escalation for replacement within a week.
**Admin makes a bad prompt change after handover?** Eval gate + canary + rollback in release procedure; change log reviewed weekly for first month.
**Champions burn out?** Rotate, recognise in team metrics, cap office hours; champions are volunteers with day jobs.
**Renewal asks for discount due to low adoption?** Counter with measured hours saved and adoption trend; offer success-plan milestones instead of price cuts.

## Deep dive — sensitivity, failure drills and operating plan

### Adoption maths: which segment actually carries the renewal?

The funnel is $800$ staff: $304$ never tried, $152$ churned, $96$ occasional, $248$ weekly active ($31\%$). Reaching $65\%$ means $520$ weekly users, a gain of $272$. Sensitivity by segment shows where effort pays. Converting half the never-tried group adds $152$ users; converting half the churned adds only $76$, but churned users are cheaper to win if first-task failure is fixed, because they already know the tool exists. Value per active user is $18$ tasks/week $\times 4.2$ minutes saved $=75.6$ minutes weekly, so

$$V_{\text{week}} = \frac{\text{WAU} \times 18 \times 4.2}{60}\ \text{hours},$$

giving about $313$ hours at $248$ users and $655$ at $520$. Stress the inputs: if tasks per user are really $10$, not $18$, the $65\%$ prize falls to about $364$ hours/week and the renewal case needs quality or intake-cycle arguments alongside. If time saved is $2.5$ minutes rather than $4.2$ — measured on enthusiasts, who may be faster anyway — value at target drops to roughly $390$ hours. The flip point for strategy: if first-task success rises from $74\%$ to $\geq 88\%$ and p95 latency falls below $3.5$ seconds yet WAU stalls near $40\%$, friction was not the binding constraint; manager discouragement or workflow mismatch is, and more engineering is the wrong spend compared with clinic-level change management or a phase-2 integration. Conversely, if the EHR sidebar embed alone converts churned users at high rate, the $61\%$ context-switch complaint was the whole story and champions matter less than placement. Segment-level WAU, not the blended number, tells you which world you are in.

### Drill: handover succeeds on paper, the token expires on a Monday

Pre-mortem: two weeks after FDE departure, the EHR integration token expires during clinic peak; the sidebar assistant fails, staff revert to manual intake, and the part-time admin cannot find the rotation procedure. Detection: synthetic intake task run every $15$ minutes through the real EHR integration, paging the customer admin and vendor escalation path after two consecutive failures; token-expiry monitoring alerting at $14$, $7$, and $2$ days before expiry, because expiry is a calendar event, not a surprise; and WAU dashboard reviewed weekly, where a drop of more than $5$ points week over week triggers investigation before renewal metrics absorb the damage. Rollback and recovery: admin follows the runbook's token-rotation steps — drilled, not just documented — while safe-mode messaging in the sidebar tells staff the assistant is down and manual intake applies, rather than leaving a spinning panel. If rotation fails within one hour, vendor escalation engages under the agreed path. The post-incident check is whether the customer team executed unaided; if the FDE had to rescue, handover acceptance was premature and paired operations resume for the specific gap.

### 30-60-90 toward the renewal review

**Days 0–30 (owner: FDE with customer owner).** Ship EHR sidebar embed, top-2 form extraction fixes, and peak-latency work; launch manager dashboards and $12$ champions. Paired operations: FDE leads weeks 1–2, customer leads week 3, customer solo week 4. Gates: first-task success $\geq 88\%$, p95 $<3.5$ seconds at clinic peak, WAU trending through $45\%$. **Days 31–60 (owner: customer owner, admin running weekly ops).** Two consecutive weekly-ops cycles — eval run, quality sampling, cost report — executed by the customer; one minor prompt or template change shipped solo through eval gate and canary. Gate: incident drill run unaided, WAU at or above $55\%$ or a segmented explanation of the shortfall with a phase-2 proposal. **Days 61–90 (owner: sponsor preparing renewal).** Renewal narrative built on WAU trend and hours saved at observed, not assumed, task rates; RACI signed with named backup owner; champion rotation to prevent burnout. Gate: WAU $\geq 65\%$ or an honest trend-plus-value case. The engagement ends when capability has demonstrably transferred, which is a stricter test than documents delivered.

### Sources

- [HL7 FHIR](https://www.hl7.org/fhir/)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)

## Rubric

- Adoption funnel segmented with friction quantified — 25 pts
- Workflow embedding over feature/training fixes — 20 pts
- Drill-based handover acceptance, paired operations — 25 pts
- Named ownership/RACI and renewal metrics agreed — 15 pts
- Value maths tied to WAU — 15 pts

## 60–90 second closing

"The system is green and adoption is 31% — renewal follows usage, so we diagnose the funnel: 38% never tried, 19% churned after a failed first task, and the agent lives in the wrong tab. Fixes are workflow embedding in the EHR sidebar, first-task success on the two failing form types, and peak latency under 3.5 seconds, plus champions and manager dashboards. Handover is paired operations over four weeks ending with the customer running an incident drill and a release solo. At 65% weekly usage, hours saved double to about 655 a week — that trend is the renewal case."
