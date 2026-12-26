---
title: Incident Response When the AI Goes Wrong in Production
group: AI Engineering Cases
order: 39
---
# Incident Response When the AI Goes Wrong in Production

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

At 09:12 on a Monday, social media screenshots show your banking assistant **inventing a fee waiver policy** and quoting a wrong interest rate. Traffic is 400k conversations/day. Support tickets are spiking; a regulator may ask questions. You are the AI engineering lead. Objective: contain harm within 1 hour, establish scope (how many users got wrong answers, since when), communicate honestly, fix root cause, and prevent recurrence — without shutting down a channel customers depend on. Constraints: answers are probabilistic and personalised; there is no single "bug" to patch; legal/comms must approve external statements.

## Clarifying questions (answers I would proceed on)

- Is harm ongoing or historical? *Assume ongoing: the behaviour reproduces now.*
- What changed recently? *Prompt release Friday; retrieval index rebuilt Sunday; provider model version pinned.*
- Can we identify affected users? *Conversation logs with release ID and retrieved chunks exist (if not, that is finding #1).*
- Kill-switch options? *Feature flag to safe-mode (FAQ-only + human handoff) exists; full shutdown possible.*

## Structure

Contain first (stop the bleeding), scope second (logs, not vibes), communicate third (users, support, regulator), root-cause fourth, prevent fifth. AI incidents differ from software incidents: failure is statistical, reproduction is fuzzy, and "fixed" needs an eval, not a unit test.

## Diagram

```text
09:12 screenshots -> declare SEV-2, freeze releases
      -> reproduce -> safe-mode fee/rate intents only
      -> scope from logs: sample 600 -> affected estimate
      -> root cause: draft doc + loose grounding
      -> fix: purge, allowlist, strict grounding, verifier
      -> eval gate + shadow 24h -> staged re-enable
```

## Quantified model solution

### First hour: containment timeline

| Time | Action | Owner |
|---|---|---|
| 09:12–09:25 | Declare incident, severity SEV-2 (financial misinformation, no data breach); freeze releases | Incident commander |
| 09:25–09:40 | Reproduce with screenshot prompts + variants; check release/index change log | AI eng |
| 09:40–10:00 | Flip to safe-mode for fee/rate intents: retrieval-grounded template answers + human handoff; other intents stay live | AI eng + product |
| 10:00–10:15 | Support macro + in-app banner drafted with legal/comms; proactive notice list built from logs | Comms/support |

Safe-mode by intent, not full shutdown: fee/rate questions are ~7% of traffic (28k conversations/day); containing those stops harm while preserving service for the other 93%. If reproduction shows broader hallucination, escalate to full safe-mode — decision point at 10:00 with data.

### Scoping from logs

```
Conversations since Friday release (72h)      ~1.1M
Fee/rate intent share 7%                      ~77k
Sample 600 fee/rate answers, human-judge      wrong-policy rate 11% (hypothetical)
Estimated affected                            77k x 11% ≈ 8,500 users
Of those, acted (opened account/paid fee)?    join with product events -> ~640
Remediation: proactive correction to 8,500; fee refunds/rate honouring
             review for 640; cost reserve = 640 x avg $38 = ~$24k + ops
```

Scope numbers drive everything: notification list, regulator disclosure, refund reserve. Sampling with confidence intervals (±2.5 points at n=600) beats asserting precision you do not have.

### Root cause (hypothetical finding)

Sunday's index rebuild ingested a *draft* internal policy document (marked do-not-publish) that described a proposed fee waiver; Friday's prompt change loosened grounding ("be helpful, summarise policy") reducing citation strictness. Neither alone caused it: draft doc + loose grounding + no source-allowlist on the index. Fix stack: (1) purge draft doc, add source allowlist + document classification gate in ingestion; (2) restore strict grounding for regulated intents — answer only from retrieved approved sources, cite, else hand off; (3) add fee/rate adversarial eval set (300 cases incl. this incident) to release gate; (4) numeric-claim verifier: rates/fees in answers must match retrieved source values exactly or the answer is blocked.

Re-enable criteria: eval set pass ≥99% on regulated intents, shadow mode 24h with judge + human sampling showing wrong-policy rate <0.5%, staged re-enable 10%→100% with auto-rollback armed.

**Recommendation:** intent-level safe-mode within the hour, log-based scoping by noon, proactive correction to affected users same day, fix stack shipped through the normal release pipeline (expedited lane), post-incident review within 5 days with eval/ingestion changes as tracked actions.

## Two alternates, when each wins

- **Full shutdown of the assistant.** Wins if harm is unbounded (data leak, discriminatory outputs, safety) or scoping is impossible because logging is absent. Loses here: 400k daily users pushed to phone queues (capacity ~60k/day) creates a second incident.
- **Silent fix, no proactive notice.** Wins almost never in regulated contexts; it converts a quality incident into a trust/regulatory incident when screenshots surface. Only defensible if scoping proves zero user impact.

## Scaling

Incident load scales with traffic: at 10x, sampling/judging must be automated (judge model + human audit of judge), safe-mode must be pre-built per intent, and notification pipelines must handle 100k+ corrections. The standing investment is observability: per-release logs, retrieved-chunk capture, and intent classification on every conversation — bought before the incident, priceless during it.

## Deployment — AWS / Google Cloud / Azure

| Capability | AWS | Google Cloud | Azure |
|---|---|---|---|
| Kill-switch/safe-mode flags | AppConfig | Cloud Deploy/remote config | App Configuration |
| Log analytics/scoping | Athena on S3 logs | BigQuery | Log Analytics |
| Alerting | CloudWatch + PagerDuty | Cloud Monitoring | Azure Monitor |
| Index purge/rebuild | OpenSearch alias swap | Vertex Vector Search | Azure AI Search |

Cloud choice is secondary; pre-built safe-mode, release-tagged logs and a rehearsed rollback are the capabilities that matter.

## Traps

- Debugging in production while harm continues; contain by intent first, investigate second.
- Declaring "fixed" after one prompt tweak without an eval set containing the failure.
- Scoping by anecdote (screenshots) instead of log sampling with confidence intervals.
- Comms minimising before scope is known; first statement must survive later facts.
- Blaming the model/provider when ingestion/prompt changes were yours.
- Post-incident actions without owners/dates; recurrence is then scheduled, not prevented.
- Forgetting adjacent surfaces: same index feeds search, email drafts, agent assist — purge everywhere.

## Follow-ups, with answers

**Regulator asks how many customers were misled?** Give the sampled estimate with method and interval, remediation list size, and refund policy — prepared with legal, consistent with user notice.
**Provider model actually changed behaviour?** Pinned versions and drift-probe evals distinguish your change from theirs; if theirs, rollback path is alternate model/region, and contract discussion follows.
**Support team overwhelmed?** Safe-mode deflects regulated intents to templates; surge staffing, macro answers, proactive notice reduces inbound contacts measurably.
**Same failure in another language?** Scope per language; eval set includes translated variants; safe-mode applies per intent×language.
**When do you re-enable fully?** Against pre-agreed criteria (eval ≥99%, shadow wrong-rate <0.5%, staged rollout), not when pressure peaks.

## Rubric

- Containment within the hour, intent-level safe-mode — 25 pts
- Log-based scoping with sampling maths and remediation sizing — 25 pts
- Root cause across ingestion+prompt+grounding, not "the model" — 20 pts
- Re-enable criteria eval-gated — 15 pts
- Communication honesty and regulator readiness — 15 pts

## 60–90 second closing

"Screenshots at 09:12, incident declared by 09:25, and by 10:00 fee and rate intents are in safe-mode — grounded templates plus human handoff — while the other 93% of traffic stays live. Scoping from release-tagged logs: about 77,000 fee/rate conversations since Friday, an 11% wrong-policy rate in sampled answers, roughly 8,500 affected users and 640 who acted. They get proactive correction today and refunds where due. Root cause was a draft policy document in Sunday's index rebuild plus loosened grounding; fixes are a source allowlist, strict citation for regulated intents, a numeric-claim verifier, and this incident in the release eval gate before re-enable."
