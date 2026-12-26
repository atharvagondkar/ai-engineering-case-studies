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

## Rubric

- Adoption funnel segmented with friction quantified — 25 pts
- Workflow embedding over feature/training fixes — 20 pts
- Drill-based handover acceptance, paired operations — 25 pts
- Named ownership/RACI and renewal metrics agreed — 15 pts
- Value maths tied to WAU — 15 pts

## 60–90 second closing

"The system is green and adoption is 31% — renewal follows usage, so we diagnose the funnel: 38% never tried, 19% churned after a failed first task, and the agent lives in the wrong tab. Fixes are workflow embedding in the EHR sidebar, first-task success on the two failing form types, and peak latency under 3.5 seconds, plus champions and manager dashboards. Handover is paired operations over four weeks ending with the customer running an incident drill and a release solo. At 65% weekly usage, hours saved double to about 655 a week — that trend is the renewal case."
