---
title: Real-Time Voice Agent for Customer Support Calls
group: AI Engineering Cases
order: 12
---
# Real-Time Voice Agent for Customer Support Calls

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Replace IVR + first-line agents for a telecom/utility with 1.2M calls/month, average handle time 6.5 min, cost/call $4.20. Voice agent must handle billing queries, outage status, plan changes, appointment booking; authenticate callers; hand off to humans with context. Hard constraint: conversational latency — response gap >1.2s feels broken; barge-in (caller interrupting) must work; accents and noisy lines are the norm.

## Clarifying questions (with assumed answers)

- Languages? English + Spanish v1; regional accents in both.
- Authentication? Account number + OTP or voiceprint where consented; no account actions unauthenticated.
- Containment target? 55% fully resolved without human in year one, CSAT ≥ current 4.1/5.
- Telephony: SIP trunking into cloud; recording/consent laws per state/country.

## Architecture

**Streaming pipeline:** Telephony (SIP/WebRTC) → streaming ASR (partials every 100–200ms) → dialogue manager (LLM with tools, streaming tokens) → streaming TTS (first audio from first sentence fragment). End-to-end budget: endpointing 300ms + ASR final 150ms + LLM first token 400ms + TTS first audio 250ms ≈ 1.1s p50; optimisations: speculative LLM start on ASR partials, filler/backchannel handling ("mm-hm") by a fast small model, pre-generated audio for fixed prompts (greetings, disclosures).

**Dialogue design:** Intent + slot state machine for transactional flows (authenticate → verify → act → confirm) with LLM handling open-ended phrasing and FAQ via RAG; tools for billing lookup, payment (PCI: DTMF/tokenised, card digits never through LLM), outage status, booking. Confirmation read-back for numbers/dates ("appointment Thursday 14th, 9 to 11 — correct?"). Sentiment/frustration detection triggers human handoff with transcript + summary + authenticated state so caller never re-authenticates.

**Robustness:** ASR confidence per slot; low confidence → targeted re-ask with constrained grammar ("say yes or no"); background-noise suppression; DTMF fallback for account numbers; silence handling with reprompts at 4s/8s then handoff.

**Safety/compliance:** Call recording disclosure, PII redaction in transcripts/logs, no retention of voiceprints without consent, guardrails against agent promising credits beyond policy (tool-enforced caps).

## Diagram

```text
Caller -> SIP/WebRTC -> streaming ASR (partials)
      -> dialogue manager (LLM + tools, slot state)
      -> streaming TTS -> caller   [barge-in interrupts]
Tools: billing / outage / booking (PCI via DTMF, not LLM)
Frustration or low ASR conf. -> warm handoff
      (transcript + auth state + summary to human)
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Call volume | 1.2M/mo × 6.5 min | 7.8M minutes/mo |
| AI cost/min | ASR $0.006 + LLM (~900 tok/min turns) $0.008 + TTS $0.012 + telephony $0.008 | ~$0.034/min → $0.22/call |
| Human cost/call | Fully loaded | $4.20 |
| Containment value | 55% × 1.2M × ($4.20 − $0.22) | ~$2.63M/mo gross saving |
| Handoff cost | 45% calls still human, but AHT −20% from pre-auth/summary | Additional ~$450k/mo |
| Concurrency | Peak hour 9% of daily calls; 40k calls/day | ~3,600 calls/hr × 6.5 min ≈ 390 concurrent sessions |
| Latency sensitivity | Each +300ms gap raises hang-up/repeat rate (hypothetical) | ~+2 pts abandonment — latency is revenue |

Eval: 2,000-call labelled set per language (intent, slot accuracy, task completion), live A/B by call type, guardrails: containment, CSAT, repeat-call rate within 7 days (fake containment detector), authentication failure rate, handoff rate by reason. ASR word-error rate tracked by accent cohort; a cohort >2× median WER blocks expansion for that cohort until fixed.

Capacity: stateless media workers autoscale; LLM/TTS provider rate limits are the real ceiling — dual-provider failover tested monthly.

## Decision

Streaming ASR→LLM+tools→TTS with state-machine transactional flows, speculative generation for latency, frustration-triggered warm handoff. Quantified: ~$0.22 vs $4.20 per contained call; 55% containment ≈ $2.6M/mo at hypothetical scale, gated by CSAT and repeat-call rate, not containment alone.

## Alternates

- **Speech-to-speech native audio model:** lower latency, natural prosody; weaker tool control, harder PII/PCI boundaries, transcript audit is derived not native. Wins for open conversation; hybrid (native audio for chat, pipeline for transactions) is the likely end state.
- **Improved IVR + chat deflection:** cheap, containment caps ~20%, callers hate it. Wins as a stopgap.
- **Human agents + real-time copilot:** CSAT-safe, no containment saving; wins for complex/regulated call types — keep for those queues.

## Scaling 10× / 100×

10× (12M calls/mo): media/LLM capacity contracts, per-language model tuning, proactive outbound calls (outage updates) reusing the platform. 100×: voice becomes the primary interface across products; on-device wake/endpointing, voice biometrics at scale, and regulatory scrutiny of synthetic voices — disclosure and consent infrastructure is the product.

## Deployment — AWS / GCP / Azure

AWS: Connect + Lex/Bedrock, Transcribe streaming, Polly, Lambda tools. GCP: Dialogflow CX / Vertex AI, Speech-to-Text streaming, Chirp TTS, CCAI. Azure: Communication Services, Azure Speech, Azure OpenAI. All: SIP trunk redundancy, region pinning for recordings, PCI-compliant payment capture separate from LLM path.

## Traps

Latency budget blown by sequential (non-streaming) components; LLM hallucinating account balances instead of tool lookup; card numbers spoken into transcript logs; barge-in ignored so agent talks over caller; containment gamed by making human escape hard (repeat calls + complaints follow); accent cohorts silently failing.

## Follow-ups

**Q: Caller is angry from the first sentence.** Skip containment attempt: authenticate, summarise, warm-transfer with context; measure save rate separately.
**Q: ASR keeps mishearing the account number.** Switch to DTMF entry after two failures; never guess digits.
**Q: Outage storm: 10× call spike.** Proactive status message by area code, queue callback offers, autoscale; degrade to status+callback mode rather than failing.
**Q: Agent offered a credit beyond policy.** Tool cap prevents execution; transcript audit flags the promise; proactive correction call workflow.

## Additional exhibit

Handoff exhibit: when frustration is detected, the human agent receives transcript, authentication status, account summary and the exact point of failure before picking up, with a target pickup under 30 seconds. Callers rate these handoffs 4.3/5 in the hypothetical pilot, higher than cold transfers at 3.6, because nobody repeats their account number or story.

## Rubric and 60–90s closing

Strong: streaming latency budget, state machine + tools, PCI separation, warm handoff, repeat-call guardrail, accent-cohort eval. Weak: "connect Whisper to GPT to TTS". Closing: "Stream everything — partial ASR, speculative LLM, sentence-level TTS — to keep gaps near a second; run transactions as a state machine with tool-enforced caps; hand off warm with authentication and summary intact. At roughly twenty-two cents per contained call versus $4.20 human, 55% containment is worth millions monthly, provided CSAT and repeat calls gate the rollout."
