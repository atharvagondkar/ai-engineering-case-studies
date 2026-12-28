---
title: MCP Tool Platform for Internal Agents
group: AI Engineering Cases
order: 10
---
# MCP Tool Platform for Internal Agents

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Fifteen internal teams are building agents that each re-implement access to Jira, GitHub, Salesforce, data warehouse, HR systems — with inconsistent auth and no audit. Build a Model Context Protocol (MCP) tool platform: one registry of governed tools any agent can discover and call. Hypothetical scale: 120 tools across 25 systems, 40 agent applications, 2M tool calls/day. Constraints: per-user authorisation (agent acts as the user, not a god service account), PII controls, versioning without breaking agents, full audit.

## Clarifying questions (with assumed answers)

- Build tools centrally or federate team-owned MCP servers? Federate with central gateway/registry — teams own domain logic.
- Auth model? OAuth2/OIDC user-delegated tokens; service identity only for scheduled jobs with scoped grants.
- Read vs write tools? Both; writes need risk tiering and some need human approval.
- Latency budget? Gateway overhead <50ms p95.

## Architecture

**Components:** (1) Registry/catalog: tool manifests (name, JSON Schema input/output, owner, risk tier, data classification, examples, version) with search/discovery API; tools must pass contract tests and security review to publish. (2) Gateway: single MCP endpoint agents connect to; handles authN (agent + user token), authZ (policy engine: user entitlements ∩ agent allowlist ∩ tool risk tier), rate limits, schema validation, PII redaction on outputs, audit logging, and routing to team MCP servers. (3) Runtime standards: SDK/templates for teams (auth propagation, tracing, error taxonomy), local dev mode with mock data.

**Risk tiers:** Tier 0 read public-internal; Tier 1 read sensitive (HR, customer PII) — logged, purpose required; Tier 2 write reversible (create ticket, comment) — idempotency key required; Tier 3 write consequential (refund, delete, send external email) — human approval step or dual control, dry-run preview mandatory.

**Versioning:** Semantic versions per tool; gateway routes agents to pinned major version; deprecation windows (90 days) with usage dashboards showing which agents still call old versions. Schema changes validated against recorded traffic replay.

**Discovery quality:** Tool descriptions are prompts — lint them (when to use / when not to, examples), embed for semantic search so agents retrieve top-10 relevant tools instead of loading 120 schemas into context (120 × ~250 tok = 30k tokens of tool definitions otherwise).

## Diagram

```text
Agent apps -> MCP gateway (authN/Z, rate limit, audit)
                  |
        tool discovery: retrieve top-10 schemas (of 120)
                  |
   +--------------+--------------+--------------+
   v              v              v              v
[Jira MCP]   [GitHub MCP]  [Warehouse MCP]  [HR MCP]
Tier 3 write -> dry-run preview -> human approval -> execute
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Context saving | 120 tools × 250 tok = 30k vs retrieved 10 × 250 = 2.5k | 27.5k tok saved per LLM request that would otherwise load all schemas (not per tool call) |
| Gateway load | 2M calls/day, peak hour 15% | ~83 RPS avg peak, ~250 RPS burst — small fleet |
| Latency | AuthZ policy eval 5ms + validation/redaction 10ms + routing | <50ms p95 overhead target |
| Duplication removed | 15 teams × ~8 overlapping integrations × 3 weeks | ~360 engineer-weeks of repeated work avoided |
| Audit volume | 2M calls × 1.5KB log | 3GB/day; 13-month retention ≈ 1.2TB before compression |
| Tool-call success | Target ≥99% gateway, tool-level SLOs per owner | Error taxonomy separates agent misuse vs tool outage |

Eval/governance metrics: % agent traffic via gateway (target >95%, shadow integrations hunted via network logs), tool selection accuracy on a benchmark of 500 tasks, Tier-3 approval override rate, time-to-publish a new tool (target <2 days including review).

## Decision

Federated MCP servers behind one governed gateway with user-delegated auth, risk tiers, and semantic tool discovery. Quantified: context savings alone (27.5k tokens per LLM request) help pay for the platform; the real win is one audit/auth surface instead of fifteen.

## Alternates

- **Central team builds all tools:** consistent, becomes a bottleneck queue; domain knowledge missing. Wins for <20 tools.
- **No platform; each agent integrates directly:** fastest first demo, un-auditable sprawl, god-mode service accounts. Wins for a single prototype.
- **API gateway without MCP semantics:** reuses existing infra but agents lose standard discovery/schema negotiation; wins if tool count is small and agents are few.

## Scaling 10× / 100×

10× (1,200 tools, 20M calls/day): registry search quality and tool-selection accuracy become the hard problems; namespace governance, per-domain gateways federated, policy evaluation cached at edge. 100× (external partners/customers as tool providers): marketplace trust model — signed manifests, sandboxing third-party servers, liability and data-residency tiers; effectively an app store for agent capabilities.

## Deployment — AWS / GCP / Azure

AWS: API Gateway/ALB + ECS gateway, Cognito/IdP federation, Cedar/OPA policies, CloudTrail-style audit to S3. GCP: Apigee/API Gateway, Cloud Run, IAM + OPA, BigQuery audit analytics. Azure: API Management, Container Apps, Entra ID conditional access, Purview. All: mTLS between gateway and tool servers, secrets in KMS, private networking to internal systems. MCP protocol revisions change over time (e.g. the 2026-07-28 revision, Model Context Protocol blog: https://blog.modelcontextprotocol.io/posts/2026-07-28/ ) — verify the current specification revision before building against lifecycle/transport details.

## Traps

God-mode service account behind the gateway (authZ theatre); tool descriptions so vague agents pick wrong tools; write tools without idempotency retried into duplicates; PII in tool outputs logged verbatim; breaking schema change shipped as minor version; approval fatigue on Tier 3 (rubber-stamping) — preview must show exact effect.

## Follow-ups

**Q: A team ships a tool that leaks customer data to agents.** Tier classification review + output redaction + canary queries; gateway can kill-switch a tool version in minutes.
**Q: Agent loops calling a Tier-2 write 500 times.** Per-agent rate limits + idempotency + anomaly alerts; circuit breaker per tool.
**Q: User leaves company; scheduled agent still acts as them.** Delegated tokens expire; scheduled jobs use scoped service grants with owner attestation quarterly.
**Q: Two tools do almost the same thing.** Catalog dedup review, usage data decides canonical; aliases deprecated with migration path.

## Additional exhibit

Discovery exhibit: an agent planning a refund workflow retrieves refund, order-lookup and approval tools — ten schemas, about 2,500 tokens — instead of all 120 tools. Tool-selection accuracy on the 500-task benchmark rises from 81% with full schema stuffing to 93% with retrieval, because irrelevant tools are also distractors; smaller context is simultaneously cheaper and more accurate.

## Deep dive — sensitivity, failure drills and operating plan

### Context savings are real, but selection quality is the prize

Loading all $120$ tool schemas costs about $30{,}000$ tokens per LLM request; retrieving ten costs $2{,}500$, saving $27{,}500$ tokens. At an illustrative $\$2.50$ per million input tokens, that saving is about $\$0.069$ per request. If agents make $2$M tool calls a day but average, say, four calls per LLM request, requests are nearer $500{,}000$ daily and saving is about $\$34{,}000$ a day before prompt caching. Prompt caching cuts the cash value sharply: if cached schema tokens cost a tenth as much, saving falls toward $\$3{,}400$ daily, still material but no longer the headline. The stronger effect is accuracy: tool selection rises from $81\%$ with full schema stuffing to $93\%$ with retrieval on the $500$-task benchmark. Twelve points on $2$M daily calls is $240{,}000$ fewer wrong-tool attempts a day, each potentially a failed task, a retry, or a Tier-2 write that should never have happened.

$$
\text{Tokens saved per request}=(120-10)\times 250=27{,}500
$$

The recommendation flips at small scale and at extreme scale. With under $20$ tools, schema stuffing costs under $5{,}000$ tokens and a central team can own everything; gateway, registry and contract tests are overhead. With $1{,}200$ tools, retrieving ten from a flat registry will confuse near-duplicates — refund versus credit versus chargeback — unless namespaces, ownership and usage signals rerank candidates. If top-ten retrieval recall for the correct tool falls under $95\%$ on the benchmark, agents cannot recover by reasoning, because the right tool is absent. Then flip to hierarchical discovery: first retrieve a domain, then tools inside it, accepting an extra round trip. Gateway latency also matters: $50$ms overhead is trivial beside LLM calls, but if policy evaluation and redaction push p95 beyond $150$ms for chatty agents making fifty calls per task, that is $7.5$ seconds added; cache policy decisions per user, agent and tool version.

### Drill: the helpful HR tool leaks salary bands

A team publishes a Tier-1 HR lookup, misclassifies it as Tier 0, and its output includes salary band and manager notes. Agents summarising org charts begin surfacing compensation hints to employees who never had HR access. Detection: canary employee records with unique marker values are queried through every tool weekly; output redaction logs count PII patterns per tool, alerting if a Tier-0 tool emits salary, health or customer identifiers even once. Audit analytics flag tools whose caller population expands tenfold in a day or whose purpose field is empty on sensitive reads. Rollback: gateway kill-switch disables that tool version within minutes, pinned agents receive a clear unavailable error rather than silent fallback to a god account, cached outputs are purged, and audit logs identify every user and agent that received marker or salary fields for disclosure review. Re-publication requires security review, corrected tier, contract tests with canary records, and owner attestation.

### Ninety-day platform rollout

Days 1–30, the platform lead ships registry, gateway auth and audit for read-only Tier-0 and Tier-1 tools, while identity engineering wires user-delegated OAuth tokens; gate: gateway overhead p95 under $50$ms at $250$ requests per second burst, and no tool callable without user entitlement intersection. Days 31–60, domain teams migrate Jira, GitHub and warehouse servers, the developer-experience engineer publishes SDK templates and description linting, and security reviews Tier-2 write idempotency; gate: at least $80\%$ of agent traffic via gateway, tool-selection accuracy at least $90\%$ on the $500$-task benchmark, time to publish under two days. Days 61–90, Tier-3 approvals with dry-run previews go live, owned by risk and compliance with platform support; gate: more than $95\%$ of traffic through the gateway, shadow integrations found by network logs trending to zero, approval override rate reviewed weekly for rubber-stamping, and deprecation dashboards naming agents still on old major versions.

### Sources

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-03-26)
- [The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)

## Rubric and 60–90s closing

Strong: user-delegated authZ intersection, risk tiers with approval, tool-discovery context maths, versioning/deprecation, audit. Weak: registry wiki page with shared API keys. Closing: "Teams keep owning their MCP servers; one gateway enforces who may call what as whom, tiers write-risk with approvals, redacts and audits everything, and serves agents only the ten tools relevant to the task — saving ~27k context tokens a call. Governance becomes the paved road instead of fifteen one-off integrations."
