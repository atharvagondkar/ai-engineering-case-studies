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

## Rubric

- Demand decomposed config/adapter/extension/bespoke — 25 pts
- Portfolio economics incl. maintenance and churn expectation — 25 pts
- Platform-shaped build with customer extension isolation — 20 pts
- Precedent and contract terms explicit — 15 pts
- Stakeholder alignment (sponsor, product, sales) — 15 pts

## 60–90 second closing

"Decomposition changes the answer: of the ten-week bespoke demand, approval chains are a rules engine eight to twelve customers need, the UI is theming, the claims integration is an adapter pattern, and only the scoring rule is truly proprietary. Platform-shaped build is eleven weeks — one week more — with no fork, sixteen engineer-weeks returned across the next customers, and the proprietary rule isolated as a paid customer extension behind a versioned API. Against $630k of expected churn loss, that keeps the flagship and sets a precedent we can defend: workflows on extension points, never a forked core."
