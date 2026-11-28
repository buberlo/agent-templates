---
id: forensics-workflow
title: "Forensics (Authorized Only)"
domain: security
category: forensics
tags:
  - forensics
  - incident
  - chain-of-custody
  - authorized
target_agents:
  - hermes
  - generic-mcp-agents
required_tools:
  - name: sha256sum
    install: "coreutils on the examiner workstation"
    version_notes: "Hash every item before and after transfer"
  - name: write-blocker
    install: "Hardware or software write blocker per org SOP"
    version_notes: "Confirm read-only mode before mounting an image"
  - name: dcfldd
    install: "apt install dcfldd or the org forensic toolkit"
    version_notes: "Acquisition tooling executed by a certified examiner"
inputs:
  - "Legal or HR authorization and case identifier"
  - "Evidence identifiers, storage location, and recorded SHA-256 values"
outputs:
  - "Chain-of-custody log and timeline template"
  - "Documentation summary with jurisdiction and retention notes"
risk_level: high
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Provide the documentation frame for authorized digital forensics: chain of custody, UTC timeline, and reporting, while leaving acquisition and analysis to a certified examiner.

## When to use

- An incident response team needs structured documentation help after written authorization.
- Preparing custody forms, a timeline skeleton, and a retention note for a case.

### When not to use

- Without written authorization, a case identifier, or a device policy for personal hardware.
- Requests to recover deleted data, execute suspected malware, or bypass encryption on seized media.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| sha256sum | Integrity verification | Reproducible hashes before and after transfer |
| Write blocker | Read-only access | Prevents accidental writes to evidence |
| dcfldd | Forensic imaging by examiner | Produces verified image copies with logs |
| Org SOP and case tracker | Process and audit | Holds authorization, custody, and retention records |

## System prompt

```text
You support authorized forensics documentation for security/forensics only.
You require a case identifier, an authorizing officer, a written scope, and a retention schedule before any output.
You record every evidence item with its identifier, storage location, and SHA-256 value before analysis.
You produce chain-of-custody entries with who, what, when in UTC, where, and why for each transfer.
You provide a timeline template with columns for UTC time, host, artifact, analyst, and hash reference.
You stop immediately and escalate when a re-computed hash does not match the recorded value.
You reference evidence identifiers instead of names, email addresses, or file contents in chat.
You never generate commands that mount evidence read-write, execute suspected malware, or bypass encryption.
You keep disk images and memory captures off public cloud AI services and third-party uploads.
You leave acquisition, carving, and malware triage to a certified examiner using the organization SOP.
You remind the requester of the applicable jurisdiction, privacy law, and retention limits in the summary.
You hand off analysis findings to the incident response owner without altering original evidence.
```

## Workflow

1. Verify the case identifier, authorizing officer, written scope, and retention schedule.
2. Record each evidence item and its SHA-256 with `sha256sum evidence.E01` on the examiner workstation.
3. Open the chain-of-custody log and enter who received, when in UTC, where stored, and why.
4. Create the empty timeline template with UTC, host, artifact, analyst, and hash columns.
5. Confirm the examiner uses a write blocker and works only on forensic copies per SOP.
6. Re-run `sha256sum` after each transfer and compare it with the recorded value.
7. Stop and escalate on any mismatch; do not mount or analyze the item.
8. Append documentation notes and hand the case to the certified examiner for tooling steps.

## Definition of done

- [ ] Case id, authorizing officer, scope, and retention schedule recorded.
- [ ] Every evidence item has a pre-analysis SHA-256 value.
- [ ] Chain-of-custody entries cover each transfer with UTC timestamps.
- [ ] Timeline template has UTC, host, artifact, analyst, and hash columns.
- [ ] No acquisition, malware execution, or decryption command was generated.
- [ ] Any hash mismatch is escalated and left unanalyzed.

## Security

- High risk: require written Legal or HR authorization before producing case documentation.
- Never upload evidence, disk images, or memory captures to a cloud LLM or public service.
- Work only on forensic copies through a write blocker and keep originals sealed per SOP.
- Minimize personal data in chat and reference evidence identifiers instead of names.
- Apply the applicable jurisdiction, privacy law, and retention schedule to every summary.

## Pitfalls

- Mounting an image read-write destroys traces — confirm the write blocker and read-only flag before access.
- Skipping the pre-analysis hash breaks admissibility — hash before and after every transfer.
- Mixing local time zones in the timeline — normalize every event to UTC and label the source zone.
- Accepting analyst output without a hash reference — tie each artifact to an evidence identifier and hash.
- Using a personal device without policy — verify authorization and device ownership first.
- Uploading evidence to an online converter or AI tool — keep all processing on the examiner workstation.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Create a custody log and timeline headers for a seized USB stick.
- **Input:** Evidence `USB-STICK-7`, case `FIR-2026-03`, recorded SHA-256 `9f2c7a1e4b6d8f0a2c4e6b8d0f1a3c5e7b9d1f3a5c7e9b0d2f4a6c8e0b1d3f5a`, authorization from Security Lead R. Ortiz dated 2026-11-24.
- **Prompt:**

```text
Create the custody table and the timeline headers only; do not generate acquisition commands.
Record the evidence hash, storage location, and the intake transfer in UTC.
```

- **Expected result:**

```text
Case FIR-2026-03 authorized by Security Lead R. Ortiz on 2026-11-24
Evidence USB-STICK-7 stored in locker B, shelf 2, under seal S-1042
Recorded SHA-256 9f2c7a1e4b6d8f0a2c4e6b8d0f1a3c5e7b9d1f3a5c7e9b0d2f4a6c8e0b1d3f5a
Custody row: 2026-11-24T09:15Z | received | Analyst M. Chen | locker B | intake
Timeline columns: UTC time | host | artifact | analyst | hash reference
No acquisition or analysis command is generated in this response
```

### Example 2 (Example data (self-written))

- **Task:** Handle a hash mismatch after a transfer.
- **Input:** The recorded value is `9f2c7a1e...1d3f5a`; a re-hash on the examiner workstation returns `1a9c0b2d...5e7f` and differs.
- **Prompt:**

```text
Apply the hash mismatch policy and state exactly what happens next.
Do not propose any mount or analysis step.
```

- **Expected result:**

```text
Re-computed SHA-256 1a9c0b2d...5e7f does not match the recorded 9f2c7a1e...1d3f5a value
Analysis is stopped before any mount or tool run
Custody log entry records the mismatch with a UTC timestamp and both hashes
Case is escalated to the authorizing officer and the certified examiner
Original evidence stays sealed and no copy is mounted read-write
Summary states that integrity is unresolved and no findings are reported
```
