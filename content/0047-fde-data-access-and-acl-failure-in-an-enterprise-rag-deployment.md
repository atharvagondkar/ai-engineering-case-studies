---
title: FDE: Data Access and ACL Failure in an Enterprise RAG Deployment
group: Forward Deployed Engineering
order: 47
---
# FDE: Data Access and ACL Failure in an Enterprise RAG Deployment

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

Enterprise RAG over 1.4M internal documents for 9,000 employees, launched 5 weeks ago. A user reports the assistant summarised an **executive compensation document** they should not access. Security wants the system shut down; the sponsor wants it kept up. You are the FDE. Objective: determine blast radius, contain, fix ACL architecture, and re-earn the right to operate. Constraints: documents have per-space and per-document ACLs in source systems; identity via SSO groups; legal/HR sensitivity around compensation data.

## Clarifying questions (answers I would proceed on)

- One document or systemic? *Unknown at report time; assume systemic until logs prove otherwise.*
- How are ACLs enforced today? *Assumed flaw: ACL checked at ingestion into metadata, but group membership cached 24h and one connector defaulted missing ACLs to "all employees".*
- Who accessed what? *Query/retrieval logs exist with user IDs and chunk IDs — verify completeness first.*
- Regulatory/HR notification duties? *Customer security/legal decide; FDE supplies facts fast.*

## Structure

Treat as a security incident, not a bug: contain (restrict sensitive collections), scope from logs (who retrieved what), fix enforcement at retrieval time with fresh identity, prove with adversarial ACL tests, re-enable in stages. Trust is rebuilt with evidence, not assurances.

## Diagram

```text
Report: comp doc summarised -> disable HR collections (T+1h)
      -> log scope: restricted retrievals by unauthorised users
      -> root cause: connector default-open + stale group cache
Fix: ingestion fail-closed (missing ACL -> quarantine)
     per-chunk ACL + current-group query filter (<=5 min)
     post-retrieval ACL drop before prompt
     purge/re-index 3,800 docs + adversarial ACL eval (0 leaks)
```

## Quantified model solution

### Containment and scoping (first 24h)

| Step | Action |
|---|---|
| T+1h | Disable retrieval for HR/compensation collections; keep general collections live; preserve logs |
| T+4h | Log analysis: all retrievals of restricted chunks by users outside authorised groups since launch |
| T+8h | Root-cause: connector default + stale group cache; enumerate documents indexed with wrong ACL |
| T+24h | Sponsor/security briefing: blast radius, affected docs/users, fix plan, re-enable criteria |

```
Hypothetical findings:
  Documents indexed with default "all employees" ACL: 3,800 of 1.4M
    (0.27%) — one connector, missing-ACL fallback
  Restricted chunks actually retrieved by unauthorised users: 214
    across 96 users, 5 weeks; compensation doc retrieved 11 times
  Group-cache staleness contributed 0 confirmed cases but is a
    latent hole (revoked access lived up to 24h)
```

### Fix architecture

1. **Fail closed at ingestion:** missing/unparseable ACL → document quarantined, never default-open. Connector contract tests with ACL fixtures.
2. **Retrieval-time enforcement:** ACL group IDs stored per chunk; query filter built from the user's *current* group membership (IdP lookup cached ≤5 min, revocation-sensitive groups uncached). Defence in depth: post-retrieval check drops any chunk failing ACL before it enters the prompt — retrieved-but-unauthorised text in context is already a leak.
3. **Re-index:** 3,800 mis-ACL'd documents purged and re-ingested with correct ACLs; full-corpus ACL audit comparing index metadata vs source ACLs (sample 20k docs, then targeted full check on sensitive collections).
4. **Adversarial ACL eval:** 500 test queries from synthetic users in wrong groups targeting restricted content; gate = zero restricted chunks retrieved. Runs in CI on every connector/index change.
5. **Monitoring:** alert on retrieval of restricted-collection chunks by users outside allowlist (should be impossible; alert means enforcement broke), weekly ACL-drift report.

Re-enable: sensitive collections return after audit + adversarial gate + security sign-off; general collections never went down. User notification/HR handling owned by customer legal with our access list.

**Recommendation:** partial containment immediately, log-based blast radius within a day, fail-closed ingestion + retrieval-time enforcement + adversarial gate before sensitive collections return.

## Two alternates, when each wins

- **Full shutdown until re-audit complete.** Wins if logs are incomplete (blast radius unknowable) or restricted retrieval is widespread. Loses here if scoping shows containment is credible: 9,000 users lose a working tool, and shadow workarounds appear.
- **Prompt-level instruction "do not reveal restricted content".** Wins never as a control; the model cannot enforce ACLs it cannot see, and retrieved text in context can be extracted by paraphrase prompts. Mention it only to reject it.

## Scaling

At 10x documents/users, ACL evaluation must be index-native (pre-filtered ANN with group bitmaps), group closures precomputed, and connector ACL contract tests mandatory for every new source. The standing risk is new connectors defaulting open — platform policy: no connector ships without fail-closed proof.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Identity/groups | IAM Identity Center, Cognito | Cloud Identity, IAM | Entra ID groups |
| Index with ACL filters | OpenSearch document-level security | Vertex AI Search ACLs | Azure AI Search security trimming |
| Audit logs | CloudTrail + S3 immutable | Audit Logs + BigQuery | Monitor + Sentinel |
| Secrets/connectors | Secrets Manager | Secret Manager | Key Vault |

Identity provider is the customer's; enforcement must consume their groups in near-real time, not a nightly export.

## Traps

- Default-open ACL fallback in any connector; missing ACL must quarantine.
- ACL checked at ingestion only; group membership changes after indexing.
- Post-filtering after ranking destroys recall and still leaks via snippets/citations.
- Announcing "one document" before log scoping; blast radius first, statements second.
- Fixing the connector without purging/re-indexing already-poisoned documents.
- No adversarial ACL tests in CI; regression returns with the next connector.

## Follow-ups, with answers

**Security demands full shutdown?** Present containment + scoping evidence and staged plan; if they insist, comply with re-enable criteria agreed — their risk call, our evidence.
**User who reported it accessed comp data repeatedly?** Access list to HR/legal; FDE does not investigate individuals.
**How did evals miss this?** Evals tested answer quality with authorised users; ACL adversarial suite now exists — gap owned openly.
**Other collections mis-ACL'd?** Full audit results by collection in the 24h briefing; sensitive collections checked 100%, others sampled with expansion triggers.
**Prevent recurrence at next customer?** Fail-closed connector template and ACL gate become platform defaults; incident becomes a checklist item.

## Rubric

- Security-incident handling: contain, scope from logs — 25 pts
- Blast radius quantified (docs, retrievals, users) — 20 pts
- Fail-closed ingestion + retrieval-time enforcement — 25 pts
- Adversarial ACL gate and re-enable criteria — 15 pts
- Stakeholder trust repair with evidence — 15 pts

## 60–90 second closing

"A compensation document surfaced to the wrong user, so we treat it as a security incident: HR collections restricted within the hour, general search stays up, logs preserved. Scoping shows 3,800 documents indexed with a default-open ACL from one connector — 0.27% of the corpus — with 214 unauthorised retrievals across 96 users. The fix is architectural: fail-closed ingestion so missing ACLs quarantine, retrieval-time enforcement from current group membership with a post-retrieval check, purge and re-index of affected documents, and a 500-query adversarial ACL gate that must show zero restricted retrievals before sensitive collections return."
