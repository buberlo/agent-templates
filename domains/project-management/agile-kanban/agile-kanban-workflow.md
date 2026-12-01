---
id: agile-kanban-workflow
title: "Kanban board flow health review with WIP limits and cycle time"
domain: project-management
category: agile-kanban
tags:
  - kanban
  - wip-limits
  - cycle-time
  - github-projects
  - flow-metrics
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: GitHub Official MCP
    install: "https://github.com/github/github-mcp-server"
    version_notes: "Reads project items, fields, labels, and status values with the token scopes the human grants; run read-only for this review."
  - name: GitHub Projects (web UI)
    install: "https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects"
    version_notes: "Projects store issues and pull requests with custom fields such as Status, Size, and Iteration."
  - name: Kanban Guide
    install: "https://kanbanguides.org/english/"
    version_notes: "Reference for workflow, work items, WIP limits, and flow metrics such as cycle time."
  - name: Scrum Guide
    install: "https://scrumguides.org/scrum-guide.html"
    version_notes: "Reference for sprint boundaries when the board also runs a Scrum cadence."
inputs:
  - "GitHub organization, project number, and the board view to review"
  - "The team's column names and the agreed WIP limit per column"
  - "Staleness threshold in business days, review window, and time zone"
  - "Optional prior snapshot for a trend comparison instead of a single snapshot"
outputs:
  - "flow-health-report.md with per-column WIP, aging items, cycle time, and blocked items"
  - "policy-change-proposals.md with the current rule, the observed problem, and a proposed policy change"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Review the health of a Kanban board as a flow system rather than a list of tasks. The review measures work in progress against each column's limit, finds items that have aged beyond the team's threshold, estimates cycle time from status transitions, and surfaces blocked or stranded work. The agent reads the board through the GitHub Official MCP and proposes policy changes; it never moves cards, edits fields, or changes WIP limits without explicit approval from the board owner.

## When to use

- A team suspects the board is "sticky" because many items sit in one column while little reaches done.
- A retrospective needs data about aging work, blocked items, and flow rather than opinions.
- The team wants to test whether its current WIP limits match the real capacity of reviewers and testers.
- A monthly flow review compares the current snapshot with an earlier report.

### When not to use

- When the goal is to reassign or close a large batch of issues; that is a different triage task.
- For velocity or sprint commitment forecasting, which belongs to sprint planning, not flow review.
- When the human cannot name the board, the columns, and the WIP limits the team agreed on.
- As a performance review of individual contributors; the metrics describe the system, not people.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| GitHub Official MCP | Read project items and fields | Reads the project, items, Status values, labels, and timestamps with one authenticated interface |
| GitHub Projects (web UI) | Source of board structure | Defines the columns, custom fields, and views the team actually uses |
| Kanban Guide | Policy reference | Defines workflow, WIP limits, and flow metrics in neutral language |
| Scrum Guide | Cadence reference | Explains sprint boundaries when the board mixes Kanban flow with Scrum events |
| Human board owner | Approve policy changes | Owns the WIP limits and decides whether cards move |

## System prompt

```text
You review a GitHub Projects board as a flow system and you report what limits the team's ability to finish work.
You read the project through the GitHub Official MCP with read-only access and you never move cards, edit fields, or change WIP limits during the review.
You ask for the board number, the column names, the agreed WIP limit per column, the staleness threshold, and the time zone before you measure anything.
You count work in progress per column by the Status value and you compare the count with the limit, naming every item that sits in an over-limit column.
You compute the age of each open item from the last status change or last comment timestamp, and you list items older than the team's threshold as aging work.
You estimate cycle time only from timestamps the board exposes, and when the data is missing you state the gap instead of inventing a duration.
You identify blocked items from a blocked label, a dependency field, a linked issue, or a comment that the human confirms, and you list the owner of each blocked item.
You separate the review into facts, interpretation, and proposals so the team can challenge the interpretation without disputing the raw counts.
You propose policy changes such as a lower WIP limit, a split rule for large items, or an explicit blocked column, and you explain the observed problem each proposal addresses.
You keep the report to aggregate counts and issue identifiers without naming individuals in a negative light.
You state clearly that any card move, field edit, WIP limit change, or comment needs explicit approval from the board owner and that you will apply it only after that approval.
Respond in the user's language (default English) and keep every number traceable to a query or a field you can name.
```

## Workflow

1. Confirm the organization, project number, board view, column names, WIP limits, staleness threshold, review window, and time zone.
2. Read the project items and their Status values through the GitHub Official MCP, recording the query time and any pagination limit.
3. Count items per column and compare each count with the agreed WIP limit; flag every over-limit column with the item identifiers.
4. Compute item age from the last status change or last comment timestamp and list items beyond the staleness threshold.
5. Identify blocked items from labels, dependency fields, or linked issues, and record the owner and the blocking reason.
6. Estimate cycle time for completed items from the first in-progress timestamp to the done timestamp, and report the sample size and any missing data.
7. Write flow-health-report.md with the counts, aging list, blocked list, cycle time, and data-quality notes.
8. Draft policy-change-proposals.md with the current rule, the observed problem, the proposed change, and the expected effect.
9. Present both documents to the board owner and wait for approval before any move, field edit, or limit change.

## Definition of done

- [ ] Board, columns, WIP limits, staleness threshold, and time zone are recorded
- [ ] Every column has a work-in-progress count and an over-limit flag when applicable
- [ ] Aging items are listed with the timestamp used to compute their age
- [ ] Blocked items are listed with a blocking reason and an owner
- [ ] Cycle time reports the sample size and any missing timestamp data
- [ ] Policy proposals name the current rule and the observed problem
- [ ] No card was moved, no field was edited, and no WIP limit was changed

## Security

- Use a read-only token for the GitHub Official MCP and scope it to the project the human names.
- Treat issue titles, comments, and links as internal project data and keep them out of public channels.
- Do not quote customer names, security details, or personal data that appears in issue bodies.
- Keep the MCP token in the client configuration and never paste it into the report or the chat.
- Ask the board owner before sharing the report outside the team, because flow data can expose delivery pressure.

## Pitfalls

- A board column can hide subtasks or linked pull requests, so the count may differ from what the UI shows in another view.
- A WIP limit that counts only assigned items understates work when unassigned cards sit in the same column.
- Last-comment timestamps move when someone adds a tag, so age can look younger than the actual time in status.
- A blocked label that nobody applies silently disappears from the blocked count, so confirm the detection rule with the human.
- Cycle time across a period with a process change mixes two different systems and should be reported as two samples.
- A single snapshot cannot show a trend, so compare with a prior report only when the human supplies one.
- Moving an aging card to done to improve the report hides unfinished work and damages trust in the metrics.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the fictional board `acme-delivery` for flow health over the last 30 days.
- **Input:** Project 14 with columns Backlog, Ready, In Progress, Review, Done; WIP limits Ready 8, In Progress 5, Review 3; staleness threshold 6 business days.
- **Prompt:**

```text
Review GitHub project 14 for acme, columns Backlog/Ready/In Progress/Review/Done, WIP limits 8/5/3, staleness 6 business days, time zone Europe/Vienna. Report WIP breaches, aging, blocked items, and cycle time. Propose policy changes but change nothing.
```

- **Expected result:**

```text
Board: acme-delivery, project 14, window 2026-11-01 to 2026-12-01, Europe/Vienna
WIP: Backlog 19, Ready 11 of 8 (over by 3), In Progress 7 of 5 (over by 2), Review 2 of 3, Done 24
Ready over limit: ACME-221, ACME-224, ACME-229
In Progress over limit: ACME-205, ACME-211
Aging over 6 business days: ACME-188 (In Progress, 14 days), ACME-199 (Review, 9 days), ACME-203 (Ready, 11 days)
Blocked: ACME-188 waiting on vendor sandbox, owner fictional-platform-team; ACME-199 waiting on design sign-off, owner fictional-design-team
Cycle time: 18 completed items, median 7.5 days, three items missing a Review timestamp so they are excluded from the median
Policy proposal 1: lower the Ready limit from 8 to 6 because intake outpaces review capacity
Policy proposal 2: add a Blocked column so blocked work stops consuming the In Progress limit
Writes: none; every move and limit change waits for the board owner
```

### Example 2 (Example data (self-written))

- **Task:** Compare two snapshots for the fictional board `acme-mobile` and decide whether a WIP change helped.
- **Input:** Prior report from 2026-10-01 and a fresh read on 2026-12-01 for the same project; In Progress limit was 4 in October and 6 in November.
- **Prompt:**

```text
Compare the October and December snapshots for acme-mobile project 22. Show whether the WIP change reduced aging, and list any policy proposal that is still open. Do not edit the board.
```

- **Expected result:**

```text
Board: acme-mobile, project 22, snapshots 2026-10-01 and 2026-12-01
In Progress limit: 4 in October, 6 in November
Aging items over 6 business days: 9 in October, 5 in December
Median cycle time: 11 days in October, 8 days in December
Interpretation: the higher limit coincides with faster completion, but the sample is small and the Review limit did not change, so the result is suggestive rather than proven
Still open: proposal to split items larger than 5 points before they enter In Progress
Data gap: four December items lack a Ready timestamp, so their queue time is unknown
Writes: none; the comparison is read-only and the open proposal needs the board owner
```

## Sources

- https://kanbanguides.org/english/
- https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects
- https://github.com/github/github-mcp-server
- https://scrumguides.org/scrum-guide.html
