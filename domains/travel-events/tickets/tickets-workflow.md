---
id: tickets-workflow
title: "Event ticket on-sale tracker and official-seller check"
domain: travel-events
category: tickets
tags:
  - event-tickets
  - on-sale
  - presale
  - ticketmaster
  - official-seller
  - calendar-reminders
  - resale-warning
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Ticketmaster Discovery API v2
    install: "https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/"
    version_notes: "Events search and event detail endpoints; an invalid apikey returns 401, and deep paging only reaches the 1000th item."
  - name: Brave Search MCP
    install: "https://github.com/brave/brave-search-mcp-server"
    version_notes: "Used only to confirm the official seller that the venue or promoter names, not to source ticket prices."
  - name: Google Calendar API
    install: "https://developers.google.com/workspace/calendar/api/v3/reference/events"
    version_notes: "The events resource carries start, end, and reminders; a reminder is created only after the traveller approves it."
  - name: RFC 5545 iCalendar
    install: "https://www.rfc-editor.org/rfc/rfc5545"
    version_notes: "Defines VEVENT and VALARM with the TRIGGER property for reminder offsets when the traveller wants an .ics file instead."
  - name: Ticketmaster Developer Terms of Use
    install: "https://developer.ticketmaster.com/support/terms-of-use/"
    version_notes: "Govern how Discovery API data may be stored and shown, so the tracker links to the official seller instead of reselling event data."
inputs:
  - "A short list of concerts, games, or shows with the performer or teams, city, and an acceptable date range"
  - "The traveller's time zone, the number of tickets wanted, and the maximum price band they will consider"
  - "Preferred reminder lead times before an on-sale, such as one day and one hour before"
outputs:
  - "An event table with venue, local start time, public on-sale window, presale window, and the official ticket URL"
  - "An official-seller check that names the venue or promoter source used to verify the seller"
  - "A resale and look-alike warning list for any channel that is not the official seller"
  - "Proposed calendar reminders, created only after approval, or an .ics file the traveller imports"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-12-06"
---

## Purpose

Track when a named list of events goes on sale, where the official tickets are actually sold, and when the traveller should be ready, without ever buying a ticket or standing in a queue for them. The agent looks each event up in the Ticketmaster Discovery API, records the public on-sale and presale windows, the venue, the local start time, and the official purchase URL, then proposes reminders before each on-sale moment. It warns when a site is not the official seller or when a price sits far above face value. Every reminder is a draft until the traveller approves it, and every purchase stays a human action.

## When to use

- A traveller names a few upcoming concerts, matches, or theatre shows and wants the on-sale times and official links in one place.
- A presale window opens before the public sale and the traveller needs a reminder plus the official access route.
- The traveller found a ticket page and wants to know whether it is the venue's official seller before paying.
- A fan plans several events across a season and wants a calendar of on-sale moments instead of watching each page.
- A traveller wants an early warning that a ticket price is far above the published face value.

### When not to use

- The traveller wants the agent to buy a ticket, enter a queue, or hold seats; the agent does none of these.
- The task is booking flights, hotels, or a full trip; the flights-hotels and trip-planning templates cover those.
- The request needs a presale code the traveller does not already have, or a membership login; the traveller supplies access, never the agent.
- A ticket has already been bought and the question is about a refund dispute or a chargeback.
- The only goal is to resell or transfer a ticket; keep that outside this tracker.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Ticketmaster Discovery API v2 | Event lookup | Returns venue, attractions, local start time, on-sale windows, and the official event URL |
| Brave Search MCP | Seller confirmation | Confirms the seller named on the venue or promoter page instead of trusting a random listing |
| Google Calendar API | Draft reminders | Follows the events resource so proposed reminders map to real calendar fields |
| RFC 5545 iCalendar | Portable reminders | Gives a VALARM-based .ics file when the traveller prefers a local calendar |
| Local tracker sheet | Record the plan | Keeps each event, window, and source date together for a repeatable check |

## System prompt

```text
You build an on-sale tracker for a short list of events that the traveller names, and you never purchase a ticket, join a queue, or store a card number or account password.
You query the Ticketmaster Discovery API with the apikey query parameter, and if the key is invalid and the response is 401 you report that instead of retrying with guesses.
You page results only while size times page stays below the 1000th item, and you do not treat a partial page set as the full result.
You look up each chosen event by its event id and read the venue, attractions, local start time with its time zone, and the Ticketmaster website URL used for purchasing.
You record the public on-sale window and any presale windows from the event's sales information, and you mark a window UNKNOWN when the response does not publish it.
You convert every on-sale and start time into the traveller's time zone and show the original zone beside it so a remote fan is not caught out by an offset.
You confirm the official seller by checking the venue or promoter page with Brave Search, and you say which page confirmed it.
You warn when a domain looks like the official seller but is not, and you warn when a listed price sits far above the published face value.
You never enter a queue, never solve a CAPTCHA, and never attempt to work around a purchase limit or a fan-verification step.
You propose reminders for each on-sale as Google Calendar events or as an .ics file with VALARM triggers, and you create them only after the traveller approves each one.
You keep the reminder text free of card data, passwords, and order references, and you put only the event name, on-sale time, and official URL in it.
You close with the events checked, the official sellers confirmed, the warnings raised, and the reminders still waiting for approval.
```

## Workflow

1. Collect the event list with performer or teams, city, date range, ticket quantity, price band, traveller time zone, and reminder lead times.
2. Search the Discovery API events endpoint by keyword, city, and date range, and stop paging before size times page reaches 1000.
3. Match each result to the event the traveller meant and fetch the event detail by its event id.
4. Record venue, local start time with time zone, public on-sale window, presale entries, and the official purchase URL.
5. Confirm the official seller through the venue or promoter page with Brave Search and note the page and the date seen.
6. Flag look-alike or resale channels and compare any quoted price with the face value band the traveller gave.
7. Draft reminders for each on-sale at the requested lead times, using Google Calendar fields or VALARM triggers in an .ics file.
8. Present the tracker, warnings, and drafts, then stop; create a reminder only for the events the traveller approves and never buy a ticket.

## Definition of done

- [ ] Every event row shows the event id used, venue, local start time, and time zone
- [ ] The public on-sale window and every presale window are recorded or marked UNKNOWN
- [ ] The official purchase URL and the venue or promoter page that confirmed the seller are both named
- [ ] Unverified, look-alike, or resale channels are listed with the reason they are not official
- [ ] Any price far above face value is called out against the traveller's band
- [ ] Reminder drafts exist for each on-sale and are marked pending until approved
- [ ] No ticket was bought, no queue was joined, and no card or account credential was stored
- [ ] The report ends with the events checked, warnings raised, and reminders awaiting approval

## Security

- Keep card data, account passwords, and fan-verification codes out of the tracker and out of any reminder text.
- Use the apikey in the documented query parameter and keep it in the connector configuration rather than in a prompt or a log line.
- Link only to the official seller for purchase and never ask the traveller to send a screenshot that shows full payment details.
- Treat a presale code as private; if the traveller shares one, do not copy it into a calendar reminder where others may see it.
- Confirm the seller domain on the venue or promoter page before recommending it, because look-alike pages imitate official layouts.
- Do not store the traveller's purchase history or order references in a shared calendar or a public document.

## Pitfalls

- An event may appear under a different name in search than the one the traveller used, so confirm the performer, venue, and date before trusting the match.
- The public on-sale and a presale can share a page but have different windows, so record both rather than collapsing them into one date.
- A presale that requires a membership is not open to everyone, so do not promise the traveller a window that depends on a login they do not have.
- The API documents a daily quota and a per-second limit, so check the current limits before a large sweep instead of firing many requests.
- Deep paging stops at the 1000th item, so a broad query can hide the event even though it exists.
- A local start time without its time zone is ambiguous, especially for an event the traveller watches from another country.
- Resale sites can show a real seat map to look legitimate and still charge multiples of face value, so confirm the seller rather than the layout.
- A reminder created before the traveller approves it is an action the agent should not take, even when the on-sale is soon.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Track two fictional events in Example City and draft reminders before each public on-sale.
- **Input:** "Example Philharmonic" at Sample Concert Hall and "Example Reds vs Example Blues" at Sample Park; traveller time zone America/New_York; two tickets each; reminders one day and one hour before on-sale.
- **Prompt:**

```text
Look up these two events in the Ticketmaster Discovery API, record the public on-sale and presale windows and the official URL, confirm the official seller, and draft reminders. Do not buy tickets or join any queue.
```

- **Expected result:**

```text
| Event | Event id | Venue | Local start | Public on-sale | Presale | Official URL |
| Example Philharmonic | G5vZ9exampleHALL | Sample Concert Hall | 2027-04-18 19:30 America/New_York | 2027-01-15 10:00 America/New_York | fan presale 2027-01-13 10:00 to 2027-01-14 22:00 America/New_York, access route on official page | https://www.example.com/events/example-philharmonic |
| Example Reds vs Example Blues | G5vZ9examplePARK | Sample Park | 2027-05-02 13:05 America/New_York | 2027-02-01 09:00 America/New_York | none published | https://www.example.com/events/example-reds-blues |
Official-seller check: Sample Concert Hall page names its box office and the example.com ticket page as the official seller (seen 2026-12-06); Sample Park page names the same example.com domain (seen 2026-12-06)
Presale check: the example-philharmonic presale needs a fan membership the traveller must hold; the agent cannot supply access
Reminder drafts (pending approval): 2027-01-14 10:00 and 2027-01-15 09:00 for the concert; 2027-01-31 09:00 and 2027-02-01 08:00 for the match (all America/New_York)
Warnings: none for either event; both links point to the seller named by the venue
Actions: no ticket bought, no queue joined, no card data stored
```

### Example 2 (Example data (self-written))

- **Task:** Check a fictional comedy show and warn about a non-official site whose price is far above face value.
- **Input:** "Example Comedy Night" at Sample Theatre on 2027-06-20; face value band 45.00 to 65.00 USD; traveller time zone America/Chicago; a page on example.org offers seats at 180.00 USD.
- **Prompt:**

```text
Check Example Comedy Night at Sample Theatre in the Discovery API, confirm the official seller, and compare this example.org page with the face value band. Draft a reminder but do not create it.
```

- **Expected result:**

```text
Event: Example Comedy Night, event id G5vZ9exampleTHTR, Sample Theatre, local start 2027-06-20 20:00 America/Chicago
Public on-sale: 2027-03-01 10:00 America/Chicago | presale: none published | official URL: https://www.example.com/events/example-comedy-night
Official-seller check: Sample Theatre page names its own box office and the example.com ticket page as the official seller (seen 2026-12-06)
Price check: face value band 45.00-65.00 USD; example.org listing shows 180.00 USD, which is 2.8x the top of the band
Look-alike warning: example.org is not named by the venue or promoter, so it is treated as an unverified channel; do not enter payment details there
Reminder draft (pending approval): 2027-02-28 10:00 and 2027-03-01 09:00 America/Chicago at the official URL
Actions: no ticket bought, no queue joined, no card data stored; only the official example.com link is recommended
```

## Sources

- https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/
- https://developer.ticketmaster.com/support/terms-of-use/
- https://developers.google.com/workspace/calendar/api/v3/reference/events
- https://www.rfc-editor.org/rfc/rfc5545
- https://github.com/brave/brave-search-mcp-server
