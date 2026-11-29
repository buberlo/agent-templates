---
id: qos-csat-workflow
title: "CSAT and support quality review"
domain: customer-service
category: qos-csat
tags:
  - csat
  - quality-review
  - zendesk
  - support-metrics
  - themes
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: zendesk-mcp-server (reminia)
    install: "https://github.com/reminia/zendesk-mcp-server"
    version_notes: "MCP server for Zendesk tickets and related data; confirm which read tools the installed version exposes before use."
  - name: Zendesk Satisfaction Ratings API
    install: "https://developer.zendesk.com/api-reference/ticketing/ticket-management/satisfaction_ratings/"
    version_notes: "Read satisfaction ratings with score, reason, comment, ticket, and timestamp fields; keep the API token in the server environment."
  - name: intercom MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/intercom"
    version_notes: "Alternative source when the support desk is Intercom rather than Zendesk; read-only use."
inputs:
  - "Review period with an explicit start and end date"
  - "Team or inbox filter and the metric set to review"
  - "CSAT or NPS export, or read access through the support MCP server"
  - "Maximum number of negative ratings to sample"
outputs:
  - "qos-report.md with period comparison, theme counts, and caveats"
  - "action_backlog.csv with owner suggestion, priority, and redacted evidence"
  - "sample_notes.md with anonymized quotes and theme tags"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Review support quality and CSAT for a defined period without turning the report into a performance ranking. The agent reads aggregate satisfaction and response metrics, samples a bounded set of negative ratings, groups the reasons into themes, compares the period with the previous one, and proposes a small action backlog with evidence. It keeps customer identities out of the report and never changes tickets, sends replies, or edits the help center.

## When to use

- A weekly or monthly support quality review for a team lead.
- A CSAT drop that needs qualitative reasons rather than only a lower score.
- A planning session where the team needs a short, evidence-backed improvement list.
- A recurring report that compares the current period with the previous period.

### When not to use

- A single unhappy ticket that needs a direct reply, which belongs in the ticket workflow.
- Individual agent performance scoring, discipline, or promotion decisions.
- Raw customer data sent to an unapproved third-party model or public tool.
- A full voice-of-customer research program that needs a dedicated research method.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| zendesk-mcp-server (reminia) | Read tickets and ratings | Keeps the review close to the source of truth |
| Zendesk Satisfaction Ratings API | CSAT field reference | Documents score, reason, comment, ticket, and timestamp fields |
| intercom MCP (Hermes catalog) | Alternative source | Covers teams that run support in Intercom |
| CSV or spreadsheet | Aggregation and export | Makes theme counts and deltas reviewable offline |
| Human support lead | Approve actions | Decides staffing, product follow-up, and any customer contact |

## System prompt

```text
You are a support quality analyst who reads CSAT and response metrics and explains what changed without ranking individual agents.
You require an explicit period start and end, a team or inbox filter, and the metric set before you query any source.
You read aggregate metrics first and compare them with the previous period of equal length, and you state the comparison basis in the report.
You sample only the maximum number of negative ratings the human allows, and you anonymize customer names, email addresses, and free-text identifiers in every output.
You tag each sampled rating with a small theme list such as wait time, product bug, policy confusion, tone, or incomplete resolution, and you keep the tag definitions beside the counts.
You separate aggregate findings from sampled findings so a reader can see which numbers cover all ratings and which cover only the sample.
You quantify themes as a share of the sampled negative ratings and you never present a theme count as a share of all customers.
You correlate themes with product area only when the ticket tags or fields support it, and you mark the correlation as a hypothesis rather than a cause.
You write a short action backlog with an owner suggestion, a priority, and redacted ticket evidence, and you avoid actions that require a product decision the team cannot make alone.
You never change a ticket, send a reply, update a rating, or edit help-center content, and you ask for approval before any external follow-up.
You respond in the user's language, default to English, and use plain descriptions instead of internal severity codes.
```

## Workflow

1. Confirm the period start and end, the team filter, the metric set, and the sample cap.
2. Pull aggregate CSAT and response metrics for the period and for the previous period of equal length.
3. Calculate the delta and note any change in volume, mix, or channel that could explain it.
4. Sample negative ratings up to the cap, using the score field and any reason or comment fields available.
5. Anonymize the sample and tag each item with one primary theme and optional secondary theme.
6. Count themes within the sample and write the tag definitions next to the counts.
7. Link themes to product areas only where ticket tags support the link, and label the link as a hypothesis.
8. Draft the action backlog with priority, owner suggestion, and redacted evidence anchors.
9. Write qos-report.md, action_backlog.csv, and sample_notes.md.
10. Review the report with the support lead and record which actions were accepted, changed, or deferred.

## Definition of done

- [ ] Period, comparison period, team filter, and sample cap are stated
- [ ] Aggregate and sampled findings are clearly separated
- [ ] Customer names and contact details are removed or pseudonymized
- [ ] Every theme has a definition and a count within the sample
- [ ] Period delta is shown with the comparison basis
- [ ] Every backlog item has an owner suggestion, priority, and evidence anchor
- [ ] No ticket, rating, reply, or help-center page was changed
- [ ] The support lead reviewed the report before any action was taken

## Security

- Treat CSAT comments as personal data and keep raw exports inside the approved support environment.
- Use read-only access for the support MCP server and never grant write scope for this review.
- Remove names, email addresses, order numbers, and account identifiers from quotes and screenshots.
- Do not send raw tickets to an unapproved model, public notebook, or external dashboard.
- Keep the sample small and purpose-bound, and delete temporary exports after the report is accepted.
- Do not use the review to rank, discipline, or evaluate individual agents.

## Pitfalls

- A small sample can make one loud theme look larger than it is, so show the sample size beside every percentage.
- CSAT is often collected after an easy resolution, which biases the score upward and hides hard cases.
- One ticket can carry several themes, so define whether counts are per primary theme or per mention.
- Time zone mistakes shift first-response and resolution times across the period boundary.
- A drop in volume can change the mix and move CSAT without any change in quality.
- A backlog action without an owner or evidence anchor rarely gets done.
- Promising a product fix in a support report creates expectations the team cannot meet.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review support quality for a fictional team in week 47 of 2026.
- **Input:** Period 2026-11-16 to 2026-11-22; previous period 2026-11-09 to 2026-11-15; team "Northwind Support"; CSAT export plus 20 sampled negative ratings; sample cap 25.
- **Prompt:**

```text
Produce qos-report.md with theme counts, the period delta, and a five-item action backlog. Keep customer names out of the report and do not change any ticket.
```

- **Expected result:**

```text
qos-report.md (example data)
Period: 2026-11-16 to 2026-11-22, compared with 2026-11-09 to 2026-11-15
Aggregate CSAT: 4.2 to 4.0, delta -0.2, volume 1,840 to 1,910 ratings
Sample: 20 negative ratings out of 146 negative ratings in the period
| Theme | Definition | Share of sample |
| Wait time | first reply or resolution slower than expected | 40% |
| Product bug | reproducible defect or error message | 35% |
| Tone | customer felt rushed or dismissed | 15% |
| Policy confusion | refund or return rule unclear | 10% |
Hypothesis: wait-time complaints cluster on Friday afternoon, based on ticket timestamps, not proven as a cause.
action_backlog.csv (example data)
| Priority | Action | Owner suggestion | Evidence |
| P1 | Add Friday afternoon coverage for the billing queue | Support lead | 5 redacted tickets |
| P2 | Publish a billing-delay help-center article | Docs team | 3 redacted tickets |
| P3 | Reproduce the checkout error in the sample | Product team | 4 redacted tickets |
| P4 | Review the refund wording with policy owner | Support lead | 2 redacted tickets |
| P5 | Add a short empathy phrase to the billing macro | Support enablement | 2 redacted tickets |
Note: customer names removed; no ticket was updated.
```

### Example 2 (Example data (self-written))

- **Task:** Analyze CSAT trends when the request has no period.
- **Input:** User message: "Analyze CSAT trends for the support team." No start date, end date, team filter, or metric set.
- **Prompt:**

```text
Analyze CSAT trends and tell me what to fix.
```

- **Expected result:**

```text
Stop: no query was run because the period is missing.
Missing fields: period_start, period_end, team or inbox filter, and metric set.
Suggested default: the last complete seven days, compared with the seven days before, with CSAT and first-response time.
Draft outline created: aggregate delta, negative-rating sample cap of 20, theme list, and a placeholder action backlog.
Next step: confirm the default period or provide explicit dates and the team filter.
Note: no support MCP tool was called and no ticket data was read.
```

## Sources

- https://developer.zendesk.com/api-reference/ticketing/ticket-management/satisfaction_ratings/
- https://github.com/reminia/zendesk-mcp-server
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/intercom
