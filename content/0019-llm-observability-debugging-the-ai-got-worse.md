---
title: LLM Observability: Debugging 'The AI Got Worse'
group: AI Engineering Cases
order: 19
---
# LLM Observability: Debugging 'The AI Got Worse'

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Production LLM feature, 5M requests/day. Support reports quality dropped this week; no deploy by your team. Causes could be: provider model update, prompt/config drift, retrieval corpus change, traffic mix shift, upstream data breakage, or perception noise. Build observability that localises the cause within an hour. Constraints: PII in prompts, logging cost at scale, multiple teams/models/prompts in production.

## Clarifying questions (with assumed answers)

- What is logged today? Request/response, model name, latency — but not prompt version, retrieval docs, or parameters. That gap is the problem.
- Quality signal: thumbs, task success, downstream conversion, sampled human/judge scores.
- Change surface: prompt registry, model versions, index builds, feature flags — all must emit change events.
- Retention: traces 30 days hot, aggregates 13 months.

## Architecture

**Trace schema (OpenTelemetry-style):** Every request emits a trace with spans: input classification, retrieval (doc IDs, scores, index version), prompt assembly (template ID+version, token counts), model call (provider, model version string, parameters, tokens, latency, finish reason), tool calls, guardrail decisions, output, user feedback join key. Prompt/response bodies stored redacted/sampled; hashes always stored for exact-match grouping.

**Change timeline:** Deploys, prompt versions, model version strings observed, index rebuilds, flag flips, provider status — one annotated timeline overlaid on quality/cost/latency charts. Most "mystery regressions" resolve at this step.

**Quality monitoring:** (1) Deterministic signals: format validity, refusal rate, empty/short response rate, tool error rate. (2) Sampled judge scoring (1% traffic, stratified) on rubric criteria. (3) User signals: thumbs rate, regeneration rate, task completion. (4) Distribution drift: input embedding/cluster mix, language mix, retrieval score distribution, output length distribution — PSI/KL alerts.

**Debugging workflow:** Alert → check change timeline → segment quality by model version/prompt version/traffic cluster/language → replay: rerun sampled failing inputs against previous prompt/model/index snapshot in sandbox → isolate variable → fix/rollback → add regression cases to eval suite.

**Cost/latency observability:** Tokens and cost per request by feature/team/model; cache hit rates; p50/p95 latency by span; budget alerts. Quality-per-dollar tracked so model swaps are judged on both.

## Diagram

```text
Request -> trace spans (retrieval/prompt/model/tools)
      -> quality signals: deterministic + 1% judge sample
      -> drift metrics (mix/language/retrieval scores)
Alert -> change timeline -> segment by version/language
      -> replay failing inputs vs old snapshot
      -> isolate variable -> fix/rollback -> eval cases
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Trace volume | 5M req/day × 3KB metadata | 15GB/day metadata; bodies sampled 5% × 8KB = 2GB/day |
| Storage cost | 17GB/day × 30 days hot, columnar compression ~5:1 | ~100GB hot — trivial; bodies are the cost driver if unsampled |
| Judge sampling | 1% × 5M = 50k/day × $0.006 | $300/day for continuous quality signal |
| Detection power | Judge score SD 18, n=50k/day | Daily SE ≈ 0.08 pt — detect 0.5 pt shifts same-day |
| Segment example | Overall thumbs −1.2 pts; segmented: one language −9 pts, others flat | Localises to language-specific corpus/prompt issue in minutes |
| Replay cost | 500 failing inputs × 4 variants × $0.02 | $40 per investigation |

Worked incident (hypothetical): judge groundedness drops 84→76 over 6 hours, no team deploy. Timeline shows index rebuild at drop start; retrieval score distribution shifted; replay with previous index snapshot restores 83. Root cause: chunking change in ingestion pipeline owned by another team. Fix: rollback index, add retrieval-quality gate to index promotion. Time to localise: 35 minutes vs days of anecdote-trading without traces.

Alert design: burn-rate alerts on quality SLOs (e.g., judge score, refusal rate) with segment breakdowns attached; avoid alerting on raw volume changes (marketing campaigns shift mix legitimately — drift metrics explain, quality-per-segment judges).

## Decision

Full trace schema with versioned everything, change timeline, sampled judge quality, drift metrics, and replay tooling. Quantified: ~$300/day judging + modest storage buys same-day detection of half-point quality shifts and hour-scale root-cause isolation at 5M requests/day.

## Alternates

- **Logs + dashboards only (no traces/judge):** cheap, cannot attribute quality changes; wins for low-volume internal tools.
- **Vendor observability platform (LangSmith/Arize-style):** faster to adopt, data leaves your cloud, per-trace pricing at 5M/day needs negotiation; wins for teams without platform capacity.
- **User feedback only:** real but sparse/biased/lagging; wins as complement, never sole signal.

## Scaling 10× / 100×

10× (50M req/day): trace sampling with tail-based retention (keep errors/low scores), streaming aggregation, judge sampling stratified smarter (0.2% suffices statistically). 100×: observability is a data platform — real-time quality control loops auto-rolling-back prompts/models, provider-level scorecards, regulatory audit trails per decision.

## Deployment — AWS / GCP / Azure

AWS: OpenTelemetry → S3/Athena or OpenSearch, Bedrock invocation logging, QuickSight. GCP: Cloud Trace/Logging, BigQuery analytics, Vertex AI. Azure: Application Insights, Log Analytics, Azure OpenAI logging. All: PII redaction pipeline before storage, per-team cost attribution tags, access controls on trace bodies.

## Traps

Logging model name but not version (provider updates invisible); averaging quality over shifting traffic mix (Simpson's paradox); judge sampling biased to short/easy requests; storing full prompts forever creating PII liability; alerts without segment breakdowns causing alert fatigue; no replay capability so root cause stays opinion.

## Follow-ups

**Q: Provider denies changing the model.** Version strings, output-distribution fingerprints (length, refusal phrasing), and replay deltas provide evidence; dual-provider routing gives fallback.
**Q: Quality drop only for one enterprise customer.** Per-tenant segmentation; check their corpus/permissions/config before global rollback.
**Q: Judge itself drifts.** Judge version pinned, calibration set rescored weekly; judge changes treated as deploys on the timeline.
**Q: Cost spiked 40% with flat quality.** Token/cost spans localise: prompt template grew, cache hit rate fell, or retry loop — each has a distinct signature.

## Additional exhibit

Segmentation exhibit: overall quality can fall while every segment improves if traffic mix shifts toward harder queries — Simpson's paradox in production form. Dashboards therefore show mix-adjusted quality alongside raw quality, and alerts fire on within-segment drops, preventing a marketing campaign's harder traffic from triggering a false rollback of a healthy release.

## Deep dive — sensitivity, failure drills and operating plan

### Sampling is powerful until the segment gets small

Continuous judging is startlingly affordable at this scale. Sampling $1\%$ of $5$ million daily requests gives $50{,}000$ judged items; at USD $0.006$ each, that is USD $300$ daily. With judge-score standard deviation $18$, standard error is $18/\sqrt{50{,}000}\approx0.08$ points, so a half-point global shift is visible the same day. Cut sampling to $0.1\%$ and cost falls to USD $30$ daily, while standard error rises to about $0.25$ points — still enough to detect half-point moves over a day, though with less segment detail. The flip appears in slices. A language carrying $2\%$ of traffic contributes only $1{,}000$ judged items daily at $1\%$ sampling, giving standard error near $0.57$ points. A one-point drop in that language is suggestive, not conclusive; stratified oversampling of small but important segments beats uniformly raising the global rate.

$$\mathrm{SE}=\frac{18}{\sqrt{50{,}000}}\approx0.08,\qquad \mathrm{SE}_{2\%\ \mathrm{segment}}\approx\frac{18}{\sqrt{1{,}000}}\approx0.57$$

Storage sensitivity is dominated by bodies, not metadata. Metadata is about $15$ GB daily; sampled bodies at $5\%$ add roughly $2$ GB. Store every $8$ KB body and bodies alone become about $40$ GB daily before replication, alongside a much larger PII liability. If judge cost rises from USD $0.006$ to USD $0.02$, daily judging becomes USD $1{,}000$; still small against $5$ million requests, but enough to justify distilled judges for routine scoring and frontier judges for calibration. The design flips to a vendor platform only if trace volume, retention or team capacity makes internal columnar storage and replay tooling slower to operate than the contract — not because dashboards look nicer.

### Drill: groundedness falls, nobody deployed

At 14:00, sampled groundedness drops from $84$ to $76$ over six hours. Support says “the AI got worse”; the product team has shipped nothing. The change timeline shows an index rebuild at the drop's start, retrieval-score distribution has shifted, and one language accounts for most of the fall while others are flat. Detection thresholds are quality burn-rate alerts with segment breakdowns, retrieval population stability index above $0.2$, refusal or empty-response rate moving beyond its control band, and judge calibration rescoring to exclude judge drift. Replay $500$ failing inputs against the previous index, prompt and model snapshots; in the case, the old index restores groundedness to about $83$, isolating chunking as the culprit.

Rollback promotes the previous index snapshot, freezes ingestion changes, and adds a retrieval-quality gate before future index promotion. If replay instead implicates a provider model version, pin or route traffic to the alternate provider and present version strings plus output-distribution fingerprints as evidence. The incident closes only when the failing inputs become eval cases and the dashboard shows mix-adjusted quality, so a later traffic-mix shift does not trigger a false rollback through Simpson's paradox.

### 30-60-90 days

**Days 1–30 — Observability Platform Lead and Site Reliability Engineer.** Ship the trace schema with prompt, model, index, retrieval and flag versions on every request; redact bodies and sample them. Gate: at least $99\%$ of requests carry complete version fields, and an engineer can segment quality by language and version in under five minutes.

**Days 31–60 — Evaluation Lead and Retrieval Lead.** Add stratified judge sampling, drift metrics, change timeline and replay tooling. Gate: half-point global shifts are detectable same-day, small segments have explicit power labels, and replay of $500$ inputs across four variants stays near USD $40$.

**Days 61–90 — Product Team Leads and Finance Partner.** Add quality-per-dollar, per-team cost attribution and burn-rate alerts with runbooks. Gate: a game-day regression is localised within one hour, alert precision is reviewed weekly, and no alert fires without segment context.

### Sources

- [OpenTelemetry, “Specification”](https://opentelemetry.io/docs/specs/otel/)
- [World Wide Web Consortium, “Trace Context”](https://www.w3.org/TR/trace-context/)

## Rubric and 60–90s closing

Strong: versioned trace schema, change timeline, sampled judging with power maths, drift/segmentation, replay. Weak: "add logging and a dashboard". Closing: "'The AI got worse' is answerable when every request carries its prompt, model, index and retrieval versions, quality is judged continuously on a sample, and changes share one timeline. Segment, replay, isolate the variable — thirty-five minutes to root cause instead of a week of anecdotes, for a few hundred dollars a day."
