---
title: FDE: Deploying an Agent Inside a Bank's VPC With Restricted Egress
group: Forward Deployed Engineering
order: 43
---
# FDE: Deploying an Agent Inside a Bank's VPC With Restricted Egress

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A retail bank wants an agent for relationship managers: summarise client portfolios, draft meeting notes, answer policy questions from internal documents. Security constraints: **no data egress to the public internet**, deployment inside the bank's VPC, model must run on bank-controlled infrastructure or a private endpoint with contractual no-retention, all access logged to the bank SIEM, penetration test before go-live, model-risk approval required. Timeline 12 weeks including security review. Users 1,200 RMs; documents 800k policy/product files.

## Clarifying questions (answers I would proceed on)

- Is a cloud private endpoint (VPC endpoint to model provider) acceptable, or must weights run in-VPC? *Assumed: private endpoint acceptable for non-client data; client portfolio data requires in-VPC model. This split drives architecture.*
- Data classification tiers? *Public/internal/confidential/client — agent features mapped per tier.*
- GPU capacity in bank cloud account? *Quota request needed; assume 8x H100 available in their AWS account after 4-week approval.*
- Change/approval process? *Model risk committee monthly; security architecture review at week 3 gate.*

## Structure

Design for the security review from day one: data-flow diagram, threat model, egress inventory. Split workloads by data tier so the hardest constraint (client data in-VPC) does not block everything. Engage security/model-risk in week 1 with artifacts, not week 10 with surprises.

## Diagram

```text
Bank VPC (no internet egress)
  RMs -> agent orchestration -> tools (allowlisted)
      -> in-VPC 32B FP8 on GPUs (client data)
      -> in-VPC document index (ACL-filtered, 800k docs)
      -> logs -> bank SIEM (immutable)
Updates: signed artifacts via bank registry + proxy pull
Policy Q&A: private endpoint only if security accepts
```

## Quantified model solution

### Architecture exhibit

| Component | Placement | Egress |
|---|---|---|
| Agent orchestration, tools | Bank VPC, private subnets | None |
| Client-data model (32B open, FP8) | In-VPC GPU nodes (vLLM-class serving) | None |
| Policy Q&A model | Private endpoint to cloud model (no-retention contract) OR same in-VPC model | VPC endpoint only, allowlisted |
| Document index (800k docs) | In-VPC OpenSearch-class, ACL-filtered | None |
| Embeddings | In-VPC small model | None |
| Logging/audit | Bank SIEM, immutable store | Internal only |
| Updates | Signed container/model artifacts via bank artifact registry, scanned | Inbound pull through proxy, allowlisted registries |

### Capacity maths for in-VPC model

```
RM usage        1,200 RMs x ~25 agent tasks/day = 30,000 tasks/day
                peak hour ~18% = 5,400 tasks/hr = 1.5 tasks/s
Per task        ~2,800 in / 500 out tokens = 3,300 tok
Peak token rate 1.5 x 3,300 = ~5,000 tok/s sustained, bursts 2x
One H100 FP8 32B ~4,200 tok/s at latency target (see GPU economics)
Fleet           3 GPUs active + 1 redundant = 4; within 8-GPU quota,
                leaving headroom for eval/batch jobs
Cost            4 x $2.40/hr x 24 x 30 = ~$6,900/month GPU
                vs API equivalent 30k tasks x 3,300 tok x 30 days
                = 3.0B tok/month at $1.50/1M blended = $4,500/month
```

In-VPC costs ~1.5x the API at this volume — the premium is the price of the egress constraint, stated plainly to the sponsor. Utilisation is low (peak-shaped RM usage); batch jobs (nightly portfolio summaries) fill valleys.

### Security/model-risk package (week 1–3 artifacts)

Data-flow diagram with every egress point enumerated (target: zero internet egress; VPC endpoints listed with destination accounts); threat model (prompt injection via client documents, data exfiltration via tool calls, insider misuse); controls: tool allowlist with per-tool data-tier permissions, output DLP scan, per-RM identity propagation to document ACLs, full prompt/response logging to SIEM with 7-year retention per bank policy, model version pinning with change control through model-risk committee. Eval pack for model risk: accuracy on 600 judged tasks, hallucination rate on policy Q&A (<1% unsupported claims), bias/fairness checks on client-facing drafts, failure-mode catalogue.

Timeline: weeks 1–3 architecture + security/model-risk engagement, 4–8 build in bank dev account, 9–10 pen test + remediation, 11 model-risk approval, 12 pilot 100 RMs. Critical path is approvals and GPU quota, not code — start those day one.

**Recommendation:** tier-split architecture, in-VPC 32B for client data, private-endpoint option for policy Q&A if security accepts (else same in-VPC model, simpler story), artifacts to reviewers in week 1.

## Two alternates, when each wins

- **Fully self-hosted everything, including policy Q&A.** Wins when security rejects any external endpoint; single model story simplifies review. Loses some quality on hard policy reasoning vs frontier model; mitigated by retrieval grounding + citations.
- **Vendor SaaS with dedicated tenant + DPA.** Wins on speed if the bank's policy permits it for the data tier. Loses here by constraint — restricted egress was the premise; proposing SaaS signals you did not listen.

## Scaling

RMs 1,200→12,000 (group-wide): GPU fleet 4→~28 with utilisation improving as time zones spread load; document index shards; model-risk approval must cover the pattern once, with per-entity rollout annexes, or approvals become the bottleneck. Multi-region residency: replicate stack per region, no cross-border client data.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| In-VPC model | EKS + P5 GPUs, Bedrock VPC endpoint option | GKE + A3, Vertex VPC-SC | AKS + ND GPUs, Azure OpenAI Private Link |
| Network controls | VPC endpoints, SCPs, Network Firewall | VPC-SC perimeters, org policies | Private Link, Azure Firewall, Policy |
| Audit | CloudTrail → SIEM | Audit Logs → SIEM | Monitor → Sentinel |
| Artifact supply chain | ECR scanning, signed images | Artifact Registry, Binary Authorization | ACR, Defender scanning |

Whichever cloud the bank already governs; FDE work is fitting their control plane, not choosing it.

## Traps

- Building first, engaging security at week 10: review findings then cost the launch date.
- Hidden egress: telemetry, package registries, licence checks, error reporting — inventory every outbound call.
- Prompt injection through client documents instructing the agent to exfiltrate via tool calls; tool permissions per data tier, output DLP.
- Logging prompts to vendor-side tools; audit logs belong in bank SIEM only.
- Model updates applied like SaaS; in a bank, model change = change control + model-risk re-approval.
- GPU quota assumed; 4-week approval on critical path if requested late.

## Follow-ups, with answers

**Pen test finds prompt-injection exfiltration path?** Remediate by tool-permission scoping (agent cannot send external messages), output DLP, retest; launch slips rather than shipping with known path — sponsor informed with options.
**Model-risk committee asks hallucination evidence?** Eval pack: 600 judged tasks, unsupported-claim rate, citation accuracy, failure catalogue with mitigations and monitoring thresholds.
**RMs demand frontier-model quality?** Show tier-split quality measurements; policy Q&A can use private-endpoint frontier if security approves; client data stays in-VPC regardless.
**GPU quota denied?** Fallback: smaller 14B model on available GPUs with quality re-eval, or private-endpoint for more tiers with security negotiation. Timeline impact stated early.
**Incident: agent drafts wrong client advice?** Kill-switch per feature, SIEM logs identify affected drafts, RM notification, model-risk incident process — rehearsed before pilot.

## Deep dive — sensitivity, failure drills and operating plan

### When does the in-VPC premium stop being the price of admission?

The capacity case is $1{,}200$ RMs $\times 25$ tasks/day $=30{,}000$ tasks, peak $1.5$ tasks/second, about $5{,}000$ tokens/second sustained with $2\times$ bursts, served by $3$ active H100s plus $1$ redundant at roughly $\$6{,}900$/month versus $\$4{,}500$ API-equivalent. Stress each input. If RMs actually run $50$ tasks/day — plausible if meeting-note drafting becomes habitual — peak demand doubles to about $10{,}000$ tokens/second, the $3$ active GPUs saturate, and queueing latency, not quality, becomes the complaint; the fleet must grow to $6$ active plus redundancy, still inside the $8$-GPU quota but leaving nothing for eval or batch. If per-task context grows from $2{,}800$ input tokens to $6{,}000$ because portfolio summaries ingest longer histories, token rate rises by a factor near

$$\frac{6{,}000+500}{2{,}800+500}\approx 1.97,$$

the same cliff by another route. Cost flips differently: the in-VPC premium is about $1.5\times$ at assumed volume, but GPUs are a fixed cost while API pricing is variable, so at one-third of forecast usage the premium approaches $4.6\times$ and the sponsor should be told the pilot is buying control, not efficiency. The architectural flip point is not cost at all, though. If security accepts a private endpoint for client data under no-retention terms, the in-VPC $32$B model loses its reason to exist for most tasks and the design simplifies to endpoint plus in-VPC index. If security rejects even policy Q&A over an endpoint, nothing breaks — the same in-VPC model serves both — but quality on hard policy reasoning must be re-measured, because the eval pack's $<1\%$ unsupported-claim target was presumably set expecting retrieval grounding to compensate. Finally, if GPU quota arrives at $4$ rather than $8$, the plan survives only by dropping redundancy or batch work; below $4$, the $14$B fallback changes the quality conversation with model risk entirely.

### Drill: a client document tries to exfiltrate the portfolio

Pre-mortem: a client-supplied PDF contains embedded instructions telling the agent to summarise other clients' holdings into the meeting notes. The control stack — tool allowlist with per-tool data-tier permissions, per-RM identity propagation to document ACLs, output DLP — should make this fail, but the drill assumes one layer is misconfigured after an update. Detection thresholds: DLP scanner flags any output containing account identifiers not present in the requesting RM's book, alerting to the security operations centre on the first occurrence, not the tenth; tool-call anomaly monitoring pages if a single session touches more than $3$ distinct client IDs; and SIEM queries run hourly for retrieval events where document ACL group and RM group do not intersect, with any hit treated as an incident. Rollback: disable the document-ingestion feature flag for client-supplied files, revert orchestration to the previous signed artifact from the bank registry, preserve SIEM logs immutably for model-risk and security review, and identify every draft produced since the suspect deploy. RMs whose drafts are affected are notified through compliance, not by the vendor. Re-enable requires the injection test suite — including this exact document pattern — passing in the bank's dev account and a pen-test retest of the tool-permission boundary.

### 30-60-90 inside the bank's control plane

**Days 0–30 (owner: bank security architect, FDE drafting).** Egress inventory signed off, data-flow diagram and threat model through architecture review, GPU quota requested on day one because its $4$-week approval is the critical path. Gate: zero unlisted egress points in a network-flow audit of the dev account. **Days 31–60 (owner: model-risk lead with FDE).** Build in the bank dev account; run the $600$-task eval pack, hallucination measurement on policy Q&A, and fairness checks on client-facing drafts. Gate: unsupported claims $<1\%$ and citation accuracy reported per data tier, not blended. **Days 61–90 (owner: RM business sponsor).** Pen test and remediation, model-risk committee submission, pilot with $100$ RMs. Gates: no unresolved high-severity pen-test findings, p95 task latency within the target used for the $4{,}200$ tokens/second/GPU assumption, and SIEM log completeness verified by sampling $100$ sessions end to end. Expansion beyond $100$ RMs waits for those gates, however enthusiastic the sponsor is; in a bank, the approval pattern is the product.

### Sources

- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)

## Rubric

- Egress inventory zero-internet design, tier-split workloads — 25 pts
- Capacity/cost maths with in-VPC premium stated — 20 pts
- Security/model-risk engagement from week 1 with artifacts — 20 pts
- Injection/exfiltration controls, identity propagation — 20 pts
- Approval critical path managed — 15 pts

## 60–90 second closing

"The constraint is the architecture: no internet egress, client data never leaves the VPC. So the agent, document index and a 32B model run inside the bank's boundary — four H100s cover 1,200 relationship managers at peak, about $6,900 a month, a stated premium over API pricing. Policy Q&A can use a private endpoint if security accepts; otherwise it runs on the same in-VPC model. Week one produces the data-flow diagram, egress inventory and threat model for security and model-risk, because approvals and GPU quota are the critical path, not code. Pen test at week nine, pilot at week twelve."
