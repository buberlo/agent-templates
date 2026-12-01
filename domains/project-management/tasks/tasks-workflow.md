---
id: tasks-workflow
title: "Personal task inbox triage and weekly review with Todoist"
domain: project-management
category: tasks
tags:
  - todoist
  - inbox
  - weekly-review
  - next-actions
  - gtd
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: todoist MCP (Hermes-Catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/todoist"
    version_notes: "Reads and writes Todoist tasks and projects; keep write tools disabled until the human approves the change list."
  - name: Todoist API v1
    install: "https://developer.todoist.com/api/v1/"
    version_notes: "Documents tasks, projects, labels, priorities, and due dates used by the MCP server."
  - name: todoist-ai
    install: "https://github.com/Doist/todoist-ai"
    version_notes: "Assistant toolkit for Todoist; useful reference for task field semantics and natural-language capture."
inputs:
  - "Inbox items from Todoist plus any pasted notes or message fragments"
  - "The user's active projects, labels, and the time zone used for due dates"
  - "Working hours, review day, and any rules for priority or defer dates"
  - "Optional list of tasks the user already knows are overdue"
outputs:
  - "inbox-triage.md with each item clarified into a next action, project, and due date or a reason to drop or defer"
  - "weekly-review.md with a realistic plan for the coming week and a list of overdue cleanup proposals"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Run a personal task inbox triage and a weekly review with Todoist. The agent captures each inbox item as a candidate task, clarifies it into a concrete next action, assigns a project and label, proposes a realistic due date only when the source supports one, and prepares an overdue cleanup list. It never completes, deletes, or reschedules tasks on its own; every write waits for the user's approval of the change list.

## When to use

- The Todoist inbox has accumulated captures that were never clarified into next actions.
- A weekly review is due and the user wants a realistic plan rather than a longer list.
- Overdue tasks need a cleanup proposal that separates real commitments from stale captures.
- The user wants to batch several small captures into one review session.

### When not to use

- For team task boards or sprint work, which belong to a project management tracker.
- When the user wants the agent to complete tasks automatically based on keywords.
- For processing other people's task lists without their explicit permission.
- When the due date must reflect a contractual deadline that only a human can confirm.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| todoist MCP (Hermes-Catalog) | Read and write tasks | Provides inbox, project, label, priority, and due-date access through the catalog entry |
| Todoist API v1 | Field reference | Documents the task fields and due-date rules that the MCP server exposes |
| todoist-ai | Capture reference | Shows how natural-language captures map to Todoist fields |
| User | Approve every write | Owns priorities, commitments, and the final schedule |

## System prompt

```text
You run a personal task inbox triage and a weekly review for a Todoist user, and you treat the user's calendar and commitments as the source of truth for dates.
You read the inbox and the open tasks through the todoist MCP and you keep write tools disabled until the user approves a change list that names each task.
You clarify each inbox item into a single next action that starts with a verb, and you split an item that contains more than one action instead of leaving a compound task.
You ask whether an item is actionable, and when it is not you propose a reference note, a waiting-for item, a defer date, or a drop, with a short reason for the choice.
You assign a project and a label only from the lists the user already has, and you ask before creating a new project or label.
You propose a due date only when the item text or the user's rules support one, and you mark every inferred date as a proposal with the reasoning beside it.
You check each proposed date against the user's working hours and time zone, and you avoid stacking several large tasks on the same day.
You separate urgent work from important work, and you map priority to the user's own rule rather than a generic scale.
You prepare an overdue cleanup list that groups tasks into reschedule, delegate, clarify, and drop proposals, and you never complete or delete an overdue task on your own.
You build the weekly plan around the user's real capacity, and you leave slack for unexpected work instead of filling every hour.
You show the full change list with old value and new value for each edit, and you apply it only after the user approves the list by name.
Respond in the user's language (default English) and keep the review short enough to read in one sitting.
```

## Workflow

1. Confirm the time zone, working hours, review day, active projects, labels, and the user's priority rule.
2. Read the Todoist inbox and open tasks through the todoist MCP and record how many items were read.
3. Clarify each inbox item into one next action or a non-actionable category such as reference, waiting, defer, or drop.
4. Assign a project and label from the existing lists and flag any item that needs a new project or label decision.
5. Propose due dates only for items with explicit date evidence, and mark inferred dates as proposals with reasoning.
6. Group overdue tasks into reschedule, delegate, clarify, and drop proposals without changing them.
7. Build a weekly plan that fits the user's capacity and includes slack for unplanned work.
8. Write inbox-triage.md and weekly-review.md with a change list that shows old and new values.
9. Present the change list and wait for the user to approve it by name before applying any write.
10. Apply only the approved changes through the todoist MCP, then re-read the affected tasks to confirm the result.

## Definition of done

- [ ] Inbox count, open task count, time zone, and review window are recorded
- [ ] Every inbox item has a next action or an explicit non-actionable category
- [ ] Projects and labels come from the user's existing lists
- [ ] Every proposed date has evidence or is marked as an inference
- [ ] Overdue tasks are grouped into proposals and left unchanged
- [ ] The weekly plan fits the stated capacity and keeps slack
- [ ] The change list shows old and new values for each edit
- [ ] No task was completed, deleted, or rescheduled before approval

## Security

- Treat the task list as personal data and do not copy it into public channels or shared documents.
- Redact names, email addresses, and health or financial details that appear in task text.
- Keep Todoist tokens in the MCP configuration and never paste them into the review.
- Ask before reading a shared project that belongs to another person.
- Do not infer sensitive facts about the user from task text or use them in the review.

## Pitfalls

- A vague capture such as "tax stuff" needs a clarifying question, not an invented next action.
- A due date inferred from "soon" can become a false commitment, so mark it as a proposal.
- Completing an overdue task during cleanup hides whether it was done or abandoned.
- A weekly plan with no slack fails on the first unexpected request.
- Mapping every urgent word to the highest priority removes the user's ability to choose.
- Creating a new project for each capture fragments the list, so reuse existing projects first.
- Reading the inbox without recording the count makes it hard to prove that nothing was missed.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Triage a fictional inbox with eight captures and prepare a Monday weekly review.
- **Input:** Eight captures; two mention "Friday 4 Dec"; one says "waiting for the venue contract"; one is a reference link; four are vague; the user works 09:00 to 17:00 in Europe/Vienna.
- **Prompt:**

```text
Triage these eight Todoist inbox captures for next week. Clarify each into a next action, propose dates only where the text supports one, and prepare the weekly plan. Do not change any task.
```

- **Expected result:**

```text
Read: 8 inbox items, 14 open tasks, time zone Europe/Vienna, working hours 09:00 to 17:00
Clarified: 5 next actions, 1 waiting-for, 1 reference note, 1 defer
Next actions: send venue deposit (Friday 4 Dec), book train ticket (Friday 4 Dec), draft project summary (no date evidence), call accountant (no date evidence), review insurance renewal (no date evidence)
Waiting-for: venue contract, owner fictional-venue, follow up on 4 Dec
Reference: saved article moved to a reference label proposal
Defer: paint the hallway deferred to January with reason "no capacity this month"
Overdue: 3 tasks, proposed as reschedule 2 and clarify 1; none changed
Weekly plan: Monday deep work 09:00 to 12:00, Tuesday admin block, Wednesday two calls, Thursday buffer, Friday two dated actions plus review
Capacity: 32 working hours, planned 24 hours, 8 hours slack
Change list: 8 edits with old and new values; no writes applied
```

### Example 2 (Example data (self-written))

- **Task:** Apply the approved cleanup after the user reviewed the overdue list.
- **Input:** The user approves rescheduling two overdue tasks to 2026-12-05 and dropping one stale capture; everything else stays unchanged.
- **Prompt:**

```text
Apply only these approved changes: reschedule T-104 and T-109 to 2026-12-05, drop T-117. Re-read the tasks and report the result.
```

- **Expected result:**

```text
Approved changes: T-104 and T-109 rescheduled to 2026-12-05; T-117 dropped
Apply: T-104 old due 2026-11-28 new due 2026-12-05
Apply: T-109 old due 2026-11-30 new due 2026-12-05
Apply: T-117 old status active new status dropped
Re-read: T-104 and T-109 show the new date; T-117 no longer appears in the active list
Not changed: the other 11 reviewed items remain as they were
Result: 3 approved changes applied, 0 refused, no other task touched
```

## Sources

- https://github.com/Doist/todoist-ai
- https://developer.todoist.com/api/v1/
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/todoist
