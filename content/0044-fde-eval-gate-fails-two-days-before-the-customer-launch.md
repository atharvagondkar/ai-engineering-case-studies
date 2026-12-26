---
title: FDE: Eval Gate Fails Two Days Before the Customer Launch
group: Forward Deployed Engineering
order: 44
---
# FDE: Eval Gate Fails Two Days Before the Customer Launch

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

You are the FDE on a customer-support agent launch: **go-live in 2 days**, executive announcement drafted, training done. The final eval gate fails: resolution quality 86.4% vs 90% required; a specific slice — billing disputes — scores 71%. The customer sponsor pressures: "Launch anyway, fix in production." Your vendor's sales team wants the launch. Objective: protect users and the customer's trust, keep the relationship and the launch momentum, and make a defensible decision with evidence in 48 hours.

## Clarifying questions (answers I would proceed on)

- Is the eval trustworthy? *600 judged cases, human-labelled, refreshed last week; billing slice n=120. Check label quality and judge agreement before trusting or dismissing.*
- What changed since the last passing eval (88.9%, 10 days ago)? *Prompt change for tone; retrieval index refresh; model version pinned.*
- What is the harm profile of billing errors? *Wrong refund promises, incorrect charges explanation — financial harm + regulatory complaint risk.*
- Contractual launch obligations? *Milestone payment tied to go-live date; scope reduction is contractually allowed with sponsor sign-off.*

## Structure

Verify the measurement, localise the failure, quantify launch risk by slice, then offer the sponsor options with consequences — never a binary launch/delay ultimatum. The FDE's job is to make the risk legible and own the recommendation.

## Diagram

```text
Eval gate fails 86.4% vs 90% (billing slice 71%)
      -> 24h diagnosis: draft policy + refund arithmetic
      -> options: A launch all / B phased / C delay all
      -> B: launch non-billing 82% on date
             billing human-routed, agent-drafted replies
      -> fix + fresh 200-case re-eval -> billing re-entry gate
```

## Quantified model solution

### Diagnosis in 24 hours

```
Eval decomposition (hypothetical)
  Overall            86.4% (gate 90%)   n=600, 95% CI ±2.8pt
  Billing disputes   71%               n=120, CI ±8pt
  Other intents      90.1%             n=480
  Billing share of production traffic: 18%
  Expected production quality if launched: 0.18x71 + 0.82x90 ≈ 86.6%
Error analysis of 35 billing failures:
  19 cite superseded refund policy (index refresh ingested draft doc)
  9  correct policy, wrong arithmetic on pro-rated refunds
  7  tone/escalation failures
```

Root causes are fixable and specific: purge draft policy from index + source allowlist (fixes ~19/35), add calculator tool + numeric verifier for refund amounts (fixes ~9/35). Tone prompt change is not the culprit. Re-eval after fixes on the same set plus 200 fresh billing cases to avoid overfitting to the gate set.

### Options exhibit for the sponsor

| Option | Scope | Risk | Commercial |
|---|---|---|---|
| A Launch all | Full scope on date | ~13% of billing conversations wrong; refund-promise errors; complaint spike | Milestone paid; churn risk at renewal |
| **B Phased launch (recommended)** | Launch non-billing intents (82% traffic) on date; billing stays human-routed 1–2 weeks while fixes re-eval | Announcement holds with "phased rollout" framing; billing users see no regression | Milestone renegotiated to phased acceptance |
| C Delay all 2 weeks | Nothing launches | Momentum/training decay; announcement pulled | Milestone slips; sponsor credibility hit |

Expected harm under A: 18% billing × 40k conversations/month × 29% error = ~2,100 wrong billing answers/month, even a third becoming refund disputes at ~$60 handling+goodwill each is ~$42k/month and a regulator-visible pattern. Under B, launch-day value is 82% of scope with quality at gate.

### 48-hour plan

Day 1: verify eval (label audit on 50 cases, judge agreement), error analysis, purge draft doc, ship calculator/verifier behind flag, re-eval. Day 2 morning: sponsor decision meeting with options exhibit; if B, reconfigure routing (billing → human queue with agent-drafted replies for agent-assist), update announcement wording, brief support leads. Launch non-billing with canary + auto-rollback; billing re-entry gate: ≥90% on fresh 200-case set + 1 week shadow.

**Recommendation:** Option B, owned jointly with sponsor; FDE states clearly that launching billing at 71% is a decision they will not sign, with the harm maths on one page.

## Two alternates, when each wins

- **Launch all with enhanced human review of billing answers** (agent drafts, human sends). Wins if review staffing exists for 7,200 billing conversations/month (~6 FTE at 3 min each) and latency tolerance allows. Loses here on staffing; becomes the agent-assist fallback in option B for a subset.
- **Delay everything.** Wins if failure is diffuse across intents (no clean slice to launch) or eval itself is broken and quality is unknown. Loses here because failure is localised and the healthy 82% should not be held hostage.

## Scaling

The pattern generalises: slice-level gates, phased rollout by intent/risk, fresh holdout cases to prevent gate overfitting. At larger scale, eval gates run continuously in CI so failure surfaces weeks before launch, not 48 hours — this incident becomes the argument for that investment.

## Deployment — AWS / Google Cloud / Azure

| Capability | AWS | Google Cloud | Azure |
|---|---|---|---|
| Intent routing/flags | AppConfig + Lambda | Remote Config/Cloud Run | App Configuration |
| Eval harness | Bedrock Evaluations + custom | Vertex AI evaluation | AI Foundry evaluations |
| Index purge/rebuild | OpenSearch alias swap | Vertex Vector Search | Azure AI Search |
| Monitoring | CloudWatch dashboards/alarms | Cloud Monitoring | Azure Monitor |

Cloud mechanics are trivial here; routing by intent and a rehearsed phased-launch config are the enablers.

## Traps

- Launching to protect the milestone; renewal and trust are worth more.
- Dismissing the eval as "too strict" without auditing labels; or trusting it without checking.
- Fixing against the gate set only (overfitting); fresh holdout cases required.
- Framing as vendor vs customer; joint options exhibit keeps sponsor as decision-maker.
- Announcing full launch externally before the decision; comms must match the phased reality.
- No re-entry gate for the held slice; "fix in production" becomes permanent.

## Follow-ups, with answers

**Sponsor overrules and launches billing anyway?** Document recommendation and risk acceptance in writing, maximise guardrails (human review sampling, kill-switch, daily quality reporting), and stay to mitigate. FDE loyalty includes honest records.
**Re-eval after fixes: billing 88%, still below 90%?** Extend human-routed phase, add agent-assist drafting, error-analyse residual; gate is gate.
**Sales escalates internally?** Provide the harm maths and phased option; protecting the customer protects the account.
**Eval labels found noisy (judge agreement 78%)?** Re-label billing slice with two annotators + adjudication within the 48h; decision on cleaned numbers.
**Announcement already sent?** "Phased rollout starting with…" wording; customers forgive phasing, not wrong refund promises.

## Rubric

- Eval verified before acting on it — 15 pts
- Failure localised by slice with root causes — 25 pts
- Options exhibit with quantified harm — 25 pts
- Phased launch preserving date and trust — 20 pts
- Re-entry gate with fresh holdout — 15 pts

## 60–90 second closing

"Two days before launch the gate fails at 86.4% against 90 — but decomposition matters: non-billing intents are at 90.1%, billing disputes at 71%, and error analysis shows a draft refund policy in the index plus arithmetic mistakes. Expected harm from launching billing is about 2,100 wrong answers a month. So we launch the healthy 82% on the announced date, keep billing human-routed with agent-drafted replies, purge the draft document, add a calculator and numeric verifier, and re-enter billing only after 90% on 200 fresh cases plus a shadow week. The sponsor keeps the launch; customers never see the failure."
