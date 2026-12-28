---
title: Support Copilot: Deflect Tickets Without Angering Customers
group: AI Engineering Cases
order: 2
---
# Support Copilot: Deflect Tickets Without Angering Customers

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A B2B SaaS with 90,000 tickets/month, median first response 6 hours, cost per resolved ticket $18. Build an AI copilot that resolves routine tickets autonomously and drafts replies for agents on the rest. Constraints: CSAT must not drop below current 4.4/5, no autonomous refunds above $50, no account changes without identity verification, full audit trail, GDPR deletion honoured.

Objective: 35% autonomous resolution within two quarters at CSAT ≥4.4, agent handle time down 25% on assisted tickets.

## Clarifying questions (with assumed answers)

- Ticket mix? Hypothetical: 30% how-to, 20% billing, 15% account access, 15% bug reports, 20% complex/technical.
- Channels? Email + in-app chat; chat tolerates shorter answers and faster escalation.
- What actions exist as APIs? Password reset, invoice resend, plan change, refund ≤$50, ticket creation — five safe tools.
- Languages? English 80%, Spanish/German 20%.

## Architecture

**Triage first, generation second.** A classifier (fine-tuned small model) predicts intent, sentiment, churn risk and required action with calibrated confidence. Routing: (a) high-confidence how-to/billing with a retrieved help-centre answer → autonomous reply with citations and a one-click "talk to a human"; (b) action intents → tool-calling agent with strict schemas, identity check (authenticated session or email-link token), confirmation step before any state change, idempotency keys; (c) everything else → agent copilot: draft reply + retrieved passages + customer context summary, agent edits and sends.

**Grounding:** RAG over help centre + resolved-ticket macros (PII-scrubbed), versioned so answers cite current policy. The generator may only use retrieved text for policy claims; prices/dates come from tools, never memory.

**Escalation triggers:** confidence <0.75, negative sentiment spike, second failed attempt, customer asks for human, any legal/threat keywords. Escalation carries a structured handoff summary so the customer never repeats themselves — the single biggest CSAT protector.

**Feedback loop:** agents rate drafts (accept/edit/reject); edits become training/eval data weekly. Autonomous replies sampled 5% for human QA.

## Diagram

```text
Ticket -> triage classifier (intent/sentiment/risk)
              |
   +----------+-----------+----------------+
   v          v           v                v
[How-to]  [Action]   [Complex]      [Low conf./angry]
RAG reply tool agent agent draft    human handoff
+citations +confirm  +context       +summary
   |          |           |                |
   +----------+-----------+----------------+
              v
     CSAT / reopen / QA sampling loop
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Addressable volume | 90k × (30% how-to + 20% billing + half of access) | ~52k tickets/mo candidates |
| Autonomous target | 35% of 90k | 31.5k resolutions/mo |
| Gross saving | 31.5k × $18 | $567k/mo |
| AI cost | 90k triage ($0.002) + 52k generations ($0.03) + drafts 58k ($0.02) | ~$2.9k/mo inference; ~$25k with infra/QA tooling |
| Agent time saved | 58k assisted × 25% × 9 min handle | ~2,175 hrs/mo ≈ 14 FTE redeployed |
| Break-even deflection | $25k ÷ $18 | 1,389 tickets/mo = 1.5% — economics are not the risk; CSAT is |

Latency: chat first token <1.5s (streaming), email reply <2 min. Confidence calibration matters more than raw accuracy: at threshold 0.75 hypothetical precision on autonomous sends is 96%, recall 61% of candidates — deliberately conservative; lowering to 0.6 gains 6 points of deflection but precision falls to 91%, and each bad autonomous reply costs ~3× a normal ticket in rework and churn risk.

Rollout: shadow mode 2 weeks (drafts unseen, compare to agent sends) → autonomous on how-to only, 10% traffic → expand by intent when CSAT and reopen rate (guardrail: <8% reopen within 72h) hold for 2 weeks each.

## Decision

Triage-gated autonomy for how-to/billing/access with tool actions capped and confirmed; copilot drafts elsewhere. Quantified: 35% deflection ≈ $540k/mo net saving at hypothetical scale, with CSAT protected by conservative thresholds and instant human escape.

## Alternates

- **Fully autonomous agent for all intents:** deflection maybe 50%, but bug/complex tickets mishandled; one viral bad reply outweighs savings. Wins only for low-stakes consumer FAQs.
- **Draft-only copilot, no autonomy:** safest, CSAT-safe, but deflection 0% and handle-time saving caps ~25%; wins when regulation forbids autonomous customer contact (e.g., some financial complaints).

## Scaling 10× / 100×

10× (900k tickets/mo): intent classifier and retrieval stay cheap; human QA sampling becomes stratified by risk, language coverage expands via multilingual embeddings, per-tenant policy isolation for enterprise customers. 100× (consumer scale): voice channel, proactive deflection in-product before ticket creation, and cost shifts to small fine-tuned models for top-20 intents covering 70% of volume; the long tail stays frontier-model + human.

## Deployment — AWS / GCP / Azure

AWS: Bedrock (LLM + Guardrails), OpenSearch RAG, Lambda tool actions behind API Gateway, Connect if voice added. GCP: Vertex AI Agent Builder / Dialogflow CX, Cloud Run tools, BigQuery ticket analytics. Azure: Azure OpenAI + AI Search, Dynamics 365 / Copilot Studio if the CRM is Microsoft. In all clouds: PII redaction before logging, VPC-private tool endpoints, secrets in the cloud KMS.

## Traps

Optimising deflection while reopen rate climbs (fake resolution); training on agent replies containing PII or outdated policy; autonomous tone-deaf replies to angry customers; tool actions without idempotency double-refunding; measuring CSAT only on survey responders (angry customers opt out); no handoff summary, forcing repeats.

## Follow-ups

**Q: Customer manipulates the bot into a $500 refund.** Hard cap in the tool layer, not the prompt: refund tool rejects >$50 regardless of model output; attempts logged.
**Q: Help centre article is wrong.** Citation + owner + feedback button; wrong-article reports feed a weekly content fix queue; answers carry article version for audit.
**Q: CSAT dips 0.2 after launch.** Pre-agreed kill switch per intent: revert that intent to draft-only, inspect QA sample, recalibrate threshold before re-enabling.
**Q: Spanish CSAT lags English.** Per-language thresholds and eval sets; do not launch a language on English evals translated.

## Additional exhibit

Rollout exhibit: week 1-2 shadow, week 3-4 how-to autonomy at 10%, week 5-8 billing/access if reopen rate stays under 8% and CSAT within 0.05 of baseline. Each expansion needs 2,000 autonomous resolutions minimum so CSAT confidence intervals are roughly ±0.06 stars; smaller samples cannot distinguish harm from noise, so intent launches are sequenced by volume, not enthusiasm.

## Deep dive — sensitivity, failure drills and operating plan

### Threshold arithmetic, not deflection vanity

Start with the uncomfortable comparison. Moving the autonomy threshold from $0.75$ down to $0.60$ gains six deflection points. On $90{,}000$ monthly tickets that is $5{,}400$ extra autonomous resolutions, nominally worth $5{,}400\times \$18=\$97{,}200$ before AI cost. But precision falls from $96\%$ to $91\%$, so the incremental bad replies are not merely $9\%$ of the new slice; the whole autonomous pool gets worse. If autonomous volume rises from $31{,}500$ to $36{,}900$, expected bad sends rise from $1{,}260$ to $3{,}321$, an increase of $2{,}061$. Each bad reply was assumed to cost about three normal tickets, or $\$54$, in rework and churn risk, giving $\$111{,}294$ of expected harm — already more than the gross saving. The flip point is therefore measurable: lowering the threshold wins only if true harm per bad autonomous reply is under $\$97{,}200/2{,}061\approx \$47$, or if precision at $0.60$ can be held at roughly $93\%$ or better through better retrieval. For billing intents involving money, harm plausibly exceeds $\$47$; for password-reset how-tos it may not, which argues for per-intent thresholds rather than one global dial.

$$
\Delta \text{value}=5{,}400\times \$18-2{,}061\times C_{\text{bad}}
$$

Ticket mix is the second sensitivity. Candidates are $52{,}000$ because how-to, billing and half of access total about $58\%$ of volume. If a product outage shifts mix so complex tickets rise from $20\%$ to $35\%$ and candidates fall to $38{,}000$, holding $35\%$ overall deflection would require resolving $83\%$ of candidates autonomously, far beyond the $61\%$ recall implied at threshold $0.75$. The honest response is to lower the deflection forecast to about $26\%$, not loosen confidence. Economics still survive: break-even is $1{,}389$ tickets, only $1.5\%$ deflection. CSAT is the binding constraint, and a $0.2$-star fall on a $4.4$ baseline should override any saving claim.

### Drill: a wrong refund policy goes autonomous

Suppose the help centre updates refund eligibility, but macro retrieval still surfaces last quarter's resolved-ticket macro promising refunds the new policy forbids. The bot cites a real passage, sounds confident, and customers screenshot inconsistent promises. Detection: sample autonomous replies at $5\%$ normally, but alert when QA failure exceeds $2\%$ in any intent over a rolling $500$ sends, reopen rate within $72$ hours exceeds $8\%$, or refund-tool attempts spike $50\%$ above the seven-day median. Version every cited article and dashboard answers by article version, so a stale version still generating traffic after its retirement date is visible within an hour. Rollback: the support operations lead flips billing to draft-only using the per-intent kill switch, purges macros older than the policy effective date, and replays the last $1{,}000$ billing tickets in shadow. Agents receive a correction macro for affected customers; autonomy resumes only after $2{,}000$ shadow drafts show precision back at $96\%$ and CSAT within $0.05$ of baseline.

### Operating sequence

Days 1–30, the ML engineer and support QA lead run shadow mode, calibrate confidence by intent and language, and label reopen outcomes; gate: no intent enters autonomy unless precision at its chosen threshold is at least $95\%$ on at least $2{,}000$ examples. Days 31–60, the product manager enables how-to autonomy for $10\%$ of traffic while the integrations engineer proves idempotency on password reset and invoice resend; gate: CSAT at least $4.35$, reopen under $8\%$, zero duplicate tool actions. Days 61–90, billing and access expand intent by intent, owned by support operations, with Spanish and German thresholds set separately; gate: $35\%$ deflection is pursued only while CSAT stays at or above $4.4$ and QA failure stays under $2\%$, otherwise the quarter ends at lower deflection with trust intact.

### Sources

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599)

## Rubric and 60–90s closing

Strong: triage + confidence gating, tool caps in code, handoff quality, reopen-rate guardrail, phased rollout. Weak: "RAG chatbot" with no escalation or action safety. Closing: "Classify first, automate only high-confidence routine intents with capped, confirmed tool actions, draft everything else, and make escaping to a human effortless with full context. That yields roughly a third of tickets resolved autonomously — over half a million a month at this scale — while CSAT and reopen rate, not deflection alone, gate every expansion."
