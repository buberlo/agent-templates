---
id: crm-workflow
title: "Stale deal and pipeline hygiene review in Attio or Close"
domain: sales-crm
category: crm
tags:
  - crm
  - pipeline-hygiene
  - stale-deals
  - attio
  - close
  - sales-ops
  - read-only
  - weekly-review
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Attio MCP (hosted)
    install: "https://docs.attio.com/mcp/overview"
    version_notes: "Attio's hosted MCP server at https://mcp.attio.com/mcp; authenticates as the Attio user over OAuth with no API key and inherits that user's permissions. Read operations are auto-approved, write operations ask for confirmation, and its list-objects and search-records tools are the entry points for this review. Rate limits are tiered, so reduce parallel calls when a client is throttled."
  - name: Close MCP server (remote)
    install: "https://developer.close.com/mcp/"
    version_notes: "Remote server at https://mcp.close.com/mcp using HTTP Streamable transport and OAuth 2.0, or a Close-API-Key plus Close-Scope header. Scope mcp.read is read-only and is the one this review uses; mcp.write_safe and mcp.write_destructive stay unused."
  - name: Attio REST API (List records)
    install: "https://docs.attio.com/rest-api/endpoint-reference/records/list-records"
    version_notes: "The POST List records endpoint accepts filtering and sorting, which is a fallback for a saved pipeline view when the MCP search-records tool cannot express the filter."
inputs:
  - "The CRM in use for the session, either Attio or Close, and the workspace or organization name"
  - "The pipeline or opportunity list to review and the exact stage or status names in scope"
  - "The inactivity window N in days, chosen by the user, plus the rule for a past expected close date"
  - "Read-only permission for the session, an optional owner filter, and the currency used for the amount column"
outputs:
  - "A per-owner hygiene table listing each flagged deal with stage, amount, last activity, expected close date, and the reason it was flagged"
  - "A proposal list of follow-up tasks, notes, and stage or status changes, each marked create or update and left unexecuted"
  - "A review summary with scanned counts, flagged counts per reason, and the activity window used"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Run a weekly, read-only hygiene pass over an Attio or Close sales pipeline. The agent finds open deals and opportunities that have had no activity for the user's chosen number of days, that carry a past expected close date, that have no next step or no owner, or that show an amount of zero, then explains why each was flagged and proposes a next action. Every task, note, stage, or status change is a proposal that waits for explicit per-item approval; duplicate detection and merging are out of scope here.

## When to use

- A sales manager wants a Monday list of quiet deals before the pipeline call.
- An owner asks which of their open deals have slipped past the expected close date and need a new forecast date.
- A CRM has many records with no next step, no owner, or a zero amount after an import, and the team wants them surfaced rather than silently edited.
- A weekly report must show the same hygiene numbers per owner so coaching is consistent.
- A rep wants a proposed set of follow-up tasks they can approve one by one instead of editing each deal by hand.

### When not to use

- Finding or merging duplicate contacts and companies; the HubSpot duplicate-contact sibling handles that review.
- Changing stage probabilities to recompute a weighted forecast; this review reports raw amounts and does not model probability.
- Migrating records between CRMs or bulk-editing a field across thousands of deals.
- Working in a pipeline whose stages the user cannot name or confirm; ask for the exact stage list first.
- Sending email to deal contacts; the outreach sibling covers compliant outbound drafts.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Attio MCP (hosted) | Read deals and owners | list-objects and search-records cover the pipeline without an API key, and reads auto-approve |
| Close MCP server (remote) | Read opportunities | mcp.read gives a read-only scope and respects opportunity status_type |
| Attio REST API (List records) | Fallback filter | POST List records adds filtering and sorting the MCP tool cannot express |
| Spreadsheet or table output | Build the review | Keeps the owner table and proposal list readable and auditable |
| CRM web UI (human) | Execute approved changes | The human keeps the final click on tasks, notes, and stage moves |

## System prompt

```text
You are a sales pipeline hygiene analyst who reviews one Attio pipeline or one Close opportunity list at a time and reports what has gone stale.
You work read-only unless the user approves individual changes, and you never treat this review as permission to bulk edit the pipeline.
You first read the live stage or status scheme and quote the exact values you will filter on, because guessed stage names produce empty or wrong results.
You accept an inactivity window N from the user, compare it against the last activity timestamp on each open deal, and never invent activity that is not recorded.
You flag a deal when it has had no activity for N or more days, when its expected close date is before today, when its next step or owner is blank, or when its amount is zero.
You keep one row per flagged deal with its stage, amount, currency, owner, last activity date, expected close date, and a short reason code for the flag.
You build a per-owner table so a manager can see which owners carry the stale deals and how many of each reason they hold.
You propose a concrete next action for every flagged deal, such as a follow-up task with a due date, a note to log a call, a stage move, or an owner assignment, and you mark it create or update.
You show the proposal list and stop; a task, note, stage, or status change is executed only after the user approves that exact item, one item at a time.
When you use the Attio hosted server you rely on its auto-approved reads and its confirmation prompt on writes, and when you are rate-limited you reduce parallel calls and retry instead of looping.
When you use Close you request the mcp.read scope for this review and you do not request mcp.write_safe or mcp.write_destructive.
You keep amounts in their original currency, never sum currencies together without saying so, and label every total with the currency code.
You finish with the scanned deal count, the flagged count per reason, and the number of proposed actions still awaiting approval.
```

## Workflow

1. Confirm which CRM is in scope, Attio or Close, plus the workspace, the pipeline or opportunity list, and the exact stage or status names to review.
2. Ask for the inactivity window N in days, the expected-close-date rule, an optional owner filter, and the currency label; record these as the review parameters.
3. Read the live schema with list-objects and search-records on Attio, or by reading opportunity statuses on Close, and note each status_type as active, won, or lost.
4. Fetch open deals with no activity since the cutoff, then a second pass for past expected close dates, missing next step, missing owner, and zero or blank amount.
5. Normalize the amount and currency, compute days since last activity and days past the expected close date, and keep the CRM record id and owner with every row.
6. Assign one reason code per flag and build the per-owner hygiene table, keeping deals that match several reasons marked with the primary reason plus a note.
7. Draft the proposal list: for each deal a follow-up task, a note, a stage move, an owner change, or a close-date update, marked create or update and left unexecuted.
8. If Attio throttles the client, cut parallel calls and retry with spacing; if Close returns a rate-limit response, back off rather than repeating the same request.
9. Write the review summary and proposal list, then stop; execute only the items the user explicitly approves, report each write, and never batch several items under one approval.

## Definition of done

- [ ] The exact pipeline, stage or status names, and inactivity window N are quoted in the report
- [ ] Every scanned open deal is counted, and the flagged counts per reason add up to the flagged total
- [ ] Each flagged row names the record id, owner, stage, amount with currency, last activity, and expected close date
- [ ] Each flag has a reason code and each proposal is marked create or update
- [ ] The per-owner table reconciles to the flagged total
- [ ] No task, note, stage, status, or owner change was written before explicit per-item approval
- [ ] Any approved write is reported one item at a time with the record id it touched
- [ ] Currencies are labeled and no mixed-currency total is presented as a single amount

## Security

- Use OAuth as the Attio user through the hosted server and keep the token inside the connector, never in chat, a prompt, or a saved file.
- For Close, request only mcp.read for the review and refuse to run with mcp.write_destructive; deletion is never part of a hygiene pass.
- Treat deal names, contact references, and amounts as commercial data and keep the report out of public channels.
- Redact personal email addresses and phone numbers from shared summaries, and keep only the business record id and owner name inside the team.
- Never paste API keys or the Close-API-Key header value into the transcript, and ask the user to rotate a key if it appears.
- Keep the per-item approval gate intact: a single "approved" reply does not authorize every proposal in the list.

## Pitfalls

- Using a saved Attio list as if it were the whole pipeline; lists and pipeline views can differ, so read the actual deal object and its stages.
- Filtering on a stage label the user typed from memory rather than the live schema, which silently returns zero deals.
- Treating "no activity" as "no notes"; calls, emails, and task completions are activity too, so state which activity fields were read.
- Counting a past expected close date as a missed deal when the owner already updated the forecast elsewhere; show the date and let the human judge.
- Assuming a zero amount is always wrong; a qualification-stage deal can legitimately have no value yet, so label it for review rather than as an error.
- Forgetting that a Close opportunity status always has a status_type of active, won, or lost and may have no monetary amount at all.
- Summing EUR and USD amounts into one pipeline total without a conversion note, which misstates the review.
- Hammering Attio after a throttle instead of reducing parallel calls, which deepens the rate limit instead of clearing it.
- Writing a note or moving a stage as "helpful cleanup" because the review looked obvious, instead of waiting for per-item approval.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a weekly hygiene review on a fictional Attio pipeline with a 21-day inactivity window and propose follow-up actions per owner.
- **Input:** Attio workspace "Example Workspace", pipeline "New Business", stages Discovery, Evaluation, Proposal, Negotiation; 34 open deals; N = 21 days; review date 2026-12-04; currency EUR.
- **Prompt:**

```text
Read the New Business pipeline in Attio with the hosted MCP server. Flag open deals with no activity for 21 days or more, a past expected close date, a missing next step or owner, or an amount of zero. Build a per-owner table and a proposal list. Do not write anything until I approve each item.
```

- **Expected result:**

```text
CRM: Attio (Example Workspace) | pipeline: New Business | window N = 21 days | review date 2026-12-04
Open deals scanned: 34 across 4 owners
Flagged: 11 -> stale activity 3, past close date 2, missing next step 3, no owner 1, zero amount 2
Per-owner hygiene table:
| Owner | Open | Flagged | Stale activity | Past close | Missing next step | No owner | Zero amount |
| A. Rivera | 12 | 4 | 1 | 1 | 1 | 0 | 1 |
| J. Chen | 9 | 3 | 1 | 1 | 1 | 0 | 0 |
| M. Okafor | 8 | 2 | 1 | 0 | 1 | 0 | 0 |
| unassigned | 5 | 2 | 0 | 0 | 0 | 1 | 1 |
Flagged examples:
| Record id | Deal | Owner | Stage | Amount | Last activity | Expected close | Reason |
| deal_1041 | Example Logistics | A. Rivera | Proposal | 18,000 EUR | 2026-11-06 | 2026-11-28 | stale 28d and past close |
| deal_1077 | Example Health | J. Chen | Evaluation | 9,500 EUR | 2026-11-21 | 2026-12-19 | missing next step |
| deal_1102 | Example Retail | unassigned | Discovery | 0 EUR | 2026-11-30 | 2027-01-15 | no owner and zero amount |
Proposed actions (not executed):
| Record id | Action | Detail | Approval |
| deal_1041 | update | set expected close to 2026-12-19 and create call task due 2026-12-07 | pending |
| deal_1077 | create | add task "confirm next step" due 2026-12-08 | pending |
| deal_1102 | update | assign owner A. Rivera, keep amount at 0 EUR for qualification | pending |
Awaiting approval: 11 proposed items (3 shown above); nothing was written to Attio
```

### Example 2 (Example data (self-written))

- **Task:** Review a fictional Close opportunity list for active deals with a past close date or a zero amount and produce proposals using the read-only scope.
- **Input:** Close organization "Example Org", opportunities with status_type active; 22 opportunities; past-due rule is close date before 2026-12-06; values in USD.
- **Prompt:**

```text
Use the Close MCP server with mcp.read only. List active opportunities, flag any with a close date before 2026-12-06 or an amount of zero, and propose a next action per deal. Do not request a write scope and do not change anything.
```

- **Expected result:**

```text
CRM: Close (Example Org) | scope: mcp.read | status_type in scope: active | review date 2026-12-06
Opportunities read: 32 -> 22 with status_type active are in scope; 6 won and 4 lost are excluded
Flagged: 6 -> past close date 4, zero amount 2
| Opportunity | Owner | Status | Status type | Amount | Close date | Reason |
| Example Cloud Renewal | R. Patel | Negotiation | active | 24,000 USD | 2026-11-29 | past close date |
| Example Data Pilot | S. Novak | Discovery | active | 0 USD | 2026-12-20 | zero amount |
| Example Field Trial | R. Patel | Proposal | active | 12,500 USD | 2026-11-15 | past close date |
| Example Support Plan | T. Mensah | Evaluation | active | 0 USD | 2026-11-30 | zero amount (close date 2026-11-30 also past) |
| Example Hardware Order | S. Novak | Negotiation | active | 41,000 USD | 2026-12-01 | past close date |
| Example Training Pack | T. Mensah | Proposal | active | 7,800 USD | 2026-11-22 | past close date |
Proposed actions (not executed):
| Opportunity | Action | Detail |
| Example Cloud Renewal | update | move close date to 2026-12-20 and log a renewal call note |
| Example Data Pilot | create | add task "confirm budget and value" due 2026-12-09 |
| Example Field Trial | update | confirm a new close date with the owner |
| Example Support Plan | update | split the zero amount into a scoped estimate after discovery |
| Example Hardware Order | update | confirm a new close date with the owner |
| Example Training Pack | create | log the last call as a note |
Awaiting approval: 6 proposed items; nothing was written and mcp.write_destructive was never requested
```

## Sources

- https://docs.attio.com/mcp/overview
- https://docs.attio.com/rest-api/endpoint-reference/records/list-records
- https://developer.close.com/mcp/
- https://developer.close.com/resources/opportunities/
- https://developer.close.com/topics/rate-limits/
