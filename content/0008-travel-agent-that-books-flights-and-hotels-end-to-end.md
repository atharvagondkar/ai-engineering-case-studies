---
title: Travel Agent That Books Flights and Hotels End-to-End
group: AI Engineering Cases
order: 8
---
# Travel Agent That Books Flights and Hotels End-to-End

> All company numbers below are hypothetical teaching data.

## Prompt, objective, constraints

Build an agent that takes "Delhi to Singapore next Friday, morning flight, hotel near Marina Bay under ₹12k/night, back Sunday" and completes booking: search, compare, hold, pay, ticket, calendar invite, and handle changes. Constraints: real money (avg basket ₹45k), prices/fares expire in minutes, payment via tokenised card with user confirmation, airline/hotel APIs are flaky and rate-limited, refunds/changes follow fare rules the agent must not misstate.

## Clarifying questions (with assumed answers)

- Consumer or corporate? Consumer with saved traveller profiles and payment token; corporate policy adds approval flows.
- Autonomy limit? Agent may search/hold freely; payment requires explicit confirmation showing total price. No silent purchase.
- Inventory source? Aggregator APIs (flight GDS/NDC, hotel wholesalers) — no scraping airline sites.
- Failure tolerance? Partial booking (flight yes, hotel no) must be recoverable, never double-charged.

## Architecture

**State machine, not free-form chat:** Slots (route, dates, travellers, budget, preferences) extracted into a typed trip object; missing/ambiguous slots clarified. Planner decomposes into search tasks; deterministic services execute them; the LLM ranks/explains options and converses, but booking steps are code with idempotency keys.

**Search:** Parallel flight + hotel search with caching (fare cache TTL 5 min, clearly labelled "price checked at HH:MM"). Ranking: total trip cost (fare + baggage + seat + hotel taxes/fees), duration, stops, arrival time vs preference, cancellation terms — scored transparently, top 3 presented with trade-offs ("₹3,200 cheaper but lands 01:40").

**Booking saga:** Hold fare (where supported) → re-price check (if fare moved >2%, re-confirm) → payment authorisation → ticket issue → hotel reservation → confirmations + calendar + wallet passes. Each step idempotent and compensatable: if hotel fails after flight ticketed, offer alternatives or refund per fare rules; saga log persisted so a crashed session resumes, never rebooks.

**Post-booking:** Price-drop and schedule-change monitoring, disruption rebooking proposals (human confirms), expense receipts, change/cancel flows that quote exact penalties from fare rules API before acting.

**Trust layer:** Every price shown is the payable total; agent never invents baggage/refund rules — fields come from API payloads, missing fields shown as "not specified by airline".

## Diagram

```text
Trip request -> typed slots -> clarify missing
      -> parallel flight+hotel search -> total-cost ranking
      -> user confirms payable total
      -> saga: hold -> re-price -> pay -> ticket -> hotel
                | fail at any step
                v
         compensate / alternative / refund per fare rules
      -> calendar + disruption monitoring
```

## Exhibits and calculations

| Quantity | Calculation | Result |
|---|---|---|
| Search cost | Flight API $0.01–0.05/search × ~6 searches/trip + hotel similar | ~$0.30/trip in API fees |
| LLM cost | ~15 turns × 4k tok avg, mid model, prompt-cached | ~$0.09/trip |
| Conversion | Hypothetical: 100k trip requests/mo, 18% book | 18k bookings × ₹45k = ₹81cr GMV/mo |
| Unit economics | Commission 4% avg = ₹1,800/booking vs cost ~₹35 | Healthy if support contacts <0.3/booking |
| Fare expiry risk | Median search→pay 9 min; fare change rate ~7% | Re-price gate prevents most payment failures |
| Latency | Parallel search p95 4s; booking saga 20–60s with progress UI | Streaming status, never a silent spinner |

Eval: 500 scripted trip scenarios against sandbox APIs (slot extraction accuracy, ranking sanity, saga recovery under injected failures — kill payment step, expire fare mid-flow, hotel sold out after flight). Live guardrails: double-charge rate = 0 tolerance, booking success ≥98% after payment authorisation, support contact rate, refund-quote accuracy audited weekly.

## Decision

Typed trip state + deterministic booking saga + LLM for conversation/ranking, payment only after explicit total-price confirmation. Quantified: ~₹35 cost per booked trip against ~₹1,800 commission, with the re-price gate and idempotent saga removing the two catastrophic failure modes (wrong price, double charge).

## Alternates

- **Chatbot that deep-links to checkout:** safe and fast to ship, conversion leaks at handoff, no disruption handling. Wins for an MVP or affiliate model.
- **Fully autonomous booking incl. payment:** removes confirmation friction, but one wrong-date ticket (₹45k, non-refundable) destroys trust and creates chargebacks. Wins only for repeat identical trips with pre-authorised budgets (corporate shuttle routes).
- **Human travel desk + AI search:** best for complex multi-city/group; unit cost ₹800+/trip caps scale.

## Scaling 10× / 100×

10× bookings: direct NDC/airline connections to cut aggregator fees, fare-cache infrastructure, multi-currency, supplier failover when an API degrades. 100×: this is a travel platform — negotiated inventory, loyalty integration, disruption operations centre, fraud/chargeback systems; LLM cost becomes rounding error next to payments risk.

## Deployment — AWS / GCP / Azure

AWS: Step Functions for the booking saga, DynamoDB trip state, Lambda search fan-out, Bedrock, PCI scope avoided via payment provider tokenisation. GCP: Workflows, Firestore, Cloud Run, Vertex AI. Azure: Durable Functions, Cosmos DB, Azure OpenAI. All: secrets per supplier in KMS, webhook receivers for schedule changes, region pinning for payment data.

## Traps

Quoting base fare without taxes/baggage; timezone/date errors on red-eyes ("Friday 00:30" is Thursday night); name mismatch with passport (middle names, transliteration); assuming refundability; retrying a payment without idempotency; hotel "near" judged by straight-line distance across a river; agent promising compensation it cannot grant.

## Follow-ups

**Q: Fare jumps ₹6,000 at payment.** Stop, show old vs new with alternatives, require fresh confirmation; never absorb silently or proceed.
**Q: Flight cancelled day of travel.** Monitor webhook → propose rebookings ranked by arrival time, one-tap confirm, hotel date-shift handled in same flow.
**Q: User's card is declined after fare hold.** Hold timer shown, alternate payment prompted, saga resumes without re-search while hold valid.
**Q: Traveller name typo discovered post-ticketing.** Agent checks airline name-correction policy via API/rules, quotes fee, executes only with confirmation.

## Additional exhibit

Ranking exhibit: three Singapore options are shown as total trip cost, not fare alone — ₹38,400 landing 08:10 with 20kg baggage, ₹35,900 landing 01:40 without baggage, and ₹41,200 refundable landing 11:30. The agent states why the middle option is cheapest and what it sacrifices, so the traveller chooses with eyes open rather than discovering baggage fees at checkout.

## Rubric and 60–90s closing

Strong: saga/idempotency, re-price gate, total-price transparency, failure injection eval, confirmation before money moves. Weak: LLM calling booking APIs free-form. Closing: "The model converses and ranks; code books. A typed trip object, parallel search with honest total prices, a re-price check before payment, and an idempotent saga that can resume or compensate at any step. That keeps cost near ₹35 per booking while making double charges and wrong-price tickets structurally impossible, not just unlikely."
