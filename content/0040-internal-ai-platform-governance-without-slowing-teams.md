---
title: Internal AI Platform: Governance Without Slowing Teams
group: AI Engineering Cases
order: 40
---
# Internal AI Platform: Governance Without Slowing Teams

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A 15,000-employee company has **47 teams** building LLM features. Each team picks its own vendor, prompts live in code, nobody can answer "what AI is customer-facing, what data does it touch, what does it cost?" Two near-misses: a team nearly shipped PII to a non-approved vendor; another's agent had write access to production CRM. Objective: a platform + governance model that makes the safe path the fast path — teams ship in days, risk is visible and controlled, spend is attributable. Constraints: platform team of 5; product teams will route around anything slow; regulated business units need stricter controls than internal tools.

## Clarifying questions (answers I would proceed on)

- Risk tiers? *Internal productivity / customer-facing read-only / customer-facing with actions / regulated decisions.*
- Current spend and sprawl? *Assumed $410k/month across 9 vendors, 30% unattributed.*
- What must never happen? *PII to non-approved vendors, agents with unscoped write access, unlogged customer-facing AI.*
- Team skill spread? *Most teams are product engineers, not ML specialists.*

## Structure

Paved-road platform (gateway, eval, observability, guardrails as defaults) + risk-tiered governance (light for internal, strict for regulated) + automated policy enforcement in the gateway/CI, not review boards. Governance that requires meetings loses to deadlines; governance encoded in defaults wins.

## Diagram

```text
47 teams -> model gateway (allowlist/PII/budgets)
      -> prompt/release registry + eval harness (CI gates)
      -> observability: cost/quality/latency per team
      -> agent tool registry (scoped write approvals)
Risk tiers 0-3 set controls + time-to-ship
Egress policy: gateway is only path to vendors
```

## Quantified model solution

### Platform exhibit

| Component | What teams get | Governance embedded |
|---|---|---|
| Model gateway | One API, all approved models/vendors, routing, caching | Vendor allowlist, PII scan, region pinning, per-team budgets/rate limits |
| Prompt/release registry | Versioned prompts, eval gates, canary/rollback | No unversioned customer-facing change |
| Eval harness | Golden-set templates, judge models, CI integration | Tier-based minimum eval bar |
| Observability | Per-team cost/quality/latency dashboards, trace logging | Attribution; audit trail by default |
| Agent tool registry | Approved tools with scoped permissions, sandboxing | Write actions need approval tier + human-in-loop option |
| Data connectors | RAG ingestion with ACL propagation | Classification labels enforced at retrieval |

### Risk-tiered controls

| Tier | Example | Requirements | Time to ship |
|---|---|---|---|
| 0 Internal | Meeting summariser | Gateway use, cost centre | Same day |
| 1 Customer read-only | Help-centre answers | Eval gate, logging, content review | ~1 week |
| 2 Customer actions | Agent updates CRM | Tool scoping, human approval for irreversible actions, red-team | 2–4 weeks |
| 3 Regulated | Credit/claims decisions | Model risk review, bias testing, audit pack, named owner | 6–12 weeks |

Tier is determined by a 10-question classifier in the intake form (data sensitivity, customer exposure, action reversibility, decision impact), self-declared but verified by gateway telemetry: if a tier-0 app starts sending customer PII patterns, the gateway flags reclassification automatically.

### Economics

```
Platform cost     5 engineers + infra ~$95k/month fully loaded
Spend visibility  $410k/month AI spend; gateway caching/routing saves
                  assumed 18% = $74k/month; unattributed 30% -> <2%
Duplication       47 teams x ~3 weeks saved each on auth/eval/logging
                  plumbing = ~2.7 engineer-years/year returned
Risk             2 near-misses/quarter at current sprawl; one PII
                  incident costed at $500k+ (notification, remediation)
Payback           spend savings cover most of platform cost;
                  risk reduction is the real return
```

Adoption strategy matters more than architecture: migrate the 10 highest-spend teams first with hands-on help, publish their before/after (cost, ship time), make gateway the only network path to model vendors (egress policy), and grandfather existing apps with a 90-day migration window. A platform teams must use but hate will be shadow-IT'd; measure developer satisfaction and time-to-first-call (target <1 hour) as platform KPIs.

**Recommendation:** gateway + registry + observability in quarter 1, eval harness + tool registry in quarter 2; tiered governance encoded in gateway/CI; adoption via migration help and egress enforcement, in that order.

## Two alternates, when each wins

- **Central AI team builds everything.** Wins in small companies or when AI is the core product. Loses at 47 teams: queue becomes the bottleneck, domain knowledge sits with product teams, shadow AI flourishes.
- **Pure guidelines, no platform** (policy docs + review board). Wins when AI use is minimal and low-risk. Loses here: unenforceable, invisible spend, and the two near-misses already proved guidelines do not stop PII egress.

## Scaling

At 10x teams, platform becomes product: self-service onboarding, paved-road templates per use-case archetype (RAG, extraction, agent), policy-as-code with simulation before enforcement. Governance scales by automation (continuous compliance checks on live telemetry) rather than headcount; human review concentrates on tier-3 and on policy design itself.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Gateway | API Gateway + Bedrock | Apigee + Vertex AI | APIM + Azure OpenAI |
| Policy enforcement | SCPs, IAM, VPC egress controls | Org policies, VPC-SC | Azure Policy, Private Link |
| Observability | CloudWatch, Cost Explorer tags | Cloud Monitoring, billing export | Azure Monitor, Cost Management |
| Eval/registry | SageMaker Model Registry + custom | Vertex Model Registry | AI Foundry + ML registry |

Multi-cloud reality: gateway abstracts vendors; identity (SSO/SCIM) and cost attribution must span clouds from day one.

## Traps

- Review board as the control: slow, bypassed, and blind to runtime behaviour.
- Platform built for the platform team's elegance, not teams' time-to-first-call.
- One-size governance: tier-0 internal tools strangled, tier-3 under-controlled.
- Budgets without alerts: teams discover overspend at month-end; soft alerts at 50/80/100%.
- Agent write-access granted by default in tool registry; scope per action, expire grants.
- Eval bar set once and never raised as models/traffic change.
- Success measured by platform features shipped, not team adoption and incidents avoided.

## Follow-ups, with answers

**Team refuses to migrate, deadline pressure?** 90-day window, migration pairing offered, then egress policy ends direct vendor access. Executive sponsor owns exceptions, time-boxed and logged.
**Gateway becomes bottleneck/SPOF?** Multi-AZ, stateless, cached config; SLO 99.95% with error budget; direct-vendor break-glass path alarmed and audited.
**How do you classify a borderline app?** Classifier plus telemetry verification; when in doubt tier up for customer-facing, with a fast appeal path measured in days.
**Regulated unit wants its own stack?** Allowed if it meets the same control evidence (logging, eval, egress) via federation; governance is about evidence, not uniformity.
**Prove platform value to CFO?** Spend attribution, unit-cost trend per team, duplication hours returned, incident/near-miss rate — quarterly, against pre-platform baseline.

## Rubric

- Paved-road platform with governance in defaults — 25 pts
- Risk tiers with differentiated controls and ship times — 20 pts
- Economics: platform cost vs savings/duplication/risk — 20 pts
- Adoption strategy and anti-shadow-IT enforcement — 20 pts
- Telemetry-verified classification, not self-declaration alone — 15 pts

## 60–90 second closing

"Forty-seven teams, nine vendors, $410k a month with 30% unattributed and two near-misses — guidelines will not fix that, and a central team becomes the queue. We build a paved road: one gateway with vendor allowlists, PII scanning and budgets built in; versioned prompts with eval gates; observability and cost attribution by default. Governance is risk-tiered — internal tools ship same-day, regulated decisions get model-risk review — and enforced by the gateway and CI, not meetings. Migrate the top-spend teams first, then close direct vendor egress. Caching and routing savings cover most of the platform cost, duplication and risk reduction close the gap; the real return is that the safe path is the fast path."
