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

## Rubric and 60–90s closing

Strong: cross-lingual retrieval rationale, per-language metrics, script mirroring, number fidelity, voice error handling. Weak: "translate to English and back" with aggregate accuracy. Closing: "One multilingual index so a Tamil question retrieves the English guideline directly, answers generated in the user's language and script, numbers copied from structured fields, and a recall floor enforced per language — augmenting only where measurement shows weakness. That serves all twelve languages at about two cents a query without maintaining twelve translated corpora."
