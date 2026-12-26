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

## Rubric and 60–90s closing

Strong: versioned trace schema, change timeline, sampled judging with power maths, drift/segmentation, replay. Weak: "add logging and a dashboard". Closing: "'The AI got worse' is answerable when every request carries its prompt, model, index and retrieval versions, quality is judged continuously on a sample, and changes share one timeline. Segment, replay, isolate the variable — thirty-five minutes to root cause instead of a week of anecdotes, for a few hundred dollars a day."
