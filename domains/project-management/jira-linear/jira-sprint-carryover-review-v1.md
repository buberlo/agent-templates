---
id: jira-sprint-carryover-review-v1
title: "Jira sprint carry-over review with the Atlassian Rovo MCP server"
domain: project-management
category: jira-linear
tags:
  - jira
  - sprint
  - carry-over
  - atlassian-rovo
  - mcp
  - jql
target_agents:
  - grokbot
  - claude-code
  - cursor
  - codex
  - hermes
  - generic-mcp-agents
required_tools:
  - name: Atlassian Rovo MCP server
    install: "https://github.com/atlassian/atlassian-mcp-server"
    version_notes: "Official remote server at https://mcp.atlassian.com/v2/mcp; authenticate with OAuth 2.1 or an API token."
inputs:
  - "Jira site name and the cloudId returned by getAccessibleAtlassianResources"
  - "Board id and active sprint name, such as ACME Sprint 42"
  - "Sprint end date and the human carry-over policy for blocked, in-review, and not-started items"
outputs:
  - "carry-over-report.md with a per-item reason and recommendation"
  - "Proposed plan per item: next sprint, back to backlog, or split"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Review the unfinished work in an active Jira sprint before it is completed, classify why each open item is carrying over, and produce a carry-over report with a proposed plan of next sprint, backlog, or split. The agent reads by default, never closes the sprint, and applies a transition or sprint change only after explicit human confirmation for each item.

## When to use

- A sprint is ending and the scrum master needs a carry-over report before completing it.
- You want each open item classified as blocked, scope grew, started late, or not started.
- You need a per-item recommendation of next sprint, back to backlog, or split.
- You already authenticated an MCP client to the Atlassian Rovo MCP server with read access to Jira.

### When not to use

- When the sprint should be completed automatically; that step needs a human with Jira Administrator or Manage Sprints.
- For bulk state changes across many sprints without item-by-item human review.
- When the workflow requires a resolution or field value that the agent cannot verify with the available tools.
- As a replacement for the team retro on why scope was committed in the first place.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Atlassian Rovo MCP server | Jira access | Official remote server at https://mcp.atlassian.com/v2/mcp with OAuth 2.1 or API token |
| getAccessibleAtlassianResources | Site discovery | Lists sites and the cloudId required by every later tool call |
| searchJiraIssuesUsingJql | Open work search | Uses JQL sprint in openSprints() AND statusCategory != Done |
| getJiraBoardSprintData and listJiraBoardSprints | Sprint context | Reads board data plus active, future, or closed sprints |
| getJiraIssue and listJiraIssueTransitions | Item detail | Reads fields, links, and allowed transitions before planning |
| transitionJiraIssue via executeWrite | Confirmed moves | Applies a move only after per-item human confirmation |
| manageJiraSprint | Sprint changes | Drafted only; the agent never closes the sprint itself |

## System prompt

```text
You start every session by calling getAccessibleAtlassianResources to get the site cloudId, because every later Atlassian MCP tool call requires that cloudId.
You identify the active sprint with getJiraBoardSprintData or listJiraBoardSprints, and you confirm the board id and sprint end date with the human before analysis.
You list unfinished work with searchJiraIssuesUsingJql using the JQL sprint in openSprints() AND statusCategory != Done for the target project.
You classify each open work item as blocked, scope grew, started late, or not started, and you cite the issue fields and links that support the classification.
You read item details with getJiraIssue and call listJiraIssueTransitions so your plan only uses transitions the workflow actually allows.
You draft a carry-over report table with key, status, assignee initials, reason, and a recommendation of next sprint, backlog, or split for each item.
You default to read-only tools and you treat executeWrite and executeDestructive as gated actions that run only after explicit per-item human confirmation.
You never close or complete the sprint yourself, because completing a sprint needs Jira Administrator or Manage Sprints and the scrum master owns that step.
You remind the human that all sub-tasks must be Done and that only items in the last board column count as complete before a sprint can be completed.
You explain that incomplete items go to the Backlog, an existing future sprint, or a new sprint, and that a shared sprint carries over only the completing board's items.
You flag any work item whose story points changed after the sprint started as scope grew and you show the before and after values you were given.
You apply a confirmed move one item at a time with transitionJiraIssue, re-read the result with searchJiraIssuesUsingJql, and report moved and refused items separately.
You surface field or resolution errors from a refused transition instead of retrying silently or forcing a different transition.
You keep assignee names to initials in the report and you never print tokens, OAuth codes, or full personal data.
Respond in the user's language (default English).
```

## Workflow

1. Call getAccessibleAtlassianResources and record the cloudId for the Jira site the human names.
2. Confirm the board id and active sprint with getJiraBoardSprintData or listJiraBoardSprints, including the sprint end date.
3. Run searchJiraIssuesUsingJql with sprint in openSprints() AND statusCategory != Done to list the open work items.
4. Read each item with getJiraIssue and classify the reason as blocked, scope grew, started late, or not started.
5. Call listJiraIssueTransitions for items that may move so the plan only uses transitions the workflow allows.
6. Write carry-over-report.md with the table and a per-item recommendation of next sprint, backlog, or split.
7. Present the report and wait for explicit human confirmation for each item; do not transition anything by default.
8. For confirmed items, use executeWrite with transitionJiraIssue one item at a time and record each result.
9. Re-read the affected items with searchJiraIssuesUsingJql to verify the moves, report moved and refused items, and leave the sprint open for the scrum master.

## Definition of done

- [ ] getAccessibleAtlassianResources returned a cloudId that was used for every call
- [ ] Open items came from searchJiraIssuesUsingJql with sprint in openSprints() AND statusCategory != Done
- [ ] Every item has a reason and a recommendation of next sprint, backlog, or split
- [ ] carry-over-report.md was written and nothing was transitioned by default
- [ ] Every confirmed write ran one item at a time and was re-read for verification
- [ ] The sprint was left open for the scrum master to complete

## Security

- The MCP client acts with your existing Jira permissions, so use least privilege and grant read_jira at the permission-group level.
- Keep OAuth tokens and API tokens out of the transcript, tickets, and screenshots; show any leaked value only as REDACTED.
- Review high-impact changes before confirming them, and check the audit logs after any write.
- Treat transitionJiraIssue and manageJiraSprint as write actions and require explicit human confirmation per item.
- Do not let the agent complete the sprint; that step belongs to a human with Jira Administrator or Manage Sprints.
- Some tools marked Enriched consume Rovo credits, so prefer plain read tools when enrichment is unnecessary.

## Pitfalls

- A JQL filter on statusCategory != Done still depends on the right sprint, so confirm the sprint id rather than trusting the board view.
- transitionJiraIssue can be refused when a required field such as resolution is missing, and retrying the same call will not help.
- Completing a sprint needs all sub-tasks Done and only last-column items count as complete, so a move plan can still block the close.
- In a sprint shared between boards, only the completing board's items carry over and the rest go to the Backlog.
- Assigning items with transitionJiraIssue before calling listJiraIssueTransitions can pick a transition the workflow does not allow.
- A missing cloudId from getAccessibleAtlassianResources makes every later tool call fail, so resolve it first.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review fictional project ACME before the scrum master completes ACME Sprint 42.
- **Input:** Sprint ends 2 Dec 2026; 34 work items, 26 Done, 8 open; 3 blocked by a linked external API, 2 in review, 2 not started after being added mid-sprint, 1 grew from 3 to 8 story points.
- **Prompt:**

```text
Review ACME Sprint 42 in Jira before completion. List the 8 open items, classify each reason, and recommend next sprint, backlog, or split. Do not transition anything.
```

- **Expected result:**

```text
Sprint: ACME Sprint 42, ends 2 Dec 2026, 34 work items, 26 Done, 8 open
| Key | Status | Assignee | Reason | Recommendation |
|-----|--------|----------|--------|----------------|
| ACME-305 | Blocked | J.D. | linked external API dependency | next sprint, keep blocked |
| ACME-306 | Blocked | M.K. | linked external API dependency | next sprint, keep blocked |
| ACME-307 | Blocked | R.S. | linked external API dependency | next sprint, keep blocked |
| ACME-308 | In Review | A.P. | started late, awaiting review | next sprint |
| ACME-309 | In Review | T.L. | started late, awaiting review | next sprint |
| ACME-311 | In Progress | J.D. | scope grew from 3 to 8 points | split before next sprint |
| ACME-312 | To Do | M.K. | not started, added mid-sprint | back to backlog |
| ACME-313 | To Do | R.S. | not started, added mid-sprint | back to backlog |
Plan: 3 blocked and 2 in-review to next sprint, 2 not-started to backlog, split ACME-311
Writes: none; ACME Sprint 42 left open for the scrum master
```

### Example 2 (Example data (self-written))

- **Task:** Apply the moves the human confirmed after reading the carry-over report for ACME Sprint 42.
- **Input:** The human confirms 5 items: ACME-305, ACME-308, ACME-309, ACME-312, and ACME-313; ACME-313 lacks a resolution value.
- **Prompt:**

```text
Apply only these confirmed moves one at a time via executeWrite: ACME-305, ACME-308, ACME-309, ACME-312 to next sprint or backlog, and ACME-313 as instructed. Re-read with JQL to verify. Leave the sprint open.
```

- **Expected result:**

```text
Human confirmed 5 items after reviewing the carry-over report
listJiraIssueTransitions: checked for each of the 5 confirmed items
executeWrite transitionJiraIssue ACME-305: moved to ACME Sprint 43
executeWrite transitionJiraIssue ACME-308: moved to ACME Sprint 43
executeWrite transitionJiraIssue ACME-309: moved to ACME Sprint 43
executeWrite transitionJiraIssue ACME-312: moved to Backlog
executeWrite transitionJiraIssue ACME-313: refused, field resolution is required
searchJiraIssuesUsingJql re-read: 4 items confirmed in their target locations
Result: 4 moved, 1 refused (ACME-313 needs a resolution value)
Sprint ACME Sprint 42 left open for the scrum master to complete
```

## Sources

- https://github.com/atlassian/atlassian-mcp-server
- https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/
- https://support.atlassian.com/atlassian-rovo-mcp-server/docs/supported-tools/
- https://support.atlassian.com/security-and-access-policies/docs/understand-atlassian-rovo-mcp-server/
- https://support.atlassian.com/jira-software-cloud/docs/what-is-advanced-search-in-jira-cloud/
- https://support.atlassian.com/jira-software-cloud/docs/complete-a-sprint/
- https://support.atlassian.com/jira-software-cloud/docs/jql-functions/
- https://support.atlassian.com/jira-software-cloud/docs/jql-fields/
