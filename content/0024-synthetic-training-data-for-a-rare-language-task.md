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

## Deep dive — sensitivity, failure drills and operating plan

### How much trust 200 gold test examples can carry

The gold-only test set is honest but small: at $88\%$ accuracy on $200$ examples the standard error is $\sqrt{0.88 \times 0.12 / 200} \approx 2.3$ points, so the reported climb $76\% \to 86\% \to 90\%$ has overlapping uncertainty at each step even though the direction is corroborated by agent accept rates. To distinguish $86\%$ from $88\%$ reliably would need roughly:

$$n \approx \frac{1.96^2 \times 0.87 \times 0.13}{0.01^2} \approx 4{,}300\ \text{gold examples}$$

for a $\pm1$-point interval, which is exactly why active learning labels should first enlarge the test set for confused intent pairs rather than only feeding training. Synthetic ratio is the next sensitivity: $21$k kept synthetic against $600$ gold training examples upweighted fourfold gives an effective ratio near $1{:}8.75$ gold-to-synthetic. Halving the upweight to $2\times$ moves that to $1{:}17.5$ and, judging by the translation-only ablation at $83\%$ with register complaints, risks style drift for perhaps a point of headline accuracy; doubling synthetic volume instead would mostly duplicate existing phrasings after dedupe, since filtering already discards $27\%$ of generations. Economics flip at low volume: serving saves $\$0.03-\$0.002=\$0.028$ per conversation, or $\$1{,}680$ monthly at $60$k conversations, repaying the roughly $\$800$ data cost in under a month. At $5$k conversations monthly the saving is $\$140$, payback stretches past five months, and the zero-shot frontier pilot — collecting real examples meanwhile — becomes the right recommendation despite its $68\%$ accuracy. The Roman-script slice deserves its own sensitivity line: it is $30\%$ of traffic, so if Roman accuracy slipped back from $87\%$ to $71\%$ while native-script accuracy held at $90\%$, blended accuracy would fall to $0.7 \times 90 + 0.3 \times 71 = 84.3\%$, missing the $88\%$ target while aggregate dashboards still looked respectable.

### Failure drill: fluent, confident, wrong register at scale

Suppose a generation prompt change quietly drops the register-tagged seed examples, and the next monthly model starts addressing users with overly formal pronouns and translated-English sentence structure. Intent accuracy may not move at all, so detection must watch drafting quality directly: native-speaker audit flag rate on sampled drafts rising above $10\%$ (against the improved $6\%$ baseline, and the original $31\%$ failure), agent edit distance on accepted drafts increasing by more than $15\%$ week over week, and draft accept rate falling below $75\%$ from its $81\%$ level. Any two of those three freeze promotion. Rollback restores the previous model version and, just as importantly, the previous dataset snapshot, because the defect lives in the data recipe; the generation prompts are then diffed against the style guide, a fresh $500$-sample native audit is run before retraining, and the incident is recorded in dataset lineage so the contaminated synthetic batch is excluded rather than silently regenerated. A parallel drill covers a new dialect region: if slice accuracy for that region trails the global figure by more than $5$ points, its traffic routes to agents with draft assistance disabled until $200$ regional seeds are collected.

### 30-60-90 day operating plan

Days 1–30, the language lead (a native speaker) curates the $800$ gold examples and style guide while the ML engineer builds the three generation strategies and filters; the gate is filter keep-rate near $73\%$, native audit flag rate under $10\%$, and no synthetic example leaking into the $200$-example test set. Days 31–60, the support operations manager pilots drafted replies with agents on the top intents, engineering reports accuracy separately for native and Roman script, and expansion requires intent accuracy at least $86\%$ on gold test, Roman slice within $4$ points of native, and agent accept rate at least $78\%$. Days 61–90, the annotation coordinator runs the active-learning queue from low-confidence production cases, the ML engineer retrains monthly with shrinking synthetic share, and the phase gate is gold training data doubled, test set enlarged toward $500$ examples for the most confused pairs, and accuracy trending to $90\%$ without register flags rising.

### Sources

- Xue et al., “mT5: A Massively Multilingual Pre-trained Text-to-Text Transformer” — https://arxiv.org/abs/2010.11934
- Wang et al., “Self-Instruct: Aligning Language Models with Self-Generated Instructions” — https://arxiv.org/abs/2212.10560

## Rubric and 60–90s closing

Strong: gold anchoring, mixed generation strategies, filtering ablation, gold-only eval, active learning, script/register slices. Weak: translate 50k English examples and train. Closing: "Eight hundred gold examples anchor style and truth; synthetic data generated three ways and filtered hard supplies volume; native speakers audit; and the test set stays purely gold so we cannot fool ourselves. That lifts accuracy ten points for under a thousand dollars, while active learning steadily replaces synthetic with real."
