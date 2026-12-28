---
title: LLM Deployment: Canary, Shadow and Rollback for Prompts+Models
group: AI Engineering Cases
order: 37
---
# LLM Deployment: Canary, Shadow and Rollback for Prompts+Models

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A support AI handling **1.8M conversations/month** ships prompt/model changes weekly. Last quarter two changes silently degraded resolution rate by 3–4 points for days before anyone noticed; one provider model update changed tone overnight. Objective: a deployment pipeline where every prompt, model, retrieval or tool change is versioned, eval-gated, shadow-tested, canaried with automatic rollback, and attributable in production logs. Constraints: quality is probabilistic (no exact-match tests), human labels lag 48h, changes must ship same-day for incident fixes.

## Clarifying questions (answers I would proceed on)

- What counts as a "change"? *Prompt, model version, temperature, retrieval index, tool schema, guardrail rules — all versioned as one release unit.*
- Fast quality signals? *CSAT thumbs (4% response), escalation-to-human rate, containment, schema/tool error rates — available within minutes.*
- Traffic segmentation? *By intent, language, customer tier; enterprise tier gets changes last.*
- Rollback speed requirement? *<5 minutes, no deploy needed — config flip.*

## Structure

Treat the whole AI configuration as a versioned artifact; offline eval gate → shadow (score, don't serve) → canary 1%→10%→50% with sequential statistical monitoring → full, with automatic rollback on guardrail breach. Every production response logs release ID so any metric can be sliced by version.

## Diagram

```text
Release = {prompt, model, params, index, tools} versioned
      -> offline eval gate -> shadow 5% (scored, unseen)
      -> canary 1% -> 10% -> 50% (sequential test)
      -> monitor containment/escalation/cost/latency
      trigger breached -> config flip rollback (<5 min)
```

## Quantified model solution

### Pipeline exhibit

| Stage | Mechanism | Gate |
|---|---|---|
| Version | Release = {prompt hash, model pinned version, params, index version, tool schemas} in git + registry | Immutable; diff viewable |
| Offline eval | 4,000-case golden set + 1,000 adversarial; judge + deterministic checks | No regression >0.5pt overall, >1.5pt any segment |
| Shadow | 5% of live traffic mirrored; candidate answers scored, never shown | Judge win-rate ≥48% vs current, latency/cost within 10% |
| Canary | 1% → 10% → 50%, min 2h or 20k conversations per step, stratified by intent/tier | Sequential test on escalation + CSAT |
| Monitor | Per-release dashboards: containment, escalation, CSAT, tool errors, cost/conv, latency | Auto-rollback triggers below |
| Rollback | Config pointer flip to previous release; prompts/models are data, not code | <5 min, rehearsed monthly |

### Statistical maths: how fast can a canary detect harm?

Baseline escalation rate 18%. Detecting a +2-point rise (18%→20%) at 80% power, α=0.05 needs roughly:

```
n per arm ≈ (1.96+0.84)^2 x [0.18x0.82 + 0.20x0.80] / 0.02^2
          ≈ 7.84 x 0.3076 / 0.0004 ≈ 6,030 conversations/arm
At 1% canary of 60k conv/day = 600/day -> 10 days. Too slow.
At 10% canary = 6,000/day -> ~1 day per step. Acceptable.
```

So 1% canary only catches catastrophes (error rates, latency, cost spikes); quality detection needs 10%+ or judge-scored shadow comparisons, which are paired (same conversation, both versions) and far more sensitive: 5,000 shadow pairs detect ~2-point win-rate shifts. Design consequence: shadow does the quality gate, canary does the safety/economics gate, and nobody pretends a 1% canary proves quality.

Auto-rollback triggers (any, sustained 30 min): tool/schema error rate >2x baseline, escalation +3 points vs control, cost/conversation +25%, p95 latency +40%, guardrail block rate anomaly. Rollback is automatic for safety triggers, human-approved for quality triggers during business hours — but the flip itself is one click either way.

Provider model updates: pin dated versions; a provider deprecation becomes a scheduled migration through the same pipeline, never a surprise. Weekly "drift probe": golden set re-run against production release; score movement >1 point without a release change means the world moved (provider, data, traffic mix) and gets investigated like an incident.

**Recommendation:** build release registry + logging first (week 1–2), offline/shadow gates (week 3), canary with auto-rollback (week 4). Incident-fix path: expedited lane with shadow-only gate and 10% canary, still versioned and rollback-able.

## Two alternates, when each wins

- **Feature flags + manual QA only.** Wins for low-volume internal tools (<10k conv/month) where a bad day is cheap. Loses here: probabilistic quality and 1.8M conversations make manual QA theatre.
- **Full blue/green with human-labelled evaluation per release.** Wins when releases are monthly and stakes are regulatory. Loses on velocity: 48h label lag × weekly releases means the pipeline is always the bottleneck, so teams route around it.

## Scaling

At 10x conversations, canary steps shorten (statistics fill faster) but segmentation matters more: canary by intent×language cells so a regression in one cell is not diluted. At 100x, release management becomes a platform: per-tenant release pinning, regional rollouts, and eval-set governance (who may add cases, preventing gate-gaming) dominate.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Config/release registry | AppConfig + DynamoDB | Cloud Deploy + Firestore | App Configuration + Cosmos DB |
| Traffic splitting | ALB weighted targets / API Gateway | Cloud Run revisions / GKE | Container Apps revisions |
| Shadow mirroring | Lambda/Kinesis mirror | Pub/Sub mirror | Event Hubs mirror |
| Eval/judge | Bedrock Evaluations + custom | Vertex AI evaluation | AI Foundry evaluations |
| Metrics/alerts | CloudWatch alarms → rollback Lambda | Cloud Monitoring → Workflows | Azure Monitor → Functions |

Keep release definitions cloud-neutral YAML in git; the pipeline logic (gates, triggers) is the asset.

## Traps

- Versioning the prompt but not the model/index/tools; the unversioned component is the one that changes.
- Golden set that only grows from past failures — it becomes a regression museum, blind to new intents; refresh from production sampling.
- Judge model from the same family/version as the candidate, grading its own style as quality.
- Canary traffic unrepresentative (internal users, one language) declaring a global win.
- Rollback that requires a deploy; if it is not a config flip rehearsed monthly, it does not exist.
- Averaging metrics across releases in dashboards; unattributed metrics hid the original incidents.
- Expedited lane becoming the normal lane; audit its usage rate.

## Follow-ups, with answers

**Shadow win-rate 52% but canary escalation rises?** Judge and users disagree — trust escalation; inspect segments where they diverge, likely tone/effort effects judges miss. Hold rollout.
**Golden set passes, production degrades?** Distribution shift: new intent, changed help-centre content, provider drift. Drift probe + per-intent canary slicing localises it.
**Change must ship in 1 hour for an incident?** Expedited lane: shadow gate, 10% canary 30 min, auto-rollback armed, post-hoc full eval within 24h.
**Cost/conversation jumps 30% with quality flat?** Rollback trigger fires; usual cause is context bloat or retry loops in a tool change.
**Who approves releases?** Automated gates approve; humans approve gate *changes*. Separation prevents deadline pressure eroding thresholds.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: detection time is a function of traffic and effect size

The canary maths generalises brutally. Required sample per arm scales as $n \propto 1/\delta^2$ for effect size $\delta$: detecting a $+2$-point escalation rise from an $18\%$ baseline needs $\sim 6{,}030$ conversations/arm, but detecting $+1$ point needs roughly $4\times$ that, $\sim 24{,}000$/arm — at a $10\%$ canary of $60$k conversations/day that is $4$ days, not $1$. Halving traffic to $30$k/day doubles every detection time; a $1\%$ canary then needs $20$ days to see a $2$-point harm, which is why it only catches catastrophes. Baseline rate matters in the other direction: if escalation were $8\%$ instead of $18\%$, detecting $+2$ points needs $7.84 \times (0.08 \times 0.92 + 0.10 \times 0.90)/0.0004 \approx 3{,}200$/arm, nearly twice as fast. CSAT is far weaker than it looks: at $4\%$ response, a $10\%$ canary yields $\sim 240$ CSAT responses/day, so a $3$-point CSAT drop is undetectable for weeks — anyone gating rollout on CSAT alone is gating on noise. Shadow pairing is the sensitivity hero precisely because it removes conversation-mix variance: $5{,}000$ paired comparisons detect $\sim 2$-point win-rate shifts that unpaired canary needs $12{,}000$ conversations for. But shadow has its own flip condition: if judge win-rate and user escalation disagree (shadow $52\%$, escalation rising), the judge is measuring style, and the pipeline must trust escalation. Judge bias is quantifiable — if the judge comes from the same model family as the candidate and inflates its win-rate by even $3$ points, the $\ge 48\%$ shadow gate passes genuinely worse releases. Cost triggers flip fastest of all: a $+25\%$ cost/conversation rise is detectable within hours at $1\%$ canary because cost variance per conversation is far lower than escalation variance, which is why safety/economics gates belong to canary and quality gates to shadow.

$$
n_{\text{arm}} \approx \frac{(1.96+0.84)^2 \left[p_1(1-p_1)+p_2(1-p_2)\right]}{\delta^2}, \qquad \delta = 0.01 \Rightarrow n \approx 24{,}000
$$

### Failure drill: the Friday prompt that degrades one language

A prompt tightening improves English containment but breaks Spanish tool-calling; pooled metrics move $0.2$ points and look fine while Spanish escalation rises $6$ points. Detection must be segmented or it does not exist: escalation, tool/schema error rate and guardrail block rate sliced by intent×language×tier per release, alerting when any cell with $\ge 500$ conversations/day diverges $>3$ points from control for $30$ minutes; drift probe on the golden set weekly, paging on $>1$-point movement without a release change. Rollback is a config-pointer flip to the previous release in under $5$ minutes, rehearsed monthly, with the expedited lane audited so it does not become the default path. The drill: inject a deliberately degraded prompt into a $1\%$ canary in staging-like production slice and verify the segmented alert fires and rollback completes before the $10\%$ step would have started.

### 30-60-90 operating plan

Days 0–30 (Platform lead + Support Analytics): release registry, immutable versioning of prompt+model+index+tools, per-release logging; gate is $100\%$ of production responses carrying a release ID, sliceable in dashboards. Days 31–60 (Eval lead + AI engineers): offline golden/adversarial gates and $5\%$ shadow scoring; gates are no segment regression $>1.5$ points offline, shadow win-rate $\ge 48\%$ with a judge from a different model family, and judge-vs-escalation agreement tracked on every release. Days 61–90 (SRE + Release manager): canary $1\% \to 10\% \to 50\%$ with sequential monitoring and auto-rollback triggers armed; gates are rollback drill $<5$ minutes, detection of an injected $+3$-point escalation regression within one canary step, and expedited-lane usage $<20\%$ of releases. A release that cannot be attributed cannot ship — that is the whole programme in one rule.

### Sources

- [Canarying releases, Google SRE Workbook](https://sre.google/workbook/canarying-releases/)
- [Holistic evaluation of language models (HELM)](https://arxiv.org/abs/2211.09110)

## Rubric

- Release unit includes prompt+model+index+tools, pinned versions — 20 pts
- Canary power maths; shadow vs canary roles separated — 25 pts
- Auto-rollback triggers numeric and rehearsed — 20 pts
- Per-release attribution in logs/metrics — 15 pts
- Drift detection for provider/world changes — 20 pts

## 60–90 second closing

"Two silent degradations happened because changes were unversioned and metrics unattributed. Now every prompt, model, index and tool change ships as one immutable release: offline eval gate, shadow scoring on 5% of live traffic, then canary steps with automatic rollback. The statistics matter — a 1% canary needs ten days to detect a two-point escalation rise, so shadow pairs carry the quality gate and canary carries safety and cost. Rollback is a config flip under five minutes, rehearsed monthly. Provider updates become scheduled migrations through the same pipeline, never surprises."
