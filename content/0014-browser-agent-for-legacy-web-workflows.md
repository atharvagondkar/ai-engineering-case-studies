---
title: Browser Agent for Legacy Web Workflows
group: AI Engineering Cases
order: 14
---
# Browser Agent for Legacy Web Workflows

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Operations team performs 30k tasks/month in legacy web portals with no APIs: insurer portals, government sites, supplier EDI web UIs — data entry, status checks, document downloads. Each takes a human 11 minutes. Build a browser agent that completes them reliably. Constraints: sites change without notice, sessions expire, CAPTCHAs/MFA exist, some actions are irreversible (submit claim), credentials are sensitive, terms of service and audit requirements apply.

## Clarifying questions (with assumed answers)

- How many distinct workflows/sites? 14 sites, 38 workflows; top 10 workflows = 80% volume.
- Human-in-loop acceptable? Yes: agent prepares, human approves irreversible submits initially.
- Credentials: per-site service accounts where allowed, vaulted; MFA via TOTP seeds in vault where policy permits.
- Success bar: ≥92% task completion without human rescue on top workflows; zero wrong submissions.

## Architecture

**Hybrid: deterministic playbooks + agent fallback.** For each workflow, record a playbook: DOM selectors/accessibility tree targets, steps, validations, expected page states. Agent executes playbook steps with per-step verification (element present, value set, page title/URL matches); on mismatch, a vision+DOM LLM agent attempts recovery (find equivalent element, handle popup/banner) within a step budget, else escalates to human with screenshot + state. Pure free-form browsing is the fallback, not the default — reliability maths demands it (below).

**Perception:** Accessibility tree + DOM snapshot primary (cheap, precise); screenshot + vision model when DOM is canvas/shadow-DOM hostile or for verification of visual state. Element grounding by role/label/text, never raw coordinates alone when a selector exists.

**Safety:** Action risk tiers: read/navigate free; form-fill free; submit/pay/delete requires approval (initially human, later policy-based for proven workflows); allowlisted domains only; downloads scanned; credentials injected by vault into browser, never visible to the model; full session recording (DOM diffs + screenshots) for audit and playbook repair.

**Self-healing:** Failed selectors trigger candidate re-grounding; successful recoveries proposed as playbook updates reviewed by ops engineer; site-change detection via nightly smoke runs of read-only paths.

## Diagram

```text
Task -> playbook step -> verify page state --ok--> next step
              | mismatch
              v
      vision+DOM recovery (step budget)
              | fail / irreversible action
              v
      human rescue / approval gate
Credentials: vault -> browser only, never to model
Session recording -> playbook patch proposal -> ops review
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Human baseline | 30k tasks × 11 min × $28/hr loaded | ~$154k/mo |
| Agent cost/task | ~35 steps; DOM context 6k tok/step small model + vision on 20% steps | ~$0.55 model + $0.25 browser compute ≈ $0.80 |
| Completion (hypothetical) | Playbook path 94% × recovery of half the rest | ~97% top workflows; 88% long tail |
| Human rescue cost | 5% × 30k × 11 min × $28/hr | ~$7.7k/mo |
| Net saving | $154k − ($24k agent + $7.7k rescue + $12k platform) | ~$110k/mo |
| Reliability maths | Free-form agent 98% per-step success, 35 steps | 0.98^35 = 49% task success — hence playbooks + verification |
| Latency | Playbook step 0.8s; agent recovery step 4–6s | Median task 45s vs 11 min human |

Eval: golden task suite per workflow on staging/mirror sites + recorded-page replay; metrics: completion rate, wrong-action rate (target 0 on submits), rescue rate, steps/task, cost/task. Every production failure classified: site change, data exception, agent error, auth/session — playbook fixes prioritised by volume × failure rate.

## Decision

Playbook-first browser automation with verified steps, LLM recovery, approval gates on irreversible actions, vaulted credentials invisible to the model. Quantified: per-step reliability compounding (0.98^35≈49%) kills pure free-form agents for 35-step workflows; playbooks lift completion to ~97% at ~$0.80/task vs ~$5.10 human.

## Alternates

- **Pure vision agent (screenshot→click):** generalises to new sites instantly, slow/expensive, compounding errors; wins for one-off long-tail tasks, not 30k/month operations.
- **RPA (UiPath-style) without LLM:** reliable until sites change, brittle selectors, no recovery; wins in frozen enterprise desktops.
- **Negotiate APIs / EDI with counterparties:** correct long-term for top partners, 6–18 month timelines; agent bridges meanwhile and its usage data prioritises API business cases.

## Scaling 10× / 100×

10× (300k tasks/mo, 200 sites): playbook factory (record → generate → test), browser fleet autoscaling, per-site health dashboards. 100×: agent operates across the open web for consumers — trust, ToS, anti-bot arms race and liability dominate; verified agent identity and site opt-in protocols become necessary infrastructure.

## Deployment — AWS / GCP / Azure

AWS: ECS/Fargate browser workers (Playwright), Secrets Manager vault, S3 session recordings, Bedrock vision/text models. GCP: Cloud Run jobs, Secret Manager, Vertex AI. Azure: Container Apps, Key Vault, Azure OpenAI vision. All: isolated browser profiles per task, egress allowlist proxy, no credential material in prompts/logs.

## Traps

Model seeing passwords/OTP seeds; submitting with wrong customer data because form pre-fill from previous session persisted; CAPTCHA solving against site policy (route to human instead); silent site change shifting a dropdown default; retrying a submit that actually succeeded (duplicate claim); screenshots containing PII retained without policy.

## Follow-ups

**Q: Site redesign breaks 6 playbooks overnight.** Smoke tests detect, affected workflows pause to human queue, recovery agent re-grounds selectors, reviewed updates redeploy; SLA communication uses queue depth.
**Q: MFA push required per login.** Session persistence with secure profile storage, login batching; where policy forbids automation, human completes MFA then agent continues.
**Q: Agent filled correct data but wrong customer record.** Pre-submit verification step compares record identifiers against task payload; mismatch blocks approval.
**Q: Counterparty bans automation in ToS.** Workflow removed from agent scope, API/partner route pursued; legal review is part of onboarding each site.

## Additional exhibit

Playbook exhibit: an insurer status-check workflow runs 22 verified steps in 38 seconds; when the portal adds a cookie banner, recovery dismisses it, completes the task, and proposes a playbook patch inserting a banner-dismiss step. An ops engineer approves the patch in two minutes, and the next thousand runs take the fast path again.

## Rubric and 60–90s closing

Strong: reliability compounding maths, playbook+recovery hybrid, approval tiers, credential isolation, failure taxonomy. Weak: screenshot-clicking agent demo. Closing: "Thirty-five steps at 98% each is a coin flip, so we run verified playbooks first and use the model to recover when pages change — with humans approving irreversible submits and credentials never entering the prompt. That turns eleven-minute manual tasks into 45-second, auditable ones at under a dollar each."
