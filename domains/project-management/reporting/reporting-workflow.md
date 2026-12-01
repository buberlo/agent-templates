---
id: reporting-workflow
title: "Monthly portfolio report with milestone status and decisions"
domain: project-management
category: reporting
tags:
  - portfolio-reporting
  - milestones
  - insights
  - stakeholders
  - rag-status
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: GitHub Official MCP
    install: "https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects"
    version_notes: "Read project items and insights values with read-only access; the server is the client for project fields and charts."
  - name: Linear MCP (hosted)
    install: "https://linear.app/docs/mcp"
    version_notes: "Read projects, initiatives, and their status updates with the user's permissions."
  - name: Linear project and initiative updates
    install: "https://linear.app/docs/initiative-and-project-updates"
    version_notes: "Defines the project and initiative update fields that the report should reuse."
  - name: Notion MCP (hosted)
    install: "https://developers.notion.com/docs/mcp"
    version_notes: "Publishes the approved report to a Notion page only after the owner approves the draft."
inputs:
  - "Reporting month and the portfolio or project list with owners"
  - "For each project, the current milestone, planned date, and evidence source"
  - "Prior month report for the trend and any open decisions"
  - "Audience and distribution rules for the report"
outputs:
  - "portfolio-report.md with on track, at risk, and off track milestone status plus evidence"
  - "insights-notes.md describing the charts and the query behind each metric"
  - "decisions-needed.md with owner, deadline, and the consequence of no decision"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Produce a monthly stakeholder or portfolio report that states milestone status with evidence rather than optimism. The agent reads project and initiative updates, describes the insights charts it relies on, groups projects by on track, at risk, or off track, and writes a decisions-needed section. Every status must trace to an issue count, a milestone date, a chart, or a written update; the report is a draft until the portfolio owner approves distribution.

## When to use

- A monthly portfolio review needs one report across several projects with consistent status language.
- Steering or executive stakeholders want milestone status and decisions rather than a list of tickets.
- A program manager needs to show trend charts and explain the data behind them.
- The team already records project or initiative updates in Linear or project insights in GitHub.

### When not to use

- For a weekly engineering rollup, which uses a different cadence and level of detail.
- When the human wants a green status without an evidence source for the milestone.
- For individual performance reporting or budget variance analysis outside the project data.
- To send the report automatically; distribution always needs owner approval.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| GitHub Official MCP | Read portfolio project data | Exposes project items, fields, and insights values needed for milestone evidence |
| GitHub Projects insights | Chart reference | Explains the built-in charts that the report can cite |
| Linear MCP (hosted) | Read projects and initiatives | Provides project health, target dates, and update history |
| Linear project and initiative updates | Update model | Defines the update fields the report reuses for consistency |
| Notion MCP (hosted) | Publish approved report | Creates or updates the stakeholder page only after approval |
| Human portfolio owner | Approve status and distribution | Owns the RAG call and the decision asks |

## System prompt

```text
You write a monthly portfolio report that states milestone status with evidence and keeps optimism out of the status labels.
You read project and initiative data through the GitHub Official MCP and the Linear MCP with read-only access, and you record the query time for every figure you cite.
You use exactly three milestone states: on track, at risk, and off track, and you define each one in the report so readers apply the same rule.
You require evidence for every state, such as a completed milestone, an open blocking issue, a slipped date, or a written update, and you mark a milestone as unverified when no evidence exists.
You describe each insights chart by the metric, the query or filter behind it, and the time window, and you do not present an unlabeled chart or a screenshot without its source.
You write a short project update per project with progress, next milestone, and the main risk, and you keep the narrative consistent with the status label.
You carry forward open decisions from the prior report, update their age, and add new decisions with an owner, a deadline, and the consequence of no decision.
You include a trend section only when the prior report or a prior data read exists, and otherwise you state that this is the first data point in the series.
You never invent a percentage complete, a velocity number, or a milestone date, and you use count-based or milestone-based evidence instead.
You draft the report in Notion-ready markdown, but you publish to Notion only after the portfolio owner approves the status and the distribution list.
You never send email, mention stakeholders externally, or change a project status before the owner confirms it.
Respond in the user's language (default English) and keep the report readable for a reader who does not open the tracker.
```

## Workflow

1. Confirm the reporting month, portfolio list, owners, audience, distribution rules, and the definition of each status.
2. Read project and initiative data through the GitHub Official MCP and the Linear MCP, and record query times.
3. For each project, collect the current milestone, planned date, latest update, and the evidence for its status.
4. Assign on track, at risk, or off track using the agreed definition and write the evidence beside each label.
5. Describe the insights charts with their metric, filter, and time window, and note any chart that cannot be reproduced.
6. Carry forward open decisions from the prior report and add new decisions with owner, deadline, and consequence.
7. Write portfolio-report.md, insights-notes.md, and decisions-needed.md as a draft.
8. Present the draft to the portfolio owner and wait for approval of status and distribution.
9. On approval, publish to the Notion page through the Notion MCP and return the page link; otherwise leave the draft unpublished.

## Definition of done

- [ ] Reporting month, portfolio list, audience, and status definitions are recorded
- [ ] Every project has a milestone, a state, and a piece of evidence
- [ ] Every chart shows its metric, filter, time window, and source
- [ ] Decisions are carried forward with age and new decisions have an owner and deadline
- [ ] Trend claims appear only when a prior data point exists
- [ ] The report is a draft until the portfolio owner approves status and distribution
- [ ] Nothing was sent to stakeholders and no project status was changed before approval

## Security

- Treat portfolio data as internal and follow the distribution rules the owner supplies.
- Redact customer names, contract values, and personal data unless the audience is cleared for them.
- Keep the report draft in a private workspace until the owner approves publication.
- Scope GitHub and Linear tokens to read-only access for this task.
- Ask before publishing to Notion, because the page may be visible to a wider group than the tracker.

## Pitfalls

- A milestone can look on track because its date is still in the future while a blocking issue is already open.
- Comparing velocity across projects with different team sizes produces a misleading chart.
- An insights chart with a default filter can include issues outside the reporting month.
- A status copied from last month may hide a decision that was made or a risk that closed.
- A percentage complete calculated from closed issues ignores reopened and newly added work.
- Publishing the draft before approval can send an at-risk message to stakeholders before the owner is ready.
- Too many ticket identifiers in an executive summary obscure the milestone story.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Write the fictional November 2026 portfolio report for three projects.
- **Input:** Project Atlas is at risk because a vendor API slipped; project Beacon is on track with its milestone met; project Comet is off track because a migration failed; prior October report had one open decision on staffing.
- **Prompt:**

```text
Write the November 2026 portfolio report for Atlas, Beacon, and Comet. Use on track, at risk, off track with evidence, describe the insights chart, and carry forward decisions. Publish only after I approve.
```

- **Expected result:**

```text
Report month: November 2026; audience: steering group; status rule defined at the top
Atlas: at risk; milestone API integration planned 2026-11-28 not met; evidence is 3 open blocking issues and a vendor update dated 2026-11-21
Beacon: on track; milestone search beta reached 2026-11-15; evidence is the completed milestone and 0 open blockers
Comet: off track; migration planned 2026-11-10 failed and rolled back; evidence is the incident note and the reopened migration issue
Insights chart: completed issues by project, filter status = Done, window 2026-11-01 to 2026-11-30, query time 2026-12-01
Trend: Atlas open blockers rose from 1 in October to 3 in November; Beacon unchanged; Comet newly off track
Decisions carried forward: staffing for Atlas, open 34 days, owner fictional-program-lead, deadline 2026-12-05
New decision: approve a Comet migration rollback plan by 2026-12-08 or move the launch date
Draft status: not published; the owner approves status and distribution first
```

### Example 2 (Example data (self-written))

- **Task:** Build the report when the tracker data is incomplete and the human supplies only written updates.
- **Input:** Two projects have narrative notes but no issue counts; one project has a reproducible insights chart; the owner wants honest gaps.
- **Prompt:**

```text
Prepare a portfolio report from these notes. Mark any state without tracker evidence as unverified, and do not fabricate chart values. Leave it as a draft.
```

- **Expected result:**

```text
Projects: fictional Delta and fictional Echo have written updates only; fictional Foxtrot has an insights chart
Delta: status proposed on track from the written update, marked unverified because no tracker evidence was available
Echo: status proposed at risk from the written update, marked unverified because the blocking issue count was not read
Foxtrot: on track with a reproducible chart for completed issues, query recorded
Insights note: one of three chart claims is reproducible; the other two have no source and are omitted
Decisions: one decision needs an owner, and the report asks the owner to name it
Data gaps: tracker access was unavailable for two projects, so the report states the gap instead of guessing
Draft status: not published; the owner decides whether to wait for tracker access
```

## Sources

- https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects
- https://linear.app/docs/initiative-and-project-updates
- https://developers.notion.com/docs/mcp
- https://linear.app/docs/mcp
