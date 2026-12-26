---
title: On-Device AI for a Mobile App (Offline-First)
group: AI Engineering Cases
order: 32
---
# On-Device AI for a Mobile App (Offline-First)

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A field-service app used by **240k technicians**, often in basements, rural sites and airplane-mode depots, wants AI help: summarise job notes, extract part numbers from photos, draft customer updates. Cloud AI fails exactly where the work happens. Objective: core features work fully offline, sync when connected; app size increase ≤250MB; works on mid-range Android (4GB RAM, 2022-era SoC) and iPhone 12+; battery impact <3% per shift; no customer data leaves the device for the offline features.

## Clarifying questions (answers I would proceed on)

- Which tasks truly need a generative model vs classical ML? *Part-number extraction = OCR + rules; summarise/draft = small LLM; photo tagging = vision classifier.*
- Device fleet distribution? *Assumed: 55% Android mid-range, 25% Android flagship, 20% iOS; 18% of Android devices have <3GB free storage.*
- Update cadence tolerance? *Model updates monthly via Wi-Fi-only download acceptable.*
- Quality bar offline vs cloud? *Draft quality can be lower offline if the technician edits before sending; extraction accuracy cannot.*

## Structure

Tier by device capability and task criticality; pick model size from memory/battery budgets, not benchmark leaderboards; design sync/conflict handling as a first-class feature; keep a cloud escalation path for hard cases when online.

## Diagram

```text
Field app -> device tier check (RAM/SoC/thermal)
      -> on-device 3B INT4 (deferred download) + OCR model
      -> offline draft/summarise/extract, streamed tokens
      -> encrypted local store -> sync when online
         (vector-clock conflicts: tech edits vs master data)
Low confidence + online -> cloud escalation (marked)
```

## Quantified model solution

### Model sizing exhibit

| Option | Params | INT4 size | RAM at runtime | Decode (mid Android) | Task quality (hypothetical eval) |
|---|---|---|---|---|---|
| Tiny | 1B | 0.6 GB | ~1.1 GB | 28 tok/s | Draft F1-ish score 0.71 — too weak |
| **Small** | **3B** | **1.8 GB** | **~2.6 GB** | **14 tok/s** | **0.83 — chosen** |
| Medium | 7B | 4.2 GB | ~5.5 GB | 6 tok/s | 0.87, but exceeds RAM/storage on mid-range |

The 3B INT4 model (quantisation-aware or GPTQ-class, per-channel scales) plus a 90MB OCR/vision model fits the 250MB *initial* budget only if the LLM is a deferred download: ship app + OCR (140MB), download the 1.8GB model on first Wi-Fi with resume and checksum, store in app-private storage. On 4GB-RAM devices, runtime must mmap weights and cap KV cache (2k context, INT8 KV ≈ 2,000 × 96KB ≈ 190MB) to avoid OOM kills alongside the host app.

Latency maths: drafting a 120-token customer update at 14 tok/s = 8.6s — too slow to watch. Stream tokens (first token ~600ms after 800-token prompt prefill at ~1,300 tok/s), cap drafts at 80 tokens, and prefill the job-context prefix in the background when the job screen opens, so perceived TTFT is ~300ms. Summarisation of 600-token notes: prefill 0.5s + 100-token output 7s streamed — acceptable because it runs while the technician packs tools; show progress, allow cancel.

Battery: sustained decode draws ~3.5W on mid-range SoC; 40 drafts/shift × 6s = 240s × 3.5W = 0.23Wh against a ~15Wh battery ≈ 1.6% — inside the 3% budget, but thermal throttling after ~90s continuous decode halves tok/s, so batch background summarisation with cooldown gaps.

### Architecture

On-device runtime (llama.cpp/MLC-class on Android, Core ML/MLX-class on iOS) behind a capability abstraction: the app queries device tier (RAM, SoC, free storage, thermal state) and selects model variant or disables generative features gracefully — OCR extraction still works everywhere. All inference local; sync layer queues job records, drafts and corrections in an encrypted local store, syncing with vector-clock conflict resolution (technician edits win over server templates; server wins on pricing/parts master data). Corrections captured offline become, with consent, fine-tuning/eval data on sync — the fleet is a data flywheel if privacy terms are explicit.

Cloud escalation: when online and the small model reports low confidence (extraction) or the user taps "improve", send to cloud model; mark cloud-improved drafts visibly. Expected escalation 12% of drafts — cloud cost at 240k users × 40 drafts/day… realistically 3M drafts/day × 12% × $0.004 = $1,440/day, versus $12,000/day if everything were cloud — and offline capability is the actual product requirement.

**Recommendation:** 3B INT4 deferred-download, OCR on all devices, tiered capability gating, offline-first sync with explicit conflict rules, cloud escalation when online. Pilot with 2,000 technicians across device tiers; gate rollout on crash-free rate, OOM rate <0.5%, draft acceptance ≥60%.

## Two alternates, when each wins

- **Cloud-only with aggressive offline queueing** (capture now, AI later). Wins if connectivity gaps are minutes, not hours, and features are non-interactive. Loses here: drafting help is needed at the customer site, and queueing turns AI into a back-office tool.
- **Hybrid split inference / speculative cloud** (small model drafts, cloud verifies when possible). Wins with intermittent-but-frequent connectivity. Loses on complexity and on the privacy promise ("nothing leaves the device") that enterprise customers were sold.

## Scaling

At 10x users (2.4M) model-download CDN cost matters: 1.8GB × 2.4M = 4.3PB per model version — delta updates (quantised weight diffs, ~15% of full size) and Wi-Fi-only, staggered rollout become mandatory. Device fragmentation, not inference, is the scaling cost: maintain a device-lab matrix of the top 40 SoC/RAM combinations and automated on-device evals per release.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Model distribution | S3 + CloudFront, signed URLs | Cloud Storage + CDN | Blob + Front Door |
| Sync backend | AppSync/DynamoDB, Cognito | Firestore, Firebase Auth | Cosmos DB, Entra External ID |
| Cloud escalation | Bedrock | Vertex AI | Azure OpenAI |
| Fleet telemetry | CloudWatch | Firebase Analytics/Crashlytics | App Insights |

On-device runtime and model format stay cloud-neutral; cloud is distribution, sync and escalation only.

## Traps

- Shipping the model inside the app bundle: store size limits and 18% low-storage devices kill installs; deferred download with resume.
- Benchmarking on flagship phones; mid-range thermals and RAM decide real quality.
- INT4 quality collapse on part-number-like tokens (alphanumeric strings); eval extraction separately, keep OCR+rules path.
- Sync conflicts resolved by "last write wins" silently destroying technician edits.
- Model update bricking offline users: keep previous version until new one verifies; never force-update in the field.
- Battery/thermal budget ignored until 1-star reviews arrive; measure per-shift drain in pilot.
- Privacy promise broken by telemetry defaults; on-device features must not phone home content.

## Follow-ups, with answers

**New 1.5B model claims equal quality?** Eval on our task suite across device tiers; smaller wins on storage/battery if draft acceptance holds within 2 points.
**Technician's phone dies mid-sync?** Local store is transactional; sync is idempotent with client-generated UUIDs; partial uploads resume.
**Enterprise customer demands MDM model pinning?** Version pinning per tenant in the distribution manifest; support N-2 versions.
**Extraction accuracy below bar on dirty nameplates?** Photo-quality guidance in camera UI, multi-frame capture, confidence threshold routing to manual entry — measure field accuracy, not lab OCR.
**App store review of downloadable model?** Declare it, host on our CDN, no code execution from download — weights only, signed and checksummed.

## Rubric

- Model size derived from RAM/storage/battery budgets — 25 pts
- Latency maths with streaming/prefill tricks — 20 pts
- Offline sync/conflict design explicit — 20 pts
- Capability tiering across fragmented fleet — 15 pts
- Cloud escalation economics and privacy boundary — 20 pts

## 60–90 second closing

"Technicians work where connectivity does not, so inference moves to the device: a 3B model in INT4, downloaded on first Wi-Fi, streaming drafts at 14 tokens a second on mid-range Android, with OCR extraction on every device and generative features gated by RAM and thermals. Battery cost is about 1.6% per shift. Sync is offline-first with explicit conflict rules — technician edits win — and cloud escalation handles the hardest 12% when online, at a tenth of all-cloud cost. Pilot on 2,000 users across device tiers, gated on OOM rate and draft acceptance, before fleet rollout."
