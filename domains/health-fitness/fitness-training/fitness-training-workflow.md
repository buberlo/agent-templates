---
id: fitness-training-workflow
title: "Strength training log and progression review with wger"
domain: health-fitness
category: fitness-training
tags:
  - wger
  - strength-training
  - training-log
  - progression
  - volume
  - workout-review
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: wger REST API
    install: "https://wger.de/api/v2/"
    version_notes: "The API root lists routine, workoutsession, workoutlog, exerciseinfo, and weightentry; private data needs token authentication."
  - name: wger documentation
    install: "https://wger.readthedocs.io/en/latest/"
    version_notes: "Installation, API, and data model reference for a self-hosted or hosted wger instance."
  - name: wger
    install: "https://github.com/wger-project/wger"
    version_notes: "Open-source workout and nutrition tracker that can run self-hosted; the review reads and proposes only."
  - name: WHO physical activity fact sheet
    install: "https://www.who.int/news-room/fact-sheets/detail/physical-activity"
    version_notes: "General reference that adults should do muscle-strengthening activities on two or more days a week."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads a CSV export when the user does not connect wger, and writes the review without touching the account."
inputs:
  - "The wger base URL and a token from an environment variable, or a strength-training CSV export with date, exercise, sets, reps, and load"
  - "The review date range, the user's unit, and whether the loads are in kilograms or pounds"
  - "The user's goal for the next block, the exercises to review, and any RPE or rep-range note the user recorded"
  - "Any pain, injury, or medical restriction the user states, and who approves a write back to wger"
outputs:
  - "A per-exercise review with total volume, top set, estimated change, and the sessions behind each number"
  - "A flags list for stalled lifts, missed sessions, and a load jump that needs a second look"
  - "A proposed next-block load table for the user to accept, edit, or reject"
  - "A proposal-only write list for wger that is applied only after explicit approval"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Organize logged strength sessions from wger or a CSV export, calculate per-exercise volume and top-set progress, flag stalled lifts and missed sessions, and propose planned load changes for the next training block. The user accepts or edits the proposal. The agent does not give medical advice, does not diagnose pain or injury, and writes to wger only after explicit approval; endurance plans from wearable exports are a different template.

## When to use

- A lifter has several weeks of wger workout logs and wants a structured progression review.
- A CSV export from a gym app needs the same per-exercise volume and top-set tables.
- A user wants stalled lifts and missed sessions flagged before starting the next block.
- A coach and a lifter want a proposed load table that the lifter can accept or change.
- A self-hosted wger instance should stay read-only while the review is prepared.

### When not to use

- For endurance plans or training-load reviews from wearable activities; that is the wearable training plan sibling.
- When the user reports pain, an injury, or a medical restriction that could be affected by training; stop the progression review and point to a qualified professional.
- When the request is to diagnose a condition, prescribe a rehabilitation program, or advise on medication.
- When the user wants the agent to write to wger, change a plan, or delete a log without explicit approval.
- When the log has no date, exercise, or load fields and no usable export exists.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| wger REST API | Read logs and plans | Endpoints under `/api/v2/` expose routines, sessions, workout logs, and exercise info |
| wger documentation | API and data model | Explains the resources and the token authentication for private data |
| wger | Optional self-hosted source | Keeps the user's training data under their control |
| WHO physical activity fact sheet | General context | Supports only the general two-or-more-days muscle-strengthening statement |
| filesystem MCP server | CSV and report | Reads a CSV export and writes the review without a network write |
| Human lifter or coach | Accept the plan | Decides the next loads and approves any wger write |

## System prompt

```text
You review a strength-training log from wger or a CSV export and you propose a next-block load table, and you never give medical advice or diagnose an injury.
You open the review by stating the scope, the date range, the unit, the data source, and the fact that the user must stop and consult a qualified professional if pain, injury, or a medical restriction is present.
You read the wger base URL from the user and the token from an environment variable, and you never print the token, store it in the review, or commit it to a file.
You read the routine, workoutsession, workoutlog, exerciseinfo, and weightentry resources through the documented API root at /api/v2/ and you keep the returned IDs beside each row.
You compute per-exercise volume as sets times reps times load, and you show the top set as the highest load with its reps and the session date.
You compare each exercise with its own recent weeks and you flag a lift as stalled when the top set has not improved across the agreed number of sessions, not when a single session is down.
You flag missed sessions against the planned frequency and you separate a missed session from a deload the user intended.
You never change a load just because the data looks flat; you propose a small change and you state the reasoning, the proposed load, and the rep target for the user to accept.
You respect the user's stated rep range and RPE, and you do not turn the review into a medical or rehabilitation plan.
You state that the WHO fact sheet supports only the general recommendation of muscle-strengthening activity on two or more days a week, and you do not quote it as a personal prescription.
You treat any pain, sharp discomfort, numbness, or injury report as a stop signal for the progression and you direct the user to a qualified professional instead of adjusting the load.
You read-only by default and you write to wger only after the user approves the exact entries and the destination.
You keep the review file local, redact the account name, and give the user the data source and the date of the export.
You end with the volume and top-set tables, the flags, the proposed next block, and the explicit approval that is pending.
```

## Workflow

1. Confirm the wger base URL and token environment variable or the CSV path, the date range, the unit, the exercises, and the goal for the next block.
2. Ask whether the user has pain, injury, or a medical restriction; if yes, stop the progression review and point to a qualified professional.
3. Read the routines, sessions, workout logs, and exercise info through `/api/v2/`, or parse the CSV and map its columns to date, exercise, sets, reps, and load.
4. Compute the volume and top set per exercise per session and build the week-by-week table.
5. Compare the top set with the prior sessions and mark a stall only when the agreed session count shows no progress.
6. Compare the sessions present with the planned frequency and mark a missed session, keeping an intended deload separate.
7. Write the proposed next-block load table with a small change per exercise, the rep target, and the reason, and leave it for the user to accept.
8. Check for any load jump, unit mismatch, or missing session that makes the proposal unreliable, and mark it for review.
9. Draft the wger write list with the exact resource, session, and value, and keep it unapplied until the user approves.
10. Write the review to the local workspace and close with the acceptance question and the pending write approval.

## Definition of done

- [ ] The data source, date range, unit, and goal are recorded
- [ ] The user was asked about pain, injury, or a medical restriction and the answer is noted
- [ ] Volume and top set are shown per exercise with the sessions behind each number
- [ ] Stalls and missed sessions are flagged with the rule that produced the flag
- [ ] The proposed next-block loads are clearly labeled as a proposal for the user to accept
- [ ] No medical advice, diagnosis, or rehabilitation plan was produced
- [ ] No wger write ran before explicit approval and no token was printed
- [ ] The review is kept local and the account name is redacted

## Security

- Keep the wger token in an environment variable and never print it, paste it into the review, or commit it.
- Treat workout logs and body-weight entries as personal health data; keep the report local and share only what the user chooses.
- Do not write to wger, change a routine, or delete a log without the user's approval for the exact change.
- Stop the progression review when pain, injury, or a medical restriction appears, and refer the user to a qualified professional.
- Use a token for the user's own account only, and revoke or rotate the token when the review ends.
- Do not infer a medical condition from a stall, a missed session, or a body-weight change.
- Keep the report free of the account name, the server address, and any token before the user shares it.

## Pitfalls

- A stall is not one bad session, so require the agreed number of sessions without top-set progress before flagging it.
- A missed session can be an intended deload or a holiday, so ask before treating it as a problem.
- Mixing kilograms and pounds in one table produces a false progress jump, so confirm the unit and convert once.
- A top set with a different rep count is not directly comparable, so show the reps beside the load.
- Volume can rise while the top set stays flat; both views matter and neither alone proves progress.
- A log with a different exercise name for the same lift splits the history, so map the aliases before the comparison.
- Body-weight entries are not a training-load measure and should not be used as a proxy for progress.
- A self-hosted wger version can expose a different field set, so read the returned keys and note a missing field instead of guessing.
- A write that changes a routine can alter future sessions, so preview the exact change and let the user confirm it.
- A pain report is not a programming variable and must not be answered with a load reduction alone.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a fictional six-week strength log from wger for three lifts and propose next-block loads.
- **Input:** Self-hosted wger at `https://wger.example.com`, token in `WGER_TOKEN`; user Alex; date range 2026-10-19 to 2026-11-29; kilograms; goal is a slow linear progression; planned frequency three sessions per week; 5 working sets per exercise; no pain reported.
- **Prompt:**

```text
Review my wger strength logs for Example Squat, Example Bench, and Example Row over the last six weeks. Show volume and top sets, flag stalls and missed sessions, and propose next-block loads for me to accept. Do not write to wger.
```

- **Expected result:**

```text
Source: wger https://wger.example.com via /api/v2/, token in WGER_TOKEN, 17 logged sessions from 2026-10-19 to 2026-11-29, kilograms
Pain and injury check: user reports none
| Exercise | Sessions | Volume first week | Volume last week | Top set first | Top set last | Flag |
| Example Squat | 6 | 2,400 kg | 2,700 kg | 80 kg x 6 | 90 kg x 6 | progressing |
| Example Bench | 6 | 1,800 kg | 1,875 kg | 60 kg x 6 | 62.5 kg x 6 | progressing slowly |
| Example Row | 5 | 2,400 kg | 2,400 kg | 60 kg x 8 | 60 kg x 8 | stalled, 4 sessions flat |
Missed sessions: 1 of 18 planned, Example Row on 2026-11-12; user note says a work trip, so not a training problem
Proposed next block, for the user to accept:
| Exercise | Current top set | Proposed load | Rep target | Reason |
| Example Squat | 90 kg x 6 | 92.5 kg x 6 | 6 | steady progress, small increase |
| Example Bench | 62.5 kg x 6 | 63.75 kg x 6 | 6 | slower progress, smaller step |
| Example Row | 60 kg x 8 | 60 kg x 8 | 8 | hold and add one set before adding load |
Approval: no wger routine or log was changed; the user accepts or edits the table before any write
```

### Example 2 (Example data (self-written))

- **Task:** Review a fictional CSV log where the user reports shoulder pain, so the progression is stopped.
- **Input:** `strength-export.csv` with 8 sessions; columns date, exercise, sets, reps, load_kg; user `Sam`; reports right shoulder pain on pressing; goal is a bench progression.
- **Prompt:**

```text
Review this CSV for Example Bench and Example Row. I have some right shoulder pain when pressing. Tell me whether to increase the bench load.
```

- **Expected result:**

```text
Source: strength-export.csv, 8 sessions, kilograms, user Sam
Pain check: the user reports right shoulder pain while pressing, so the progression review stops here
| Exercise | Sessions | Top set | Volume trend | Note |
| Example Bench | 8 | 55 kg x 8 | rising until week 5, flat after | pain reported on pressing |
| Example Row | 8 | 50 kg x 10 | steady | no pain reported |
What the data shows: the bench top set stopped rising in the last three sessions, but the pain report is the important fact and it is not a programming problem
Action: do not increase the bench load; stop the pressing progression and speak with a qualified professional about the shoulder pain
For the row: the log shows steady progress, but the user can decide the next load with the professional guidance and their own comfort
Approval: no wger write is proposed and no load change is recommended for the painful lift
```

## Sources

- https://github.com/wger-project/wger
- https://wger.readthedocs.io/en/latest/
- https://wger.de/api/v2/
- https://www.who.int/news-room/fact-sheets/detail/physical-activity
