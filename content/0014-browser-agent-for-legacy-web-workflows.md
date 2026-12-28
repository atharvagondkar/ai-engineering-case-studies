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

## Deep dive — sensitivity, failure drills and operating plan

### The coin-flip maths, and where money stops mattering

A human task costs $11/60\times28\approx$ USD $5.13$. The agent costs about USD $0.80$, so even mediocre completion saves money. At the planned $97\%$ top-workflow completion, rescue is small. If completion falls to the long-tail figure of $88\%$ across all $30{,}000$ monthly tasks, rescue cost becomes $30{,}000\times12\%\times5.13\approx$ USD $18{,}500$, versus USD $7{,}700$ in the exhibit. Net saving falls from about USD $110{,}000$ to roughly USD $99{,}000$ monthly. Annoying, not fatal. The recommendation flips on correctness and step reliability, not on a few points of rescue.

For a $35$-step workflow to reach the $92\%$ completion bar without recovery, per-step success must satisfy $p^{35}=0.92$, so $p\approx99.76\%$. At $99.5\%$ per step, completion is only $0.995^{35}\approx83.9\%$; at $99.8\%$, it is about $93.2\%$. That is why verified playbooks matter: they convert model judgement into checked state transitions. Vision sensitivity also matters. If vision is needed on $60\%$ rather than $20\%$ of steps and model cost triples from USD $0.55$ toward USD $1.65$, task cost approaches USD $1.90$ before rescue. Still cheaper than USD $5.13$, but latency and error risk rise; at that point, repairing selectors or negotiating an API beats celebrating agent generality. Human approval has a price too: if $30\%$ of tasks need a two-minute approval, that is $9{,}000\times2/60\times28=$ USD $8{,}400$ monthly. Acceptable for irreversible submits, wasteful for status checks.

$$p_{\mathrm{required}}=0.92^{1/35}\approx0.9976,\qquad 0.98^{35}\approx0.49$$

### Drill: a dropdown quietly changes its mind

An insurer portal redesign moves “claim type” options and changes the default from “windscreen” to “theft”. Playbook steps still find the field, values appear set, and the agent prepares submissions with the wrong category. Worse, a timeout after submit tempts a retry, risking duplicate claims. Detection relies on pre-submit identifier and field-value verification against the task payload, nightly read-only smoke runs, and production monitors: selector-mismatch rate above $2\%$ for a workflow, recovery-agent use doubling week over week, approval rejection above $5\%$, or any duplicate-submit suspicion. Wrong-action rate on submits has a zero target; one confirmed wrong submission pauses that workflow automatically.

Rollback is deliberately boring. Pause the affected playbook version, route its queue to humans with screenshots and prepared data, and mark in-flight tasks “verify before retry” rather than resubmitting. Re-ground selectors from recorded DOM diffs, add a verification step that reads back every consequential field, and replay golden tasks against recorded pages. Re-enable at $5\%$ of volume with human approval on every submit, then widen only after $500$ consecutive clean completions.

### 30-60-90 days

**Days 1–30 — Automation Lead and Operations Manager.** Record playbooks for the top ten workflows, vault credentials outside the model, and build session recording. Gate: golden-task completion at least $92\%$ on top workflows, zero wrong submits, and every irreversible action approval-gated.

**Days 31–60 — Browser Platform Engineer and Quality Assurance Lead.** Add self-healing proposals, nightly smoke tests and failure taxonomy by site change, data exception, agent error and auth. Gate: median task under $60$ seconds, rescue below $8\%$, and playbook patches reviewed within one business day.

**Days 61–90 — Product Manager, Legal Counsel and Finance Partner.** Expand to the long tail only where volume justifies maintenance, and use task data to prioritise API negotiations. Gate: net saving above USD $80{,}000$ monthly after platform and rescue costs, with no workflow operating against site terms.

### Sources

- [Zhou et al., “WebArena: A Realistic Web Environment for Building Autonomous Agents”](https://arxiv.org/abs/2307.13854)
- [Playwright documentation, “Introduction”](https://playwright.dev/docs/intro)

## Rubric and 60–90s closing

Strong: reliability compounding maths, playbook+recovery hybrid, approval tiers, credential isolation, failure taxonomy. Weak: screenshot-clicking agent demo. Closing: "Thirty-five steps at 98% each is a coin flip, so we run verified playbooks first and use the model to recover when pages change — with humans approving irreversible submits and credentials never entering the prompt. That turns eleven-minute manual tasks into 45-second, auditable ones at under a dollar each."
