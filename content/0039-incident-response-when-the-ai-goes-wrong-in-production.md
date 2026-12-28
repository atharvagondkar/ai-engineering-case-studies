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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: scope uncertainty drives money and disclosure

The scoping estimate $77{,}000 \times 11\% \approx 8{,}500$ affected users carries sampling uncertainty that should be stated, not hidden: at $n=600$ and $\hat{p}=0.11$, the standard error is $\sqrt{0.11 \times 0.89/600} \approx 1.3$ points, so the $95\%$ interval is roughly $8.5\%$–$13.5\%$, i.e. $6{,}500$–$10{,}400$ affected users. Notification lists should use the log-identified population, but the regulator statement and refund reserve must be sized to the interval's top, not the point estimate. Duration is the biggest multiplier: had the Friday release run a full week before detection instead of $72$ hours, fee/rate conversations rise to $\sim 196$k and affected users to $\sim 21{,}600$ at the same $11\%$ rate; had the wrong-policy rate been $25\%$ (a more confident hallucination), affected users reach $\sim 19{,}000$ in the same $72$ hours. Remediation cost scales with the acted-upon fraction: $640$ of $8{,}500$ ($\sim 7.5\%$) at $\$38$ average is $\sim \$24$k reserve, but if honouring the invented waiver means waiving fees for a year rather than refunding once, per-user cost could be $5$–$10\times$ higher and the reserve becomes $\$120$–$240$k — a finance decision that must be made with legal before the proactive notice promises anything. Containment scope flips on reproduction breadth: fee/rate intents are $7\%$ of $400$k daily conversations ($28$k/day), containable with templates plus human handoff; if sampling shows wrong answers above $2\%$ in adjacent intents (payments, account opening), intent-level safe-mode is no longer credible and full safe-mode, despite pushing users toward phone capacity of only $\sim 60$k/day, becomes the lesser harm. Detection lag is the meta-variable: every extra day at $11\%$ of $28$k fee/rate conversations adds $\sim 3{,}100$ affected users, which prices investment in automated wrong-claim monitoring directly.

$$
\hat{N}_{\text{affected}} = 77{,}000 \times 0.11 \approx 8{,}500, \qquad 95\%\ \text{CI} \approx [6{,}500,\ 10{,}400]
$$

### Failure drill: the second screenshot, in another language

Pre-mortem within the incident: while English fee/rate intents are in safe-mode, the same draft document grounds wrong answers in Spanish, and a second screenshot wave lands before the first statement is approved. Detection: wrong-claim sampling stratified by intent×language, not pooled; numeric-claim verifier block rate (rates/fees not matching retrieved sources) alerting above $0.5\%$ of regulated-intent answers; support-ticket tagging for fee/rate themes with hourly counts versus baseline; and social-listening escalation to the incident commander, since screenshots were the original detector. Rollback/containment: safe-mode applies per intent×language cell, the draft document is purged from every surface sharing the index (search, email drafts, agent assist — not just the assistant), index alias swaps to the pre-Sunday snapshot if purge verification fails, and re-enable requires the $300$-case adversarial eval at $\ge 99\%$ plus $24$ hours of shadow below $0.5\%$ wrong-policy rate in each language separately.

### 30-60-90 operating plan

Days 0–30 (Incident commander + AI eng lead): post-incident review within 5 days, source allowlist and document-classification gate in ingestion, strict grounding and numeric verifier for regulated intents; gates are eval set containing this incident passing in the release pipeline and proactive correction sent to the full affected list. Days 31–60 (Platform/SRE + Compliance): automated sampling and judge-based wrong-claim monitoring on regulated intents, safe-mode pre-built per intent×language; gates are detection drill (seeded wrong policy) alerting within 1 hour and scoping query producing an affected-user estimate within 2 hours. Days 61–90 (Product + Legal/Comms): staged re-enable complete, refund/honouring programme closed out, regulator follow-up pack delivered; gates are wrong-policy rate $<0.5\%$ sustained in production sampling, support contacts on the topic back to baseline, and every post-incident action closed with a named owner or explicitly re-dated. The incident is over when monitoring would catch its recurrence, not when the screenshots stop.

### Sources

- [Postmortem culture, Google SRE Book](https://sre.google/sre-book/postmortem-culture/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- Containment within the hour, intent-level safe-mode — 25 pts
- Log-based scoping with sampling maths and remediation sizing — 25 pts
- Root cause across ingestion+prompt+grounding, not "the model" — 20 pts
- Re-enable criteria eval-gated — 15 pts
- Communication honesty and regulator readiness — 15 pts

## 60–90 second closing

"Screenshots at 09:12, incident declared by 09:25, and by 10:00 fee and rate intents are in safe-mode — grounded templates plus human handoff — while the other 93% of traffic stays live. Scoping from release-tagged logs: about 77,000 fee/rate conversations since Friday, an 11% wrong-policy rate in sampled answers, roughly 8,500 affected users and 640 who acted. They get proactive correction today and refunds where due. Root cause was a draft policy document in Sunday's index rebuild plus loosened grounding; fixes are a source allowlist, strict citation for regulated intents, a numeric-claim verifier, and this incident in the release eval gate before re-enable."
