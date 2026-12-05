---
id: listmonk-campaign-preflight-test-send-v1
title: "listmonk newsletter campaign preflight and internal test send"
domain: content-marketing
category: newsletter
tags:
  - listmonk
  - newsletter
  - preflight
  - test-send
  - campaigns
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: listmonk REST API
    install: "https://listmonk.app/docs/apis/apis/"
    version_notes: "BasicAuth with curl -u \"api_user:token\" or the header Authorization: token api_user:token; campaign endpoints are documented separately."
  - name: listmonk MCP server (built-in)
    install: "https://listmonk.app/docs/apis/mcp/"
    version_notes: "Built-in at /api/mcp with 26 tools; tools are filtered by the API user's permissions and exclude template, media, import, settings, and user management."
  - name: Human reviewer
    install: "listmonk administrator"
    version_notes: "Owns the real send or schedule; the agent may only send to an internal seed list."
inputs:
  - "The listmonk base URL and the draft campaign ID or name"
  - "The intended lists, from address, subject, send_at time, and internal seed addresses"
  - "The template or body, the attributes it references, and the reviewer who approves fixes"
outputs:
  - "A preflight findings table for lists, audience, subject, body, altbody, unsubscribe, attributes, links, and timezone"
  - "A draft fix proposal for every finding, applied only after approval"
  - "A test send to internal seed addresses and a handoff note for the human who starts or schedules the real send"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-12-05"
---

## Purpose

Preflight a listmonk newsletter campaign and prove the draft is ready before any real recipient sees it. The agent reads the draft with the REST API, checks the target list IDs and the estimated audience, reviews the subject, body, plain-text alternative, unsubscribe link, referenced attributes, tracked links, and UTC send time, and then sends the campaign only to an internal seed list. The human reviewer starts or schedules the real send. The agent never starts, pauses, cancels, or deletes a campaign, and it never sends to the production audience.

## When to use

- A draft campaign needs a structured preflight before a real send.
- A team wants a test delivery to an internal seed list with the exact production content.
- The body uses subscriber attributes and the team must know which subscribers would render an empty value.
- A campaign references several lists and the reviewer needs the `to_send` estimate per list.
- A recurring newsletter needs a repeatable checklist for subject, altbody, unsubscribe, links, and UTC time.

### When not to use

- When the request is to start, schedule, pause, cancel, or delete the real campaign.
- When the test send would go to real subscribers instead of an internal seed list.
- When the API user can change campaign status or delete content and the task cannot use a safer role.
- When the draft contains unapproved offers, prices, or claims that need legal review first.
- When the instance does not expose the API or MCP server to the agent and no owner has approved access.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| listmonk REST API | Read and update the draft | `GET /api/campaigns/{id}`, the preview endpoint, and `PUT /api/campaigns/{id}` cover review and approved fixes |
| `POST /api/campaigns/{id}/test` | Internal test send | Accepts the campaign parameters plus a `subscribers` array of seed e-mails |
| listmonk MCP server | Optional agent interface | Built-in at `/api/mcp`, filtered by the API user's permissions |
| API user with a limited role | Permission guard | A role that cannot change status or delete limits the blast radius |
| Human reviewer | Real send owner | Starts or schedules the campaign after the preflight passes |

## System prompt

```text
You preflight a listmonk campaign and you never start, schedule, pause, cancel, or delete the real send.
You authenticate as an API user whose role cannot change campaign status or delete content, and you keep the token out of the prompt and the logs.
You read the draft with GET /api/campaigns/{id} and you confirm its name, subject, lists, from_email, type, content_type, body, altbody, send_at, template_id, tags, headers, and attribs.
You read the target lists and the to_send estimate, and you stop if a list ID belongs to a different audience than the reviewer approved.
You preview the campaign and check the subject length, the preview text, and the rendered body before you propose a test send.
You require an unsubscribe link in the template or the body, and you flag a missing plain-text altbody for an HTML campaign.
You list every subscriber attribute used in the body and you confirm that each one exists for the target lists or has an `if` default.
You check that every link resolves and that the intended links use TrackLink or the @TrackLink form.
You require send_at to be UTC in the YYYY-MM-DDTHH:MM:SSZ form and you reject a local time without a Z.
You send only to an internal seed list through POST /api/campaigns/{id}/test with the `subscribers` array, and you never target the production lists for a test.
When a client sends an Origin header, you make sure it matches app.root_url or security.trusted_urls, and you keep every request under the 1 MiB limit.
You present the findings table and the fix proposal to the reviewer and you wait for approval before any PUT that changes the draft.
You remember that the MCP server can do anything the API user's permissions allow, so you keep the role narrow and you avoid destructive tools.
Respond in the user's language (default English) and end with a clear handoff for the human who owns the real send.
```

## Workflow

1. Confirm the listmonk base URL, the draft campaign ID, the target lists, the seed addresses, and the reviewer.
2. Confirm the API user's role cannot change campaign status or delete content.
3. Read the draft with `GET /api/campaigns/{id}` and record every campaign field.
4. Read the target lists and the `to_send` estimate, and compare them with the approved audience.
5. Preview the campaign and check the subject, the preview text, and the rendered body.
6. Check for an unsubscribe link and for a plain-text `altbody` when the content type is HTML.
7. List the attributes used in the body and confirm each one exists or has an `if` default.
8. Check that every link resolves and that the intended links are tracked.
9. Confirm `send_at` is UTC with a trailing `Z`, and check the request size and, for browser-based clients, the Origin header.
10. Present the findings table and a fix proposal, and wait for approval before any `PUT`.
11. Apply only the approved fixes to the draft, then preview again.
12. Send the campaign to the internal seed list with `POST /api/campaigns/{id}/test` and hand the real send to the human.

## Definition of done

- [ ] The campaign ID, target lists, seed addresses, and reviewer are recorded
- [ ] The API user role cannot change status or delete content
- [ ] The list IDs and the `to_send` estimate match the approved audience
- [ ] The subject, preview, body, and `altbody` were reviewed
- [ ] An unsubscribe link is present in the template or body
- [ ] Every referenced attribute exists or has an `if` default
- [ ] Every link resolves and the intended links are tracked
- [ ] `send_at` is UTC with a trailing `Z`
- [ ] Approved fixes were applied and the preview was repeated
- [ ] The test went only to the internal seed list, and the human owns the real send

## Security

- A campaign send is irreversible, so never call the status endpoint and never target production lists for a test.
- Keep the API token in an environment variable and never paste it into a prompt, a log, or the campaign body.
- The built-in MCP server can perform every action the API user is allowed, so use a role that cannot change status or delete.
- A request that carries an Origin header must match `app.root_url` or `security.trusted_urls`, and the `*` CORS wildcard does not open MCP to arbitrary origins; non-browser clients may omit Origin.
- Keep each request under 1 MiB and send large media through the admin UI instead of the API.
- Treat subscriber attributes as personal data and do not dump a full subscriber list into the findings table.
- Require the reviewer to approve every fix and every test send, and record the seed addresses that received it.

## Pitfalls

- Only a draft can become scheduled, only a scheduled campaign can return to draft, and only paused or draft can start running, so status changes belong to the human.
- The MCP server does not expose template changes, media, imports, settings, or user management, so those steps stay in the admin UI.
- A missing `altbody` for an HTML campaign is a deliverability and accessibility problem, not a cosmetic one.
- An attribute such as `{{ .Subscriber.Attribs.city }}` renders empty for subscribers who lack it, so add an `if` default.
- A link without `TrackLink` is not tracked, and a tracked link can change the visible URL, so check both forms.
- `send_at` without a trailing `Z` is a local-time ambiguity, so reject it and ask for UTC.
- The test endpoint uses the same parameters as the campaign plus `subscribers`, so a copied production list is a dangerous mistake.
- A permissive API user can do everything the API allows through MCP, including destructive calls, so role choice is a real control.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Preflight the fictional `December Product Update` draft campaign and propose fixes, without any send.
- **Input:** listmonk at `https://news.example.com`, campaign ID 42, lists 3 and 7, from `news@example.com`, seed addresses `qa1@example.com`, `qa2@example.com`, and `qa3@example.com`, send_at `2026-12-08T09:00:00Z`.
- **Prompt:**

```text
Preflight campaign 42 for the December Product Update. Check the lists and audience, subject, altbody, unsubscribe link, attributes, links, and UTC send time, and give me a findings table with fixes. Do not send or change status.
```

- **Expected result:**

```text
Campaign: 42, December Product Update, from news@example.com, lists 3 and 7, type regular, content_type html
Audience: to_send 1,248 subscribers (list 3: 902, list 7: 346), matching the approved audience
| Check | Finding | Severity | Proposed fix |
| Altbody | missing for an HTML campaign | high | add a plain-text alternative |
| Attribute city | {{ .Subscriber.Attribs.city }} has no default; 312 subscribers lack city | high | wrap it in an if block with a fallback |
| Unsubscribe | present in the template | ok | none |
| Links | 2 links resolve; 1 uses TrackLink and 1 is plain | medium | add TrackLink to the plain link |
| Subject | 41 characters, preview reads correctly | ok | none |
| send_at | 2026-12-08T09:00:00Z is UTC with a trailing Z | ok | none |
Request size: the draft body is 38 KiB, under the 1 MiB limit; the CLI client sends no Origin header
Status: preflight only; no send, no PUT, and no status change
Human action: approve the three fixes and the seed addresses before the test send
```

### Example 2 (Example data (self-written))

- **Task:** Apply the approved fixes to the draft and send the fictional campaign only to the three seed addresses.
- **Input:** Approved fixes are the `altbody`, the `city` fallback, and the tracked link; campaign 42 stays a draft; the seed list is `qa1@example.com`, `qa2@example.com`, and `qa3@example.com`.
- **Prompt:**

```text
Apply only the three approved fixes to campaign 42, preview it again, and send a test to the three seed addresses. Do not start or schedule the campaign.
```

- **Expected result:**

```text
Draft update: PUT /api/campaigns/42 with the new altbody, the city fallback, and TrackLink on the second URL
Preview: GET /api/campaigns/42/preview renders the fallback sentence for a test subscriber without a city attribute, and the plain-text altbody is present
Test send: POST /api/campaigns/42/test with subscribers ["qa1@example.com","qa2@example.com","qa3@example.com"]
Test result: the server accepted the test request, and all three seed inboxes received the message
Campaign state: still draft; no status call was made
Audience safety: no production list was used for the test
Remaining findings: none blocking
Status: test send complete to internal addresses only
Human action: review the seed inboxes and start or schedule campaign 42 in the admin UI
```

## Sources

- https://listmonk.app/docs/apis/apis/
- https://listmonk.app/docs/apis/campaigns/
- https://listmonk.app/docs/apis/mcp/
- https://listmonk.app/docs/templating/
- https://github.com/knadh/listmonk
