---
title: AI Product Imagery for E-Commerce Catalogues
group: AI Engineering Cases
order: 36
---
# AI Product Imagery for E-Commerce Catalogues

> All company numbers are hypothetical teaching data, labelled as assumptions where they drive a decision.

## Prompt, objective, constraints

A marketplace seller platform has **2.4M SKUs**; 38% have poor imagery (cluttered backgrounds, low resolution, single angle) and convert 31% worse than SKUs with studio shots. Studio photography costs $18/SKU and takes weeks. Objective: AI-generated/enhanced imagery (background replacement, lifestyle scenes, angle variants) at <$0.40/SKU, lifting conversion on treated SKUs by ≥8% in A/B test, with **zero tolerance for misrepresenting the product** (colour, shape, included accessories) — returns and regulator complaints are the guardrail. Constraints: brand guidelines per category, model/human likeness rights, sellers must approve imagery for their listings.

## Clarifying questions (answers I would proceed on)

- Source image quality floor? *Assumed 85% of SKUs have at least one usable 800px+ product shot; 15% need seller re-upload prompts.*
- Which categories are sensitive? *Apparel fit, cosmetics shade, jewellery scale — misrepresentation risk highest; electronics/food lower.*
- Who approves? *Seller opt-in with preview; auto-publish only for background-cleanup tier.*
- Rights on generated scenes/models? *No real-person likeness; synthetic models disclosed per platform policy.*

## Structure

Tier by risk: (1) background cleanup/replacement — product pixels untouched; (2) lifestyle scene compositing — product segmented and relit; (3) full generative variants — restricted categories excluded. Fidelity verification (product-region comparison) gates every tier; conversion A/B decides rollout, not image-quality scores.

## Diagram

```text
SKU photo -> QC -> segmentation mask (product pixels kept)
      -> scene generation x4 (product region forbidden)
      -> fidelity check: colour dE, shape IoU, label OCR
      -> rank/select -> seller approval -> publish
      -> A/B by SKU cluster, returns guardrail
Tier 3 angle synthesis: rigid goods only
```

## Quantified model solution

### Pipeline exhibit

| Stage | Design | Key parameter |
|---|---|---|
| Ingest/QC | Resolution, blur, product-coverage checks; reject → seller guidance | ≥800px, product ≥25% of frame |
| Segment | Matting model extracts product mask incl. transparent/reflective handling | Mask IoU ≥0.97 on audit set |
| Generate | Background/scene generation conditioned on category style guide; product region inpainting-forbidden | 4 candidates/SKU |
| Fidelity check | Compare product region before/after: colour ΔE, shape IoU, OCR of labels, accessory count | ΔE <3, IoU >0.98 or reject |
| Rank/select | Aesthetic + category-fit scorer picks best candidate; human review for sensitive categories | Review 8% of SKUs |
| Publish | Seller preview/approval; A/B assignment at SKU level | Rollback per SKU |

### Economics and experiment maths

```
Cost/SKU   segmentation $0.01 + generation 4 candidates x $0.05 = $0.20
           + fidelity checks $0.02 + review amortised $0.05 = ~$0.28
Catalogue  2.4M SKUs x 38% poor imagery = 912k SKUs x $0.28 = $255k
           vs studio 912k x $18 = $16.4M
Value      treated SKUs assumed $42M/yr GMV at 12% take rate = $5.0M revenue
           +8% conversion -> +$400k/yr revenue, payback < 8 months
           (before counting return-rate guardrail effects)
A/B sizing baseline conversion 2.1%, detect +8% relative (2.27%)
           ~120k sessions/arm at 80% power (before SKU-cluster inflation) -> ~1-2 weeks at category traffic
```

Fidelity is the licence to operate: generative models happily "improve" a product — extra buttons, wrong shade, invented logo text. The pipeline therefore never lets the generator redraw product pixels in tiers 1–2; it composites the segmented original into a generated scene with matched lighting/shadow. Tier 3 (angle variants via generative view synthesis) is allowed only where shape fidelity is verifiable (rigid goods) and excluded for apparel/cosmetics/jewellery. Label text is OCR-checked because garbled brand text is the fastest trust-killer in thumbnails.

Guardrail metrics in the A/B: return rate (must not rise >0.3 points), "item not as pictured" complaints, seller opt-out rate. A conversion win with a returns increase is a net loss once reverse logistics (~$7/return) is counted: +8% conversion on 912k SKUs at assumed volumes is ~+19k orders/month; a 0.5-point return-rate rise on those orders costs ~95 returns × $7 ≈ $665/month — small, but complaint-driven delisting risk is not.

**Recommendation:** tier 1–2 for all categories, tier 3 for rigid goods only; seller approval default-on; A/B by category with returns guardrail; expand only categories clearing +5% conversion with flat returns.

## Two alternates, when each wins

- **Seller-side capture app with guided photography** (AR framing, auto background removal on phone). Wins for new listings and categories where authenticity matters most; imagery is real. Loses for the 912k-SKU back catalogue — sellers will not re-shoot old stock.
- **Full generative product shots from text/spec** (no source photo). Wins for concept/pre-launch listings with no physical sample. Loses on fidelity: without source pixels there is nothing to verify against, and misrepresentation risk is uninsurable for existing SKUs.

## Scaling

At 10x SKUs (24M) generation cost dominates: candidate count drops 4→2 with a better ranker, distillation to a smaller in-house model cuts $0.05→$0.015/image, and caching scene templates per category reuses backgrounds. Review capacity scales by exception only — fidelity-check failure rate, not volume, sets headcount. Seasonal refresh (holiday scenes) becomes a re-render job over the same masks: segmentation is computed once, scenes are cheap to redo.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Generation | Bedrock image models / SageMaker | Vertex AI Imagen-class | Azure OpenAI image models |
| Segmentation | SageMaker custom endpoints | Vertex AI custom | Azure ML endpoints |
| Batch pipeline | Batch + Step Functions | Batch + Workflows | Batch + Durable Functions |
| Asset storage/CDN | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |
| Content moderation | Rekognition | Vision API SafeSearch | AI Content Safety |

Keep masks, fidelity scores and approval state in your own store; generation providers are interchangeable per category.

## Traps

- Generator redraws the product: colour drift, extra accessories, invented text — fidelity gate or fraud.
- Optimising aesthetic scores instead of conversion with returns guardrail.
- Synthetic human models without disclosure/likeness checks; category rules for apparel.
- Seller listings changed without approval; opt-outs and churn follow.
- Reflective/transparent products (glass, chrome) breaking segmentation silently; category-specific QC.
- Cultural/regional scene inappropriateness (backgrounds, props) at global scale.
- A/B contamination: same SKU in both arms via duplicate listings; assign by product cluster.

## Follow-ups, with answers

**Conversion up, returns up 0.8 points in apparel?** Roll back tier 2/3 for apparel, keep background cleanup; investigate fit/shade misrepresentation with complaint text mining.
**Seller disputes generated image?** One-click revert to original, dispute reason logged as training signal; approval flow already prevents most.
**Brand-owner complaint about logo rendering?** OCR fidelity check should have caught it; add brand-specific checks, purge affected SKUs, show audit trail of mask/fidelity scores.
**Why 4 candidates, not 1?** Ranker selection among 4 lifts aesthetic pass rate from ~62% to ~89% in pilot assumption; cost delta $0.15/SKU is repaid by conversion.
**Regulator asks which images are AI-generated?** Provenance metadata per asset (tier, model version, fidelity scores, approval) exportable per SKU; disclosure badge where required.

## Rubric

- Risk-tiered generation; product pixels preserved — 25 pts
- Fidelity verification with numeric thresholds — 20 pts
- Unit economics and A/B sizing with returns guardrail — 25 pts
- Seller approval/provenance — 15 pts
- Category-specific traps — 15 pts

## 60–90 second closing

"Thirty-eight percent of 2.4M SKUs have imagery that converts 31% worse, and studio shots at $18 each are $16M to fix. We segment the product, generate scenes around the untouched product pixels, and verify fidelity — colour, shape, label text — before anything publishes. That is about $0.28 per SKU. Rollout is an A/B by category gated not just on conversion, up 8% to win, but on returns and not-as-pictured complaints staying flat. Generative angle variants stay restricted to rigid goods; apparel and cosmetics get cleanup and compositing only. Sellers approve, provenance is recorded per asset."
