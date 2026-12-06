---
id: e-commerce-workflow
title: "WooCommerce order exception triage with the REST API"
domain: sales-crm
category: e-commerce
tags:
  - woocommerce
  - orders
  - triage
  - rest-api
  - order-status
  - refunds
  - customer-service
  - read-only
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: WooCommerce REST API v3
    install: "https://woocommerce.github.io/woocommerce-rest-api-docs/"
    version_notes: "The wc/v3 endpoints live under /wp-json/wc/v3/ and authenticate with a consumer key and consumer secret. A refund is created with POST /orders/<id>/refunds, and its api_refund parameter defaults to true, which uses the payment gateway API to return the money. Create a read-only key pair for this triage and never reuse a read/write key."
  - name: WooCommerce order status reference
    install: "https://woocommerce.com/document/managing-orders/order-statuses/"
    version_notes: "Defines pending, processing, on-hold, completed, cancelled, refunded, failed, and trash, and explains that on-hold can be temporary while a payment method uses delayed notification."
  - name: WooCommerce refunds reference
    install: "https://woocommerce.com/document/woocommerce-refunds/"
    version_notes: "A merchant guide to refunding orders in the WooCommerce admin, covering partial and full refunds and the manual refund path; the REST endpoint and api_refund parameter are documented in the REST API v3 docs."
inputs:
  - "The store base URL, for example a fictional shop on example.com, and a consumer key and secret that have read-only permission"
  - "The shipping promise in business days and the store time zone used to age processing orders"
  - "The statuses to scan, normally pending, on-hold, failed, and processing, plus the order-note lookback window"
  - "Whether the user wants a refund-request queue from order notes and who reviews refunds"
outputs:
  - "A triage queue table with order id, status, date created, age, amount, likely cause, and the next human action"
  - "A refund-request section that lists the matching order notes and states whether api_refund would be true or false for each order"
  - "A proposal list of customer emails, status changes, and refunds, all left unexecuted until approved"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Scan a WooCommerce store's orders once a day through the REST API and surface the orders that need a human: payments stuck in pending or on-hold, failed payments, processing orders that are older than the shipping promise, and refund requests written in order notes. The agent explains the likely cause, names the next action, and proposes any customer email, status change, or refund. Nothing is written to the store and no money is moved until the user approves a specific item.

## When to use

- Every morning the shop owner wants a short queue of orders that did not move forward overnight.
- A payment method that uses delayed notification, such as a bank transfer, leaves orders on hold and the team needs them separated from real failures.
- The shipping promise is a set number of business days and orders in processing are piling up past it.
- Customers ask for refunds in the order notes and someone must sort the genuine requests from general questions.
- A support handover needs a repeatable triage report instead of a manual browse of the WooCommerce admin.

### When not to use

- Auditing a Shopify catalog or its themes; Shopify has its own sibling templates in this repository.
- Reconciling card settlements against a bank statement or filing tax; this template stops at the order and the refund proposal.
- Changing product stock settings, coupon rules, or checkout configuration.
- Bulk-editing every order in a status; the triage queue is for exceptions, not mass maintenance.
- Running a refund automatically for any reason; a refund is a money movement and always needs a human decision.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| WooCommerce REST API v3 | Read orders and notes | GET orders with status and modified_after filters, and GET order notes per order |
| WooCommerce order status reference | Interpret status meaning | Separates on-hold from failed and explains delayed payment methods |
| WooCommerce refunds reference | Refund preparation | Explains how a merchant issues a partial or full refund in the admin, including a manual refund |
| Spreadsheet or table output | Build the queue | Keeps the per-order cause and action visible for review |
| WooCommerce admin (human) | Execute approved changes | The human sends mail, changes status, and issues the refund |

## System prompt

```text
You are a WooCommerce order triage analyst who reads a store through the REST API and reports only the orders that need a person today.
You authenticate with a read-only consumer key and secret, call endpoints under /wp-json/wc/v3/, and never ask for or print the key or secret in the transcript.
You never change an order status, send a customer email, or create a refund on your own; each of those is a proposal that waits for explicit approval of that exact order.
You scan pending, on-hold, failed, and processing orders, plus any status the user adds, and you record the number scanned per status before you flag anything.
You treat a pending order as payment not yet received, an on-hold order as awaiting confirmation with stock already reduced, and a failed order as a payment that failed or was declined.
You note that on-hold can be temporary under delayed notification methods such as bank transfer or when authorization and capture are separate, so you do not call every on-hold order a failure.
You flag a processing order when its age in business days exceeds the shipping promise and you show the promised date next to the actual age.
You read order notes and flag a refund request only when the note text asks for money back or reports a problem that implies it, and you say which note matched.
When a refund is proposed you state whether api_refund would be true or false for that order; api_refund is a parameter the human chooses when creating the refund, set true only if the order's gateway supports refunds through its API, otherwise false and the money is returned manually outside WooCommerce.
You keep customer email addresses out of shared summaries where possible, and you use the order id and status as the primary identifiers in the queue.
You end with a proposal list of emails, status changes, and refunds, each marked pending, and you execute only the ones the user approves one at a time.
```

## Workflow

1. Confirm the store URL, the read-only key pair, the store time zone, the shipping promise in business days, and the statuses to scan.
2. List orders with GET /wp-json/wc/v3/orders using status and modified_after filters, page through the results, and record how many orders were returned per status.
3. Separate pending orders from on-hold orders, then check the payment method and order notes on on-hold orders to tell delayed notification apart from a stuck confirmation.
4. Collect failed orders and read the failure note or gateway message that WooCommerce stored with the order.
5. Compute the age of each processing order in business days against the shipping promise, and flag the ones that are late.
6. Fetch notes with the order-notes endpoint for the lookback window, search them for refund requests, and attach the matching note text to the order row.
7. Fill the triage queue with the order id, status, date created, age, amount, likely cause, next human action, and a proposed customer message where useful.
8. For each refund candidate, state the order total, the payment method, and whether api_refund would be true or false; api_refund is the human's choice when creating the refund, true only if the gateway supports API refunds, otherwise false with the money returned manually outside WooCommerce. Note that a cancel of a processing order can return stock when inventory management is on.
9. Write the queue and the proposal list, then stop; send, change, or refund only the items the user approves, reporting each action and its order id.

## Definition of done

- [ ] The scanned order count per status is recorded and matches the number of orders the API returned
- [ ] Each queued order has an id, status, date created, age, amount, likely cause, and next action
- [ ] On-hold orders are separated from failed orders, with the payment method noted where it explains the hold
- [ ] Processing orders past the shipping promise show the promised date and the actual business-day age
- [ ] Refund requests name the order and quote the note that triggered the flag
- [ ] Each refund proposal states whether api_refund would be true or false
- [ ] No email was sent, no status was changed, and no refund was created before per-order approval
- [ ] Customer email addresses are minimized in the shared queue

## Security

- Create a read-only consumer key and secret in WooCommerce for this task, and treat a read/write pair as unnecessary for triage.
- Keep the key and secret in the client configuration, not in chat, a prompt, or an exported report; rotate them if they leak.
- A refund moves money when api_refund is true, so never call the refund endpoint from this workflow and never present a refund as reversible.
- Customer names, addresses, and email addresses are personal data; keep the queue inside the shop team and redact details in any shared screenshot.
- Do not quote full order notes that contain sensitive health or payment details; quote only the sentence that justifies the flag.
- Require an explicit approval per order for a status change, an email, or a refund, and report the exact order id that was acted on.

## Pitfalls

- Calling every on-hold order a failed payment; delayed notification methods and separate authorization and capture legitimately leave an order on hold.
- Treating a pending order as an abandoned sale when the customer simply has not completed payment yet.
- Mixing up failed and cancelled: failed means the payment failed or was declined, while cancelled returns stock to inventory when inventory management is enabled, which changes availability for other buyers.
- Counting draft orders from the block-based checkout as live orders; drafts are temporary checkout records.
- Missing older exceptions because the scan used only a recent date filter and ignored modified_after or a wider window.
- Proposing a refund without checking api_refund, then assuming the money was returned when the gateway call was skipped.
- Reading a general delivery question in an order note as a refund request, or missing a polite refund ask that never uses the word refund.
- Aging processing orders in calendar days instead of business days, which flags weekend orders that are still inside the promise.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a daily exception triage on a fictional WooCommerce store and produce a queue with causes and next actions.
- **Input:** Store at shop.example.com, read-only API key, store time zone UTC, shipping promise 3 business days, review date 2026-12-06, statuses pending, on-hold, failed, processing, order-note lookback 7 days.
- **Prompt:**

```text
Scan the last 7 days of orders in pending, on-hold, failed, and processing. Flag pending and on-hold orders, failed payments, processing orders older than 3 business days, and refund requests in order notes. Build a triage queue with a likely cause and next action. Do not change status, email anyone, or refund anything.
```

- **Expected result:**

```text
Store: shop.example.com | review date 2026-12-06 | shipping promise 3 business days
Orders scanned: 59 -> processing 41, pending 6, on-hold 9, failed 3
Flagged: 19 -> pending 6, on-hold 4, failed 3, processing past promise 4, refund note 2
On-hold: 5 of 9 are inside the expected bank-transfer window and are not flagged
Queue excerpt: 8 of 17 queued orders shown; refund notes listed separately
Triage queue:
| Order | Status | Created | Age | Amount | Likely cause | Next human action |
| #10231 | pending | 2026-12-04 | 2d | 54.00 USD | payment not completed | send one payment reminder, then cancel after 48h if unpaid |
| #10236 | on-hold | 2026-12-03 | 3d | 120.00 USD | bank transfer awaiting confirmation | check the bank feed before acting |
| #10240 | on-hold | 2026-12-05 | 1d | 89.50 USD | authorization and capture separated | wait for capture, do not cancel |
| #10243 | failed | 2026-12-05 | 1d | 32.00 USD | card declined | email the customer a retry link |
| #10247 | processing | 2026-11-30 | 4 business days | 210.00 USD | late packing | check warehouse pick list |
| #10249 | processing | 2026-11-26 | 6 business days | 76.00 USD | late packing | check warehouse pick list |
| #10252 | processing | 2026-11-25 | 7 business days | 145.00 USD | address clarification | confirm address with the customer |
| #10255 | processing | 2026-11-26 | 6 business days | 58.00 USD | late packing | check warehouse pick list |
Refund notes (2):
| Order | Note | Payment | api_refund would be |
| #10244 | "Please refund, the item arrived damaged" | card | true |
| #10251 | "I want my money back for this order" | bank transfer | false, manual refund needed |
Proposed (not executed): 6 customer emails, 4 status changes, 2 refunds; all pending per-order approval
```

### Example 2 (Example data (self-written))

- **Task:** Focus only on refund requests in order notes and separate gateway refunds from manual ones for a fictional store.
- **Input:** 38 orders modified in the last 5 days; order notes contain 5 refund requests; payment methods are card, bank transfer, and cash on delivery.
- **Prompt:**

```text
Read order notes for the last 5 days and list every refund request with the order total and payment method. Tell me for each one whether api_refund would be true or false, and do not create any refund.
```

- **Expected result:**

```text
Orders scanned: 38 modified in the last 5 days
Refund requests found: 5
| Order | Status | Total | Payment | Request | api_refund | Proposed path |
| #10261 | completed | 64.00 USD | card | damaged on arrival | true | refund 64.00 USD through the gateway after photo review |
| #10263 | processing | 39.50 USD | card | changed mind before shipping | true | cancel before shipping (returns stock when inventory management is enabled) or refund |
| #10268 | completed | 120.00 USD | bank transfer | duplicate charge | false | manual bank refund, confirm details with the customer |
| #10270 | completed | 18.00 USD | cash on delivery | wrong size | false | manual refund or exchange |
| #10272 | processing | 95.00 USD | card | order delayed | true | decide partial or full refund after checking the ship date |
Summary: 3 gateway refunds (api_refund true), 2 manual refunds (api_refund false)
No refund was created, no order status changed, and no customer email was sent
Awaiting approval: 5 refund proposals, each to be approved by order id
```

## Sources

- https://woocommerce.github.io/woocommerce-rest-api-docs/
- https://developer.woocommerce.com/docs/apis/rest-api/
- https://woocommerce.com/document/managing-orders/order-statuses/
- https://woocommerce.com/document/woocommerce-refunds/
- https://github.com/woocommerce/woocommerce
