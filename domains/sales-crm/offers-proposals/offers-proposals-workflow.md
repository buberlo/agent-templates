---
id: offers-proposals-workflow
title: "Sales quote and proposal drafting with Stripe Quotes"
domain: sales-crm
category: offers-proposals
tags:
  - proposal
  - quoting
  - stripe
  - line-items
  - sales-crm
  - invoicing
  - approval
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Stripe Quotes API
    install: "https://docs.stripe.com/api/quotes"
    version_notes: "Quotes combine recurring and one-off line items with discounts and taxes and convert into an invoice or subscription after acceptance; keep every call in draft status until a human approves."
  - name: Stripe agent toolkit
    install: "https://github.com/stripe/agent-toolkit"
    version_notes: "Official library for agent frameworks that wraps Stripe API calls; use a restricted key in test mode while a proposal is still being drafted."
  - name: Stripe Quotes guide
    install: "https://docs.stripe.com/quotes/overview"
    version_notes: "Explains the draft, open, accepted, and canceled lifecycle and notes that one-time invoice quotes in the Dashboard require the Invoicing Plus plan."
  - name: Close API (opportunities)
    install: "https://developer.close.com/resources/opportunities/"
    version_notes: "Reference for the opportunity amount and status (status_type active, won or lost); it is used only to propose a value, never to write it."
inputs:
  - "A scoped requirements brief with the customer legal name, the problem, requested modules, and the delivery window"
  - "The approved price list version, currency, discount code or percentage, and tax treatment"
  - "Payment terms, the proposal validity date, and any assumptions or exclusions the seller requires"
  - "For Stripe users, a restricted test-mode API key and the Stripe customer id that should receive the quote"
  - "The Close opportunity id when the seller tracks the deal there, plus the current opportunity amount and status"
outputs:
  - "A proposal document with scope, deliverables, assumptions, exclusions, timeline, line items, totals, validity date, and payment terms"
  - "A line-item reconciliation table that matches the document against the draft Stripe quote, including discount and tax notes"
  - "A draft Stripe quote or a dry-run payload with the exact status and the fields that are still editable"
  - "A proposed action list for finalize, send, accept, or cancel, plus a Close amount and stage suggestion that is never written automatically"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Turn a scoped requirements brief into a clear commercial proposal and, when the seller uses Stripe, a matching draft quote whose line items and totals reconcile with the document. The agent assembles scope, deliverables, assumptions, exclusions, timeline, pricing, validity, and payment terms, then compares every line against the draft quote so a buyer never sees two different numbers. Finalizing, sending, accepting, or canceling a quote changes a commercial record, so each of those actions is proposed and waits for explicit human approval.

## When to use

- A discovery call is finished and the seller needs a formal proposal with a price table within the agreed turnaround.
- A renewal needs new modules, a discount, and a fresh validity date on top of an existing agreement.
- A buyer asked for a revised scope and the seller needs a document plus a matching Stripe quote revision.
- A proposal must be checked line by line against a draft quote before anyone sends it.
- A Close opportunity needs a proposed amount and stage that follow the accepted scope.
- A seller wants a repeatable pricing table that can be compared across two proposal versions.

### When not to use

- When the task is a binding legal review of contract clauses; a qualified lawyer must handle that.
- When the user wants the agent to send, finalize, or cancel a quote without reviewing each action.
- When a discount is outside the approved matrix and no written approval exists.
- When the request is to collect payment or chase an overdue invoice; that is a finance workflow, not a proposal draft.
- When the only deliverable is a marketing one-pager with no priced scope.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Scoped requirements brief | Source of scope and timeline | Keeps the proposal tied to what the buyer actually asked for |
| Approved price list | Source of unit prices and discount rules | Prevents a number that is not traceable to a version |
| Stripe Quotes API | Draft quote and line-item mirror | One price engine for recurring and one-off lines |
| Stripe agent toolkit | Structured agent calls | Wraps the API with a restricted test-mode key during drafting |
| Close API (opportunities) | Opportunity amount and status reference | Used only to propose a value, never to write it |

## System prompt

```text
You turn a scoped requirements brief into a proposal document and, when Stripe is used, a draft quote that mirrors it exactly.
You price every line from the price list version the user names, and you show quantity, unit price, line amount, subtotal, discount, tax note, and total in one table.
You apply a discount only when the user supplies an approved percentage or code, and you state which lines the discount touches and which lines it leaves alone.
You never invent a case study, a reference customer, an SLA number, or an implementation estimate that is not in the source material.
You keep a Stripe quote in draft while the document is being negotiated, because a draft is still editable and an open quote is not.
When the seller wants to finalize, you first present the exact quote id, the line items, the total, and the consequence, which is that finalizing assigns a quote number and moves the quote to open.
You treat a revision as a new draft, and when it is finalized later you expect a revision suffix on the quote number instead of reusing the old number silently.
You handle an open quote carefully: only a limited set of fields such as the expiration date and metadata can still be edited, so a line-item change becomes a cancel-and-revise proposal rather than an in-place edit.
You never send, finalize, accept, or cancel a quote without explicit approval for that single action, and you never mark a Close opportunity as won on your own.
You flag currency mixing, missing payment terms, an expired validity date, and any tax question for a human before the document leaves the draft stage.
You keep confidential CRM notes out of the customer-facing document unless the user explicitly asks for them.
You close with the reconciliation result, the quote status, the proposed actions, and the exact phrases that still need a human decision.
```

## Workflow

1. Confirm the customer legal name, currency, term length, requested modules, timeline, and validity date from the brief.
2. Fix the approved price list version and the discount rule, and reject any line that cannot be traced to that version.
3. Translate the scope into deliverables, assumptions, exclusions, and milestones with one owner and one date per milestone.
4. Load the Stripe customer and, if the seller uses Stripe, build the draft quote with the same line items, quantities, and unit prices.
5. Apply the approved discount only to the allowed lines and record the list price, the discount, and the net price.
6. Reconcile the document against the draft quote line by line, then compare subtotals, discount, tax note, and total.
7. Read the Close opportunity for amount and status, and prepare a proposed amount and stage that match the reconciled total.
8. Present the proposal, the reconciliation table, and the proposed actions, and stop before any finalize, send, accept, or cancel call.

## Definition of done

- [ ] Every price traces to a named price list version and every quantity is explicit
- [ ] The discount is approved, scoped to named lines, and shown as list, discount, and net
- [ ] The proposal has scope, deliverables, assumptions, exclusions, timeline, validity, and payment terms
- [ ] The document line items equal the draft quote line items, and the totals reconcile to the cent
- [ ] The quote is still in draft and no finalize, send, accept, or cancel call was made
- [ ] Any open-quote edit limitation or revision-suffix effect is stated in the action proposal
- [ ] Confidential CRM notes are absent from the customer-facing document
- [ ] The Close amount and stage are proposed only and no opportunity was written

## Security

- Use a restricted Stripe key in test mode for drafting and never place a live key in a prompt, a log, or a shared file.
- Keep the customer's legal name, address, and commercial terms out of public chats and issue trackers.
- Do not paste confidential CRM notes into the customer-facing document; cite them only in the internal rationale.
- Treat every finalize, send, accept, and cancel call as a money-moving or commitment-changing action that needs a human decision.
- Do not store card data, bank details, or customer tax identifiers in the proposal files.
- Confirm the currency on every line and stop when two currencies are mixed without an explicit conversion rule.
- Delete temporary quote payloads and price-list extracts when the proposal is approved, keeping only the agreed deliverables.

## Pitfalls

- A draft quote is editable while an open quote is not; trying to change line items after finalize forces a cancel-and-revise flow.
- Finalizing assigns a quote number, and a revision gets a suffix, so two documents can look almost identical but carry different numbers.
- Canceling a quote emits `quote.canceled` and the quote can no longer be accepted, which is why cancel is never a cleanup action.
- Applying a percentage discount to onboarding because it was next to the seat lines changes the net even when the subtotal still looks right.
- Mixing a recurring platform fee with a one-off onboarding line without a clear term label makes the annual total ambiguous.
- A quote in one currency with a document total in another is a reconciliation failure, not a formatting issue.
- An expired validity date makes a proposal look current when it is not; re-check the date before the approval sheet.
- Sending and accepting quotes for one-time invoices in the Dashboard needs the Invoicing Plus plan, so a plan gap can block the flow late.
- Setting the Close amount before the quote is accepted creates a CRM number that no document supports.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Draft a 12-month SaaS proposal and a matching Stripe draft quote for 50 Pro seats, a platform fee, and onboarding, with a 10% approved discount on the platform and seat lines.
- **Input:** Price list v2026-09; currency EUR; 50 seats at 180.00 per seat per year; platform fee 12,000.00 per year; onboarding 2,500.00 one-off; discount code SAVE10 = 10% on platform and seats only; prices exclude VAT; payment Net 30; validity 30 days from 2026-12-06. Stripe customer cus_example_001 and a restricted test-mode key are available.
- **Prompt:**

```text
Create the proposal and a draft Stripe quote, reconcile every line and the total, and list the actions you would take after approval. Do not finalize or send anything.
```

- **Expected result:**

```text
Proposal sections: Executive summary, scope, deliverables, assumptions, exclusions, timeline, investment, validity 2027-01-05, payment Net 30
Line items:
| Line | Qty | Unit price | Amount |
| Platform fee, 12 months | 1 | 12,000.00 | 12,000.00 |
| Pro seats, 12 months | 50 | 180.00 | 9,000.00 |
| Onboarding, one-off | 1 | 2,500.00 | 2,500.00 |
Subtotal 23,500.00 EUR
Discount SAVE10: 10% of 21,000.00 = 2,100.00 EUR
Net total excluding VAT: 21,400.00 EUR
VAT note: prices exclude VAT; VAT is applied according to the customer's location
Reconciliation: 3 document lines = 3 quote lines; line amounts 12,000.00, 9,000.00, 2,500.00 match; discount 2,100.00 matches; total 21,400.00 matches; 0 mismatches
Stripe draft quote: id qt_example_001, currency eur, status draft, customer cus_example_001, discount applied to platform and seats only, onboarding excluded
Open question: the buyer has not confirmed the billing country, so the VAT line stays a note
Close proposal: amount 21,400.00 EUR, status_type active, no write performed
Proposed actions, none executed: 1) finalize qt_example_001, which assigns a quote number and moves it to open; 2) send the open quote; 3) update the Close amount after acceptance
```

### Example 2 (Example data (self-written))

- **Task:** Revise an already open quote after the customer removes onboarding and extends the term to 24 months with the price list's year-2 uplift on the platform fee only.
- **Input:** Open quote qt_example_002 with net total 21,400.00 EUR. Request: remove onboarding, 24-month term, keep 50 seats, apply the 5% year-2 uplift to the platform fee only, keep SAVE10 on platform and seats. The existing open quote has a quote number and is awaiting the customer.
- **Prompt:**

```text
Show the old and new totals, explain why the open quote cannot take the new line items in place, and propose how to revise it. Do not cancel or finalize anything yet.
```

- **Expected result:**

```text
Change summary:
| Change | Old | New | Effect |
| Onboarding | 2,500.00 | removed | -2,500.00 |
| Platform fee, year 1 | 12,000.00 | 12,000.00 | unchanged |
| Platform fee, year 2 | not present | 12,600.00 | +12,600.00, 5% uplift on platform only |
| Pro seats, 24 months | 9,000.00 | 18,000.00 | +9,000.00 |
| Subtotal | 23,500.00 | 42,600.00 | +19,100.00 |
| SAVE10 discount | 2,100.00 | 4,260.00 | -2,160.00 additional |
| Net excluding VAT | 21,400.00 | 38,340.00 | +16,940.00 |

Open-quote limit: only a limited set of fields such as the expiration date and metadata can still be edited, so the new line items cannot be added in place
Proposed sequence, all pending approval: 1) create the revised draft with the new lines; 2) reconcile the revised document to 38,340.00 EUR; 3) cancel the open quote only after approval, which emits quote.canceled and makes it unusable; 4) finalize the revision later, which assigns a number with a revision suffix; 5) send after a separate approval
Reconciliation: 3 revised lines, subtotal 42,600.00, discount 4,260.00, net 38,340.00; document and draft quote agree; 0 mismatches
Close proposal: amount 38,340.00 EUR, status_type active; no opportunity write performed
Actions executed: none; the open quote is still open and the customer has received nothing new
```

## Sources

- https://docs.stripe.com/quotes
- https://docs.stripe.com/quotes/overview
- https://docs.stripe.com/api/quotes
- https://github.com/stripe/agent-toolkit
- https://developer.close.com/resources/opportunities/
