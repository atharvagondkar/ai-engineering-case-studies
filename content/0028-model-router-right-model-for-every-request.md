---
title: Model Router: Right Model for Every Request
group: AI Engineering Cases
order: 28
---
# Model Router: Right Model for Every Request

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

An assistant serving **3M requests/day** sends everything to one frontier model: p50 latency 2.2s, spend ~$32k/day, task success 94.5%. Most requests look easy (rewrite, extract, summarise short docs). Design a router sending each request to the cheapest model that will succeed: cost −60% or more, p50 latency −40% or more, success drop ≤0.5 points. Constraints: router decision ≤60ms p95, router failure must never fail a request, regulated/financial-advice traffic stays on frontier.

## Clarifying questions (answers I would proceed on)

- Is success auto-checkable? *Schema/task checkers cover 70% of traffic; sampled human audit for the rest.*
- Is difficulty predictable pre-generation? *Mostly: task type, input length, entity count, language explain most variance offline.*
- Cost of a wrong cheap answer? *Extraction error ≈ $0.02 rework, reversible; wrong advice is why regulated traffic has a hard rule.*
- Contractual model pinning? *Top tier pinned to frontier — 9% of volume.*

## Structure

Characterise tiers by price, latency and *segment-conditional* quality; predict difficulty before generation and verify after (pre-routing plus cascade catch different errors); tune thresholds per task family on an explicit cost–quality objective; keep learning via exploration so labels do not go stale.

## Diagram

```text
Request -> hard rules (regulated/pinned/long -> L)
      -> difficulty classifier (~12ms) -> S / M / L
      -> generate -> verifier --fail--> escalate one tier
2% exploration routes one tier up (counterfactual labels)
Logs: features+decision+propensity+outcome -> threshold tune
```

## Quantified model solution

### Tier exhibit (hypothetical prices; avg 1,800 in / 350 out tokens)

| Tier | Price in/out per 1M | Cost/req | p50 | Success easy | Success hard |
|---|---|---|---|---|---|
| S small | $0.15 / $0.60 | $0.00048 | 0.4s | 96.1% | 71% |
| M mid | $0.80 / $3.20 | $0.00256 | 0.9s | 97.0% | 88% |
| L frontier | $3.00 / $15.00 | $0.01065 | 2.2s | 97.4% | 94.5% |

L check: 1,800×$3/1M + 350×$15/1M = $0.01065; all-L today = 3M × $0.01065 = **$31,950/day**. On easy requests S is within 1.3 points of L at 1/22 the price; on hard ones S collapses to 71%. Routing is a difficulty-classification problem, not a model-quality problem.

### Design and expected outcome

```
Request -> hard rules (regulated? pinned tenant? >32k context? -> L)
        -> difficulty classifier (~12ms): task type, length,
           entity/code density, language, tenant tier, chunk count
        -> per-task-family thresholds -> S / M / L
        -> generate -> verifier (schema, grounding) -> escalate one tier
```

Thresholds tuned on 200k labelled historical requests give a simulated 55% S / 32% M / 13% L mix:

```
Avg cost = 0.55x0.00048 + 0.32x0.00256 + 0.13x0.01065 = $0.00247/req
Daily    = 3M x $0.00247 = $7,404; +~$310 escalations (6% of S/M) = ~$7,700
Result   -76% cost, mix-weighted p50 ~0.55s, success 94.1% vs 94.5% all-L
```

Thresholds optimise `cost + λ × failure_rate` per task family, λ set by rework cost: high for extraction into systems of record, low for brainstorming. One global threshold over-spends on low-stakes tasks and under-protects high-stakes ones.

### Keeping the router honest

- **Exploration:** 2% of requests route one tier above prediction, generating unbiased "would bigger have helped?" labels. Without it you only observe the path taken and never learn the router is wrong.
- **Counterfactual logging:** features, decision, propensity, outcome per request; candidate thresholds evaluated by inverse-propensity weighting before going live.
- **Drift monitors:** weekly per task family — mix, escalation rate, verifier failures, audited success. Escalation moving >2 points is the earliest signal a provider updated a model.
- **Version pinning:** dated model versions, never floating aliases; provider updates become deliberate migrations with their own eval.

**Recommendation:** rules + classifier + cascade, per-family thresholds, 2% exploration from day one; shadow → 10% → 100% over three weeks, gated on audited success ≥94.0% and escalation ≤9%.

## Two alternates, when each wins

- **Cascade only** (always start S, escalate on verifier failure). Wins when difficulty is unpredictable upfront but success is cheaply verifiable (code with tests, schema extraction). Here it costs ~$9.8k/day with worse tail latency, and weak verifiers ship confident wrong answers.
- **Single mid-tier model.** Wins with homogeneous traffic, <200k req/day, or no staff for eval/logging. Here: 3M × $0.00256 = $7,680/day, similar spend, but hard-slice success ~88% breaks the quality guardrail. Simplicity is its only edge.

## Scaling

At 10x (30M/day) the classifier must stay in-process (no network hop) to hold 60ms p95, and per-tier provider quotas become a routing input: shed to M when L quota exhausts, queue pinned traffic. At 100x add per-region routing for residency, tier-specific committed capacity, and treat the router as tier-1: multi-AZ, fail-open to **M** — failing open to L at that scale is a five-figure-per-hour accident.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed routing | Bedrock Intelligent Prompt Routing | API Gateway model routing (by model name; verify current docs) / custom | Azure OpenAI model router |
| Custom router | ECS/EKS in-VPC | Cloud Run/GKE | Container Apps/AKS |
| Classifier | SageMaker or in-process | Vertex endpoints or in-process | Azure ML or in-process |
| Counterfactual logs | Kinesis → S3/Athena | Pub/Sub → BigQuery | Event Hubs → Data Lake |
| Evals | Bedrock Evaluations + custom | Vertex AI evaluation | AI Foundry evaluations |

Managed routing is a fine v1; go custom when per-task λ, exploration logging or pinning rules outgrow it.

## Traps

- Training on "which model was used historically" learns past policy, not difficulty; label cheapest tier that *succeeded*.
- No exploration: router freezes its mistakes into training data and degrades as traffic shifts.
- Same-model verifier shares the generator's blind spots; deterministic checks first, different model second.
- Users learn phrasing that routes to S to dodge filters; hard rules run before and independently of the classifier.
- Floating aliases: silent provider update changes S quality overnight; pin versions, watch escalation.
- Router as single point of failure failing open to the priciest tier.

## Follow-ups, with answers

**Label difficulty training data?** Run S/M/L offline over a stratified 200k sample, label cheapest passing tier, train classifier to predict it. Refresh quarterly and on any model version change.
**Production success 93.5% vs simulated 94.1%?** Distribution shift, verifier gaps on open-ended tasks, or a version change. The exploration slice separates them: predicted vs actual success per task family.
**Tenant demands frontier-only?** Pinning 9% of volume raises spend ~$7.7k→$10.1k/day; price it as a contract line item, do not absorb silently.
**Why not route on length alone?** Length correlates r≈0.4 with difficulty; short prompts can be brutal, long ones trivial. Extra features buy ~9 points of routing accuracy ≈ $1.9k/day here.
**When retire the router?** When one tier dominates the price/quality curve; re-run the tier exhibit quarterly.

## Deep dive — sensitivity, failure drills and operating plan

### How wrong the mix can be before the router stops winning

The simulated $55/32/13$ S/M/L mix gives $\$0.00247$ per request against $\$0.01065$ all-frontier. Mix errors are expensive in a specific direction: shifting ten points of traffic from S to L adds $0.10 \times (\$0.01065-\$0.00048) \approx \$0.00102$ per request, or about $\$3{,}050$ daily at $3$M requests — a $40\%$ increase on the $\$7{,}700$ routed bill from a single threshold mistake. Shifting ten points from S to M costs only about $\$620$ daily, so thresholds should err toward M, not L, when uncertain. Quality sensitivity runs the other way: S succeeds on $96.1\%$ of easy requests but $71\%$ of hard ones, so if the classifier mislabels $5\%$ of hard traffic as easy and that traffic is, say, $20\%$ of volume, the added failure rate is $0.05 \times 0.20 \times (94.5-71)\% \approx 0.24$ points — half the entire $0.5$-point quality budget consumed by one error mode. The objective makes the trade explicit per task family:

$$\text{choose tier} = \arg\min_{t}\ \left( \text{cost}_t + \lambda \times (1-\text{success}_t) \right)$$

For extraction with $\$0.02$ rework, $\lambda = 0.02$ means a tier must buy at least $5$ points of success to justify $\$0.001$ more per request; for brainstorming with near-zero rework cost, $\lambda$ approaches zero and S wins almost everywhere. Exploration is not free either: routing $2\%$ of requests one tier up costs roughly $0.02 \times 3\mathrm{M} \times \$0.003 \approx \$180$ daily at blended tier gaps, about $2.3\%$ of the routed bill — cheap insurance, but if exploration rose to $10\%$ it would cost near $\$900$ daily and should then be justified by measured threshold improvements. The router itself flips to the single-mid-tier alternate if hard traffic shrinks below the point where M's $88\%$ hard success breaks the guardrail, or if volume falls under roughly $200$k requests daily, where $\$7{,}680$-style simplicity beats operating a classifier, verifier and logging pipeline.

### Failure drill: the provider quietly updates the small model

Floating aliases are banned for this reason, but suppose a pinned S version is deprecated and its replacement, migrated hastily, is $4$ points worse on extraction. The first signal is not user complaints; it is escalation rate moving more than $2$ points within a week and verifier failures concentrating in one task family, while audited success on the exploration slice — where bigger models still see comparable traffic — stays flat, isolating S as the culprit. Thresholds for action: escalation above $9\%$ overall or audited success below $94.0\%$ freezes further rollout and shifts the affected family's thresholds one tier up automatically. Rollback means reverting to the previous pinned version if still served, or rebalancing mix toward M (costing roughly $\$620$ daily per ten points shifted) while the new S version is re-labelled offline on the $200$k difficulty set. The drill also covers router failure itself: the classifier is in-process with a $60$ms p95 budget, and if it errors, traffic fails open to M — at $3$M requests that is $\$7{,}680$ daily, painful but bounded, whereas failing open to L would burn $\$31{,}950$ daily for the duration of the outage.

### 30-60-90 day operating plan

Days 1–30, the ML engineer labels the $200$k historical sample by cheapest succeeding tier and trains the difficulty classifier, while the platform engineer builds counterfactual logging with propensities; the gate is offline simulation reproducing a mix near $55/32/13$ with predicted success at least $94.0\%$. Days 31–60, the product manager agrees per-family $\lambda$ values with task owners, hard rules for regulated and pinned traffic go live first, and shadow mode must show router p95 under $60$ms with zero requests failed by router errors before $10\%$ rollout. Days 61–90, engineering expands to full traffic with $2\%$ exploration running, the evaluation lead publishes weekly drift reports per family, and the closing gate is seven consecutive days at or under $\$8{,}500$ daily spend, audited success at least $94.0\%$, escalation at most $9\%$, and a rehearsed fail-open-to-M test.

### Sources

- Ong et al., “RouteLLM: Learning to Route LLMs with Preference Data” — https://arxiv.org/abs/2406.18665
- Ding et al., “Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing” — https://arxiv.org/abs/2404.14618

## Rubric

- Per-request tier economics, segment-conditional quality — 25 pts
- Pre-routing + cascade, per-task cost–quality thresholds — 20 pts
- Exploration/counterfactual logging vs feedback loops — 20 pts
- Fail-open, version pinning, hard rules first — 15 pts
- Alternates quantified — 20 pts

## 60–90 second closing

"All-frontier costs $31,950 a day at 2.2 seconds median. The small model is within 1.3 points of frontier on easy requests at one twenty-second of the price and collapses on hard ones, so this is difficulty classification. A 12-millisecond classifier, hard rules for regulated traffic, per-task thresholds balancing cost against failure cost, and cascade escalation produce a 55/32/13 mix: about $7,700 a day, p50 near 0.55 seconds, success 94.1% versus 94.5%. Two percent exploration keeps the labels honest as traffic drifts."
