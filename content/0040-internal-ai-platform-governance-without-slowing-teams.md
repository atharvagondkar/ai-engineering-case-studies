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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: savings cover most of the platform, adoption covers the rest

The platform costs $\sim \$95$k/month; gateway caching/routing saving $18\%$ of $\$410$k/month spend is $\$74$k, leaving a $\$21$k/month gap that duplication and risk must close. The break-even saving rate on spend alone is $95/410 \approx 23.2\%$: if routing to cheaper models and caching deliver $25\%$, the platform pays for itself in cash; if they deliver only $10\%$ ($\$41$k), the case rests entirely on the $\sim 2.7$ engineer-years/year of duplicated plumbing returned and on avoiding one $\$500$k PII incident — at two near-misses per quarter, even a $10\%$ annual conversion probability to a real incident is $\$50$k/year expected value, which does not close a $\$54$k/month gap by itself. Adoption is the sharper sensitivity: savings and attribution scale with migrated spend, so if only the top-10 teams migrate and they represent, say, $55\%$ of spend, realised savings fall to $\sim \$41$k/month and unattributed spend stays near $13\%$, not $<2\%$. Egress enforcement after the 90-day window is therefore an economic control, not just a security one. Team count cuts both ways: at $47$ teams the $5$-person platform team must support $\sim 9$ teams each, feasible only if time-to-first-call is genuinely under an hour and templates exist for RAG/extraction/agent archetypes; if onboarding needs a week of pairing per team, the queue the platform was built to abolish re-forms inside the platform team. Risk-tier mix matters too: if $30\%$ of the $47$ teams turn out to be tier 2–3 rather than mostly tier 0–1, review and red-team capacity, not gateway throughput, becomes the bottleneck and ship times in the tier table slip. Conversely, if AI spend doubles to $\$820$k/month, the same $18\%$ saving is $\$148$k and the platform is unambiguously cash-positive — the governance argument gets easier as sprawl grows, which is an argument for building before it does.

$$
\text{break-even saving rate} = \frac{95}{410} \approx 23.2\%, \qquad \text{at } 18\%: \$74\text{k saved vs } \$95\text{k cost}
$$

### Pre-mortem: the gateway is up, the shadow stack is thriving

Six months in, gateway dashboards look clean, but a product team under deadline pressure routes around egress policy via a SaaS tool with embedded AI, and customer data flows to a non-approved vendor exactly as in the original near-miss — invisible because it never touches the gateway. Detection: egress/DNS monitoring for known AI vendor endpoints outside the gateway (alert on any new destination), expense and procurement scanning for AI subscriptions, gateway telemetry flagging tier-0 apps emitting PII patterns for reclassification, and unattributed-spend percentage as a headline metric (page the programme, not a person, if it stalls above $10\%$ after day 90). Rollback here means containment of the bypass: block the egress path, assess what data left, migrate the team with pairing help rather than punishment, and time-box any exception through the executive sponsor with logging. A gateway outage drill belongs in the same plan: multi-AZ, cached config, $99.95\%$ SLO, and a break-glass direct-vendor path that alarms — because if the paved road closes, teams will build dirt roads.

### 30-60-90 operating plan

Days 0–30 (Platform lead + Security): gateway with vendor allowlist, PII scan, budgets and attribution; migrate top-10 spend teams with hands-on help; gates are time-to-first-call $<1$ hour, migrated teams' spend $100\%$ attributed, and developer satisfaction measured, not assumed. Days 31–60 (Platform + Risk/Compliance): prompt/release registry, eval harness in CI, tier classifier verified against gateway telemetry; gates are tier-0 same-day shipping demonstrated, tier-2 tool-scoping enforced in the registry, and budget alerts firing at $50/80/100\%$ in a drill. Days 61–90 (CIO sponsor + Platform): 90-day grandfather window closes, egress policy makes the gateway the only vendor path, quarterly CFO report against the pre-platform baseline; gates are unattributed spend $<2\%$, realised savings tracked against the $18\%$ assumption, near-miss rate falling, and exceptions all time-boxed and logged. If adoption stalls, fix onboarding before tightening enforcement — order matters.

### Sources

- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/projects/top-10-for-large-language-model-applications?tab=example)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric

- Paved-road platform with governance in defaults — 25 pts
- Risk tiers with differentiated controls and ship times — 20 pts
- Economics: platform cost vs savings/duplication/risk — 20 pts
- Adoption strategy and anti-shadow-IT enforcement — 20 pts
- Telemetry-verified classification, not self-declaration alone — 15 pts

## 60–90 second closing

"Forty-seven teams, nine vendors, $410k a month with 30% unattributed and two near-misses — guidelines will not fix that, and a central team becomes the queue. We build a paved road: one gateway with vendor allowlists, PII scanning and budgets built in; versioned prompts with eval gates; observability and cost attribution by default. Governance is risk-tiered — internal tools ship same-day, regulated decisions get model-risk review — and enforced by the gateway and CI, not meetings. Migrate the top-spend teams first, then close direct vendor egress. Caching and routing savings cover most of the platform cost, duplication and risk reduction close the gap; the real return is that the safe path is the fast path."
