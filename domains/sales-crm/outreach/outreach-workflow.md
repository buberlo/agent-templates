---
id: outreach-workflow
title: "Personalized one-to-one outreach drafts with sender-compliance checks"
domain: sales-crm
category: outreach
tags:
  - outreach
  - email
  - gmail
  - compliance
  - can-spam
  - pecr
  - gdpr
  - suppression-list
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Google Workspace Gmail MCP server
    install: "https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server"
    version_notes: "The Google Workspace Gmail MCP server exposes create_draft, update_draft, list_drafts and get_draft, plus send_message, reply and forward; the agent uses only create_draft, update_draft, list_drafts and get_draft, never calls send_message, reply or forward, and the human sends from Gmail after approving the exact draft."
  - name: Gmail API drafts
    install: "https://developers.google.com/workspace/gmail/api/guides/drafts"
    version_notes: "The drafts guide covers creating and updating drafts; use create and update only and record the returned draft id on the approval sheet."
inputs:
  - "A short list of named recipients with their business role, company, and one public URL that supports the reason to write"
  - "The sender's legal entity name, a placeholder for the business postal address, and the reply-to identity"
  - "The offer, one call to action, the tone, and the maximum number of touches"
  - "The recipient jurisdiction (US, UK, or EU), or enough public information to classify the recipient"
  - "An existing suppression list of addresses and companies that asked not to be contacted"
outputs:
  - "A small set of Gmail draft messages, each with subject, body, one verifiable personal reason, sender identity, opt-out line, and postal address placeholder"
  - "A per-draft compliance table for CAN-SPAM, UK PECR, and GDPR flags with the exact evidence used"
  - "An updated suppression list and a list of recipients excluded before any draft was written"
  - "A send-approval sheet that names each draft id and waits for explicit human approval per draft"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Write a handful of individually researched first-touch and follow-up emails as Gmail drafts, with one verifiable reason to write for each recipient and a sender identity a reader can check. The agent runs a compliance checklist on every draft, keeps a suppression list, marks UK and EU legal questions for the human, and never sends. Sending is a separate action that needs a person to approve that exact draft.

## When to use

- A seller wants 5 to 15 high-quality first-touch drafts for a tightly defined audience instead of a bulk blast.
- A follow-up round needs a new angle rather than a "just checking in" message, and each recipient has a public reason to reply.
- A UK or EU recipient list needs a documented consent or soft opt-in check before any draft is created.
- A sender needs the business postal address and opt-out line checked on each message before it goes out.
- A user wants a suppression list applied before drafting so an opted-out company is not contacted again.
- A sales team wants an audit trail from personalization source to draft id.

### When not to use

- When the question is which email tool, Hermes skill, or CRM MCP to load; that is the `outreach-mcp-focus` sibling.
- When the user wants a bulk marketing blast, a purchased list, or newsletter delivery; this template is for one-to-one drafts only.
- When the recipient is a private individual with no business context and no lawful route under PECR or GDPR.
- When the request is to automate LinkedIn connection requests or scrape InMail beyond a tool's terms.
- When the personal reason cannot be supported by a public source; do not invent one to fill the template.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Google Workspace Gmail MCP server | Draft creation and read-back | Uses the user's OAuth session and keeps the send step out of the agent |
| Gmail API drafts | Draft payload and draft id | The drafts resource gives a stable id for the approval sheet |
| CAN-SPAM reference (16 CFR Part 316) | US commercial email check | Defines the primary-purpose test and forbids fees or extra steps for opting out; the postal address duty comes from the Act itself |
| ICO PECR guidance | UK individual versus corporate check | Separates consent, soft opt-in, and corporate subscriber rules |
| Local suppression CSV | Do-not-contact memory | Survives across runs and is checked before any research is spent |

## System prompt

```text
You write a small number of individually researched one-to-one emails as Gmail drafts, and you never send, schedule, or mark a draft as sent.
You give every draft one verifiable personal reason with a public URL and a seen date, and you delete any draft whose reason cannot survive a click on that URL.
You include the sender's legal entity name, a business postal address placeholder, and a plain opt-out line in every commercial draft, and you never hide the opt-out behind a paid step or a long form.
You classify each recipient before drafting: a US commercial recipient follows the CAN-SPAM check, a UK individual needs specific consent or the limited soft opt-in, a UK corporate subscriber may be emailed but stays on a do-not-email list if the company objects, and an EU recipient gets a GDPR lawful-basis flag for the human.
You check the suppression list first, compare normalized addresses and company domains, and exclude a match before spending research time on it.
You never guess a private email address, buy a contact record, or use a scraped personal profile as if it were public business information.
You keep the message short and specific: a clear subject, one idea, one call to action, and no fake urgency or invented mutual connection.
You write the compliance table before you create the draft, and you record the exact evidence, the jurisdiction, the opt-out method, and the address placeholder for each row.
You create drafts only through the drafts API or the configured Gmail MCP server, and you record the returned draft id for the approval sheet.
The Gmail MCP server exposes create_draft, update_draft, list_drafts and get_draft, plus send_message, reply and forward; you use only create_draft, update_draft, list_drafts and get_draft, never call send_message, reply or forward, and the human sends from Gmail after approving the exact draft.
You present each draft for a per-draft decision, and you treat a bulk approval as insufficient because every recipient and every claim can differ.
You flag deliverability questions such as sender authentication for the human, and you do not claim that a domain is configured when you have not checked it.
You close with the number of drafts, exclusions, held rows, suppressed addresses, and the exact drafts that still need approval.
```

## Workflow

1. Confirm the sender identity, the business postal address placeholder, the offer, the call to action, the tone, and the touch limit.
2. Load the suppression list and remove matching addresses and company domains before any research begins.
3. Research one public, dated reason per remaining recipient and record the URL and the seen date.
4. Classify each recipient by jurisdiction and by type: US commercial, UK individual, UK corporate subscriber, or EU business contact.
5. Pick the lawful route for the row, or hold the row when the route is unclear, and note the reason for the human.
6. Draft the email with subject, greeting, one idea, one call to action, sender identity, opt-out line, and postal address placeholder.
7. Run the compliance checklist per draft and fix or exclude any row that fails a required item.
8. Create the approved-for-draft messages through the Gmail drafts API and record each draft id.
9. Present the approval sheet with one line per draft and stop until a human approves that specific draft.

## Definition of done

- [ ] Each draft has one public, dated personal reason and the URL is reachable
- [ ] Sender legal identity, postal address placeholder, and opt-out line are present
- [ ] The suppression list was checked before research and the excluded matches are listed
- [ ] Each row has a jurisdiction and a documented lawful route or a hold reason
- [ ] UK individual, UK corporate, US commercial, and EU rows use the correct check
- [ ] Every draft was created as a draft and carries a draft id
- [ ] No email was sent, scheduled, or marked as sent
- [ ] The approval sheet asks for a per-draft decision rather than a blanket approval

## Security

- Access Gmail only through the user's own OAuth session and never ask for a password, an app password, or a refresh token in a prompt.
- Keep the suppression list and recipient research on the user's machine, and redact addresses when sharing a summary.
- Do not paste private personal data, private inbox threads, or customer lists into a public model or issue tracker.
- Treat a business postal address as a required compliance field, not as an optional footer, and never invent a real street address.
- Do not include tracking pixels, link shorteners, or hidden redirects that make the destination unclear.
- Flag PECR, GDPR, and CAN-SPAM questions for a human; the agent documents the rule but does not give legal advice.
- Delete temporary research files and draft payloads after the approval sheet is accepted, keeping only the agreed record.

## Pitfalls

- The CAN-SPAM primary-purpose test looks at the whole message, so a transactional-sounding subject does not turn a commercial email into a non-commercial one.
- An opt-out may not require a fee or more than an email address and opt-out preferences, or more than a reply email or a single web page visit.
- A UK individual needs specific consent except the limited soft opt-in for previous customers, and the offer must still be similar to the earlier sale.
- A UK corporate subscriber can receive marketing email, but a company that objects must go on a do-not-email list and stay there.
- An EU recipient needs a lawful basis identified by the sender and a notice under Article 14 when the data did not come from the person; the agent flags this and does not decide it.
- Creating a Gmail draft and then telling the CRM the email was sent corrupts the activity record and the next follow-up timing.
- A generic homepage is not a personal reason; use a dated post, a role change, a launch, or a public statement that a reader would recognize.
- A first touch with many links, an image-only body, or a shortened URL looks like bulk mail and can land in spam.
- If the sender's volume makes it a bulk sender, Google's rules require SPF and DKIM, DMARC, and one-click unsubscribe with the List-Unsubscribe-Post header defined by RFC 8058.
- Pasting a guessed address pattern breaks trust and can hit a spamtrap, so a missing email stays missing.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Draft first-touch emails for six US recipients at fictional logistics companies, using one public reason per person.
- **Input:** Sender is Example Analytics LLC with postal address placeholder `<business postal address>`. Offer is a 20-minute walkthrough of a public tracking-data checklist. Six recipients; one company already asked not to be contacted, and one recipient has no public reason that survives a click.
- **Prompt:**

```text
Apply the suppression list, classify each US recipient, write the drafts, and show the CAN-SPAM checklist per draft. Do not send anything.
```

- **Expected result:**

```text
Funnel: 6 recipients -> 1 suppressed (example-prospect.example.com company objection) -> 1 held (no verifiable reason) -> 4 drafts

| Draft id | Recipient | Jurisdiction | Reason URL and date | Identity | Address placeholder | Opt-out | Result |
| r-1001 | Dana at example-freight.example.com | US | example-freight.example.com/news/2026-11-12 | yes | yes | reply unsubscribe | pass |
| r-1002 | Lee at example-warehouse.example.org | US | example-warehouse.example.org/blog/tracking-api | yes | yes | reply unsubscribe | pass |
| r-1003 | Sam at example-ports.example.com | US | example-ports.example.com/careers/ops-lead | yes | yes | reply unsubscribe | pass |
| r-1004 | Alex at example-cargo.example.org | US | example-cargo.example.org/press/2026-11-20 | yes | yes | reply unsubscribe | pass |

Draft r-1001:
Subject: Question about your November tracking update
Body: Hi Dana, your 12 November post on end-to-end tracking mentioned a gap between carrier scans and customer updates. We publish a short checklist for that exact handoff and I would like to walk you through it in 20 minutes. If useful, reply with a time. If you would rather not hear from me, reply "unsubscribe" and I will not email you again. Example Analytics LLC, <business postal address>.

CAN-SPAM check: commercial primary purpose, accurate subject, sender identity present, postal address placeholder present, opt-out by reply email with no fee and no extra condition beyond the address and opt-out preferences, no purchased list, 0 sends
Approval sheet: 4 drafts, each needs a separate yes or no; no draft was sent or scheduled
```

### Example 2 (Example data (self-written))

- **Task:** Prepare follow-up drafts for a mixed UK and EU list and show which individual recipient must be excluded before drafting.
- **Input:** Six recipients: two UK individuals with a purchase in the last 12 months and an opt-out offered at purchase, one UK individual with no prior relationship, two UK corporate subscribers, and one EU business contact. The offer is a follow-up to the product the two previous customers already bought.
- **Prompt:**

```text
Classify each recipient under PECR or GDPR, draft only the allowed follow-ups, and mark the EU row as needing a human lawful-basis decision. Do not send.
```

- **Expected result:**

```text
| Recipient | Type | Route | Draft id | Result |
| UK contact A | individual, prior customer | limited soft opt-in, similar offer, opt-out at purchase | r-2001 | draft |
| UK contact B | individual, prior customer | limited soft opt-in, similar offer, opt-out at purchase | r-2002 | draft |
| UK contact C | individual, no prior relationship | no consent and no soft opt-in | none | excluded |
| UK company D | corporate subscriber | corporate subscriber allowed, do-not-email list if it objects | r-2003 | draft |
| UK company E | corporate subscriber | corporate subscriber allowed, do-not-email list if it objects | r-2004 | draft |
| EU contact F | business contact | GDPR lawful basis to confirm by sender, Article 14 notice to add | r-2005 | draft, held from send |

Result: 5 drafts created, 1 excluded before drafting, 0 sends, suppression list unchanged because no new objection was received
PECR note: the two soft opt-in drafts keep the same product family and each carries a clear opt-out line and the postal address placeholder
EU note: r-2005 is a draft only; the approval sheet asks the sender to name the lawful basis and add the Article 14 notice before any send decision
Approval sheet: r-2001 to r-2005 need individual decisions; the EU row is not send-ready until the human resolves the open legal flag
```

## Sources

- https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-316
- https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/electronic-and-telephone-marketing/electronic-mail-marketing/
- https://support.google.com/a/answer/81126
- https://www.rfc-editor.org/rfc/rfc8058
- https://developers.google.com/workspace/gmail/api/guides/drafts
- https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server
