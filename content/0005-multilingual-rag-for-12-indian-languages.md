---
title: Multilingual RAG for 12 Indian Languages
group: AI Engineering Cases
order: 5
---
# Multilingual RAG for 12 Indian Languages

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Citizen-services assistant answering in Hindi, Bengali, Telugu, Marathi, Tamil, Urdu, Gujarati, Kannada, Malayalam, Odia, Punjabi and Assamese (plus English), over scheme guidelines, FAQs and forms that exist mostly in English/Hindi. Users mix scripts (Roman Hindi/Hinglish is common), ask by voice, and need exact eligibility numbers. Hypothetical: 5M queries/month, p95 <3s text, answer in the user's language and script, citations to source documents.

## Clarifying questions (with assumed answers)

- Source language coverage? 70% English, 25% Hindi, 5% other — so cross-lingual retrieval is mandatory, not translation of the whole corpus upfront.
- Script expectations? Reply in native script, but mirror Roman script if the user typed Roman.
- Voice share? 40% voice notes; ASR errors compound retrieval errors.
- Which languages are low-resource here? Assamese/Odia have far less training data; quality will differ by language and must be measured per language.

## Architecture

**Language handling:** Script + language ID on input (fastText-style classifier, handles Romanised text), transliteration normalisation for indexing (Roman Hindi → Devanagari canonical form kept alongside original). Query kept in original language for retrieval — modern multilingual embeddings (e.g., BGE-M3 / multilingual E5 class) map all 12 languages into one vector space, so a Tamil query retrieves English chunks directly.

**Retrieval:** Single multilingual hybrid index (BM25 per-language analysers + shared vectors), reranker multilingual. Chunking preserves tables of eligibility/income thresholds as structured text; numbers/dates also extracted to fields so generation copies them exactly.

**Generation:** Answer in user's language, grounded in retrieved passages, citations shown with source title (translated) + original snippet on tap. Glossary enforcement: scheme names, legal terms kept in official form with transliteration. A per-language quality gate: if retrieval confidence low for low-resource languages, fall back to Hindi/English answer with a notice rather than fluent nonsense.

**Voice:** Streaming ASR per language (IndicWhisper-class models), confidence-scored; low-confidence transcripts trigger a clarifying repeat-back for numbers ("₹2 lakh income — correct?").

**Eval:** Native-speaker labelled sets, minimum 300 queries/language, measuring retrieval recall@8, answer correctness, and script appropriateness separately per language — aggregate metrics hide Assamese failures behind Hindi volume.

## Diagram

```text
User (12 Indic langs + Roman script) -> LID/script detect
      -> transliteration normalise -> multilingual embedding
                                          |
                              [Shared hybrid index]
                               BM25 per-lang + vectors
                                          v
                              rerank -> generate in
                              user language/script
                                          |
                    low confidence -> Hindi/English + notice
Voice: streaming ASR -> same path -> TTS sentence stream
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Corpus | 800k docs × 8 chunks | 6.4M chunks; embedding ~$51 one-off |
| Token inflation | Indic scripts tokenise 2–4× English per word on many tokenisers | Hindi answer 300 words ≈ 900–1,200 tokens vs 400 English |
| Cost/query | 5k context + 800 output tokens, mid-tier model | ~$0.02 text; voice adds ASR $0.006/min ≈ $0.004 |
| Monthly | 5M queries × ~$0.022 blended | ~$110k/mo; small-model routing for top FAQs cuts ~35% |
| Recall gap (hypothetical) | recall@8: Hindi 90%, Tamil 86%, Assamese 74% | Assamese needs query translation augmentation |
| Translation augmentation | Translate corpus titles/summaries into 4 weakest languages | +recall 74%→83% for ~$8k one-off |

Decision maths: translating the full corpus into 12 languages = 6.4M chunks × 12, stale on every update, and translation errors become ground truth. Cross-lingual retrieval + generate-in-language avoids that; targeted augmentation only where measured recall lags.

Latency: LID 20ms, retrieval 250ms, rerank 300ms, generation streaming; voice adds ASR partials so perceived latency stays <2s to first audio with TTS sentence streaming.

## Decision

One multilingual index, cross-lingual retrieval, generation in the user's language/script, per-language eval gates, augmentation only for measured weak languages. Quantified: avoids 12× corpus duplication, ~$0.022/query, with explicit recall floors per language (≥80% or the language launches with fallback behaviour).

## Alternates

- **Translate everything into English, answer, translate back:** strong retrieval, but double translation mangles numbers, names and honorifics, adds 600ms+; wins when corpus is small and languages are 2–3.
- **Separate index/model per language:** best per-language tuning, 12× operational burden, sparse data for low-resource languages; wins for Hindi-only scale products.
- **English-only with UI translation:** cheapest, fails the actual user need and trust.

## Scaling 10× / 100×

10× (50M queries/mo): cache top scheme FAQs per language (head-heavy: top 200 intents = 55% volume), fine-tune a small multilingual model on accepted answers, regional ASR/TTS capacity. 100×: dialect handling (Bhojpuri, Rajasthani as spoken variants), offline/IVR channels for feature phones, and federated corpora per state government — governance, not modelling, becomes the constraint.

## Deployment — AWS / GCP / Azure

AWS: Bedrock multilingual models, OpenSearch, Transcribe (limited Indic coverage — check per language), Polly voices. GCP: Vertex AI, Translation API, Speech-to-Text with Indic models, strong regional presence in Mumbai/Delhi. Azure: Azure OpenAI, AI Search, Speech service with broad Indic voices. Data residency: keep citizen data in India regions (ap-south-1 / asia-south1 / Central India) regardless of cloud.

## Traps

Evaluating in aggregate; Roman-script users forced into Devanagari; numbers converted wrongly between lakh/crore and million; honorific/register errors destroying trust; ASR silently mishearing income figures; machine-translated corpus treated as authoritative over the English original.

## Follow-ups

**Q: User code-switches mid-sentence.** LID at sentence level; retrieve with the full mixed query (embeddings handle it), reply in the dominant language/script.
**Q: Assamese recall stays below floor.** Augment with translated summaries, add Assamese BM25 analyser tuning, human-reviewed FAQ pack for top 100 intents; launch gated, not silent.
**Q: Scheme rules changed yesterday.** Source versioning + effective-date metadata; answers cite the version and date, stale chunks tombstoned.
**Q: User asks in Urdu script but sources use Hindi terms.** Glossary mapping for scheme vocabulary across scripts; keep official names untranslated.

## Additional exhibit

Script exhibit: a user typing 'mera ration card kab banega' in Roman Hindi receives a Roman-Hindi answer citing the state portal guideline, while the same question in Devanagari receives Devanagari. Retrieval uses both original and transliterated forms, so script choice does not change which guideline is found; eval slices report recall separately for Roman and native script per language.

## Deep dive — sensitivity, failure drills and operating plan

### Per-language maths hides inside the average

Blended cost is $5$M queries at about $\$0.022$, or $\$110{,}000$ monthly. Token inflation makes that average fragile. A $300$-word Hindi answer may need $900$–$1{,}200$ output tokens versus $400$ in English, so if voice and Indic-script share rise, output cost can double for those slices while English dashboards look calm. Suppose $40\%$ voice share grows to $60\%$ and ASR adds $\$0.004$ to those queries; blended cost rises by $0.20\times \$0.004=\$0.0008$ per query, only $\$4{,}000$ monthly. The bigger swing is model routing: small-model handling of top FAQs cutting cost by $35\%$ saves about $\$38{,}500$ a month, but if those FAQs include eligibility thresholds and small-model number errors rise above $0.5\%$ of answers, the saving is not worth a citizen being told the wrong income limit. Route by risk, not just frequency: scheme names and deadlines can go small; income, age and benefit amounts stay on the stronger model with structured-field copying.

$$
\text{Recall floor: }\min_{\ell\in 12} \text{recall@8}_{\ell}\ge 0.80
$$

Recall sensitivity decides augmentation. Assamese at $74\%$ recall@8 misses roughly one relevant guideline in four; translating titles and summaries for the four weakest languages costs about $\$8{,}000$ once and lifts Assamese to a hypothetical $83\%$. If Assamese is only $2\%$ of $5$M queries, that is $100{,}000$ queries monthly, and nine points of recall means about $9{,}000$ more queries find the right passage — under a dollar per rescued query in month one, then nearly free. The decision flips if augmentation lifts recall by under three points, staying below the $80\%$ floor; then spend instead on native FAQ packs and BM25 analyser work, and keep the Hindi/English fallback notice. It also flips for Hindi itself: at $90\%$ recall, translated summaries add little and risk stale copies outranking the English original.

### Failure drill: lakh becomes million

A voice user says income is “do lakh,” ASR hears a similar-sounding phrase, retrieval finds the right scheme, but generation converts ₹$2$ lakh into ₹$2$ million in the eligibility sentence. The answer is fluent, cited, and wrong where it matters. Detection must separate number fidelity from general correctness: extract every number in the answer and compare it with structured fields and cited spans; alert if numeric mismatch exceeds $0.2\%$ of sampled answers in any language, or if ASR low-confidence rate for number-bearing utterances exceeds $10\%$. Repeat-back confirmation triggers whenever a spoken amount sits near an eligibility threshold, within $10\%$ of the cutoff. Rollback: disable voice answers for that scheme, force text confirmation of amounts, purge cached answers containing the faulty conversion, and add the exact phrase to per-language regression sets. The language lead for the affected language, not a central team, signs off re-enablement after $300$ native-speaker test queries pass with zero threshold-number errors.

### Ninety days by language, not by launch date

Days 1–30, the multilingual ML lead builds native eval sets of at least $300$ queries per language and the data engineer versions scheme sources with effective dates; gate: recall@8, script appropriateness and number accuracy reported separately for all twelve languages plus Roman Hindi. Days 31–60, language owners for Assamese and Odia ship translated-summary augmentation and glossary fixes, while the voice engineer tunes repeat-back for amounts; gate: every launched language reaches $80\%$ recall@8 or explicitly launches with fallback behaviour and a visible notice. Days 61–90, the product manager enables small-model routing for low-risk FAQs and caches top scheme answers per language; gate: blended cost at or under $\$0.022$ per query, p95 text latency under $3$s, and no language's correctness drops more than one point after routing.

### Sources

- [BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings](https://arxiv.org/abs/2402.03216)
- [Unsupervised Cross-lingual Representation Learning at Scale](https://arxiv.org/abs/1911.02116)

## Rubric and 60–90s closing

Strong: cross-lingual retrieval rationale, per-language metrics, script mirroring, number fidelity, voice error handling. Weak: "translate to English and back" with aggregate accuracy. Closing: "One multilingual index so a Tamil question retrieves the English guideline directly, answers generated in the user's language and script, numbers copied from structured fields, and a recall floor enforced per language — augmenting only where measurement shows weakness. That serves all twelve languages at about two cents a query without maintaining twelve translated corpora."
