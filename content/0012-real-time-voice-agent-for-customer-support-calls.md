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

## Deep dive — sensitivity, failure drills and operating plan

### Containment is robust; the caller's patience is not

Recompute the headline before defending it. A contained call saves USD $4.20-0.22=3.98$ dollars. At $55\%$ of $1.2$ million monthly calls, that is USD $2.63$ million, matching the exhibit. If containment disappoints and reaches only $35\%$, contained-call savings fall to about USD $1.67$ million, but the handoff benefit grows because more calls receive pre-authentication and summaries: $65\%\times1.2\mathrm{M}\times0.84\approx$ USD $0.66$ million. Total benefit is still roughly USD $2.33$ million monthly before platform fixed costs. Even $20\%$ containment yields about USD $0.96$ million plus USD $0.81$ million of handoff value. The business case therefore does not flip at $54\%$ instead of $55\%$; it flips when supposedly contained callers call back, complain, or abandon.

$$S=1.2\mathrm{M}\left[c(4.20-0.22)+(1-c)(0.20\times4.20)\right]$$

Cost sensitivity is similarly forgiving. Doubling TTS from USD $0.012$ to USD $0.024$ per minute adds $6.5\times0.012=$ USD $0.078$ per call, lifting AI cost to about USD $0.30$. That barely dents a USD $3.98$ gap. Latency is the sharper variable. The budget already sums to roughly $1.1$ seconds against a $1.2$-second “broken” threshold. One extra $300$ ms is associated in the case with about two points more abandonment or repetition; on $1.2$ million calls, two points is $24{,}000$ calls monthly. If p50 response gap exceeds $1.4$ seconds, or repeat calls within seven days rise by more than one point versus the human baseline, the recommendation flips from “expand containment” to “restrict the agent to outage status and authentication, and route transactions to people” until streaming is repaired. A native speech-to-speech model becomes attractive only if it reliably removes at least $300$ ms without weakening PCI separation or tool caps.

### Drill: outage storm meets a slow TTS provider

At 08:10 a regional outage multiplies arrivals while the TTS provider's first-audio latency doubles. Queues look healthy because sessions connect, but callers hear long silences, barge in, repeat account numbers, and hang up. The drill injects $3\times$ peak concurrency — about $1{,}170$ simultaneous sessions versus the planned $390$ — plus $600$ ms of extra TTS delay. Detection thresholds are response-gap p95 above $1.4$ seconds for ten minutes, barge-in interruption failure above $3\%$ of turns, authentication failure up five points, or abandonment above baseline by two points. Accent-cohort WER is watched separately; a cohort crossing twice the median blocks expansion for that cohort even during the incident.

Rollback protects trust before containment. Switch affected area codes to a pre-generated outage message with callback offers, fail TTS over to the second provider, disable plan changes and payments, and keep only status, authentication and warm transfer. If gaps remain above threshold for another fifteen minutes, route new calls to IVR-plus-human queues rather than letting the agent improvise through silence. Restore transaction intents in $10\%$ traffic steps only after p95 gap, CSAT sampling and repeat-call proxies return inside gates.

### 30-60-90 days

**Days 1–30 — Telephony Lead and Dialogue Lead.** Instrument every latency span, barge-in, slot confidence and handoff reason; run English and Spanish shadow calls. Gate: p50 gap at or below $1.1$ seconds, p95 below $1.4$, and no card digits appearing in transcript logs during PCI tests.

**Days 31–60 — Contact-Centre Operations Manager and Compliance Lead.** Launch billing and outage intents to $10\%$ of eligible calls, with frustration-triggered transfer under $30$ seconds. Gate: CSAT at least $4.1/5$, seven-day repeats no worse than human handling, and no accent cohort above twice median WER.

**Days 61–90 — Product Manager and Workforce Planner.** Add plan changes and booking, tune speculative generation, and reforecast staffing from observed containment rather than the $55\%$ hope. Gate: containment above $45\%$ without repeat-call inflation; otherwise keep the narrower intent set and bank the handoff savings.

### Sources

- [Radford et al., “Robust Speech Recognition via Large-Scale Weak Supervision”](https://arxiv.org/abs/2212.04356)
- [Rosenberg et al., “SIP: Session Initiation Protocol,” RFC 3261](https://www.rfc-editor.org/rfc/rfc3261)

## Rubric and 60–90s closing

Strong: streaming latency budget, state machine + tools, PCI separation, warm handoff, repeat-call guardrail, accent-cohort eval. Weak: "connect Whisper to GPT to TTS". Closing: "Stream everything — partial ASR, speculative LLM, sentence-level TTS — to keep gaps near a second; run transactions as a state machine with tool-enforced caps; hand off warm with authentication and summary intact. At roughly twenty-two cents per contained call versus $4.20 human, 55% containment is worth millions monthly, provided CSAT and repeat calls gate the rollout."
