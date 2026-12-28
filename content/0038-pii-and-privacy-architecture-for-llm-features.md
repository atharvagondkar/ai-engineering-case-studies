---
title: PII and Privacy Architecture for LLM Features
group: AI Engineering Cases
order: 38
---
# PII and Privacy Architecture for LLM Features

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A healthcare-adjacent SaaS (clinic scheduling + patient messaging) wants LLM features: summarise message threads, draft replies, extract intake-form fields. Data includes names, phone numbers, appointment reasons that can reveal conditions. Objective: ship features with **no raw PII sent to third-party model APIs**, HIPAA-aligned controls, auditability per request, and quality within 2 points of the raw-data baseline. Volume 2M messages/month. Constraints: BAA available with one cloud provider but not the preferred model vendor; EU clinics require GDPR data residency; patients can request deletion.

## Clarifying questions (answers I would proceed on)

- Which PII is actually needed for the task? *Summarisation needs clinical content, not names/phones; drafting needs first name only; extraction needs the fields themselves.*
- Threat model? *Vendor retention/training, log leakage, cross-patient leakage via cache/RAG, insider access, deletion non-compliance.*
- Latency budget for redaction layer? *<150ms added p95.*
- Retention rules? *Prompts/responses retained 30 days for abuse review, then deleted; deletion requests honoured in 72h across stores.*

## Structure

Data minimisation by design: classify fields, redact/tokenise before any external call, keep the mapping vault inside our boundary, rehydrate only in our systems. Defence in depth: gateway enforcement (not developer discipline), output scanning, log hygiene, per-tenant isolation, deletion propagation.

## Diagram

```text
Message -> PII detection (regex + NER) -> tokenise
      [PATIENT_1] placeholders, mapping in per-tenant vault
      -> privacy gateway (blocks unscanned payloads)
      -> route by data class: EU/BAA/self-hosted endpoint
      -> output PII scan -> response (re-hydrate in app)
Deletion -> crypto-shred vault keys + purge caches/index
```

## Quantified model solution

### Architecture exhibit

| Layer | Design | Key parameter |
|---|---|---|
| PII detection | Ensemble: regex/validators (phone, email, IDs) + NER model + context rules | Recall ≥99% on direct identifiers, audited |
| Tokenisation | Replace PII with typed placeholders `[PATIENT_1]`, `[PHONE_1]`; mapping in encrypted vault, per-tenant keys | Consistent within conversation, unlinkable across |
| Gateway | All model calls via privacy gateway; blocks payloads failing PII scan; enforces region routing | No direct vendor SDK access from services |
| Model routing | EU data → EU-region endpoint; PHI-adjacent → BAA-covered provider or self-hosted small model | Policy table by data class |
| Output scan | Check response for PII not in input (hallucinated/leaked), placeholder integrity | Block + alert on mismatch |
| Logging | Logs store redacted payload + hashes; raw text only in vault with 30-day TTL | Access logged, break-glass only |
| Deletion | Patient deletion → vault keys destroyed (crypto-shredding), caches/indexes purged, vendor deletion API called | 72h SLA, proof report |

### Detection quality and cost maths

```
Messages            2M/month, avg 450 tokens
PII density         ~3.2 direct identifiers/message (hypothetical audit)
Detection ensemble  regex/validators catch structured IDs at ~100% recall;
                    NER catches names/addresses; combined audited recall
                    99.2% direct identifiers, precision 96% (over-redaction
                    costs quality, under-redaction costs compliance)
Residual risk       0.8% x 3.2 x 2M = ~51k identifiers/month would leak
                    to vendor if gateway were the only control ->
                    therefore BAA/region routing still required;
                    redaction reduces exposure, does not eliminate duty
Gateway cost        NER inference ~$0.0004/message = $800/month;
                    added latency p95 ~90ms (parallel regex+NER)
Quality impact      summarisation with placeholders: -0.8pt vs raw (pilot
                    assumption); drafting with first-name token: -0.3pt
```

The honest conclusion: redaction at 99.2% recall is a risk-reduction layer, not a compliance silver bullet. Architecture therefore combines minimisation (most PII never needed), tokenisation (needed context without identity), and contractual/regional controls (BAA provider for the residual). Anyone selling "redact then send anywhere" is miscounting the tail.

Quasi-identifiers matter too: rare condition + small town + appointment date can re-identify. Free-text clinical content goes only to BAA-covered/self-hosted models; third-party non-BAA models receive only fully de-identified, aggregated tasks (e.g. template drafting with no patient content). RAG over message history is per-tenant partitioned with ACL-filtered retrieval; embeddings of raw text are treated as PII (they can leak via inversion) and stored in-region, deleted with the patient.

**Recommendation:** privacy gateway + tokenisation vault + data-class routing table; self-hosted small model for extraction (fields are PII by definition), BAA cloud model for summarisation/drafting, non-BAA models only for zero-PII tasks. Gate launch on red-team PII-leak test (seeded identifiers, extraction attempts) and deletion drill.

## Two alternates, when each wins

- **Self-host everything in our VPC.** Wins when regulators/customers demand zero external processing or volume makes GPU economics work. Loses on model quality for hard summarisation and on operating burden; here it is right for extraction, wrong as a blanket.
- **Send raw data to BAA-covered vendor only.** Wins on simplicity and quality where BAA + residency are satisfiable. Loses here because the preferred model vendor lacks a BAA and EU residency splits providers; also concentrates breach impact in vendor logs.

## Scaling

At 10x messages (20M/month) gateway NER must be GPU-batched or distilled; vault lookups need caching with strict TTLs. At 100x, per-region vaults and key management, plus continuous PII-recall auditing on sampled traffic (human-labelled), become standing operations. Detection recall must be re-audited per language — NER quality varies sharply.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| PII detection | Comprehend Medical/PII + custom | DLP API + custom NER | AI Language PII + custom |
| Vault/keys | KMS + DynamoDB, per-tenant keys | Cloud KMS + Firestore | Key Vault + Cosmos DB |
| BAA model path | Bedrock (HIPAA-eligible) | Vertex AI (HIPAA) | Azure OpenAI (HIPAA) |
| Region pinning | VPC endpoints, SCPs | VPC-SC, org policies | Private Link, Azure Policy |
| Audit | CloudTrail + Macie | Audit Logs + DLP scans | Monitor + Purview |

Verify current BAA/eligibility per service and region before committing; eligibility lists change.

## Traps

- Redaction recall quoted on synthetic data; real messages have nicknames, typos, concatenated identifiers.
- Placeholders that leak structure: `[PATIENT_1]` consistent across conversations enables linkage; scope tokens per conversation.
- Logs and traces capturing raw prompts via framework defaults; scrub at the logger, audit with canary PII strings.
- Embeddings treated as anonymous; they are derived personal data for deletion purposes.
- Cache shared across tenants serving another patient's summary fragment.
- Deletion that misses backups, eval sets and fine-tuning corpora; crypto-shredding plus data inventory.
- Developers bypassing the gateway with a direct SDK key; network policy must make bypass impossible.

## Follow-ups, with answers

**Patient requests deletion; what exactly happens?** Vault keys for that patient destroyed, message store/index/cache purged, vendor deletion requested, completion report generated; backups expire by rotation with tombstone re-application on restore.
**NER misses a name in a dialect/language?** Recall audited per language; low-recall languages route to BAA/self-hosted path only until detection improves.
**Model outputs a real phone number not in input?** Output scan blocks, incident logged; investigate training-data memorisation vs coincidence; response never reaches user.
**Quality drops more than 2 points with placeholders?** Improve placeholder typing (role/age-band context without identity), or move that task to BAA path with minimised fields.
**Regulator audit tomorrow?** Data-flow diagram, gateway enforcement logs, per-request data-class routing records, deletion drill evidence, vendor BAAs — produced from systems, not assembled by hand.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: residual leakage scales with recall's last decimal

The residual-risk arithmetic is unforgiving: leaked identifiers per month $\approx 2\text{M} \times 3.2 \times (1-\text{recall})$. At $99.2\%$ recall that is $\sim 51$k; at $98\%$ it is $\sim 128$k; even at $99.9\%$ it is $\sim 6{,}400$ identifiers reaching a vendor. No plausible NER improvement makes redaction alone sufficient for a non-BAA vendor — recall would need to exceed $99.99\%$ to bring leakage under $\sim 640$/month, and that claim would not survive an audit on real messages with nicknames and typos. So the routing table, not the detector, carries compliance, and any proposal to send clinical free text to the preferred non-BAA model flips the recommendation to "no" regardless of its quality advantage. Precision flips the other way: at $96\%$ precision, over-redaction already costs $0.8$ points of summarisation quality; if precision falls to $90\%$ because the ensemble starts masking drug names and clinic locations as identifiers, quality loss plausibly exceeds the $2$-point budget and the fix is better placeholder typing, not looser recall. Latency has a hard edge too: gateway adds $\sim 90$ms p95 against a $150$ms budget, so a slower NER model or serial (rather than parallel) regex+NER execution breaches the budget and teams will demand a bypass — which network policy must make impossible, or the architecture is decorative. Volume sensitivity is mild: gateway NER at $\$0.0004$/message is $\$800$/month at $2$M messages and $\$8{,}000$ at $20$M, trivial against breach cost; the real scaling cost is re-auditing recall per language, since a language where recall is $97\%$ leaks $3.75\times$ the headline rate and must route to BAA/self-hosted only. Deletion sensitivity is binary: if embeddings, eval sets or backups are outside the crypto-shredding inventory, the $72$-hour deletion proof is false no matter how good detection is.

$$
\text{leaked/month} \approx 6.4 \times 10^6 \times (1-R), \qquad R=0.992 \Rightarrow \sim 51{,}000
$$

### Pre-mortem: the summary that named the wrong patient

A cached summary fragment from one patient surfaces in another's thread because a cache key omitted tenant ID, and the output scanner passes it because the name is a valid placeholder-shaped string after rehydration. Detection: canary PII strings seeded per tenant, alerting if they appear in any other tenant's traffic or logs; output-scan block rate and placeholder-integrity failures (page on any mismatch reaching the app layer); gateway bypass attempts detected at network policy; and weekly sampled human audit of redaction recall per language, paging if any language drops below $99\%$. Rollback/containment: disable the shared cache path immediately (per-tenant partitioning enforced in key schema), purge caches and indexes for affected tenants, revoke any direct vendor keys, and treat the event as a privacy incident with notification assessment — not a bug fix. Deletion and breach drills share machinery: crypto-shredding vault keys, purging embeddings, and producing the proof report are rehearsed together quarterly.

### 30-60-90 operating plan

Days 0–30 (Privacy engineer + Platform lead): gateway as the only egress path, tokenisation vault with per-tenant keys, data-class routing table; gates are zero direct vendor SDK calls possible from services, gateway added latency p95 $<150$ms, and log scrubbing verified with canary PII. Days 31–60 (ML engineer + Compliance): extraction on self-hosted model, summarisation/drafting on BAA path, non-BAA models restricted to zero-PII tasks; gates are audited recall $\ge 99\%$ per language, quality within $2$ points of raw baseline, and red-team leak test passed with seeded identifiers. Days 61–90 (Security + Support Ops): deletion drill end-to-end including embeddings and backups, regulator-audit pack generated from systems; gates are deletion proof within $72$ hours in drill, output-scan blocks demonstrated on injected PII, and per-request routing records complete for a sampled audit day.

### Sources

- [HHS guidance on HIPAA de-identification](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html)
- [Microsoft Presidio PII detection and de-identification](https://github.com/microsoft/presidio)

## Rubric

- Minimisation/tokenisation/vault design with data-class routing — 25 pts
- Detection recall maths and residual-risk honesty — 25 pts
- Gateway enforcement, output scan, log hygiene — 20 pts
- Deletion propagation incl. embeddings/backups — 15 pts
- Alternates (self-host, BAA-only) with win conditions — 15 pts

## 60–90 second closing

"Most tasks do not need identity, so we tokenise PII into placeholders, keep the mapping in a per-tenant encrypted vault, and force every model call through a privacy gateway that scans, routes by data class and region, and blocks leaks. Detection recall of 99.2% still leaves a tail, so redaction is paired with BAA-covered or self-hosted models for anything clinical — redaction reduces exposure, it does not replace duty. Logs hold redacted text, embeddings count as personal data, and deletion is crypto-shredding plus purge with a 72-hour proof. Quality cost is under a point; compliance posture is auditable per request."
