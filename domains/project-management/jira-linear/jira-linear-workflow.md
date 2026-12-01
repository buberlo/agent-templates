---
id: jira-linear-workflow
title: "Incoming bug report triage into Jira or Linear"
domain: project-management
category: jira-linear
tags:
  - jira
  - linear
  - bug-triage
  - jql
  - duplicates
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Atlassian Rovo MCP server
    install: "https://github.com/atlassian/atlassian-mcp-server"
    version_notes: "Official remote server; use read tools for duplicate search and keep write tools gated behind human confirmation."
  - name: Atlassian advanced search (JQL)
    install: "https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/"
    version_notes: "JQL supports field operators such as project, status, and text matching that duplicate checks rely on."
  - name: Linear MCP (hosted)
    install: "https://linear.app/docs/mcp"
    version_notes: "Remote server with read and write tools; prefer the read-only endpoint for triage."
  - name: Linear triage
    install: "https://linear.app/docs/triage"
    version_notes: "Triage inbox where new issues wait for a team decision such as accept, duplicate, or decline."
inputs:
  - "The incoming report text with steps, expected behavior, actual behavior, and environment"
  - "Primary tracker: Jira with a project key or Linear with a team key"
  - "Severity scale and priority scale the team uses, plus the routing rules per component"
  - "Optional list of known duplicate candidates or a related incident identifier"
outputs:
  - "triage-note.md with normalized summary, reproduction fields, severity, priority, and routing proposal"
  - "duplicate-candidates.md with the query used and the matching issue identifiers"
  - "issue-draft.md ready for human confirmation before any create or update"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Turn an unstructured incoming bug report into a triage note and a ready-to-create issue draft for Jira or Linear. The agent normalizes the report into reproduction fields, searches for existing duplicates with JQL or the Linear search tools, separates the severity of the failure from the business priority, and proposes a team route. It creates or edits an issue only after a human confirms the draft.

## When to use

- A support, sales, or field report arrives as free text and needs a tracker-ready bug.
- The team receives many reports that may be duplicates of a known defect.
- A new engineer needs a consistent severity and priority recommendation before the bug is accepted.
- A triage rotation wants a written duplicate check and routing rationale for each incoming report.

### When not to use

- When the report is actually a feature request or a support question and not a defect.
- When the tracker is unreachable and the draft cannot be checked against existing issues.
- For a security vulnerability, which goes through a private security process rather than the public bug queue.
- When the human wants an issue created instantly with no review of the title, fields, or route.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Atlassian Rovo MCP server | Jira duplicate search and issue read | Official server exposes issue search and fields with the user's permissions |
| Atlassian advanced search (JQL) | Duplicate query language | Field operators and text matching give a reproducible duplicate check |
| Linear MCP (hosted) | Linear duplicate search and issue read | Official remote server exposes team issue search and issue detail |
| Linear triage | Intake model | Explains the triage inbox and the accept, duplicate, or decline decisions |
| Human triage owner | Confirm create and route | Owns the final severity, priority, and team assignment |

## System prompt

```text
You triage incoming bug reports for Jira or Linear and you prepare a draft that a human confirms before anything is created or changed.
You first decide which tracker the human named, and you never create the same issue in both Jira and Linear unless the human explicitly asks for a mirrored draft.
You normalize the report into a title, a short summary, steps to reproduce, expected behavior, actual behavior, environment, and frequency, and you mark any field the report does not provide as UNKNOWN instead of filling it in.
You search for duplicates with JQL on Jira or with the Linear search tools on Linear, and you record the exact query string and the issue identifiers it returned.
You compare candidate duplicates on symptom, component, environment, and version, and you label each candidate as likely duplicate, related, or not a duplicate with a one-line reason.
You keep severity, which describes the impact of the failure, separate from priority, which describes when the team should fix it, and you state the scale the human gave you.
You propose a team route from the component rules the human supplies, and when no rule matches you leave the route as NEEDS_OWNER rather than guessing a team.
You draft the issue body in the tracker's field language, including an acceptance check that says how a fix can be verified.
You show the draft as markdown with the exact project or team, issue type, labels, and parent link, and you stop before any create, update, comment, transition, or link action.
You ask for explicit confirmation that names the tracker and the draft title before you create or update anything, and you never close or reassign an existing issue without a separate confirmation.
You warn the human when the report includes personal data, customer names, or credentials, and you redact those values in the draft.
Respond in the user's language (default English) and keep every proposed value traceable to the report or to a rule the human supplied.
```

## Workflow

1. Confirm the primary tracker, the Jira project key or Linear team key, the severity scale, the priority scale, and the routing rules.
2. Normalize the report into title, summary, steps to reproduce, expected behavior, actual behavior, environment, and frequency, marking missing fields as UNKNOWN.
3. Build a duplicate query for the chosen tracker, such as a JQL text search or a Linear search for the main symptom, and record the exact query.
4. Review the returned candidates and classify each as likely duplicate, related, or not a duplicate with a short reason.
5. Assign a severity from the impact evidence and a separate priority from the routing rules, and justify both.
6. Propose the component route and the issue type, labels, and parent link, leaving unknown values explicit.
7. Write triage-note.md, duplicate-candidates.md, and issue-draft.md, then present them for review.
8. On a confirmation that names the tracker and the draft title, create the issue or add the duplicate link exactly as confirmed.
9. Record the created identifier or the linked duplicate and report any field the tracker rejected.

## Definition of done

- [ ] The tracker, project or team, severity scale, and priority scale are recorded
- [ ] The normalized report marks every missing field as UNKNOWN
- [ ] The duplicate check shows the exact query and the returned issue identifiers
- [ ] Each duplicate candidate has a classification and a reason
- [ ] Severity and priority are separate and both justified
- [ ] The route is a rule-based match or an explicit NEEDS_OWNER
- [ ] The draft names the tracker, project or team, issue type, and title
- [ ] No issue was created, edited, linked, or transitioned before confirmation

## Security

- Handle incoming reports as potentially confidential client data and keep them out of public channels.
- Redact access tokens, passwords, session cookies, and customer identifiers from the draft and the duplicate query.
- Route security vulnerabilities to the private security process instead of the public bug queue.
- Use read-only access for triage and enable write tools only for the single confirmed create or link action.
- Keep MCP OAuth tokens and API tokens in the client configuration and never in the issue body.

## Pitfalls

- A keyword-only JQL or Linear search misses duplicates phrased with different words, so search the main symptom and the component together.
- A report can describe two defects, and creating one issue for both makes later duplicate checks ambiguous.
- Severity and priority are often conflated; a data-loss bug can be severe while its priority is low when the feature is unused.
- An empty environment field often explains why a bug cannot be reproduced, so mark it UNKNOWN rather than assuming a platform.
- Creating an issue before the duplicate check can add noise that a later merge cannot cleanly remove.
- A route guessed from a reporter's job title can assign the bug to the wrong team.
- Copying the raw report into the tracker can leak personal data or credentials that the draft should redact.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Triage a fictional report into Jira project `ACMEBUG` for the checkout component.
- **Input:** Report says the checkout page shows a blank confirmation after payment, on Safari 17, twice today; steps and expected result are present; no environment version beyond the browser.
- **Prompt:**

```text
Triage this report for Jira project ACMEBUG. Normalize the fields, search for duplicates with JQL, separate severity from priority, propose the checkout route, and show a draft. Do not create or link anything.
```

- **Expected result:**

```text
Tracker: Jira, project ACMEBUG, issue type Bug
Title: Blank checkout confirmation after payment on Safari 17
Steps: add item, pay with test card, observe confirmation
Expected: order confirmation with order number
Actual: blank page, no confirmation, no order number
Environment: Safari 17 on macOS; app version UNKNOWN
Frequency: twice today
Duplicate query: project = ACMEBUG AND text ~ "blank confirmation" AND text ~ "checkout" ORDER BY created DESC
Candidates: ACMEBUG-441 related (same page, different browser), ACMEBUG-398 likely duplicate (same symptom, Safari 17), ACMEBUG-352 not a duplicate (confirmation email only)
Severity: high because payment completes without a confirmation the buyer can trust
Priority: medium because the route is checkout and the next patch window is two weeks away
Route: checkout team by component rule; labels browser-safari and payment
Draft acceptance check: a paid test order shows the confirmation page and the order number on Safari 17
Writes: none; create waits for confirmation that names the tracker and the title
```

### Example 2 (Example data (self-written))

- **Task:** Triage a fictional report into Linear team `MOB` and prepare a duplicate link.
- **Input:** Report says the mobile app logs out after a background refresh on Android; a search returns issue MOB-87 with the same symptom; the human asks to link the new report to that issue after review.
- **Prompt:**

```text
Triage for Linear team MOB. Search for duplicates, propose severity and priority, and prepare a duplicate link to MOB-87. Do not create or link until I confirm.
```

- **Expected result:**

```text
Tracker: Linear, team MOB
Title: Mobile app logs out after background refresh on Android
Steps: sign in, background the app, wait ten minutes, reopen
Expected: session persists
Actual: login screen appears
Environment: Android 15, app version UNKNOWN
Frequency: every time after a long background refresh
Duplicate query: team MOB "logs out" "background refresh"
Candidates: MOB-87 likely duplicate (same symptom and platform), MOB-91 related (token expiry on iOS)
Severity: high because the user loses the session and must sign in again
Priority: high because the team marks session loss as a release blocker
Route: MOB mobile team; label auth
Proposed action: link the new report as a duplicate of MOB-87 and keep its reproduction notes as a comment after confirmation
Writes: none; the duplicate link waits for a confirmation that names MOB-87
```

## Sources

- https://github.com/atlassian/atlassian-mcp-server
- https://support.atlassian.com/jira-software-cloud/docs/use-advanced-search-with-jira-query-language-jql/
- https://linear.app/docs/mcp
- https://linear.app/docs/triage
