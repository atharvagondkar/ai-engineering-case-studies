---
title: FDE: Production Incident at the Customer Site — Agent Giving Wrong Answers
group: Forward Deployed Engineering
order: 45
---
# FDE: Production Incident at the Customer Site — Agent Giving Wrong Answers

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

Three weeks after launch, the customer's support lead escalates: the agent you deployed is **giving wrong delivery-date answers** — screenshots attached, two enterprise clients affected, sponsor asking "can we trust this thing?" You are the FDE on site. Traffic 25k conversations/day. Objective: contain, scope, fix, and restore trust with evidence — in the customer's building, under their incident process, without defensiveness. Constraints: customer owns the data and the customer relationship; your vendor's reputation and renewal are on the line; root cause unknown at escalation time.

## Clarifying questions (answers I would proceed on)

- When did it start? *Check release/index/data changes in last 72h; assume a data pipeline change is suspect until cleared.*
- Scope: which intents/clients? *Delivery-date intent; enterprise segment over-represented in screenshots.*
- Can we safe-mode that intent immediately? *Yes — flag exists from launch runbook.*
- Who communicates to affected clients? *Customer's account team, with our technical input; we do not contact their clients directly.*

## Structure

Contain by intent, scope from logs, root-cause across data/model/prompt/tool layers, fix with eval proof, communicate on a cadence the sponsor sets. Presence matters: be in the room, bring numbers, never blame the customer's data in the first meeting even if it is the customer's data.

## Diagram

```text
Escalation -> safe-mode delivery-date intent (T+30m)
      -> reproduce + pull logs (release/records/tools)
      -> scope: sample 400 -> ~1,450 affected
      -> root cause: ERP timezone shift (+5:30)
      -> fix: tz-normalise + contract test + drift monitor
      -> replay affected -> correction list
      -> eval + shadow + canary re-enable, daily reports
```

## Quantified model solution

### Timeline (first 24 hours)

| Time | Action |
|---|---|
| T+0–30m | Acknowledge in customer's incident channel; declare severity with their IC; safe-mode delivery-date intent (template + human handoff) |
| T+30–90m | Reproduce from screenshots; pull logs: release ID, retrieved records, tool calls for affected conversations |
| T+2h | Scope estimate to sponsor: affected conversations, clients, time window |
| T+4h | Root-cause hypothesis with evidence; fix candidate in staging |
| T+8h | Fix validated on eval + replay of affected conversations; staged re-enable plan |
| T+24h | Written incident summary: impact, cause, fix, prevention, monitoring added |

### Scoping maths (hypothetical)

```
Delivery-date intent share        16% of 25k/day = 4,000/day
Suspect window (pipeline change)  38 hours -> ~6,300 conversations
Sample 400, human-judge wrong date rate 23% (CI ±4pt)
Estimated affected                ~1,450 conversations, ~210 enterprise
Root cause found: ERP export timezone shift (+5:30) after customer
  pipeline change -> dates computed off by one day for orders after
  18:30 UTC; agent faithfully reported wrong source data
```

The agent was "wrong" because its source data shifted — but from the customer's seat, our system gave wrong answers. Fix stack: (1) timezone-normalise ERP timestamps at ingestion with explicit offset handling + contract test on export schema; (2) sanity verifier: delivery dates in the past or >60 days out trigger human handoff; (3) data-drift monitor: distribution of computed delivery offsets alerts on shift >2h; (4) replay affected conversations through fixed pipeline to generate correction list for account teams.

Re-enable: eval set augmented with timezone-boundary cases (150), pass ≥98% on delivery intent, shadow 12h, canary 10% with wrong-answer sampling, then full. Sponsor receives daily quality report for 2 weeks post-incident.

Trust repair specifics: joint incident summary co-signed, prevention actions with owners/dates (ours and theirs, framed as system improvements), office hours with support leads, and a blameless review where the timezone contract test is presented as a shared gap: their pipeline changed, our ingestion trusted it silently.

**Recommendation:** safe-mode fast, scope with sampling, fix data contract + verifier + drift monitor, re-enable against eval, over-communicate for two weeks.

## Two alternates, when each wins

- **Full agent shutdown until root cause proven.** Wins if wrong answers span intents or harm is severe (financial/safety). Loses here: localised intent, safe-mode contains it, shutdown punishes 84% healthy traffic and signals panic.
- **Quiet fix without incident process.** Wins never when enterprise clients already have screenshots; discovery converts a data bug into a trust breach.

## Scaling

At larger deployments the FDE cannot manually sample: automated wrong-answer detection (verifiers, judge sampling), per-intent quality SLOs with paging, and data-contract tests on every customer feed become standard. Incident playbooks per customer (contacts, safe-mode flags, comms templates) are prepared at launch, not improvised.

## Deployment — AWS / Google Cloud / Azure

| Capability | AWS | Google Cloud | Azure |
|---|---|---|---|
| Safe-mode flags | AppConfig | Remote Config | App Configuration |
| Log scoping | Athena/BigQuery-class analytics | BigQuery | Log Analytics |
| Data pipeline tests | Glue Data Quality / custom | Dataplex/data quality | Purview/data quality |
| Alerting | CloudWatch → PagerDuty | Cloud Monitoring | Azure Monitor |

Mechanics are commodity; pre-agreed incident roles and log access in the customer environment are the enablers.

## Traps

- Defending the model ("the agent was correct given data") before containing harm.
- Scoping from screenshots instead of log sampling; enterprise anecdotes skew estimates.
- Fixing the timezone bug without a contract test; the next export change re-breaks it.
- Re-enabling on a spot check instead of eval + shadow + canary.
- Vendor-side comms to customer's clients; account team owns that relationship.
- Incident summary that assigns blame; co-signed system improvements only.

## Follow-ups, with answers

**Sponsor demands shutdown?** Present containment evidence and healthy-intent metrics; offer enhanced monitoring + daily reports; if they still insist, comply gracefully with a re-enable plan — their system, their call.
**Root cause is entirely customer's pipeline?** Still our incident to help fix; prevention framed jointly; contract test protects both sides.
**Affected enterprise client demands explanation?** Support account team with timeline, affected orders list, correction confirmation; FDE available for technical session.
**Wrong answers found in another intent during scoping?** Widen safe-mode, re-scope, update sponsor same day — no surprises later.
**Renewal conversation next month?** Incident handled transparently with prevention evidence usually strengthens it; bring quality trend since fix.

## Rubric

- Containment by intent within 30 minutes — 20 pts
- Log-based scoping with sampling and client impact list — 25 pts
- Root cause to data contract, fix + verifier + drift monitor — 25 pts
- Eval-gated re-enable — 15 pts
- Trust repair: cadence, co-signed summary, no blame — 15 pts

## 60–90 second closing

"Escalation at T-zero, delivery-date intent in safe-mode within thirty minutes, healthy traffic untouched. Log scoping: about 6,300 conversations in the suspect window, 23% wrong in sampled answers, roughly 1,450 affected including 210 enterprise. Root cause was a timezone shift in the ERP export — the agent reported shifted source data faithfully, which is still our problem to fix. We normalise timestamps at ingestion, add a contract test on the export, a sanity verifier on implausible dates, and a drift monitor. Re-enable is eval-gated with timezone-boundary cases, and the sponsor gets daily quality reports for two weeks."
