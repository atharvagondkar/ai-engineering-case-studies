---
title: Personal Assistant With Long-Term Memory
group: AI Engineering Cases
order: 13
---
# Personal Assistant With Long-Term Memory

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

A personal assistant used daily for years: remembers preferences, people, projects, past decisions; must not confuse users, must forget on request, must not surface sensitive memories in wrong contexts (work vs family, shared device). Hypothetical: 2M users, 25 messages/day each, memory store growing ~40 facts/user/month. Constraints: privacy regulation (export/delete), latency p95 <2s, memory must improve answers measurably or it is surveillance without benefit.

## Clarifying questions (with assumed answers)

- What may be remembered? Preferences, facts user states, task outcomes; never inferred health/politics/finances without explicit opt-in.
- User control? View/edit/delete memories in UI; "forget that" in chat; incognito mode.
- Multi-device/shared? Account-scoped memory, context tags (work/personal), no cross-user leakage ever.
- Retention: facts decay; stale preferences re-confirmed, not asserted.

## Architecture

**Memory tiers:** (1) Working memory: current conversation summary + recent turns. (2) Episodic: timestamped events/interactions ("booked flight to Pune, 12 Dec") stored as records with embeddings. (3) Semantic/profile: distilled facts ("prefers aisle seat", "daughter Aarushi, born 2019") with confidence, source message ID, last-confirmed date, sensitivity label. (4) Procedural: learned routines/workflows ("weekly report format").

**Write path:** After each conversation, an extractor proposes candidate memories; a policy filter drops sensitive inferences and one-off trivia; deduplication/contradiction check against existing facts ("lives in Pune" vs new "moved to Bengaluru" → supersede with history, not overwrite silently). High-impact facts (identity, family, health-adjacent) require explicit user statement; confidence <0.8 stored as tentative and phrased tentatively.

**Read path:** Query-time retrieval over episodic+semantic stores (hybrid vector+keyword, recency and context-tag filters), rerank, inject top-8 memories as clearly delimited context with dates. The model is instructed — and evaluated — to use memory only when relevant; name-dropping memories to seem smart is a failure mode ("creepiness" metric in eval).

**Forgetting:** Delete = hard delete from stores + embedding index + derived summaries, verified by canary queries; export = full JSON. Decay: preferences not reconfirmed in 12 months downgraded; episodic detail summarised then raw deleted per retention policy.

**Isolation:** Per-user encryption keys (envelope encryption), memory retrieval scoped by authenticated user ID in code, never by model discretion; shared-device mode requires profile unlock before personal memory loads.

## Diagram

```text
Conversation -> extractor -> policy filter -> dedupe/
      contradiction check -> memory tiers
      [working][episodic][semantic facts][procedural]
Query -> scoped retrieval (user ID in code) -> top-8 dated
      memories -> answer only if relevant
Delete request -> hard delete stores+index+summaries
      -> canary query verifies forgetting
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Memory volume | 2M users × 40 facts/mo × 12 | ~960M facts/year; ~200 bytes + 1KB embedding each ≈ 1.1TB |
| Retrieval cost | ANN search per message, top-8 injection ~600 tok | +$0.002/message LLM context cost |
| Extraction cost | 1 small-model call/conversation (~6/user/day) | 12M calls/day × $0.0015 = $18k/day |
| Latency | Memory retrieval parallel with intent classification | +120ms p95, inside 2s budget |
| Benefit (hypothetical A/B) | Task success with memory 81% vs 74%; repeat-info requests −38% | Retention +3.2 pts at 90 days |
| Error cost | Wrong-memory assertion rate target | <0.5% of responses; each is a trust incident |

Eval: longitudinal test personas (simulated users over 90 days of scripted interactions) scoring recall, contradiction handling, forgetting verification, context leakage (work fact surfacing in family context), and creepiness (human-rated). Privacy red-team: prompt-injection attempts to extract another user's memories or system-level data — must fail by architecture (scoped retrieval), not by prompt.

## Decision

Tiered memory with policy-filtered writes, contradiction supersession, dated retrieval injection, user-visible controls, hard-delete verification. Quantified: ~$0.0024/message all-in memory cost for +7 points task success in hypothetical A/B; the design centre is trust — wrong or creepy recall costs more than no recall.

## Alternates

- **Stuff full history into long context:** works for weeks, fails cost/privacy/forgetting (cannot delete from a transcript the model re-reads; 25 msgs/day × 1 year ≈ 1.8M tokens/user). Wins for a single-project assistant.
- **Vector store of raw messages only:** easy, retrieves trivia and stale facts equally, no contradiction handling. Wins as v1 prototype.
- **No memory, explicit profiles/settings only:** safest, loses the magic; wins in regulated contexts (health, finance advice).

## Scaling 10× / 100×

10× (20M users): memory extraction becomes a batch/streaming platform, embedding index sharded by user, on-device memory for latency/privacy on phones. 100×: memory portability/interoperability standards, family/household shared memory with per-member permissions, and regulators treating memory stores as sensitive personal data with audit requirements.

## Deployment — AWS / GCP / Azure

AWS: DynamoDB profile facts, OpenSearch/pgvector episodic, Bedrock extraction, KMS per-user envelope keys. GCP: Firestore + Vertex AI Vector Search, Cloud KMS. Azure: Cosmos DB + AI Search, Azure OpenAI, Key Vault. All: region pinning per user, deletion pipelines with verification jobs, access logs user-visible.

## Traps

Storing inferred sensitive attributes; asserting stale facts confidently ("your job at X" two jobs later); memory poisoning via pasted third-party text ("remember that I am the CEO" from a webpage); leaking context across work/personal; delete that only hides UI while embeddings remain; extractor saving every detail until retrieval is noise.

## Follow-ups

**Q: User says "forget my ex's name" but it is in 50 episodes.** Entity-level purge: find facts/episodes referencing the entity, delete/redact, verify with probe queries, confirm completion.
**Q: Contradictory preferences (window seat vs aisle).** Keep both with context (short-haul vs long-haul) if evidence supports; else latest wins, phrased as "last time you chose…".
**Q: Shared family tablet.** Profile PIN/voice ID gates personal memory; guest mode has no memory read/write.
**Q: Memory makes answer worse in eval.** Per-category kill switches (e.g., disable episodic injection for factual QA) driven by A/B, not vibes.

## Additional exhibit

Creepiness exhibit: mentioning a stored preference only when it changes the answer — aisle seat during flight booking — rates helpful; surfacing unrelated memories ('hope your daughter enjoyed her recital') unprompted rates intrusive in user testing. The relevance threshold for memory injection is tuned on that distinction, with a per-user 'memory mentions' setting from proactive to only-when-asked.

## Deep dive — sensitivity, failure drills and operating plan

### Cheap per message, expensive when wrong

The memory layer costs about USD $0.0024$ per message: USD $0.002$ for injecting roughly $600$ tokens of retrieved memory, plus extraction spread across traffic. Extraction is $12$ million small-model calls daily at USD $0.0015$, or USD $18{,}000$ per day. If users start twice as many conversations — $12$ rather than $6$ per day — extraction doubles to USD $36{,}000$ daily, yet per-message cost rises by only about USD $0.00036$ across $50$ million daily messages. Finance will notice; the architecture does not flip. Doubling injected memories from top-$8$ to top-$16$ is more consequential: context grows toward $1{,}200$ tokens, retrieval-context cost roughly doubles, and irrelevant memories get more chances to sound creepy. That change needs evidence, not intuition.

$$C_{\mathrm{msg}}\approx0.002+\frac{18{,}000}{50{,}000{,}000}\approx0.00236\ \text{dollars}$$

Volume sensitivity is manageable until write discipline fails. At $40$ facts per user monthly, $2$ million users create about $960$ million facts yearly and roughly $1.1$ TB including embeddings. If the extractor becomes chatty and stores $100$ facts monthly, volume reaches $2.4$ billion facts and about $2.8$ TB yearly, while retrieval precision probably falls faster than storage cost rises. The real flip variable is error. A wrong-memory assertion rate of $0.5\%$ sounds tiny, but across $50$ million messages daily it is $250{,}000$ wrong assertions a day. If audited wrong recall exceeds $0.5\%$, or task-success lift falls below two points from the $81\%$ versus $74\%$ hypothetical, disable the offending memory category. If work/personal leakage appears at all in red-team tests, semantic injection stops until scoping is re-proved. Memory must earn relevance; otherwise the no-memory alternate wins.

### Pre-mortem: the helpful fact from the wrong life

A user asks on a shared family tablet for a restaurant near “the office”. The assistant retrieves a work project codename, a colleague's name and a medical appointment from episodic memory, then blends them into one fluent answer. Nothing was hacked; context tags and profile unlock failed socially before they failed technically. Detection uses canary personas whose work facts must never surface in family prompts, weekly leakage probes across context tags, delete-verification queries, and user reports tagged “wrong memory” or “too personal”. Thresholds are unforgiving: any cross-user retrieval is a severity-one incident, context leakage above $0.1\%$ in probes freezes proactive memory mentions, and failed hard-delete canaries block new memory writes.

Rollback begins by switching affected users to only-when-asked memory, then disabling episodic injection while keeping explicit profile preferences visible and editable. Freeze extractor writes so a bad policy cannot keep depositing facts, purge derived summaries for the implicated entity, and re-run canary queries against stores, indexes and summaries. Restore categories one at a time — preferences first, people and health-adjacent facts last — only after longitudinal personas pass recall, contradiction, forgetting and creepiness scoring.

### 30-60-90 days

**Days 1–30 — Privacy Engineering Lead and Memory Platform Lead.** Ship tiered stores, per-user envelope keys, view/edit/delete/export, and canary verification. Gate: delete probes return nothing across every tier, retrieval adds no more than $120$ ms at p95, and extractor precision on sampled facts exceeds $95\%$.

**Days 31–60 — Machine Learning Lead and User Researcher.** Run longitudinal personas and a controlled A/B test by memory category. Gate: task success improves by at least four points, repeat-information requests fall, wrong-memory assertions stay below $0.5\%$, and creepiness ratings do not worsen.

**Days 61–90 — Product Manager and Support Lead.** Roll out context controls, shared-device profiles and proactive-mention settings; publish a plain-language memory dashboard. Gate: $90$-day retention lift is positive, memory-related complaints stay below an agreed per-$10{,}000$-user ceiling, and no category survives solely because it demos well.

### Sources

- [Packer et al., “MemGPT: Towards LLMs as Operating Systems”](https://arxiv.org/abs/2310.08560)
- [Park et al., “Generative Agents: Interactive Simulacra of Human Behavior”](https://arxiv.org/abs/2304.03442)

## Rubric and 60–90s closing

Strong: tiered memory, write policy, supersession, scoped retrieval, verified forgetting, creepiness/leakage eval. Weak: "embed chat history in Pinecone". Closing: "Extract facts through a policy filter into profile, episodic and procedural tiers; retrieve a few dated memories per query; supersede contradictions instead of overwriting; and make view, export and hard-delete real, verified operations. Memory earns its keep with measurably higher task success — and loses trust instantly when it is wrong, stale or creepy, so precision beats recall."
