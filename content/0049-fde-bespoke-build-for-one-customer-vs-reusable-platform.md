---
title: FDE: Bespoke Build for One Customer vs Reusable Platform
group: Forward Deployed Engineering
order: 49
---
# FDE: Bespoke Build for One Customer vs Reusable Platform

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

Your largest customer ($1.8M ARR, renewal in 5 months) demands a bespoke workflow: agent integrated with their proprietary claims engine, custom approval chains, and a UI matching their internal design system. Engineering estimates 10 weeks bespoke. The product team wants those 10 weeks for platform features serving 40 other customers. You are the FDE who must recommend. Objective: keep the flagship customer, avoid forking the product into unmaintainable bespoke code, and set a precedent you can defend to the next customer who asks.

## Clarifying questions (answers I would proceed on)

- What is genuinely unique vs configuration? *Assumed analysis: approval chains = config; claims-engine integration = adapter; custom UI = mostly branding/layout; one scoring rule is truly proprietary.*
- Renewal risk if refused? *Sponsor says workflow is renewal-critical; churn probability rises materially without it.*
- Reuse potential? *Approval chains and adapter pattern likely needed by 8–12 similar customers.*
- Maintenance burden? *Bespoke fork = every platform upgrade needs merge work; estimate +30% support cost.*

## Structure

Decompose the demand into config, adapter, extension and true bespoke; price each in build + maintenance; generalise what repeats, isolate what is unique behind stable interfaces, refuse what forks the core. The decision is portfolio economics, not customer-pleasing.

## Diagram

```text
Bespoke demand decomposed:
  approval chains -> platform rules engine (reuse 8-12)
  claims integration -> adapter behind tool interface
  custom UI -> theming tokens (all enterprise)
  proprietary scoring -> customer extension module + fee
Platform-shaped 11 wks, no fork  vs  bespoke 10 wks + fork
Precedent: extension points yes, core fork no
```

## Quantified model solution

### Decomposition exhibit

| Demand element | Nature | Bespoke cost | Platform-shaped cost | Reuse |
|---|---|---|---|---|
| Approval chains (4 levels, delegation) | Configuration + rules engine | 2 wks hard-coded | 4 wks rules engine | 8–12 customers |
| Claims-engine integration | Adapter behind tool interface | 3 wks point-to-point | 3 wks adapter + interface | Pattern reusable |
| Custom UI/design system | Theming + layout config | 3 wks forked UI | 2 wks theming tokens | All enterprise |
| Proprietary scoring rule | True bespoke logic | 2 wks in core | 2 wks as customer extension module | None |
| **Total** | | **10 wks + fork** | **11 wks, no fork** | |

```
Economics (hypothetical):
  Customer ARR at risk        $1.8M; churn prob. without feature 35%
                              -> expected loss $630k/yr
  Bespoke fork maintenance    +30% support/upgrade cost ~$140k/yr,
                              growing; blocks platform upgrades
  Platform-shaped build       +1 week now; rules engine/theming
                              accelerate next 8 customers by ~2 wks each
                              = 16 engineer-weeks returned
  Extension module            customer-owned logic, versioned API,
                              customer pays professional-services fee
```

Recommendation structure: build approval rules engine + theming as platform (product team owns), claims adapter as reusable pattern (FDE + platform), proprietary scoring as a customer extension behind a versioned interface with a services fee and explicit maintenance terms. Timeline: 11 weeks vs 10 bespoke — sponsor gets renewal-critical workflow with a 1-week delta explained as upgrade safety. Contract language: extension API stability commitment, customer-specific logic owned/maintained under services agreement, platform features remain vendor roadmap.

Precedent set: "We build your workflow on platform extension points; we do not fork the core." That sentence must be true for the next customer too, which is why the decomposition matters more than this one deal.

## Two alternates, when each wins

- **Full bespoke fork.** Wins if customer is effectively the market (single-customer company) or contract pays fork maintenance explicitly at high margin. Loses here: 40 other customers, upgrade blockage, precedent that every large customer gets a fork.
- **Refuse, roadmap only.** Wins if demand is idiosyncratic with no reuse and churn risk is bluff. Loses here: $630k expected loss, and decomposition shows most of the demand is platform-shaped anyway.

## Scaling

Extension points (rules engine, adapters, theming, customer modules) scale to dozens of enterprise customers; forks scale to exactly one each and compound. Portfolio metric to watch: % of customer-specific code behind versioned interfaces vs in core — target >95%.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Extension hosting | Lambda/ECS per-tenant | Cloud Run per-tenant | Container Apps per-tenant |
| Rules engine | Step Functions/custom service | Workflows/custom | Durable Functions/custom |
| Theming/config | AppConfig + S3 assets | Remote Config + CDN | App Configuration + CDN |
| Adapter integration | PrivateLink | VPC-SC/interconnect | Private Link |

Deployment topology follows the same principle: shared core, isolated customer extensions.

## Traps

- Bespoke logic creeping into core "temporarily"; temporary forks are permanent.
- Pricing build cost but not maintenance/upgrade blockage.
- Extension API without versioning; customer module breaks every release.
- Sponsor sold a fork by sales before engineering decomposition.
- Platform generalisation gold-plating: rules engine for imaginary customers while flagship waits.
- No services fee for true bespoke; free bespoke invites unlimited bespoke.

## Follow-ups, with answers

**Customer insists on forked UI exactly?** Theming tokens + layout config demo; show upgrade-risk evidence from forked customers; escalate commercially with maintenance pricing for a fork.
**Product team resists rules engine scope?** Show reuse list (8–12 customers) and 16 engineer-weeks returned; FDE co-builds first version.
**Extension module causes production incident?** Isolation, timeouts, kill-switch per extension; core SLO protected; customer logic debugged jointly under services terms.
**Next customer demands same treatment?** Same decomposition, same extension points — precedent works in your favour now.
**Renewal still at risk after delivery?** Adoption/value metrics from workflow usage; executive review with measured cycle-time improvement.

## Deep dive — sensitivity, failure drills and operating plan

### Portfolio economics under less convenient assumptions

The headline comparison is $10$ weeks bespoke plus a fork versus $11$ weeks platform-shaped with no fork, against $\$1.8$M ARR with $35\%$ churn probability if refused, an expected loss of $\$630{,}000$ per year. Attack the churn figure first: if the sponsor's threat is bluff and true churn probability without the feature is $10\%$, expected loss falls to $\$180{,}000$, and refusing or deferring becomes respectable — which is why the FDE should test renewal-criticality with the sponsor's own workflow data rather than accepting the adjective. If churn probability is $60\%$, expected loss is $\$1.08$M and even the fork starts to look purchasable, though platform-shaped still dominates because it delivers the same workflow one week later. Maintenance sensitivity: fork cost is estimated at $+30\%$ support/upgrade burden, about $\$140{,}000$/year growing. Over a three-year horizon that is roughly

$$\$140{,}000 \times (1 + 1.15 + 1.32) \approx \$486{,}000$$

if growth compounds at $15\%$ annually, before counting delayed platform upgrades for this customer. Reuse sensitivity cuts the other way: the rules engine returns about $16$ engineer-weeks if $8$ customers each save $2$ weeks; if only $3$ customers ever need approval chains, return falls to $6$ weeks against the $2$ extra weeks spent generalising ($4$ versus $2$ hard-coded), still positive but no longer a landslide. The flip condition is therefore narrow: bespoke wins only if reuse is near zero, churn risk is both high and immediate, and the customer contractually pays fork maintenance at a margin that compensates $40$ other customers' delayed roadmap. Absent all three, decomposition wins. The one-week delta also deserves honesty: if platform-shaped slips to $14$ weeks while bespoke would have shipped in $10$, and renewal is in $5$ months, schedule risk becomes the argument — mitigated by delivering approval chains first as the renewal-critical slice.

### Drill: the customer extension takes down the shared core

Pre-mortem: the proprietary scoring extension, running as a customer module, begins timing out under month-end claims volume; retries from the core amplify load and other tenants see latency. Detection: per-extension latency and error budgets, alerting when extension p95 exceeds its timeout budget or error rate passes $1\%$ over $15$ minutes; tenant-level SLO dashboards proving core health for the other $40$ customers, because "is it just us?" is the first question; and circuit-breaker trip events paged to platform on-call. Rollback: kill-switch disables the scoring extension, workflow falls back to manual scoring queue for that customer only, core and other tenants unaffected — that isolation is the entire point of the architecture. The extension is re-enabled after load testing at $3\times$ observed month-end volume and a hard concurrency cap. Contractually, debugging customer logic happens under the services agreement, but the platform team owns isolation guarantees; the drill rehearses both halves so an incident does not become a blame negotiation.

### 30-60-90: build the platform shape, prove the precedent

**Days 0–30 (owner: product manager with FDE).** Decomposition agreed with sponsor, rules-engine design reviewed against the $8$–$12$ customer reuse list, extension API versioning and services-fee terms in contract language. Gate: sponsor signs the platform-shaped plan with the $11$-week timeline and upgrade-safety rationale, not a fork promise sales made earlier. **Days 31–60 (owner: platform engineering).** Approval rules engine and theming tokens built as platform features; claims adapter behind the tool interface; proprietary scoring isolated as customer extension. Gates: extension isolation tests pass, including timeout and kill-switch drills; no customer-specific code in core, verified by repository checks. **Days 61–90 (owner: FDE with customer sponsor).** Workflow live for the flagship, adoption and cycle-time metrics reported for the renewal review, and the next customer's similar ask handled with the same decomposition template. Gate: percentage of customer-specific code behind versioned interfaces above $95\%$, and renewal conversation grounded in measured workflow value. The precedent sentence — extension points yes, core fork no — is now evidence, not policy.

### Sources

- [The Twelve-Factor App](https://12factor.net/)
- [Microservices](https://martinfowler.com/articles/microservices.html)

## Rubric

- Demand decomposed config/adapter/extension/bespoke — 25 pts
- Portfolio economics incl. maintenance and churn expectation — 25 pts
- Platform-shaped build with customer extension isolation — 20 pts
- Precedent and contract terms explicit — 15 pts
- Stakeholder alignment (sponsor, product, sales) — 15 pts

## 60–90 second closing

"Decomposition changes the answer: of the ten-week bespoke demand, approval chains are a rules engine eight to twelve customers need, the UI is theming, the claims integration is an adapter pattern, and only the scoring rule is truly proprietary. Platform-shaped build is eleven weeks — one week more — with no fork, sixteen engineer-weeks returned across the next customers, and the proprietary rule isolated as a paid customer extension behind a versioned API. Against $630k of expected churn loss, that keeps the flagship and sets a precedent we can defend: workflows on extension points, never a forked core."
