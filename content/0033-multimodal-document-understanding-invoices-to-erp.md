---
title: Multimodal Document Understanding: Invoices to ERP
group: AI Engineering Cases
order: 33
---
# Multimodal Document Understanding: Invoices to ERP

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A manufacturer receives **1.2M supplier invoices/year** (~4,600/workday) as PDFs, scans and photos, in 9 languages and thousands of layouts. Manual entry costs $4.10/invoice and takes 3 days; early-payment discounts (2/10 net 30) are missed. Objective: straight-through posting to ERP for ≥80% of invoices, field-level accuracy ≥99.5% on amount/vendor/date, cycle time <4 hours, cost <$0.80/invoice all-in. Constraint: a wrong posting creates payment errors and audit findings — accuracy gates outrank automation rate.

## Clarifying questions (answers I would proceed on)

- Document quality mix? *70% born-digital PDF, 20% clean scans, 10% phone photos with skew/glare.*
- Master data quality? *Vendor master has duplicates; ~8% of invoices reference vendors with name variants.*
- What must match before posting? *Three-way match: PO, goods receipt, invoice; tolerance ±0.5% or ±$5.*
- Human review capacity? *AP team can review ~900 invoices/day at 3 min each.*

## Structure

Pipeline by confidence: classify → extract (vision model) → validate deterministically (arithmetic, tax rules, master-data match) → auto-post or route to human review with the uncertain fields highlighted. Deterministic validation is the safety net that makes a probabilistic extractor postable.

## Diagram

```text
Invoices -> intake/classify -> VLM schema extraction
      -> validate: arithmetic, duplicates, bank-change flag
      -> vendor + PO three-way match
      -> all gates pass? --yes--> auto-post to ERP
      | no
      v
Human review UI (field crops) -> post / correct
Review corrections -> calibration set (monthly)
```

## Quantified model solution

### Architecture exhibit

| Stage | Design | Key parameter |
|---|---|---|
| Intake | Email/EDI/portal ingestion, virus scan, page splitting, de-skew/enhance photos | 4,600 docs/day, peak 9,000 |
| Classify | Invoice vs credit note vs statement vs other; language ID | 98.5% accuracy needed; errors are cheap if caught |
| Extract | Vision-language model, schema-constrained JSON: vendor, tax ID, dates, line items, totals, currency, bank details | Per-field confidence scores |
| Validate | Arithmetic (lines sum to subtotal, tax recomputed), date logic, currency, duplicate check (vendor+number+amount hash), bank-detail change flag | Hard fail → review |
| Match | Fuzzy vendor match to master (tax ID exact, else name+address similarity ≥0.92), PO/receipt three-way match | Tolerance ±0.5% / ±$5 |
| Post/review | Auto-post if all gates pass; else human review UI with field highlighting and source crop | Review target ≤20% |

### Economics and accuracy maths

```
Current state   1.2M x $4.10 manual            = $4.92M/year, 3-day cycle
Proposed unit cost
  VLM extraction  ~3 pages x 1,200 img tok + prompt, ~$0.06/invoice
  OCR fallback + validation compute            ~$0.02
  Human review    20% x 3 min x $28/hr loaded = $0.28 avg per invoice
  Platform/ERP integration amortised           ~$0.15
  Total                                        ~$0.51/invoice = $612k/year
Early-pay discount capture: if 30% of spend ($480M) becomes discount-eligible
  at 2% on even half of it                     = ~$4.8M/year upside
```

Accuracy: field accuracy 99.5% sounds high until compounded — an invoice with 25 extracted fields at 99.5% each has 0.995^25 ≈ 88% chance of being fully correct. That is why auto-post requires *all* critical fields high-confidence *and* deterministic checks pass: arithmetic validation catches most amount errors (a misread digit usually breaks the sum), duplicate hash catches re-submissions, bank-change flag catches the fraud pattern that matters most. Target: auto-posted invoices have <0.1% posting-error rate, measured by downstream reversals; overall straight-through 80% is the *result* of gates, not a quota to force.

Confidence calibration: raw VLM confidence is poorly calibrated; calibrate per field on 20k labelled invoices (isotonic/Platt), set per-field thresholds to hit precision targets (amount ≥99.9% precision at threshold), and re-calibrate monthly as supplier mix drifts. Review queue prioritised by value × uncertainty so high-value invoices clear first for discount capture.

**Recommendation:** pilot on top-50 suppliers (55% of volume, stable layouts) for 6 weeks; expand by supplier cohort; gate each cohort on posting-error rate <0.1% and review rate ≤25% before enabling auto-post for it.

## Two alternates, when each wins

- **Template/OCR + rules per supplier.** Wins when supplier count is small (<100) and layouts stable — near-perfect accuracy, tiny unit cost. Loses at thousands of layouts: template maintenance becomes the bottleneck, and every supplier redesign breaks extraction silently.
- **Outsourced AP automation vendor.** Wins when speed matters more than unit cost and ERP integration is standard. Loses on per-invoice pricing at 1.2M/year ($1.50–3.00 typical), data-residency constraints, and limited control over confidence thresholds/audit trail.

## Scaling

At 10x (12M invoices/year) extraction cost scales linearly but review does not have to: better calibration and supplier-specific fine-tuning push straight-through toward 90%, and review concentrates on exceptions. Peak handling (month-end 3x) needs queue-based autoscaling and prioritisation by discount deadline. At 100x you are building a document platform; layout clustering and active learning (review corrections → training data) become core.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Document AI | Textract + Bedrock vision models | Document AI + Vertex Gemini | Document Intelligence + Azure OpenAI vision |
| Workflow/queue | Step Functions + SQS | Workflows + Pub/Sub | Durable Functions + Service Bus |
| Review UI hosting | ECS/Amplify | Cloud Run | Container Apps |
| ERP integration | PrivateLink to SAP/Oracle | VPC-SC + interconnect | ExpressRoute + API Management |

Keep extraction schema and validation rules portable; they encode your AP policy, the vision model is replaceable.

## Traps

- Optimising straight-through rate as the headline metric; it incentivises loosening gates. Headline = posting-error rate and cost/invoice.
- Trusting VLM confidence uncalibrated; thresholds set on raw scores miss precision targets.
- Bank-detail changes auto-posted: classic invoice fraud. Any bank change → human verification via known contact, always.
- Duplicate invoices via resubmission with different scan quality; hash on semantic fields, not file bytes.
- Line-item extraction evaluated per-invoice instead of per-field; errors hide in averages.
- Review UI showing whole document instead of field crops; review time triples and accuracy falls.
- Training on review corrections without holding out an audit set; you lose the ability to measure.

## Follow-ups, with answers

**Supplier sends intentionally ambiguous invoice?** Validation gates fail → review; repeated patterns flagged to procurement. Extraction never guesses amounts.
**Multi-page invoice with line items spanning pages?** Page-level extraction with continuation detection, then arithmetic check across pages; failure routes to review with pages linked.
**Currency/tax regime new country?** Tax validation rules are config per jurisdiction; new country starts in review-all mode until calibrated on 500 labelled docs.
**VLM provider outage at month-end?** Queue absorbs hours; OCR+rules fallback for top suppliers; review team surge plan. Cycle-time SLA degrades gracefully, accuracy does not.
**Measure ROI honestly?** Cost/invoice all-in, discount capture $, posting-error reversals, cycle time — reported monthly against the $4.10 baseline.

## Rubric

- Confidence-gated pipeline with deterministic validation — 25 pts
- Field-accuracy compounding maths; precision targets per field — 20 pts
- Unit economics incl. review labour and discount upside — 20 pts
- Fraud controls (bank change, duplicates) — 15 pts
- Cohort rollout gated on posting-error rate — 20 pts

## 60–90 second closing

"1.2M invoices at $4.10 manual entry is $4.9M a year and missed early-payment discounts. We extract with a vision model into a strict schema, then let deterministic validation — arithmetic, tax recomputation, duplicate hashes, three-way match — decide what auto-posts. Field accuracy compounds, so gates are per-field, calibrated, and strictest on amounts and bank details. Eighty percent straight-through at about $0.51 an invoice, humans reviewing the uncertain fifth with field-level highlighting. Rollout by supplier cohort, each gated on posting errors under 0.1% — automation rate is the outcome, never the target."
