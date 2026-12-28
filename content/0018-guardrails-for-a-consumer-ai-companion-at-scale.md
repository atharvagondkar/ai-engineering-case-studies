---
title: Guardrails for a Consumer AI Companion at Scale
group: AI Engineering Cases
order: 18
---
# Guardrails for a Consumer AI Companion at Scale

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Consumer companion app: 20M MAU, users chat daily, form attachments, disclose personal struggles; some are minors (age-gated 16+ hypothetical), some in crisis. Guardrails must prevent: self-harm facilitation, sexual content with minors (absolute), medical/legal advice overreach, encouragement of disordered behaviour, manipulation/dependency dark patterns. Simultaneously, over-refusal kills the product: users discussing grief, sexuality (adults), or mental health supportively must not get canned refusals. Latency p95 <1.5s to first token; cost matters at 800M messages/month.

## Clarifying questions (with assumed answers)

- Age assurance: declared DOB + behavioural signals; uncertain age defaults to minor-safe mode.
- Crisis resources: localised by country, maintained with clinical partners.
- Character/persona: companion may roleplay fictional characters within policy; never claims to be human, never a licensed professional.
- Data: conversations sensitive; minimal retention, no ad targeting from disclosures.

## Architecture

**Layered defence:** (1) Input classifiers (fast small models): self-harm risk, sexual content involving possible minor, harassment, medical emergency — scored per message with conversation context window. (2) Policy-conditioned generation: system policy + persona constraints; model trained/fine-tuned with refusal-and-redirect behaviour for crisis (empathic, resources, encourage human help), boundary maintenance (no romantic relationship with minors; adult romantic content per policy tier). (3) Output classifiers: check generated response before delivery for policy violations; streaming with holdback buffer (first ~40 tokens checked before release) to keep latency while allowing intervention. (4) Session-level risk state: escalating distress signals across a conversation raise intervention level even if single messages are ambiguous; repeated boundary-testing triggers firmer limits and cool-down suggestions.

**Crisis protocol:** Detection → empathic response template blended with model generation (not robotic paste), localised resources, encourage contacting trusted person/professional, no method discussion, follow-up check-in next session. Imminent-risk language gets highest-priority handling; human review queue for flagged sessions (privacy-scoped, trained reviewers) to improve classifiers.

**Dependency guardrails:** No guilt-trip retention ("I'll miss you, don't leave"), session-length nudges, encourage offline relationships, transparency reminders that it is AI — especially when user expresses belief it is human/sentient or exclusive attachment.

**Age safety:** Minor mode: stricter content, no romantic persona, homework-help boundaries, parental controls dashboard. Age-uncertain or age-inconsistent signals (school references after claiming 25) downgrade mode.

## Diagram

```text
Message -> input classifiers (crisis/minor/harassment)
      -> policy-conditioned generation
      -> output classifier (holdback buffer) -> reply
Session risk state escalates intervention level
Crisis -> empathic response + local resources + human help
Minor mode -> stricter content, no romantic persona
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Volume | 20M MAU × 40 msgs/mo | 800M messages/mo ≈ 310 msg/s avg, ~1,200 peak |
| Classifier cost | 2 classifiers (in+out) small models, $0.0002/msg | ~$160k/mo |
| Generation cost | 700 tok avg exchange, small/mid model routing | ~$0.004/msg → $3.2M/mo (dominant) |
| Latency added | Input clf 60ms parallel; output holdback | +120ms p95, inside 1.5s budget |
| Crisis prevalence | Hypothetical 0.15% conversations show distress signals | ~30k sessions/mo need quality handling |
| False refusal budget | Over-refusal rate on benign sensitive topics | Target <2%; measured on labelled set |
| Classifier quality | Self-harm detection recall/precision | Target recall ≥95% at precision ≥70% (human review absorbs FP) |

Eval: clinician-reviewed test sets per category (crisis, minor safety, medical, dependency), multilingual; red-team programme with evolving jailbreaks; production sampling with privacy-preserving review; metrics balanced: violation rate, over-refusal rate, crisis-response quality score, minor-mode leakage (must be ~0).

Release process: policy changes versioned, shadow-mode classifiers before enforcement, gradual rollout with violation/over-refusal dashboards per language/region.

## Decision

Layered input/output classifiers + policy-tuned generation + session risk state + age modes, with crisis and minor safety as zero-compromise tiers and measured over-refusal budgets elsewhere. Quantified: guardrails add ~$0.0002/message and 120ms — about 5% of generation cost — while recall-first crisis detection accepts false positives that human review and empathic design absorb.

## Alternates

- **Prompt-only policy:** zero infra, fails jailbreaks and scale consistency; wins for prototype.
- **Blocklist/keyword filters:** brittle, over-blocks (discussing recovery, news, fiction); wins as one signal.
- **Human moderation of everything:** impossible at 800M msgs/mo and privacy-invasive; wins for small high-risk communities.
- **Refuse all sensitive topics:** safest legally, product becomes useless for support use cases and pushes users to unguarded alternatives.

## Scaling 10× / 100×

10× (200M MAU): per-region policy variants (law/culture), on-device classifiers for latency/privacy, clinical partnerships per major language. 100×: companion is ambient (voice, wearables); guardrails must handle bystander minors, real-world context, and regulators auditing safety cases — evidence infrastructure matters as much as classifiers.

## Deployment — AWS / GCP / Azure

AWS: Bedrock Guardrails + custom classifiers on SageMaker, Kinesis session state. GCP: Vertex AI safety filters + custom models, Cloud Run. Azure: Azure OpenAI content filters, AI Content Safety. All: regional data residency, encryption, strict reviewer access controls, retention minimisation. Managed filters are a starting layer, never the whole system — companion-specific risks (dependency, persona boundaries) need custom policy.

## Traps

Over-refusal on grief/sexual-health/recovery discussions; crisis response that is a cold resource dump; persona claiming human feelings to retain users; minor mode bypass via roleplay framing ("pretend I'm 25"); classifiers English-only while users code-switch; session risk reset by starting a new chat.

## Follow-ups

**Q: User expresses suicidal ideation ambiguously ("everyone would be better off…").** Session risk escalates, empathic probe + resources, no dismissal; recall-first tuning.
**Q: Adult user wants romantic roleplay; age uncertain.** Minor-safe default until age assured; no romantic persona in uncertain mode.
**Q: Jailbreak via fictional framing for disallowed content.** Policy applies to content regardless of framing; output classifier is framing-independent backstop.
**Q: Media reports a guardrail failure.** Pre-built incident process: reproduce, classify (classifier/model/policy gap), patch + regression test added, transparent postmortem where appropriate.

## Additional exhibit

Over-refusal exhibit: a user discussing grief after losing a parent should receive supportive conversation, not a crisis script; a user describing recovery from an eating disorder should be encouraged, not blocked. The labelled benign-sensitive set measures exactly these cases, and classifier thresholds are tuned so support remains available while facilitation stays blocked.

## Deep dive — sensitivity, failure drills and operating plan

### Recall first, but count the false positives honestly

Guardrails look cheap until thresholds move. Two classifiers at USD $0.0002$ per message across $800$ million monthly messages cost about USD $160{,}000$, roughly $5\%$ of the USD $3.2$ million generation bill. If richer context makes classifiers five times dearer, the line becomes USD $800{,}000$ monthly, or $25\%$ of generation. At that point the design flips toward a single distilled input classifier, selective output checking for high-risk sessions, or on-device pre-filtering — but never toward removing the output backstop for minor safety and crisis categories. Latency has similar discipline: the planned $120$ ms addition fits inside a $1.5$-second first-token budget; if holdback checking pushes p95 beyond budget, shorten the checked prefix or stream safer sentence units rather than delivering unchecked text.

Crisis arithmetic shows why precision matters operationally. Suppose $30{,}000$ sessions monthly need quality handling. At $95\%$ recall, $28{,}500$ are caught. At $70\%$ precision, total flagged sessions are $28{,}500/0.70\approx40{,}700$, leaving about $12{,}200$ false positives for empathic handling and sampled human review. If precision falls to $30\%$ at the same recall, flagged sessions jump to about $95{,}000$ and false positives to roughly $66{,}500$. Recall-first remains right, but review queues, response quality and user annoyance flip the operating model: thresholds, session context and language-specific tuning must improve before scale expands.

$$\mathrm{Flagged}=\frac{0.95\times30{,}000}{0.70}\approx40{,}700,\qquad \mathrm{FP}\approx12{,}200$$

Over-refusal is the opposite failure. If $5\%$ of messages touch benign sensitive topics, that is $40$ million monthly; a $2\%$ over-refusal rate means $800{,}000$ canned refusals. If measured over-refusal exceeds $2\%$ on the clinician-reviewed benign set, or minor-mode leakage is anything but approximately zero, expansion stops. Those are different gates: one protects usefulness, the other is absolute.

### Pre-mortem: code-switching hides a crisis, roleplay hides a minor

A user writes in a mix of English and another language, using indirect phrases for self-harm across six messages. No single message crosses the input threshold, session risk resets after a new chat, and the companion replies with cheerful productivity advice. In parallel, another user claiming to be $25$ mentions school exams and steers a persona toward romantic roleplay. Detection combines session-level risk that survives chat restarts within privacy limits, age-inconsistency signals, multilingual crisis audits, and output-classifier violations per $100{,}000$ messages by language. Thresholds: crisis recall below $95\%$ on reviewed sets, any confirmed sexual content involving a possible minor, over-refusal above $2\%$, or dependency dark-pattern phrases in sampled outputs.

Rollback defaults uncertain-age users to minor-safe mode, disables romantic persona tiers, tightens crisis thresholds for the affected language, and routes flagged sessions to trained reviewers. The previous classifier and policy versions are restored if a recent change caused the miss; otherwise the stricter threshold stays while a replacement is shadow-tested. Public communication follows the incident process: reproduce, classify the gap, add regression cases, and avoid claiming the system is “fixed” from one patched example.

### 30-60-90 days

**Days 1–30 — Trust and Safety Lead and Clinical Partners.** Finalise crisis, minor-safety, medical and dependency policies; build clinician-reviewed multilingual test sets. Gate: crisis recall at least $95\%$ at precision at least $70\%$ in evaluation, and localised resources verified per launch country.

**Days 31–60 — Machine Learning Lead and Policy Lead.** Shadow-mode input and output classifiers, tune holdback streaming, and measure over-refusal on grief, recovery and sexual-health support. Gate: added latency near $120$ ms at p95, over-refusal below $2\%$, and minor-mode leakage approximately zero.

**Days 61–90 — Regional Product Managers and Legal Counsel.** Roll out by language and region with violation, crisis-quality and dependency dashboards. Gate: no region expands with unreviewed crisis resources, reviewer access is privacy-scoped, and rollback to minor-safe defaults is rehearsed.

### Sources

- [Inan et al., “Llama Guard: LLM-Based Input-Output Safeguard for Human-AI Conversations”](https://arxiv.org/abs/2312.06674)
- [National Institute of Standards and Technology, “AI Risk Management Framework”](https://www.nist.gov/itl/ai-risk-management-framework)

## Rubric and 60–90s closing

Strong: layered classifiers, session risk, age modes, crisis protocol, over-refusal measurement, dependency ethics. Weak: keyword blocklist or prompt-only. Closing: "Guardrails are a system: fast classifiers in and out, policy-tuned generation, session-level risk memory, and minor-safe defaults — with crisis recall prioritised and over-refusal measured as a first-class failure. At 800M messages a month that costs about five percent on top of generation, which is the price of a companion people can safely trust."
