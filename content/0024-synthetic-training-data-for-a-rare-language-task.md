---
title: Synthetic Training Data for a Rare-Language Task
group: AI Engineering Cases
order: 24
---
# Synthetic Training Data for a Rare-Language Task

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Build a support-intent classifier + response drafter for Assamese (or any low-resource language): only 800 labelled examples exist, native-speaker annotators are scarce, base models handle the language poorly. Target: intent accuracy ≥88% across 24 intents, drafted replies acceptable to agents ≥80%. Hypothetical volume 60k conversations/month. Synthetic data is necessary — and must not teach the model a translated-English caricature of the language.

## Clarifying questions (with assumed answers)

- What native resources exist? 800 gold examples, some monolingual text (news, Wikipedia), bilingual speakers on team (3), no large parallel corpus.
- Script/register: native script primary, Romanised input common; formal vs colloquial matters for replies.
- Base model: multilingual model with some Assamese; fine-tuning feasible.
- Error cost: misrouted intent = delay; wrong drafted reply caught by agent review (human-in-loop).

## Architecture

**Seed-and-expand pipeline:** (1) Taxonomy + seed set: 800 gold examples curated with native speakers, covering all 24 intents with real phrasing diversity. (2) Generation strategies, mixed: (a) translate-and-adapt: high-quality English/Hindi support examples translated by frontier model, then native-speaker spot-correction of style/register on samples; (b) paraphrase/augmentation of gold seeds (register shift, typos, Romanisation, code-switching with English/Hindi words as users actually type); (c) scenario generation: model writes new examples from intent definitions + persona prompts, grounded in seed style examples (few-shot with gold). (3) Filtering: language-ID + script checks, dedupe (n-gram + embedding), classifier-consistency filter (train interim model, drop examples whose label the ensemble strongly disputes — likely mislabelled), native-speaker audit of random 500 + all low-confidence categories.

**Training:** Fine-tune multilingual encoder/decoder with gold upweighted (600 gold train vs ~21k synthetic is ~1:35 raw; gold repeated ~4x for an effective ~1:8), label smoothing, eval only on held-out gold test set (200 examples, never trained on, never synthetic). Drafting model: SFT on gold replies + audited synthetic replies; agent accept/edit rate as production metric.

**Active learning loop:** Production low-confidence cases routed to native-speaker labelling queue (highest value labels); monthly retrain; synthetic share shrinks as gold grows. Dialect/register coverage tracked per intent.

**Cultural/linguistic QA:** Native speakers review generated reply templates for honorifics, idioms, festival/season references; a style guide distilled from corrections feeds generation prompts.

## Diagram

```text
800 gold Assamese examples (600 train / 200 test)
      -> expand: translate-adapt + paraphrase + scenario gen
      -> filter: LID, dedupe, label-consistency, native audit
      -> fine-tune (gold upweighted) -> eval on gold test only
Production low-confidence -> native labelling -> monthly retrain
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Gold data | 800 examples; 600 train / 200 test | Test SE at 88% accuracy ≈ 2.3 pts — small but honest |
| Synthetic volume | 24 intents × 1,200 examples | 28,800 generated; after filtering ~21k kept (73%) |
| Generation cost | 28.8k × 600 tok frontier model | ~$90 — trivial; audit is the real cost |
| Native audit | 500 samples + corrections, 2 speakers × 20 hrs × $18/hr | ~$720 |
| Accuracy progression (hypothetical) | Gold-only 76% → +synthetic 86% → +active learning 3 months 90% | Synthetic buys +10 pts; gold growth buys the rest |
| Draft accept rate | Agent accepts/edits minor | 81% after synthetic SFT vs 57% zero-shot frontier |
| Cost/conversation | Fine-tuned small model serving | ~$0.002 vs $0.03 frontier API with worse quality |

Filtering value quantified (hypothetical ablation): unfiltered synthetic → 82% accuracy; +consistency/dedupe filtering → 86%; translation-only synthetic (no gold-seeded style) → 83% and register complaints from agents. The gold seed's role is style/distribution anchoring, not volume.

Romanisation handling: 30% of production input is Roman script; augmentation with transliterated variants lifts Roman-input accuracy 71%→87% in hypothetical eval — a slice invisible in aggregate metrics.

## Decision

Gold-seeded, mixed-strategy synthetic generation with aggressive filtering and native-speaker audit, gold-only test set, active-learning loop to replace synthetic with real over time. Quantified: ~$800 total data cost lifts accuracy 76%→86% immediately, with a credible path to 90%+ as production labels accumulate.

## Alternates

- **Zero-shot frontier model:** no training, 68% hypothetical accuracy, register errors, $0.03/conversation; wins for a pilot to collect real data.
- **Hire annotators for 20k gold labels:** best quality, 3–6 months and scarce native speakers; wins long-term — active learning is the bridge.
- **Cross-lingual transfer only (train on Hindi/Bengali, hope):** related languages help some; script/vocabulary gaps cap accuracy ~78% hypothetical; wins as augmentation ingredient, not sole strategy.

## Scaling 10× / 100×

10× (600k conversations, more intents): gold set grows via active learning to 10k+, synthetic share falls; add speech (ASR for the language is its own project). 100× / many rare languages: platformise the pipeline — seed curation, generation, filtering, audit tooling per language; native-speaker community partnerships become the constraint and the moat.

## Deployment — AWS / GCP / Azure

AWS: Bedrock frontier generation, SageMaker fine-tuning/serving. GCP: Vertex AI, strong multilingual models. Azure: Azure OpenAI generation, Azure ML training. All: data residency as required, annotator tooling with access controls, model registry with dataset lineage (which examples synthetic vs gold).

## Traps

Translated-English syntax teaching unnatural phrasing; synthetic test set inflating accuracy; label noise from generation (example drifts to another intent); honorific/register errors offending users; Roman-script users ignored; synthetic data overwhelming gold style (ratio and upweighting matter).

## Follow-ups

**Q: Accuracy plateaus at 86% despite more synthetic.** Distribution mismatch — spend on gold active learning for confused intent pairs, not more generation.
**Q: Two intents chronically confused.** Inspect gold examples; taxonomy may need merge/split; targeted seed collection for those intents.
**Q: Native speakers say drafts sound "translated".** Style-guide feedback into generation, more gold-seeded paraphrase, less direct translation; agent edit distance tracked.
**Q: New dialect region launches.** Collect 200 seed examples from region before trusting model; slice metrics by region.

## Additional exhibit

Register exhibit: generated replies initially used overly formal pronouns for everyday support chats; native auditors flagged this in 31% of sampled drafts. Adding register-tagged seed examples and a style guide cut the flag rate to 6%, and agent edit distance fell correspondingly — a quality dimension invisible to intent accuracy alone.

## Rubric and 60–90s closing

Strong: gold anchoring, mixed generation strategies, filtering ablation, gold-only eval, active learning, script/register slices. Weak: translate 50k English examples and train. Closing: "Eight hundred gold examples anchor style and truth; synthetic data generated three ways and filtered hard supplies volume; native speakers audit; and the test set stays purely gold so we cannot fool ourselves. That lifts accuracy ten points for under a thousand dollars, while active learning steadily replaces synthetic with real."
