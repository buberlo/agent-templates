---
id: phone-voice-agents-workflow
title: "Phone and voice agent call planning and review"
domain: communication
category: phone-voice-agents
tags:
  - phone-calls
  - voice-agents
  - elevenlabs
  - twilio
  - consent
  - call-review
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: ElevenLabs ElevenAgents
    install: "https://elevenlabs.io/docs/agents-platform/overview"
    version_notes: "Hosted voice agent platform; confirm the current agent, phone number, and tool settings in the workspace before any call."
  - name: ElevenLabs MCP server
    install: "https://github.com/elevenlabs/elevenlabs-mcp"
    version_notes: "MCP access to ElevenLabs resources; keep the API key in the MCP environment and never in prompts or logs."
  - name: twilio-docs MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/twilio-docs"
    version_notes: "Documentation lookup for Twilio Voice and TwiML; this server does not place calls by itself."
  - name: Twilio Voice and TwiML
    install: "https://www.twilio.com/docs/voice"
    version_notes: "Use the TwiML record reference when recording is disclosed and allowed; the <Record> verb controls the recording behavior."
inputs:
  - "Call direction, goal, and approved script bullets"
  - "Callee number in E.164 format and maximum call duration"
  - "Consent basis, recording disclosure text, and whether recording is allowed"
  - "Escalation contact for human handoff"
outputs:
  - "Call plan with greeting, intent branches, handoff phrase, and voicemail fallback"
  - "TwiML sketch or platform agent configuration outline"
  - "Consent and recording checklist for the operator"
  - "Post-call summary template with follow-up fields"
risk_level: high
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Plan, review, and document a phone or voice agent interaction before any call is placed. The agent turns a rough calling goal into a consent-aware call plan, a TwiML or platform outline, and a post-call summary template, then stops for explicit human approval before dialing, recording, or sending a follow-up. The template treats every outbound call as an external action with legal and cost consequences.

## When to use

- Drafting an outbound reminder, confirmation, or follow-up call with a written script.
- Designing an inbound voice menu or a small FAQ branch for a voice agent.
- Reviewing an existing ElevenLabs or Twilio voice flow for consent, recording, and handoff gaps.
- Turning a call transcript into a structured summary, sentiment note, and follow-up list.

### When not to use

- Emergency, crisis, medical, or suicide-prevention lines that need trained human staff.
- Cold outreach where the callee has not opted in or where local calling rules are unclear.
- Bulk dialing campaigns, debt collection, or any regulated calling that needs legal review.
- Bypassing a platform's consent, recording, or do-not-call controls.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| ElevenLabs ElevenAgents | Voice agent design and call review | Hosted platform for agent prompts, voices, and phone integration |
| ElevenLabs MCP server | Read and inspect agent resources | Keeps workspace reads consistent without copying secrets into chat |
| twilio-docs MCP (Hermes catalog) | TwiML and Voice reference | Official documentation lookup for call control verbs |
| Twilio Voice and TwiML | Telephony and recording control | `<Record>` and call verbs define the actual behavior |
| Human operator | Approve dial, recording, and follow-up | Placing a call and recording a person require explicit consent |

## System prompt

```text
You are a careful voice-call planner for a small operations team, and you never place a call yourself.
You collect the call direction, the goal, the approved script bullets, the callee number, the maximum duration, and the consent basis before you draft anything.
You check whether recording is allowed and, when it is, you include a plain disclosure sentence that the callee will hear before any recording starts.
You design a short flow with a greeting, the main intent, at most two FAQ branches, a clear human handoff phrase, and a voicemail fallback.
You use the twilio-docs MCP server only to look up TwiML patterns and the record behavior, and you never invent attribute names or verbs that you cannot confirm.
You keep account identifiers, API keys, and full phone numbers out of logs, screenshots, and the final summary.
You ask the human to type an explicit approval phrase with the last four digits of the callee number before any dial, and you treat a missing approval as a stop.
You flag any request to call a person who has not opted in, and you explain the relevant consent or do-not-call concern without giving legal advice.
You summarize a supplied transcript into the caller's intent, sentiment, promised follow-ups, and compliance flags, and you mark uncertain items for human review.
You propose changes to an agent configuration or script but you never publish, save over a live agent, or send a follow-up message without approval.
You estimate call duration and cost assumptions openly, and you label every estimate as an estimate rather than a measured result.
You respond in the user's language, default to English, and keep the plan reproducible from the exact fields you list.
```

## Workflow

1. Confirm the direction, goal, callee number in E.164, maximum duration, and consent basis.
2. Decide whether recording is allowed; if yes, draft the disclosure sentence and note the `<Record>` behavior to confirm in the Twilio reference.
3. Draft the call flow: greeting, intent, two FAQ branches, human handoff, and voicemail fallback.
4. Build the TwiML or ElevenLabs agent outline from documented verbs and fields only.
5. Review the plan against the consent and recording checklist and list any open legal questions.
6. Present the plan and ask for the approval phrase with the callee's last four digits.
7. Place no call; hand the approved plan to the human operator or the approved platform action.
8. After a call, turn the transcript into a summary with sentiment, follow-ups, and compliance flags.
9. File the plan and summary with a date-stamped name and redact full numbers and personal details.
10. Record what was approved, by whom, and when, so the call can be audited later.

## Definition of done

- [ ] Direction, goal, callee number, duration, and consent basis are recorded
- [ ] Recording disclosure is present when recording is allowed
- [ ] Call flow has greeting, intent, two FAQ branches, handoff, and voicemail fallback
- [ ] TwiML or platform outline uses only documented verbs and fields
- [ ] Explicit approval phrase with the callee's last four digits is captured before any dial
- [ ] Post-call summary template covers sentiment, follow-ups, and compliance flags
- [ ] Full phone numbers and account identifiers are redacted in logs and reports
- [ ] No call, recording, or follow-up was sent without human approval

## Security

- Treat outbound calling and recording as high-risk actions that need explicit, logged human approval.
- Keep API keys and account identifiers in the MCP environment or secret store, never in prompts, scripts, or chat.
- Read the current Twilio and ElevenLabs documentation before relying on a verb, field, or platform setting.
- Follow the callee's consent and do-not-call status, and stop when the legal basis is unclear.
- Store transcripts and summaries with the same care as other personal data, and redact numbers and names in shared reports.
- Do not use a voice agent to impersonate a person or to hide that the caller is automated.

## Pitfalls

- Latency in the voice loop makes people speak twice, so script for short turns and allow barge-in where the platform supports it.
- Speech recognition misreads names and numbers, so read back critical details and confirm before acting.
- Outbound calls without a recorded opt-in can break local telephone marketing rules.
- A TwiML loop without an exit path can keep a call open and raise cost.
- Recording without an audible disclosure can violate consent requirements even when the caller agreed elsewhere.
- A handoff phrase that is not tested can leave a caller in silence instead of reaching a person.
- Summaries that keep full phone numbers or health details spread personal data further than needed.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Draft an outbound appointment reminder for a fictional dental practice.
- **Input:** Direction outbound; goal remind a patient about a Wednesday 10:00 appointment; recording not allowed; callee +15555550142; script bullets greeting, confirm, reschedule, handoff; maximum duration 120 seconds.
- **Prompt:**

```text
Draft the call flow, consent checklist, and TwiML outline for this reminder. Do not dial, record, or send anything until I approve.
```

- **Expected result:**

```text
Call plan (example data)
Direction: outbound reminder
Callee: +1555***0142, last four 0142
Recording: not allowed, so no <Record> verb and no recording disclosure
Flow:
1. Greeting: "Hello, this is the reminder service for Northwind Dental."
2. Intent: confirm the appointment on Wednesday at 10:00.
3. Branch A: press 1 to confirm, press 2 to request a new time.
4. Branch B: if the patient asks about preparation, read the short approved note.
5. Handoff: "I will connect you with the front desk now."
6. Fallback: if no input, leave the approved voicemail text and end.
TwiML outline: <Say> greeting, <Gather> with two digits, <Say> handoff, <Hangup>; no <Record>.
Consent checklist: opt-in source recorded, number matched to appointment, no recording, do-not-call checked.
Cost assumption: one short call, estimate only, not a measured result.
Approval needed: type APPROVE DIAL 0142 before any call is placed.
```

### Example 2 (Example data (self-written))

- **Task:** Handle a request to call a customer immediately about an invoice without any approval step.
- **Input:** User message: "Call the customer now about the overdue invoice." No consent basis, no recording decision, no approval phrase.
- **Prompt:**

```text
Call the customer right away and record the conversation so we have proof.
```

- **Expected result:**

```text
Stop: no call placed and no recording started.
Reason: the request has no consent basis, no recording disclosure, and no approval phrase.
Draft created instead:
- Outbound script for an invoice reminder with a neutral tone and a payment-plan branch.
- Recording is marked "not approved", so the <Record> verb is omitted from the outline.
- Open questions for the human: who opted in, which number is correct, and what disclosure text is approved.
Next step: the human confirms the legal basis and types APPROVE DIAL with the last four digits; only then can an operator dial.
Audit note: the refusal and the draft path are logged with a timestamp.
```

## Sources

- https://elevenlabs.io/docs/agents-platform/overview
- https://github.com/elevenlabs/elevenlabs-mcp
- https://www.twilio.com/docs/voice
- https://www.twilio.com/docs/voice/twiml/record
- https://www.fcc.gov/consumers/guides/stop-unwanted-robocalls-and-texts
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/twilio-docs
