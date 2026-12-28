---
title: Ask Questions Over 10,000 Spreadsheets and Tables
group: AI Engineering Cases
order: 7
---
# Ask Questions Over 10,000 Spreadsheets and Tables

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Finance/ops teams hold 10,000 spreadsheets (plus warehouse tables) and ask: "total Q3 travel spend by department vs budget", "which SKUs had margin below 10% in March?" Answers must show the computation, not just a number. Constraints: sheets are messy (merged cells, title rows, units in headers, multiple tables per sheet, formulas vs values), permissions per file, numbers must be exact — an LLM doing arithmetic over pasted rows is unacceptable.

## Clarifying questions (with assumed answers)

- Where do sheets live? Drive/SharePoint + uploaded files; warehouse tables via SQL.
- Typical question shape? Aggregations, comparisons, lookups — mostly computable, rarely free-text.
- Freshness? Sheets change daily; answers must state data-as-of timestamp.
- Who verifies? Analysts spot-check; show query + intermediate table for every answer.

## Architecture

**Table understanding at ingest:** Parse each sheet into logical tables (detect header rows, merged-cell expansion, title/footnote separation), profile columns (type, units, currency, date format, cardinality, sample values, null rate), and store: (a) the data in a columnar store (DuckDB/Parquet per table), (b) a catalog entry with LLM-written table/column descriptions grounded in profiling, (c) embeddings of descriptions + column names + sampled values for discovery. Formula cells: store both formula and cached value; flag stale cached values.

**Query path:** 1) Table discovery: hybrid search over catalog → top-10 candidate tables with schemas. 2) Planning: model selects tables, joins only on plausible keys (validated against value overlap), writes SQL (DuckDB dialect) — never computes in prose. 3) Execution in sandbox with row/byte limits, timeout 30s. 4) Self-check: result sanity (row count, null share, magnitude vs column profile), one repair round on SQL errors with the error message. 5) Answer: number + SQL + result table + source files with sheet/cell ranges + as-of time; chart when time series.

**Ambiguity handling:** If two tables plausibly match ("budget_v3" vs "budget_final_FINAL"), ask a clarifying question with distinguishing facts (owner, updated date, row count) instead of guessing. Metric definitions ("margin") resolved from a governed glossary when available; otherwise state the assumed formula explicitly.

## Diagram

```text
Spreadsheets -> table detect/profile -> Parquet + catalog
                                          |
Query -> catalog search top-10 -> table select -> SQL gen
      -> sandbox execute -> sanity check --fail--> repair x1
      -> answer = number + SQL + sources + as-of time
Ambiguous tables -> clarifying question (owner/date/rows)
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Corpus | 10k files × 3.2 tables avg × 800 rows | 32k tables, ~25.6M rows |
| Storage | Parquet compressed ~8 bytes/cell avg, 6 cols | ~1.2GB — trivial |
| Profiling/description | 32k tables × 1 LLM call ($0.004) | ~$128 one-off; daily churn 400 files ≈ $5/day |
| Query cost | discovery + SQL gen (6k tok) + repair (30% × 4k) | ~$0.025/query |
| Volume/value | 25k queries/mo; analyst lookup 25 min × $55/hr | cost $625/mo vs ~$570k gross time value |
| Accuracy target | 400-question golden set, exact-match on value | ≥85% correct, ≥95% of errors flagged/clarified rather than silent |

Why SQL-not-RAG maths: a 50k-row table pasted into context is ~600k tokens and the model still sums unreliably; SQL execution is exact and auditable. The model's job is table selection and query writing, where hypothetical error split is: wrong table 45%, wrong column/filter 35%, SQL syntax 10% (auto-repaired), join fan-out 10% — hence investment in catalog descriptions and join validation, not bigger models.

Latency p95: discovery 400ms, SQL gen 1.5s, execution <2s for typical scans, total <5s; long queries stream progress.

## Decision

Catalog + text-to-SQL over a columnar copy, with clarifying questions on ambiguity and full computation shown. Quantified: ~$0.025/query, exact arithmetic, and errors concentrated in table selection, which the catalog and clarification step directly attack.

## Alternates

- **RAG over sheet text:** fine for "what does this sheet say about X", hopeless for sums/joins over thousands of rows. Wins for document-like sheets (notes, specs).
- **Code-interpreter agent loading files with pandas:** flexible, handles weird layouts per query, but slow (30–90s), non-reproducible, hard to permission. Wins for one-off analyst deep-dives.
- **Migrate everything to a governed warehouse first:** correct long-term, 12-month programme; the catalog approach delivers value now and identifies which tables deserve migration (query frequency).

## Scaling 10× / 100×

10× (100k files): catalog search needs sharding and owner/team scoping; profiling becomes incremental; popular tables promoted to materialised, governed datasets. 100×: this is a data platform — lineage, metric layer (semantic models so "margin" is defined once), row-level security, and query-cost governance; natural language is just one interface over the metric layer.

## Deployment — AWS / GCP / Azure

AWS: S3 + Athena/DuckDB on ECS, Glue catalog, Bedrock SQL generation, QuickSight for charts. GCP: BigQuery (external tables over Sheets), Dataplex catalog, Vertex AI. Azure: Fabric/OneLake, Synapse serverless SQL, Azure OpenAI, Purview catalog. All: per-file ACLs enforced at catalog discovery *and* execution (service identity checks user entitlement), audit log of SQL + sources per answer.

## Traps

Header row mis-detected (title row treated as data); units/currency mixed across sheets summed blindly; join fan-out double-counting revenue; dates as strings in three formats; "final" file actually superseded; cached formula values stale after source edit; silent row-limit truncation presenting partial sums as totals.

## Follow-ups

**Q: Two departments define "headcount" differently.** Glossary with scoped definitions; answer names the definition used; unscoped ambiguity triggers clarification.
**Q: Sheet has a hidden filter / hidden rows.** Ingest records hidden state; default excludes hidden rows only if the sheet's own totals do — and say so.
**Q: User asks for a forecast.** Separate path: SQL extracts series, forecasting model/library computes, LLM narrates assumptions; never extrapolate in prose.
**Q: Result looks wrong to the user.** One-click "show workings": SQL, intermediate tables, source ranges; corrections feed the golden set.

## Deep dive — sensitivity, failure drills and operating plan

### Error budget decides where to spend

The golden-set target is $85\%$ exact-match correctness, with at least $95\%$ of errors flagged or clarified rather than silent. Decompose the $15\%$ error allowance using the stated split: wrong table $45\%$ of errors is $6.75$ points, wrong column or filter $35\%$ is $5.25$ points, SQL syntax $10\%$ is $1.5$ points but mostly auto-repaired, and join fan-out $10\%$ is another $1.5$ points. A bigger SQL model mainly attacks syntax and some column choice; even halving syntax errors gains under one point. Halving wrong-table errors through better catalog descriptions, owner signals and clarification gains about $3.4$ points, moving correctness toward $88\%$. That is why catalog investment beats model upgrade until wrong-table share falls under roughly $20\%$ of errors. At that point column semantics and metric definitions dominate, and the next rupee belongs in a governed glossary for terms like margin and headcount.

$$
P(\text{correct})\approx 1-(0.0675+0.0525+0.015+0.015)=0.85
$$

Volume sensitivity is forgiving. At $25{,}000$ queries monthly and $\$0.025$ each, inference is $\$625$. If repair rate rises from $30\%$ to $60\%$, added cost is roughly $25{,}000\times 0.30\times \$0.017\approx \$128$, trivial beside analyst time. The real flip is clarification rate. If ambiguity prompts fire on $25\%$ of questions instead of a tolerable $10\%$, users experience a system that asks rather than answers, and adoption falls even though accuracy rises. Conversely, if clarification drops under $3\%$ while wrong-table errors stay high, the system is guessing. Set the operating band explicitly: clarify $5\%$–$15\%$ of queries, prioritise tables by query frequency for governance, and migrate a sheet to the warehouse when it is queried more than, say, $500$ times a month or feeds a board metric.

### Pre-mortem: budget_final_FINAL wins

Finance asks for Q3 travel spend versus budget. Discovery ranks `budget_final_FINAL` above the governed budget table because its description mentions travel more often; SQL executes perfectly over the wrong file and returns a precise, wrong variance. Detection begins before users complain: log chosen table, runner-up score margin, owner and last-updated date for every answer; alert when the top-two margin is thin yet no clarification was asked, when a table untouched for ninety days suddenly serves executive queries, or when result magnitude differs from the column profile by more than three standard deviations. Golden questions run nightly against current data, and any exact-match failure pages the analytics engineer. Rollback is not model rollback but catalog rollback: demote the stale file, pin the governed table for that metric, invalidate cached answers citing the wrong source, and notify users who received answers from it in the last seven days. The finance data owner confirms the canonical source before the pin is lifted.

### Ninety-day operating plan

Days 1–30, the data platform engineer profiles the $10{,}000$ files into about $32{,}000$ tables, records hidden rows and formula-versus-value state, and the analytics lead builds the $400$-question golden set; gate: header detection sampled at $98\%$ accuracy and every answer shows SQL, sources and as-of time. Days 31–60, finance and ops data owners resolve duplicate budget and headcount definitions, while the ML engineer tunes join validation against value overlap; gate: exact-match correctness at least $85\%$, silent errors under $5\%$ of errors, clarification inside the $5\%$–$15\%$ band. Days 61–90, the product manager promotes the most queried tables to governed datasets and adds forecasting as a separate path; gate: p95 answer under five seconds, join fan-out checks catching seeded double-counts, and audit logs reproducing any answer's SQL and cell ranges on demand.

### Sources

- [Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL](https://arxiv.org/abs/1809.08887)
- [DuckDB CLI API documentation](https://www.duckdb.org/docs/1.2/clients/cli/overview)

## Rubric and 60–90s closing

Strong: table profiling/catalog, SQL execution for arithmetic, ambiguity clarification, join validation, provenance. Weak: paste rows into an LLM. Closing: "Profile every sheet into a searchable catalog, copy data to a columnar store, and let the model write SQL that actually executes — showing the query, the result table and the source cells. Arithmetic becomes exact and auditable at about two and a half cents a question, and when two files could be 'the budget', we ask instead of guessing."
