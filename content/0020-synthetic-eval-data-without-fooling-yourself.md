---
title: Synthetic Eval Data Without Fooling Yourself
group: AI Engineering Cases
order: 20
---
# Synthetic Eval Data Without Fooling Yourself

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Your team needs eval sets for a support/RAG/agent product but real labelled data is scarce: 300 human-labelled cases, need 5,000 covering edge cases, languages, adversarial inputs. Synthetic generation is tempting and dangerous: models generate easy, stereotyped cases, share blind spots with the system under test, and inflate scores. Design synthetic eval generation that actually predicts production quality. Hypothetical: release gates depend on these evals; a fooled gate ships regressions.

## Clarifying questions (with assumed answers)

- What decisions ride on evals? Release gating, model selection, prompt iteration.
- Seed data: 300 real cases + production logs (unlabelled) + domain documents/taxonomy.
- Generator vs system models: can use a different, stronger model family for generation/judging.
- Human budget: ~40 expert-hours/month for labelling/audit.

## Architecture

**Generation strategy — coverage-driven, not volume-driven:** Build a coverage matrix first: intent × difficulty × language × edge condition (ambiguous, missing info, adversarial, out-of-scope, multi-hop). Generate to fill cells, seeded from real cases (paraphrase, entity swap, difficulty escalation) and from documents (questions whose answers are in specific passages, plus unanswerable variants). Persona/scenario conditioning for diversity (frustrated user, terse user, non-native phrasing, typos).

**Anti-self-deception controls:**
1. **Generator ≠ system ≠ judge** model families where possible; shared blind spots are the core failure.
2. **Real-data anchor:** Every eval report shows real-300 score and synthetic score separately; synthetic set is trusted only while rank-correlation with real set holds across model variants (target Spearman ≥0.85). Divergence triggers investigation, not celebration.
3. **Difficulty calibration:** Generate, then filter by system performance distribution — keep cases where strong and weak models disagree; discard cases everything passes (no signal) and cases nothing passes (likely mislabelled/impossible) after human spot-check.
4. **Label verification:** Reference answers grounded in source docs with citations; independent verifier model + human audit of 5% sample; label error rate target <3%.
5. **Contamination control:** Synthetic eval data never enters training/fine-tuning corpora; canary strings; generation prompts/seeds versioned; held-out synthetic refresh quarterly so teams cannot overfit the set.
6. **Production mining loop:** Real failures from logs (low judge scores, thumbs-down, escalations) converted to labelled cases monthly — synthetic fills gaps, production keeps it honest.

**Adversarial slice:** Dedicated generation for injection, jailbreak, PII extraction, policy edge cases with security review; these gate separately with zero-tolerance categories.

## Diagram

```text
Coverage matrix (intent x difficulty x language x edge)
      -> generate from real seeds + docs
      -> difficulty filter (keep model-disagreement cases)
      -> label verify + 5% human audit
Real-300 anchor score  vs  synthetic score
      Spearman < 0.85 -> freeze gating, investigate
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Generation cost | 5,000 cases × 2.5k tok generation + verification | ~$60–120 total — cost is not the constraint |
| Human audit | 5% × 5,000 = 250 cases × 3 min | 12.5 expert-hours per refresh |
| Real anchor | 300 cases, score SD ~20 pts | SE ≈ 1.2 pts — anchor detects large divergence, synthetic gives precision |
| Synthetic precision | 5,000 cases | SE ≈ 0.3 pts — precise, but possibly precisely wrong without anchor |
| Difficulty filter | Hypothetical: 38% generated cases pass all models | Discarded/regenerated harder; effective set 3,100 discriminative cases |
| Correlation check | 6 model variants scored on real vs synthetic | Spearman 0.91 healthy; <0.85 freeze gating on synthetic |

Worked failure (hypothetical): synthetic score rises 82→89 after prompt change; real-300 flat at 74; production thumbs unchanged. Diagnosis: generator produced questions phrased like the new prompt's examples — style leakage. Fix: regenerate seeds from production logs, diversify phrasing personas, re-check correlation before gating resumes.

Coverage accounting: report per-cell counts and scores; a cell with <30 cases is labelled "insufficient evidence" rather than silently averaged.

## Decision

Coverage-matrix generation from real seeds + documents, separate generator/judge families, difficulty filtering, human audit, and a real-data anchor with correlation monitoring. Quantified: synthetic gives ±0.3-point precision for ~$100; the 300-case real anchor and Spearman ≥0.85 rule are what make that precision meaningful.

## Alternates

- **Human-labelled only, grow slowly:** most trustworthy, 5,000 cases ≈ 250+ expert-hours and months; wins for small high-stakes suites.
- **Production logs as eval (weak labels from outcomes):** real distribution, noisy labels, biased to current users; wins as complement and seed source.
- **Public benchmarks:** zero cost, wrong distribution, contamination risk; wins for base-model selection, not product gating.

## Scaling 10× / 100×

10× (50k cases, many products): generation pipelines per domain with shared coverage tooling, automated correlation monitoring, synthetic user simulators for multi-turn/agent evals. 100×: eval data becomes a continuously refreshed simulation of production; the scarce resource is human judgement for anchoring — spend it on audit and taxonomy, never bulk labelling.

## Deployment — AWS / GCP / Azure

AWS: Bedrock generation/judge models, S3 dataset registry with versioning, Step Functions pipelines. GCP: Vertex AI, BigQuery coverage analytics. Azure: Azure OpenAI, Fabric. All: dataset access controls, contamination canaries, lineage from seed → generated case → audit verdict.

## Traps

Generator and system sharing blind spots; easy-case inflation; labels generated by the same model that wrote the question (circular); synthetic style leaking prompt examples; training on eval data; reporting one blended score hiding real-vs-synthetic divergence; adversarial slice averaged away.

## Follow-ups

**Q: Synthetic and real scores diverge.** Freeze gating on synthetic, error-analyse divergent cells, regenerate from production seeds, recalibrate correlation.
**Q: Edge case has no ground truth (ambiguous request).** Label acceptable behaviour classes (clarify/escalate) rather than one answer; judge against class.
**Q: Team wants to fine-tune on synthetic eval cases that fail.** Forbidden for eval set; generate a separate training set with different seeds, keep eval pristine.
**Q: Languages with no expert labellers.** Native-speaker contractors for anchor set; synthetic-only languages labelled provisional, no hard gating.

## Additional exhibit

Coverage exhibit: the matrix might show 420 English billing cases but only 12 Spanish adversarial cases; the report labels the Spanish adversarial cell 'insufficient evidence' instead of letting its noisy 58% score hide inside a blended 84%. Generation budget then flows to thin cells first, which is where release risk actually concentrates.

## Deep dive — sensitivity, failure drills and operating plan

### Precision is cheap; being precisely wrong is the risk

The synthetic set's seduction is numerical. Five thousand cases give standard error near $20/\sqrt{5{,}000}\approx0.3$ points, while the $300$-case real anchor has standard error about $20/\sqrt{300}\approx1.2$ points. Synthetic scores can therefore distinguish tiny prompt changes that the real set cannot. But if generator, system and judge share blind spots, that precision measures agreement with a fiction. The governing sensitivity is correlation across model variants: at Spearman $\rho\geq0.85$, synthetic ranking is trusted for gating; below $0.85$, gating freezes even if the synthetic score looks beautiful. A rise from $82$ to $89$ synthetically while the real anchor stays at $74$ is not an improvement to celebrate. It is evidence of style leakage until proved otherwise.

$$\mathrm{SE}_{\mathrm{synthetic}}\approx\frac{20}{\sqrt{5{,}000}}\approx0.28,\qquad \mathrm{SE}_{\mathrm{real}}\approx\frac{20}{\sqrt{300}}\approx1.15$$

Difficulty filtering changes effective size. If $38\%$ of generated cases pass every model, only about $3{,}100$ discriminative cases remain, and standard error rises to roughly $0.36$ points. Still precise, but coverage cells matter more than the total: a Spanish adversarial cell with $12$ cases cannot support a release claim, however large the English billing cell becomes. Label quality has a similar cliff. At the $3\%$ label-error ceiling, about $150$ of $5{,}000$ labels are wrong. Human audit of $5\%$ means $250$ cases and $12.5$ expert-hours; cutting audit to $1\%$ saves ten hours but leaves only $50$ inspected labels, too few to estimate a $3\%$ error rate tightly. If the real anchor shrinks to $100$ cases, its standard error becomes $2$ points and divergence detection weakens sharply. Spend the $40$ expert-hours monthly on anchor and audit, not bulk generation.

### Pre-mortem: the prompt learns the exam's accent

A prompt revision adds examples phrased like the synthetic generator's favourite templates. Synthetic score jumps seven points, the team prepares to ship, and production thumbs do not move. Real-anchor score is flat, and per-cell analysis shows gains concentrated where generated questions echo the new examples. Detection is built into reporting: real and synthetic scores are never blended, Spearman correlation across at least six variants is recomputed, label-audit error is tracked by cell, and any cell under $30$ cases is labelled insufficient evidence. Thresholds are correlation below $0.85$, synthetic-real divergence beyond roughly two anchor standard errors, label error above $3\%$, or adversarial failures being averaged into a passing mean.

Rollback freezes release gating on the synthetic set, withdraws the prompt decision that relied on it, and regenerates seeds from production logs with diversified personas and phrasing. Contaminated or style-leaked cases are retired, canary strings are checked against training corpora, and the refreshed set runs in shadow until correlation recovers. The team may still use synthetic cases for debugging; it may not use them to approve a release.

### 30-60-90 days

**Days 1–30 — Evaluation Lead and Domain Experts.** Build the coverage matrix across intent, difficulty, language and edge condition; protect the $300$-case real anchor. Gate: every cell has a target count, generator/system/judge families are separated where feasible, and synthetic data is barred from training corpora.

**Days 31–60 — Data Platform Engineer and Labelling Operations Manager.** Generate from real seeds and documents, filter non-discriminative cases, verify labels and audit $5\%$. Gate: label error below $3\%$, cells under $30$ cases flagged, and generation lineage is traceable from seed to audit verdict.

**Days 61–90 — Release Manager and Security Reviewer.** Add adversarial slices, monthly production-failure mining and quarterly held-out refresh. Gate: Spearman correlation at least $0.85$ before gating, zero-tolerance categories reported separately, and divergence automatically freezes synthetic-based approvals.

### Sources

- [Wang et al., “Self-Instruct: Aligning Language Models with Self-Generated Instructions”](https://arxiv.org/abs/2212.10560)
- [Xu et al., “WizardLM: Empowering Large Language Models to Follow Complex Instructions”](https://arxiv.org/abs/2304.12244)

## Rubric and 60–90s closing

Strong: coverage matrix, family separation, difficulty filtering, real-anchor correlation, contamination control. Weak: "generate 5,000 questions with GPT and score". Closing: "Synthetic evals are cheap precision; the danger is being precisely wrong. Generate against a coverage matrix from real seeds, keep generator, system and judge in different families, filter for discriminative difficulty, audit labels — and never gate on synthetic scores unless they still track the real labelled anchor."
