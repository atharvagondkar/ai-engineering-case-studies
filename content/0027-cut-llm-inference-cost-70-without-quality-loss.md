---
title: Cut LLM Inference Cost 70% Without Quality Loss
group: AI Engineering Cases
order: 27
---
# Cut LLM Inference Cost 70% Without Quality Loss

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A B2B SaaS copilot spends **$606k/month** on a frontier model API: 40M requests/month averaging 2,800 input and 450 output tokens. Finance wants a 70% cut (≤$182k/month) within a quarter. Guardrails: audited task success (now 91.2%) drops at most 0.5 points, p95 latency stays <3.5s, top-50 enterprise accounts see no unannounced behaviour change. Two engineers for six weeks; no fine-tuning team.

## Clarifying questions (answers I would proceed on)

- Traffic mix? *45% summarise/extract, 30% draft/rewrite, 15% classify/route, 10% hard long-context reasoning.*
- How much prompt is static? *~1,900 of 2,800 input tokens are system prompt, tool schemas, boilerplate — identical per tenant.*
- Any asynchronous traffic? *~20% is batch reporting/enrichment with a 6-hour deadline.*
- Cost of a cheap-slice error? *Extraction errors land in CRM fields; schema-detectable and reversible.*

## Structure

Decompose the bill (input vs output, static vs dynamic) before choosing levers; sequence by savings per engineer-week and reversibility; apply each lever multiplicatively to the *remaining* bill; gate every lever on stratified evals, never the global average.

## Diagram

```text
Baseline $606k -> context trim -> $522k
      -> prompt caching (static prefix first) -> $401k
      -> model routing 60% small + escalation -> $209k
      -> batch API 20% async -> $188k
      -> output caps -> ~$180k  (70% cut)
Gateway: budgets + cache prefix + router + metering
Golden set gates every lever, per stratum
```

## Quantified model solution

### Baseline decomposition

```
Input   40M x 2,800 tok = 112B tok at $3/1M  = $336k/month
Output  40M x 450 tok   = 18B tok  at $15/1M = $270k/month
Total $606k; $0.0152/request; $0.0166 per successful task
```

Output is 14% of tokens but 45% of spend — input-only plans miss half the bill.

### Savings waterfall

| Lever | Mechanism | Bill after | Cumulative cut |
|---|---|---|---|
| Baseline | Frontier model for everything | $606k | — |
| Context trim | Drop stale chunks, compress tool schemas, per-task budgets: input 2,800→2,100 tok | $522k | 14% |
| Prompt caching | Static prefix 1,600 of 2,100 tok; 70% hit rate; cached tokens at 10% price | $401k | 34% |
| Model routing | 60% of requests to small model at ~12% of frontier price; 8% of routed escalate, paying twice | $209k | 66% |
| Batch API | 20% async traffic at 50% discount | $188k | 69% |
| Output discipline | Per-task max-token caps, structured outputs, stop sequences: output −15% | ~$180k | **70%** |

Check the two big steps. Caching: effective input factor = (500 uncached + 1,600×(0.30 miss + 0.70×0.10 cached price))/2,100 = 1,092/2,100 = 0.52, so input spend falls $252k→$131k. Routing factor = 0.40 stay + 0.60×0.12 small price + 0.60×0.08 escalation = 0.52. The two 0.52s multiply — no single lever gets near 70% alone, and adding percentages would double-count.

### Architecture and quality gates

A gateway owns per-task token budgets, cache-prefix construction (static content first, tenant variables after the cache breakpoint), the router (rules + difficulty classifier), escalation on schema failure, and per-tenant metering. A 5,000-case golden set stratified by task × account tier gates every change; rollout is shadow → 5% → 50% → 100% with automatic rollback if any stratum drops >0.5 points or escalation exceeds 12%. Top-50 accounts (18% of volume) stay pinned to frontier for month one — about $35k/month of foregone routing savings, absorbed because trim and caching apply to them immediately.

**Recommendation:** levers 1–2 in weeks 1–2 (~34% cut, minimal quality risk), routing weeks 3–5, batch/output caps week 6. Landing zone $175–190k; commit to Finance at $190k rather than promising $182k exactly.

## Two alternates, when each wins

- **Distil/fine-tune a small open model for the top-3 tasks.** Wins when one stable task exceeds ~15M requests/month — cost becomes GPU-hours, quality on a narrow task can match frontier. Loses now: no training team, six-week deadline, task mix still shifting monthly.
- **Self-host a mid-size open model for everything.** Wins at sustained >~60% GPU utilisation or strict data residency. Loses here: peak:mean traffic is 3.5:1, so peak capacity idles at night.

## Scaling

At 10x (400M requests/month) the waterfall lands near $1.8M/month, but committed-use discounts (20–40%) become the largest lever, the 240M-request small-model slice justifies reserved self-hosted GPUs, and a 1-point routing error is 4M bad tasks, so router quality binds. At 100x you are a model-platform company: capacity planning, multi-provider failover, in-house evals; API list price is the fallback, not the plan.

## Deployment — AWS / Google Cloud / Azure

| Lever | AWS | Google Cloud | Azure |
|---|---|---|---|
| Prompt caching | Bedrock prompt caching | Vertex AI context caching | Azure OpenAI prompt caching |
| Cheap tier | Bedrock small models | Gemini Flash-class on Vertex | Azure OpenAI mini models |
| Batch | Bedrock batch inference | Vertex batch prediction | Azure OpenAI Batch |
| Committed capacity | Provisioned Throughput | Vertex provisioned throughput | PTUs |
| Metering | API Gateway + CloudWatch | Apigee + Cloud Monitoring | APIM + Azure Monitor |

Keep the gateway provider-neutral; prefix layout and router are the assets, endpoints are commodities.

## Traps

- Tenant variables at the top of the prompt destroy cache-prefix sharing; hit rate falls from 70% to single digits.
- Global-average quality hides a 3-point enterprise-stratum drop; stratify or be surprised.
- Client retries re-bill full input; idempotency keys and retry budgets belong in the gateway.
- Ignoring output tokens because they are fewer — at 5x price they are 45% of spend.
- Tuning the router on the gating eval set inflates the gate; hold out a rotating production sample.
- Uncapped escalation: a degrading small model quietly re-routes everything to frontier and the bill returns.

## Follow-ups, with answers

**Quality drops 1.2 points after routing?** Roll back the router threshold by flag to last green config, segment failures: concentrated in one task → that task leaves the routed slice; spread evenly → move threshold until escalation absorbs the hard tail. The 0.5-point guardrail is a hard gate.
**Why not just negotiate?** A 25% discount gives $454k, not $182k. Architecture gets 70%; negotiation then applies to the remainder.
**Stop prompt re-inflation?** Gateway-enforced per-task token budgets plus monthly cost-per-successful-task per team; breaches need an eval-backed exception.
**Cache hit rate only 40%?** Caching factor becomes (500+1,600×0.64)/2,100 = 0.73; bill lands ~$215k. Audit prefix construction first — variable content creeping above the breakpoint is the usual cause.
**Report to Finance?** Cost per successful task by segment, volume/mix shown separately so growth is not mistaken for inefficiency.

## Deep dive — sensitivity, failure drills and operating plan

### Stress-testing the waterfall, lever by lever

The landing zone of roughly $\$180$k rests on two factors near $0.52$ multiplying together, so small misses compound rather than average out. Cache hit rate is the most fragile input: the follow-up already shows $40\%$ hits landing near $\$215$k, which implies each point of hit rate is worth roughly $(\$215\mathrm{k}-\$180\mathrm{k})/30 \approx \$1.2$k monthly. Finance's ceiling of $\$182$k therefore needs hit rate to stay within about two points of the assumed $70\%$ — a prefix-layout regression that drops hits to $60\%$ pushes the bill toward $\$192$k and the $70\%$ promise fails even though every other lever delivered. Routing share is next: moving from $60\%$ routed to $45\%$ changes the routing factor from $0.52$ to $0.55 + 0.45 \times 0.12 + 0.45 \times 0.08 = 0.64$, a $23\%$ larger post-routing bill, taking the final figure from about $\$180$k to roughly $\$215$k before batch and output caps partially compensate. Escalation behaves similarly but more quietly: at $8\%$ of routed requests the double-pay term is $0.60 \times 0.08 = 0.048$ of the bill; at $20\%$ escalation it is $0.12$, adding back about $7\%$ of pre-routing spend, near $\$28$k monthly. The combined flip condition can be written directly:

$$\text{final} \approx \$606\mathrm{k} \times f_{\mathrm{trim}} \times f_{\mathrm{cache}}(h) \times f_{\mathrm{route}}(s,e) \times f_{\mathrm{batch}} \times f_{\mathrm{output}} \le \$182\mathrm{k}$$

Output growth is the slow leak: output is $45\%$ of baseline spend at $450$ tokens, so if product changes push average output to $600$ tokens, output spend rises a third and adds roughly $\$40$k monthly after the other levers — enough to erase the margin. Conversely, if a single task exceeds $15$M stable requests monthly, distillation flips from alternate to recommendation, because GPU-hour pricing then beats even the small-model API price.

### Pre-mortem: the month the bill came back

Imagine a prompt-template change by a feature team inserts a per-tenant variable above the cache breakpoint. Hit rate collapses from $70\%$ to single digits within a day, the small model starts failing schema checks on the longer uncached prompts, escalation climbs past $12\%$, and the monthly bill annualises back toward $\$350$k before Finance notices. Detection must be hourly, not monthly: cache hit rate by task with an alert below $55\%$ sustained for two hours; escalation rate above $12\%$ triggering automatic router-threshold rollback to the last green config; cost per successful task by segment on a daily dashboard with a $15\%$ week-over-week alarm; and token-budget violations in the gateway logged as deploy-blocking warnings for the owning team. Rollback is configuration, not code: restore the previous prefix layout from the gateway's versioned templates, pin the affected tasks to frontier if quality strata dropped more than $0.5$ points, and replay the golden set before re-enabling routing. The incident review then adds a CI check that renders prompts for two tenants and diffs the prefix above the breakpoint, so the failure class — not just the instance — is closed.

### 30-60-90 day operating plan

Days 1–30, the two engineers ship context trimming and prompt caching behind the gateway, the product manager pins top-50 accounts to frontier, and the gate is a verified $34\%$ cut with cache hit rate at least $65\%$ and no stratum of the $5{,}000$-case golden set down more than $0.5$ points. Days 31–60, the ML engineer tunes the difficulty router and escalation path, support operations monitors extraction errors landing in CRM fields, and routing expands from shadow to $50\%$ only while escalation stays under $12\%$ and audited task success holds within $0.5$ points of $91.2\%$. Days 61–90, the platform engineer enables batch for the $20\%$ async slice and per-task output caps, Finance receives cost-per-successful-task reporting by segment, and the closing gate is a full month at or under $\$190$k with a written plan for the distillation decision if any task crosses $15$M monthly requests.

### Sources

- Chen, Zaharia and Zou, “FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance” — https://arxiv.org/abs/2305.05176
- Gim et al., “Prompt Cache: Modular Attention Reuse for Low-Latency Inference” — https://arxiv.org/abs/2311.04934

## Rubric

- Bill decomposed input/output, static/dynamic before levers — 20 pts
- Multiplicative waterfall, escalation double-pay counted — 25 pts
- Stratified quality gate with rollback trigger — 20 pts
- Distillation/self-hosting win conditions quantified — 15 pts
- Caching/routing-specific traps — 20 pts

## 60–90 second closing

"The bill is 45% output tokens and two-thirds static prompt, so we attack structure, not the model: trim context, cache the static prefix at a 70% hit rate, route the easy 60% to a small model with escalation for the hard tail, batch the async fifth, cap outputs. Multiplied through, $606k becomes about $180k — Finance's 70% — each lever gated on a stratified eval with automatic rollback past a half-point quality drop. Distillation and self-hosting win later at stable high volume; today they are slower and riskier than routing."
