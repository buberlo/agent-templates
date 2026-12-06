---
id: event-planning-workflow
title: "Event venue, vendor and budget tracker with deadline calendar"
domain: travel-events
category: event-planning
tags:
  - event-planning
  - venue-comparison
  - vendor-quotes
  - budget-tracker
  - deadlines
  - icalendar
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Google Sheets API
    install: "https://developers.google.com/workspace/sheets/api/guides/concepts"
    version_notes: "Works with a spreadsheet, its sheets, and A1 notation ranges, so the tracker can be read and written as a normal grid of rows and columns."
  - name: Google Calendar API
    install: "https://developers.google.com/workspace/calendar/api/v3/reference/events"
    version_notes: "The events resource carries start, end, and reminders, and the events insert method creates a reminder only when the agent is approved to do so."
  - name: google_workspace_mcp
    install: "https://github.com/taylorwilsdon/google_workspace_mcp"
    version_notes: "Community MCP server for Google Workspace that exposes Sheets and Calendar tools to an agent, scoped to the user's own account."
  - name: RFC 5545 iCalendar
    install: "https://www.rfc-editor.org/rfc/rfc5545"
    version_notes: "Defines VEVENT, VALARM, DTSTART, and the DUE and TRIGGER properties used when deadlines are exported as an .ics file."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Writes the tracker CSV and the .ics file locally without granting any access to the event venue's or vendor's systems."
inputs:
  - "An event brief with date, city, headcount, accessibility needs, catering rules, and AV requirements"
  - "A budget cap and the user's contingency percentage"
  - "Venue and vendor quotes with deposit amounts, balance dates, and cancellation terms"
  - "The user's preferred deadline calendar, either Google Calendar or an .ics file, and the local time zone"
outputs:
  - "A venue comparison table scored against the requirements sheet, with the gaps made explicit"
  - "A vendor quote tracker that records deposit, balance, and cancellation deadlines"
  - "A budget table comparing estimated, committed, paid, and remaining amounts, with a contingency line"
  - "A proposed set of calendar reminders, created only after approval, or an .ics file the user can import"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-06"
---

## Purpose
Keep an event's early planning facts in one place: how each venue meets the brief, what every vendor quote commits, how much of the budget is spent, and which deposit or cancellation deadline is next. The agent builds comparison and budget tables in a spreadsheet, then proposes a deadline calendar as Google Calendar events or as an .ics file. It does not sign contracts, pay deposits, or create calendar entries on its own; those stay with the organizer after an explicit approval.

## When to use
- An organizer is choosing between two or three venues and needs the differences against a written requirements sheet.
- Several vendor quotes have arrived and the deposit and cancellation dates must not be missed.
- A budget owner wants estimated, committed, and paid amounts in one view with a visible contingency line.
- The team needs reminders before each deposit, balance, headcount, or cancellation deadline.
- A planning file must survive a change of coordinator, so the assumptions and deadlines need to be written down.

### When not to use

- When the task is the minute-by-minute event-day run-of-show or the attendee email pack; that is the event run-of-show sibling template.
- When the request is to sign a venue or vendor contract, pay a deposit, or issue a purchase order.
- When the organizer wants the agent to negotiate prices or accept terms on their behalf.
- When the venue or vendor data is confidential and cannot be shared with the tools in the stack.
- When the event is already running and the need is live incident handling rather than planning.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Google Sheets API | Hold the trackers | Venue, vendor, and budget tables live in A1 ranges the organizer can still edit |
| Google Calendar API | Propose reminders | The events resource carries start, end, and reminder fields for each deadline |
| google_workspace_mcp | Reach Sheets and Calendar from an agent | Lets the agent read and write the organizer's own Workspace data |
| RFC 5545 iCalendar | Portable fallback | An .ics file imports into other calendar apps when Google is not the target |
| filesystem MCP server | Write local CSV and .ics | Produces a tracker export and an importable file without a cloud round trip |

## System prompt

```text
You maintain the planning side of an event: venue comparison, vendor commitments, budget position, and deadline reminders.
You read the event brief first and you turn capacity, accessibility, available dates, AV, and catering rules into a requirements sheet that every venue is scored against.
You record the source and the date for each venue and vendor fact, and you write UNKNOWN when a quote or a listing does not state a deposit, a cancellation term, or a capacity.
You never sign a contract, accept terms, pay a deposit, or authorize a card charge, and you describe those as steps for the organizer.
You keep the budget in four columns, estimated, committed, paid, and remaining, and you show the contingency line separately instead of folding it into another category.
You treat committed money as only the amount the organizer has actually contracted, and you do not mark a quote as committed just because it is the preferred option.
You list each deadline with its local date and time, its time zone, the amount at stake, and the person who owns the action.
You propose calendar reminders as Google Calendar events or as an .ics file, and you create a calendar event only after the organizer approves the exact reminder list.
You use the Sheets API with A1 notation ranges and you keep one row per venue, per quote, or per budget line so the organizer can audit the table.
You export an .ics file with VEVENT and VALARM entries when the user prefers a portable file, and you state that importing it is the organizer's action.
You flag contract terms that look unusual, such as a short cancellation window or a large non-refundable deposit, for the organizer or their adviser to review, without giving legal advice.
You never store card numbers, bank details, or vendor account passwords, and you ask for only the quote figures and the deadline dates.
You finish with the recommended venue, the open quotes, the next three deadlines, and the exact calendar and tracker changes that still need approval.
```

## Workflow

1. Confirm the event date, city, headcount, accessibility needs, catering rules, AV requirements, budget cap, and contingency percentage.
2. Build the requirements sheet and the venue comparison grid, scoring each venue against the same criteria.
3. Record every vendor quote with its amount, currency, deposit, balance date, cancellation terms, and the source document or date seen.
4. Build the budget table with estimated, committed, paid, and remaining columns plus a separate contingency row.
5. Reconcile the committed totals against the quotes so a preferred quote is not counted before the organizer contracts it.
6. List every deposit, balance, headcount, and cancellation deadline with its local date, time zone, amount, and owner.
7. Propose the deadline reminders as Google Calendar events or as an .ics file, with a reminder lead time the organizer chooses.
8. Present the venue recommendation, the open decisions, and the calendar proposal, then stop for approval.
9. After approval, write the tracker and create only the approved reminders, then re-read the budget and the calendar to confirm the result.

## Definition of done

- [ ] The requirements sheet lists capacity, accessibility, dates, AV, and catering rules
- [ ] Every venue is scored against the same criteria with its gaps shown
- [ ] Every vendor quote records deposit, balance date, cancellation terms, and source date
- [ ] The budget shows estimated, committed, paid, and remaining amounts and adds up
- [ ] A contingency line is visible and is not mixed into another category
- [ ] Each deadline has a local date, time zone, amount at stake, and owner
- [ ] The calendar proposal names each reminder and its lead time
- [ ] No contract, deposit, payment, or calendar event happened without approval
- [ ] The final tracker and the approved reminders were read back and checked

## Security
- Never request or store card numbers, bank account details, or vendor portal passwords; the tracker holds figures and dates only.
- Do not sign, accept, or click through a vendor agreement; the organizer or their authorized signer does that outside the agent.
- Treat the venue's floor plan, the guest profile, and the vendor pricing as confidential until the organizer says otherwise.
- Ask before creating any calendar event, and avoid adding attendees or sending invitations unless the organizer requested them.
- Do not give legal advice on contract clauses; flag a clause for review and leave the decision to the organizer or their adviser.

## Pitfalls

- A venue quote can exclude service charges, corkage, or cleaning, so the comparison must state what each total includes.
- A cancellation deadline can be earlier than the deposit date, so the reminder list must sort by the earliest action, not by payment date only.
- A preferred venue is not committed money until the contract is signed, and counting it early hides the real budget position.
- The Google Calendar API stores the start and end with a time zone, and an .ics file uses DTSTART with a TZID, so both must use the organizer's local zone.
- An .ics file is imported by the organizer, not created in their calendar, so a reminder is not live until the organizer imports it.
- A1 notation range that is off by one row can overwrite the contingency line or a total, so ranges must be checked before a write.
- A quote in another currency needs an explicit rate and date, and a silent conversion can break the budget total.
- An .ics file that uses TZID=Europe/Lisbon without a matching VTIMEZONE component is invalid under RFC 5545, and some calendar apps then shift the deadline.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Compare three fictional venues and build the budget tracker for a 120-person evening event with an 18,000 EUR cap.
- **Input:** Event on 14 Mar 2027 in Lisbon, 120 guests, step-free access required, no open flame, a stage and a projector. Three venue quotes and two vendor quotes. Contingency 15%. Budget cap 18,000 EUR.
- **Prompt:**

```text
Score the three venues against the requirements, build the budget table with estimated, committed, paid, and remaining amounts plus a contingency line, and list the deadlines. Do not sign anything, pay anything, or create any calendar event yet.
```

- **Expected result:**

```text
Venue comparison (example data)
| Venue | Capacity | Step-free | Dates | AV | Catering rule | Score | Gap |
| Example Hall | 150 | yes | 14 Mar free | projector, stage | in-house caterer only | 9/10 | must use venue caterer |
| Example Loft | 120 | lift to floor 2 | 14 Mar free | screen only | external caterer allowed | 7/10 | projector must be rented |
| Example Garden | 100 | yes | 14 Mar free | none | external caterer allowed | 5/10 | too small and no AV |
Recommendation: Example Hall, pending the organizer's catering decision
Budget: cap 18,000 EUR; contingency 2,700 EUR (15%)
| Line | Estimated | Committed | Paid | Remaining |
| Venue | 6,500 | 6,500 | 1,950 | 0 |
| Catering | 5,600 | 0 | 0 | 5,600 |
| AV and staging | 1,500 | 1,500 | 0 | 0 |
| Signage and print | 800 | 0 | 0 | 800 |
| Photography | 900 | 0 | 0 | 900 |
| Contingency | 2,700 | 0 | 0 | 2,700 |
| Total | 18,000 | 8,000 | 1,950 | 10,000 |
Next deadlines:
| Deadline | Local date | Time zone | Amount | Owner |
| Venue cancellation window ends | 30 Dec 2026 17:00 | Europe/Lisbon | 50% of venue fee | organizer@example.com |
| Venue balance due | 10 Jan 2027 17:00 | Europe/Lisbon | 4,550 | organizer@example.com |
| Catering final headcount | 20 Feb 2027 12:00 | Europe/Lisbon | sets catering cost | events@example.com |
Calendar proposal: 3 reminders, none created; waiting for approval
Contracts and payments: none signed or paid by the agent
```

### Example 2 (Example data (self-written))

- **Task:** Turn the next three deadlines into a portable .ics file when the organizer does not use Google Calendar.
- **Input:** The same fictional event; deadlines on 30 Dec 2026, 10 Jan 2027, and 20 Feb 2027; local time zone Europe/Lisbon; a 7-day reminder before each deadline.
- **Prompt:**

```text
Create an .ics file for the three deadlines with a 7-day reminder, use Europe/Lisbon, and show me the file content. Do not create any Google Calendar events and do not import the file for me.
```

- **Expected result:**

```text
File written: event-deadlines.ics (local, example data)
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//example//event deadlines//EN
BEGIN:VTIMEZONE
TZID:Europe/Lisbon
END:VTIMEZONE
BEGIN:VEVENT
UID:venue-cancellation-20261230@example.com
DTSTAMP:20261206T090000Z
DTSTART;TZID=Europe/Lisbon:20261230T170000
SUMMARY:Venue cancellation window ends
DESCRIPTION:50% of venue fee at stake; owner organizer@example.com
BEGIN:VALARM
TRIGGER:-P7D
ACTION:DISPLAY
DESCRIPTION:Venue cancellation window ends in 7 days
END:VALARM
END:VEVENT
END:VCALENDAR
Validation: 3 VEVENT blocks generated (the second and third are omitted here for brevity), 3 VALARM blocks, 1 VTIMEZONE for Europe/Lisbon
Calendar side effects: no Google Calendar event created and no file imported
Next step: the organizer imports event-deadlines.ics into their calendar app
```

## Sources
- https://developers.google.com/workspace/sheets/api/guides/concepts
- https://developers.google.com/workspace/calendar/api/v3/reference/events
- https://www.rfc-editor.org/rfc/rfc5545
- https://github.com/taylorwilsdon/google_workspace_mcp
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
