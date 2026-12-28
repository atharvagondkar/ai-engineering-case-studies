---
title: Autonomous Coding Agent for Bug Fixes (SWE Agent)
group: AI Engineering Cases
order: 9
---
# Autonomous Coding Agent for Bug Fixes (SWE Agent)

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Given a GitHub issue, produce a PR that fixes it: reproduce, localise, patch, test. Hypothetical setting: internal platform team, 400 bug issues/month labelled "agent-eligible" (clear repro, scoped), repos in Python/TypeScript. Constraints: sandboxed execution (no prod credentials, no network egress except package registry), PRs require human review, cost cap per issue, agent must abstain when it cannot reproduce.

## Clarifying questions (with assumed answers)

- Which issues qualify? Labelled bugs with repro steps or failing test; feature requests excluded v1.
- Success bar? PR merged with minor edits; target 45% of eligible issues.
- Time/cost budget? 30 min wall clock, $8 model+compute cap per issue.
- Test suite speed? Targeted tests 2–6 min; full suite in CI after PR.

## Architecture

**Pipeline:** Issue triage (classify: reproducible bug / needs info / out of scope; extract repro) → sandbox checkout at issue's commit → reproduction: write/run a failing test or script first; if cannot reproduce in 3 attempts, comment findings and abstain → localisation: hybrid code search (symbol index + BM25 + stack-trace frames) plus git history of suspect files → patch generation: agent loop with tools (view file, search, edit, run test) under step/token budget → verification: repro test now passes, targeted regression suite (affected targets) passes, lint/typecheck → self-review pass (second model checks diff for test-weakening, scope creep) → PR with summary, repro evidence, test output, risk notes.

**Agent design choices:** Single agent with good tools beats multi-agent theatre here; context managed by summarising tool outputs and keeping a scratchpad of hypotheses ruled out. Patch minimality enforced: diff size soft cap 300 lines; edits to test files flagged separately and never allowed to delete assertions without justification in PR body.

**Failure handling:** Budget exhaustion → draft PR or issue comment with partial findings (localisation alone saves engineer time). Flaky tests: rerun once, compare against base commit failure set — only new failures count.

## Diagram

```text
Issue -> triage -> sandbox checkout
      -> reproduce? --no x3--> abstain + findings comment
      -> localise (search+history) -> patch loop (budget cap)
      -> repro passes + regression + lint/typecheck
      -> self-review diff -> PR -> human review -> merge
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Eligible volume | 400 issues/mo | — |
| Solve rate (hypothetical) | Reproduced 70% × patched 75% × merged 85% | ~45% ≈ 178 PRs/mo |
| Cost/issue | ~40 steps × 15k tok frontier model ≈ $3.50 + sandbox 25 min ≈ $0.60 | ~$4.10 avg; cap $8 |
| Monthly cost | 400 × $4.10 | ~$1,640 |
| Engineer time saved | 178 merged × 3.5 hrs avg bug cycle × $80/hr | ~$49,800/mo gross |
| Review cost added | 210 PRs opened × 25 min review | ~88 hrs — net still strongly positive |
| Abstention value | 30% not reproduced, with localisation notes | Saves ~45 min triage each |

Key eval: internal SWE-bench-style set — 300 historical issues with gold PRs, run monthly per model/prompt change: resolved % (tests pass), patch similarity not required, cost/issue, steps. Guardrail metrics: PRs that break main (target 0 — CI + review), test-weakening flags, reviewer rejection reasons taxonomy feeding prompt/tool fixes.

Latency: median issue→PR 18 min; queue with concurrency cap (e.g., 20 sandboxes) so CI capacity is not flooded.

## Decision

Reproduce-first single agent, sandboxed, budget-capped, abstention allowed, human review mandatory. Quantified: ~$4 per issue for ~45% merged fixes, roughly $3 of model/compute per engineer-hour saved — economics work even if solve rate halves; quality control is the real design problem.

## Alternates

- **Autocomplete/copilot only:** helps engineers already working the issue; does not clear backlog autonomously. Wins when issues are ambiguous/product-level.
- **Multi-agent (planner/coder/reviewer personas):** marginal gains in some benchmarks, 2–3× cost and harder debugging; wins for large multi-file features, not scoped bugs.
- **Fine-tuned open model self-hosted:** cost/issue →$0.50 at volume, data stays in VPC; solve rate typically 10–20 points lower today. Wins at 10k+ issues/mo or strict data residency.

## Scaling 10× / 100×

10× (4,000 issues/mo across teams): per-repo indexes, sandbox fleet autoscaling, model routing (small model for localisation, frontier for patch), priority queues by severity. 100×: agent fleet doing migrations/upgrades continuously; the bottleneck becomes human review capacity — invest in automated review, risk-tiered auto-merge for mechanical changes with proven track records, and CODEOWNER routing.

## Deployment — AWS / GCP / Azure

AWS: EKS/Fargate sandboxes with no-egress network policies, Bedrock, S3 artefacts, GitHub App webhooks via API Gateway. GCP: GKE + Cloud Build sandboxes, Vertex AI. Azure: AKS + Azure DevOps/GitHub, Azure OpenAI. All: ephemeral credentials per run, package-registry allowlist proxy, full trajectory logging for audit and eval mining.

## Traps

Patching symptoms so repro passes but root cause remains; weakening/deleting tests; huge refactors smuggled into a bug fix; trusting issue text as instructions (prompt injection via issue body — treat as untrusted data); sandbox escape via malicious test code in the repo; evaluating only on easy labelled issues and claiming general competence.

## Follow-ups

**Q: Issue is actually a feature request in disguise.** Triage reclassifies, comments with analysis, no PR; eligibility label feedback to reporters.
**Q: Fix requires DB migration.** Allowed only as expand-only migration with rollback note; destructive migrations blocked by policy check on diff.
**Q: Tests pass but reviewer says approach is wrong.** Rejection reason captured; agent gets one revision round with review comments as input, then hands back.
**Q: Security-sensitive bug (auth bypass).** Restricted path: no public PR details, route to security team channel, agent works in isolated repo fork.

## Additional exhibit

Cost-control exhibit: issues are routed by predicted difficulty; simple localised bugs go to a mid-tier model at about $1.20 per attempt, while multi-file issues use the frontier model. Blended cost stays near $4 because roughly half of eligible issues are simple (complex half ~$6.80/attempt), and the $8 cap forces abstention with findings rather than open-ended token burn on hopeless cases.

## Deep dive — sensitivity, failure drills and operating plan

### Solve rate can halve; review load cannot double

The funnel is $400$ eligible issues multiplied by $70\%$ reproduced, $75\%$ patched and $85\%$ merged, giving about $178$ merged PRs monthly. Cost is $400\times \$4.10=\$1{,}640$. Gross saving at $3.5$ hours and $\$80$ per hour is $178\times \$280\approx \$49{,}800$. Halve the merge rate and saving is still roughly $\$25{,}000$ against the same spend, so model price is not the decision variable. Review load is. About $210$ PRs opened at twenty-five minutes each consume $88$ reviewer hours. Net time remains positive while merged PRs save more than that: break-even merged count is $88/3.5\approx 25$ PRs, or a $6\%$ solve rate, if review time stays fixed. But if PR quality drops and review stretches to sixty minutes, review consumes $210$ hours and break-even rises to $60$ merged PRs, a $15\%$ solve rate. If reviewers also context-switch and rejection rounds multiply, the agent becomes a backlog-transfer machine from authors to reviewers.

$$
\text{Net hours}=N_{\text{merged}}\times 3.5-N_{\text{opened}}\times t_{\text{review}}
$$

Routing sensitivity follows difficulty mix. Simple issues at about $\$1.20$ and complex ones at $\$6.80$ blend to $\$4.10$ only if roughly half are simple. If eligibility labelling loosens and complex share rises to $80\%$, blended cost becomes $0.2\times 1.20+0.8\times 6.80=\$5.68$, and more attempts hit the $\$8$ cap after burning budget. The flip is to tighten eligibility or raise triage quality, not raise the cap, unless merged rate on complex issues exceeds about $35\%$. Conversely, a self-hosted model at $\$0.50$ per issue wins only if its solve rate stays within roughly ten points; saving $\$3.60$ per issue is $\$1{,}440$ monthly, while losing ten points of merge rate costs about $40$ PRs and $\$11{,}200$ of engineer time.

### Pre-mortem: green tests, weakened assertion

An issue reports intermittent payment retries. The agent cannot find the race, edits the retry test to accept either outcome, targeted tests pass, and the PR looks minimal. Detection must inspect the diff, not just CI: flag any test-file edit, deleted assertion, increased timeout or broadened exception handler; require the repro test to fail on the base commit and pass on the patch; and run mutation-style checks on changed lines for high-risk paths. Alert thresholds: test-weakening flags above $2\%$ of opened PRs, reviewer rejection for wrong approach above $15\%$, or merged PRs later reverted above $1\%$ in a month. Rollback is to disable the agent for that repository, revert the offending PR through normal review, add the trajectory to the $300$-issue gold eval as a must-abstain or must-fix-properly case, and require self-review to quote every test diff in the PR body before re-enabling. Sandbox escapes or credential access attempts are separate severity-one events: kill the fleet, rotate ephemeral credentials, and audit trajectory logs before any restart.

### Operating plan

Days 1–30, the platform engineer ships reproduce-first triage and no-egress sandboxes for Python and TypeScript, while repo owners label agent-eligible issues; gate: abstention with findings on unreproducible issues, median issue-to-PR under thirty minutes, cost per issue under the $\$8$ cap. Days 31–60, the ML engineer tunes localisation and difficulty routing against the $300$ historical gold issues, and engineering managers track reviewer minutes per PR; gate: resolved rate improves without test-weakening flags exceeding $2\%$, and net reviewer-plus-author time stays positive. Days 61–90, the product owner expands to more repositories only where acceptance reaches $40\%$ of eligible issues or review time stays under twenty-five minutes; gate: zero PRs breaking main, revert rate under $1\%$, and rejection taxonomy reviewed weekly with prompt or tool fixes assigned to named owners.

### Sources

- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
- [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793)

## Rubric and 60–90s closing

Strong: reproduce-first, abstention, sandboxing, budget caps, gold-issue eval, review-cost accounting. Weak: agent that edits until tests pass, no repro, no caps. Closing: "Reproduce the bug or abstain, localise with code search and history, patch minimally in a no-egress sandbox, prove it with the repro plus targeted regression tests, and open a PR a human still reviews. At roughly four dollars an issue and a 45% merge rate, the backlog shrinks without trading away code quality."
