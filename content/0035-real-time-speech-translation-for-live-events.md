---
title: Real-Time Speech Translation for Live Events
group: AI Engineering Cases
order: 35
---
# Real-Time Speech Translation for Live Events

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A conference platform streams keynotes to **80k concurrent viewers** across 12 target languages. Human interpreters cost ~$900/language/hour and cannot cover parallel tracks. Objective: live translated captions (and optional dubbed audio) with **lag ≤3s behind speech**, caption quality ≥ human-interpreter adequacy on technical talks, cost <$60/language/hour all-in, graceful behaviour on applause, crosstalk and code-switching. Constraints: venue audio is messy (PA echo, audience mics), speakers use dense jargon and product names, viewers join mid-stream.

## Clarifying questions (answers I would proceed on)

- Captions only, or dubbed audio too? *Captions primary; dubbed audio for top-4 languages as phase 2.*
- Source languages? *English 80%, plus Spanish/German/Japanese keynotes; 12 targets.*
- Latency tolerance by content? *Keynotes 3s; Q&A is harder (crosstalk) — 5s acceptable if labelled.*
- Glossary available? *Speaker slides + product glossary in advance for keynotes; not for panels.*

## Structure

Streaming ASR → incremental translation with a stability policy (when to commit words) → caption rendering; the core trade-off is lag vs quality, controlled by how much context you wait for before translating. Glossary biasing and speaker adaptation are where technical-talk quality is won.

## Diagram

```text
6 tracks -> mixer feed -> streaming ASR (shared per track)
      -> adaptive wait (clause boundary, max 1.8s)
      -> 72 MT streams (6 x 12 languages)
      -> caption CDN fan-out -> 80k viewers
Glossary from slides -> ASR phrase hints + MT constraints
Low ASR confidence -> hold caption / [applause]
```

## Quantified model solution

### Latency budget (p95, per language pipeline)

| Stage | Budget | Notes |
|---|---|---|
| Audio capture/transport | 250ms | WebRTC/RTMP ingest, 20ms frames, jitter buffer |
| Streaming ASR partials | 600ms | Partial hypotheses every 200ms; finalised on phrase boundaries |
| Translation wait policy | 1,200ms | Wait-k / adaptive: commit when ASR segment stable + clause boundary |
| MT inference | 250ms | Small dedicated MT model per language pair, batched |
| Caption distribution/render | 400ms | CDN fan-out, client render with 2-line rolling captions |
| **Total lag** | **~2.7s** | Inside 3s objective |

The wait policy is the quality dial: translating word-by-word produces garbage for verb-final languages (German/Japanese targets need the clause end). Adaptive policy: hold until ASR confidence stabilises and a clause boundary is detected, max hold 1.8s, then force-commit. Hypothetical pilot: fixed 500ms wait → COMET-style quality 0.71; adaptive ~1.2s average wait → 0.79; offline full-sentence translation → 0.83. The 3s lag budget buys most of the offline quality; chasing 1s lag would cost ~8 quality points.

### Capacity and cost maths

```
Source streams        6 parallel tracks
Language pipelines    6 tracks x 12 languages = 72 MT streams
                      (ASR shared per track: 6 ASR streams, fan-out text)
GPU per MT stream     small model, ~0.15 GPU at streaming batch
Fleet                 72 x 0.15 = ~11 GPUs + 6 ASR GPUs + redundancy ~20 GPUs
Cost                  20 GPU x $1.80/hr = $36/hr for ALL languages/tracks
                      = $0.50 per language-hour vs $900 human
```

Fan-out architecture is why this is cheap: ASR runs once per track, translation is text-only and small. Distribution dominates at viewer scale: captions are ~0.2KB/s/viewer/language — 80k viewers ≈ 16MB/s aggregate, trivial for CDN; dubbed audio (phase 2) is 64kbps × viewers and needs TTS per language (streaming TTS ~0.3 GPU/language/track) plus lip-sync is explicitly out of scope.

### Quality mechanics

- **Glossary biasing:** product names/terms from slides injected into ASR (phrase hints) and MT (terminology constraints); untranslated brand terms preserved verbatim. Pilot assumption: term accuracy 78% → 94% with biasing.
- **Speaker adaptation:** 60s of keynote audio adapts ASR (accent/noise); PA echo handled by venue feed tap (clean mixer output) rather than room mics — contractually require the mixer feed.
- **Stability rendering:** committed caption text never changes on screen (flickering revisions destroy readability); only the trailing partial line updates, max 2 revisions.
- **Confidence fallback:** low ASR confidence (applause, crosstalk) → show "[applause]"/hold last caption rather than hallucinated text; Q&A mics gated by push-to-talk metadata where available.

**Recommendation:** captions for 12 languages on all tracks, adaptive wait policy, glossary biasing from slides, mixer-feed requirement in venue contract; dubbed audio phase 2 for top-4 languages. Gate launch on a rehearsal event: lag p95 ≤3s, term accuracy ≥92%, caption stability violations <1/minute.

## Two alternates, when each wins

- **End-to-end speech-to-speech translation model.** Wins on prosody/naturalness for dubbed audio and languages with scarce text MT. Loses today on controllability: no glossary enforcement, harder caption extraction, quality varies sharply by language pair, and debugging a bad translation has no intermediate transcript.
- **Human interpreters + ASR captions in source language only.** Wins for flagship moments (CEO keynote, legal/regulatory content) where error cost is reputational. Loses on coverage economics: $900/language/hour × 12 × 6 tracks is $65k/hour.

## Scaling

At 10x viewers (800k) inference cost barely moves — pipelines scale with tracks×languages, not viewers; CDN caption fan-out is the scaling item and it is cheap text. At 10x tracks/languages (60 tracks, 30 languages = 1,800 MT streams ≈ 270 GPUs) scheduling and per-pair quality monitoring dominate; low-resource pairs need quality gates before being offered, not after complaints.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Streaming ASR | Transcribe Streaming | Speech-to-Text streaming | Azure Speech streaming |
| MT | Translate / SageMaker custom | Translation API / Vertex custom | Translator / custom models |
| Dubbed TTS | Polly neural | Text-to-Speech | Azure Neural TTS |
| Fan-out | CloudFront + IVS | Cloud CDN + Live Stream API | Front Door + partner live ingest (Azure Media Services retired 2024; verify current docs) |

Custom MT models per pair (fine-tuned on domain data) beat generic APIs on jargon; keep the pipeline model-agnostic per language pair.

## Traps

- Translating ASR partials immediately: revisions flicker, verb-final languages break; commit policy is a product feature.
- Room-mic audio instead of mixer feed: echo/reverb halves ASR accuracy; fix at the venue contract, not in ML.
- Product names translated literally or mangled; glossary biasing plus do-not-translate list.
- Hallucinated captions during applause/silence; confidence gating and explicit non-speech tags.
- One lag target for all language pairs; SOV targets need longer waits — set per-pair budgets.
- Evaluating quality offline on clean audio; pilot on real venue recordings with PA echo.
- Mid-stream joiners getting no context; caption history buffer (last 60s) per language.

## Follow-ups, with answers

**Speaker code-switches mid-sentence?** Language ID per segment; ASR model with multilingual mode for panels; MT source language switches per committed segment.
**Profanity/slur in Q&A?** Caption policy filter per target culture, applied at render; source transcript retained unfiltered for moderation.
**Lag spikes during applause bursts?** ASR endpointing stalls; force-commit timer caps hold at 1.8s, captions catch up within one phrase.
**Dubbed audio voice cloning of speaker?** Consent and rights first; default is a neutral TTS voice labelled as AI dub. Cloning only with explicit speaker agreement.
**Quality regression for one pair after model update?** Per-pair canary on recorded rehearsal set; pin model versions per pair, roll back independently.

## Rubric

- Lag budget by stage; wait policy as quality dial quantified — 25 pts
- Fan-out economics: ASR once, MT per language — 20 pts
- Glossary biasing and venue-audio realism — 20 pts
- Caption stability/confidence fallback UX — 15 pts
- Alternates with coverage economics — 20 pts

## 60–90 second closing

"Live translation is a lag-versus-quality trade: wait about 1.2 seconds for clause boundaries and you recover most of offline translation quality inside a 3-second total lag. Architecturally, ASR runs once per track and fans out to twelve small text-translation streams, so the whole event costs roughly $36 an hour in GPUs — fifty cents per language-hour against $900 for human interpreters. Glossary biasing from the slides fixes product names, a clean mixer feed fixes the audio, and committed captions never flicker. Humans stay for flagship moments; machines cover every track and language."
