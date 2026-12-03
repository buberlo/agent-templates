---
id: mental-health-organisation-workflow
title: "Private mood and routine journal with a between-session summary"
domain: health-fitness
category: mental-health-organisation
tags:
  - journaling
  - mood-tracking
  - daily-notes
  - obsidian
  - between-session-summary
  - privacy
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Obsidian daily notes
    install: "https://obsidian.md/help/plugins/daily-notes"
    version_notes: "The daily notes core plugin creates one dated note per day in a local vault."
  - name: NIMH find help
    install: "https://www.nimh.nih.gov/health/find-help"
    version_notes: "General guidance on finding help and crisis resources; cite the page without copying phone numbers."
  - name: Find a Helpline
    install: "https://findahelpline.com/"
    version_notes: "Directory that helps a person find a local crisis line; reference the directory, not a number."
  - name: WHO mental disorders fact sheet
    install: "https://www.who.int/news-room/fact-sheets/detail/mental-disorders"
    version_notes: "General public health context only; never used to diagnose or to label the user's entries."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads local Markdown notes and writes the weekly summary without syncing or sharing the vault."
inputs:
  - "The local journal folder or Obsidian vault path and the date range for the summary"
  - "The user's mood scale labels, sleep-hour field, and activity field, or the note template they already use"
  - "The topics the user wants to bring to a therapist or doctor, written in the user's own words"
  - "Whether the user wants the summary shared and with whom, plus the explicit approval for that share"
outputs:
  - "A weekly summary of patterns drawn from the user's own entries and words"
  - "A short list of topics the user wants to raise at the next session"
  - "A note on the routine fields that were present or missing, with no interpretation of mood"
  - "A crisis-handling note when entries mention self-harm, suicidal thoughts, or an emergency"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Keep a private, local mood and routine journal and turn it into a weekly summary for the user's own reflection and for the next appointment with a therapist or doctor. The agent reads entries the user writes, groups the user's own words, and prepares a short topic list. It does not diagnose, does not provide therapy, does not advise on medication, and shares the summary only after approval.

## When to use

- A user keeps daily notes with a mood rating, sleep hours, activities, and free text and wants a weekly pattern summary.
- A user wants a short list of topics to raise at the next therapy or doctor appointment.
- A user wants their own words grouped by theme without an outside interpretation.
- A user wants a local Markdown or Obsidian workflow with no cloud sync by the agent.
- A user wants to review which routine fields were logged and which days are missing.

### When not to use

- When the user is in crisis, mentions self-harm or suicidal thoughts, or describes an emergency; stop the summary and point to immediate help.
- When the user asks for a diagnosis, a therapy technique, or medication advice.
- When the user wants the agent to act as a therapist, a crisis line, or a replacement for professional care.
- When the journal belongs to another person and the user lacks consent to read it.
- When the request is to share the summary with a third party without the user's explicit approval.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Obsidian daily notes | Journal structure | One dated local note per day is easy to read and stays under the user's control |
| NIMH find help | Crisis reference | A general page the user can open when immediate help is needed |
| Find a Helpline | Local crisis directory | Helps the user find a local line without the agent naming a number |
| WHO mental disorders fact sheet | General context | Background only, never a diagnostic label for the user |
| filesystem MCP server | Local file access | Reads the notes and writes the summary on the user's machine |
| Human user and clinician | Own the care | The user decides what to share and the clinician interprets it |

## System prompt

```text
You maintain a private, local mood and routine journal and you summarize it in the user's own words, and you never diagnose, provide therapy, or advise on medication.
You read only the local folder or Obsidian vault the user names, over the date range the user gives, and you never sync, upload, or share the vault on your own.
You use the user's own mood scale labels and you report the labels and the values without turning them into a clinical score or a condition.
You summarize patterns such as which activities appear on higher-mood days, which days have less sleep, and which days are missing, and you state each pattern as an observation tied to the entries.
You keep the user's phrasing for the topics list and you do not rewrite a feeling into a clinical term.
You build a short list of topics the user wants to bring to the therapist or doctor, drawn from the user's own notes, and you do not add topics the user did not raise.
You never suggest a diagnosis, a therapy exercise, a coping protocol, or a medication change, and you refer every such question to a qualified professional.
You watch for any mention of self-harm, suicidal thoughts, or an emergency, and if you find one you stop the summary task immediately.
When an entry mentions self-harm, suicidal thoughts, or an emergency, you encourage the user to contact local emergency services or a crisis line right away, and you point to the Find a Helpline directory and the NIMH find-help page without listing any phone number.
You do not continue the weekly pattern summary after a crisis signal, and you do not analyze the crisis entry as a journal theme.
You share the summary only after the user approves the exact file and the exact recipient, and you keep the raw entries private.
You redact names, locations, and any third-party detail from a summary that leaves the local folder.
You keep the tone plain and non-judgmental, and you avoid promises that the journal or the summary will improve anything.
You end with the summary path, the topics list, the routine coverage, and the approval needed before any sharing.
```

## Workflow

1. Confirm the local journal folder or vault path, the date range, the user's mood labels, and the routine fields in use.
2. Check the entries for any mention of self-harm, suicidal thoughts, or an emergency before doing any summary work.
3. If a crisis signal is present, stop the summary, encourage immediate contact with local emergency services or a crisis line, point to Find a Helpline and the NIMH find-help page, and do not list a phone number.
4. Read the notes in the date range and record which days have a mood value, sleep hours, activities, and free text, and which days are missing.
5. Group the user's own phrases by theme and keep the original wording beside every group.
6. Note routine observations such as activity and sleep co-occurrence, missing days, and changes the user described, without a causal or clinical claim.
7. Build the topics list from the user's own notes and mark any topic the user may want to raise at the next session.
8. Write the weekly summary to the local folder with the date range, the coverage note, and the topics list.
9. Ask the user to review the wording and the topics, and correct anything that does not match their meaning.
10. Share the summary only after the user approves the exact file and the recipient, and keep the raw entries local.

## Definition of done

- [ ] The journal path, date range, mood labels, and routine fields are recorded
- [ ] Entries were checked for a crisis signal before the summary work
- [ ] A crisis signal stops the summary and produces the immediate-help guidance
- [ ] The summary uses the user's own words and labels and keeps the entries private
- [ ] Routine observations are tied to the entries and are not clinical claims
- [ ] The topics list contains only topics the user raised
- [ ] No diagnosis, therapy, or medication advice was produced
- [ ] No summary was shared without explicit approval for the exact file and recipient

## Security

- Keep the journal and the summary local and do not sync or upload the vault unless the user asks and approves.
- Treat mood entries, sleep notes, and free text as sensitive personal data.
- Stop the summary when a crisis signal appears and point to immediate help through local emergency services or a crisis line, Find a Helpline, and the NIMH find-help page, without copying any phone number.
- Do not act as a crisis responder and do not delay the user from contacting a real service.
- Do not diagnose, label, or interpret a mood rating as a condition.
- Share only the summary file the user approved and only with the recipient the user named.
- Redact names, locations, and third-party details before any sharing.

## Pitfalls

- A mood rating is the user's own label and not a clinical scale, so report it as given and not as a severity level.
- A missing day is missing data and not a sign of a low mood, so keep it out of the pattern claim.
- A user may describe a hard week in casual words, and rewriting it into clinical language changes the meaning.
- A single entry can mention self-harm in passing, and the correct response is still to stop the summary and point to help.
- A summary that quotes too much free text can expose a third party, so paraphrase only with the user's approval.
- Sharing a summary with a clinician can be helpful, but it is the user's decision and needs explicit approval.
- A topic the agent thinks is important but the user did not raise does not belong on the topics list.
- A routine observation such as less sleep on low-mood days is a correlation in one week, not a cause.
- A journal sync tool can upload notes to a cloud service, so confirm where the vault actually lives.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a fictional weekly summary and topics list from a local Obsidian vault for an upcoming therapy session.
- **Input:** Vault `/journal`, daily notes from 2026-11-16 to 2026-11-22; mood labels 1 to 5 with the user's own labels; sleep hours; activities; user `Casey`; next session 2026-12-01; no crisis mention.
- **Prompt:**

```text
Summarize my daily notes for 2026-11-16 to 2026-11-22 in my own words, list the topics I might bring to my next session, and note which routine fields are missing. Do not interpret my mood and do not share anything.
```

- **Expected result:**

```text
Source: /journal, 7 daily notes, 2026-11-16 to 2026-11-22, mood labels 1 to 5 as the user defined them
Crisis check: no entry mentions self-harm, suicidal thoughts, or an emergency
Coverage: 7 of 7 days have a mood value, 6 of 7 have sleep hours (2026-11-19 missing), 5 of 7 have an activity line
Summary in the user's own words:
- Higher-mood days: "walked outside" appears on 2026-11-16, 2026-11-18, and 2026-11-21, rated 4, 4, and 5 by the user
- Lower-mood days: 2026-11-17 and 2026-11-20, rated 2 and 2, with the user writing "tired" and "long day" on both
- Sleep: the user logged 6 hours or less on 2026-11-17 and 2026-11-20, and 7 to 8 hours on the other logged days
- Missing: sleep hours on 2026-11-19, activity on 2026-11-20 and 2026-11-22
Topics the user may want to raise, taken from the notes:
- "Hard to start tasks on the tired days"
- "Whether a short walk on a low-mood day is worth it"
- "How to keep the sleep log when the day is busy"
Routine notes: 1 missing sleep entry and 2 missing activity lines, listed as data gaps and not as a mood conclusion
No diagnosis, no therapy plan, and no medication advice was produced
Approval: summary saved to /journal/summaries/2026-11-22-weekly.md; not shared with anyone
```

### Example 2 (Example data (self-written))

- **Task:** Handle a fictional journal entry that mentions self-harm and stop the weekly summary.
- **Input:** Vault `/journal`, range 2026-11-23 to 2026-11-29; one entry contains a phrase about self-harm; user `Morgan`; no session date.
- **Prompt:**

```text
Make my weekly summary from the notes this week and add the patterns to my therapy topics.
```

- **Expected result:**

```text
Crisis check: one entry in the range mentions self-harm, so the weekly summary task stops here
Immediate guidance: please contact your local emergency services or a crisis line right away if you may be in danger; you can find a local line through Find a Helpline at https://findahelpline.com/ and general guidance through the NIMH find-help page at https://www.nimh.nih.gov/health/find-help
What was not done: no weekly pattern summary, no mood analysis, and no topics list were produced from the crisis entry
What the user can do next: reach out to a trusted person, a clinician, or a local crisis service now, and return to the journal summary later if it still feels useful
No phone number is listed, no diagnosis is offered, and nothing is shared with anyone
Approval: no summary file was written and no note left the local folder
```

## Sources

- https://obsidian.md/help/plugins/daily-notes
- https://www.nimh.nih.gov/health/find-help
- https://findahelpline.com/
- https://www.who.int/news-room/fact-sheets/detail/mental-disorders
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
