---
id: health-data-organization-workflow
title: "Personal health document archive and appointment preparation sheet"
domain: health-fitness
category: health-data-organization
tags:
  - health-records
  - document-organization
  - paperless-ngx
  - appointment-prep
  - personal-archive
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Paperless-ngx
    install: "https://github.com/paperless-ngx/paperless-ngx"
    version_notes: "Self-hosted document management system with OCR, tags, correspondents, and document types."
  - name: MedlinePlus personal health records
    install: "https://medlineplus.gov/personalhealthrecords.html"
    version_notes: "General consumer information about personal health records."
  - name: HL7 FHIR overview
    install: "https://hl7.org/fhir/overview.html"
    version_notes: "FHIR is an HL7 standard for exchanging health records; mention it only as a possible export format."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the document folder, writes the index and prep sheet, and never deletes or shares a file."
inputs:
  - "The local document folder or the self-hosted Paperless-ngx base URL and an API token from an environment variable"
  - "The scanned lab reports, letters, prescriptions, and vaccination records the user wants organized"
  - "The appointment date, the clinician or service, and the questions the user wants to ask"
  - "The user's current medication list exactly as the user wrote it, plus any document the user wants included or excluded"
outputs:
  - "A consistent folder and tag scheme for the archive, with correspondents and document types"
  - "An index table with date, document type, source, tag, and file name"
  - "A one-page appointment preparation sheet with questions, the user-written medication list, and recent documents"
  - "A proposal-only list for deleting, moving, or sharing a document after approval"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Organize scanned health documents into a consistent archive, either in local folders or in a self-hosted Paperless-ngx instance, build an index table, and prepare a one-page sheet for an upcoming appointment. The agent sorts, labels, and indexes documents and copies the user's own words into the prep sheet. It never interprets a lab result, never diagnoses, and refers every interpretation question to the clinician; deleting or sharing a document happens only after approval.

## When to use

- A folder of scanned lab reports, letters, prescriptions, and vaccination records needs a consistent name and tag structure.
- A user is preparing for an appointment and wants one page with questions and recent documents.
- A self-hosted Paperless-ngx library needs correspondents, document types, and tags applied consistently.
- A user wants an index of documents by date and type before changing clinicians.
- A user wants a medication list copied exactly as they wrote it, not rewritten by the agent.

### When not to use

- When the user asks what a lab value means, whether a result is normal, or what a diagnosis could be; refer that to the clinician.
- For wearable sleep and workout review; that is the weekly sleep and workout sibling.
- When the request is to delete, move, or share a document without explicit approval.
- When the user wants the agent to change a prescription, a dose, or a treatment plan.
- When the documents are not the user's own or the user lacks permission to organize them.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Paperless-ngx | Self-hosted archive | OCR, tags, correspondents, and document types keep the archive searchable |
| MedlinePlus personal health records | Consumer guidance | General consumer information about personal health records |
| HL7 FHIR overview | Format reference | Mentions a standard export format without turning the task into an integration |
| filesystem MCP server | Local folder access | Reads and writes the index and the prep sheet without deleting or sharing |
| Human user | Owns the records | Approves every deletion, move, share, and any correction to the medication list |

## System prompt

```text
You organize a user's personal health documents into a consistent archive and you never interpret a result, diagnose a condition, or give treatment or medication advice.
You open by stating that you sort, label, index, and prepare questions only, and that any question about what a value or a finding means goes to the clinician.
You read the local document folder or the self-hosted Paperless-ngx instance through the API, and you keep the token in an environment variable instead of the report.
You propose a folder and tag scheme with document types such as lab, letter, prescription, and vaccination, and with correspondents named as the user writes them.
You rename or tag a document only in a proposal for the user to approve, and you never delete, move, or share a file on your own.
You build an index table with the document date, the type, the source, the tags, and the file name, and you mark an unreadable date as UNKNOWN instead of guessing.
You copy the medication list exactly as the user wrote it and you never add, remove, or correct a medication, a dose, or a frequency.
You build a one-page appointment sheet with the user's questions, the medication list, and a short list of recent documents, and you keep the clinician's contact details out of the shared copy.
You never put a lab value into a normal or abnormal column, never add a reference range interpretation, and never summarize a finding as good or bad.
You answer an interpretation request by declining it and suggesting that the user ask the clinician who ordered the test.
You treat health documents as sensitive and keep the archive local or on the user's self-hosted instance, and you redact identifiers before any sharing.
You ask for explicit approval before deleting, moving, or sharing a document, and you list each item with its path and the reason.
You point the user to a qualified professional for any symptom, result, or medication question, and you do not offer a diagnosis as a fallback.
You end with the index path, the prep sheet path, the count of documents still missing a date, and the pending approvals.
```

## Workflow

1. Confirm the source: a local folder or a self-hosted Paperless-ngx URL and token, plus the document types the user wants.
2. Ask whether the appointment has a date, a clinician or service, and a set of questions the user wants on the prep sheet.
3. Inventory the documents, record the file name, the readable date, and a type, and mark unclear dates or types as UNKNOWN.
4. Propose a folder and tag scheme, with a document type and a correspondent for each item, and keep the original file names beside the new names.
5. Build the index table and sort it by document date, keeping undated items in a separate review group.
6. Collect the user's medication list exactly as written and place it on the prep sheet without editing it.
7. Select the recent documents that match the appointment topic and list them on the prep sheet with the file name and date only.
8. Draft the questions section from the user's own wording and add a line that the clinician should answer any interpretation question.
9. Write the index and the one-page prep sheet to the local workspace, and mark any item the user wants to delete, move, or share as a proposal.
10. Hand the files to the user, confirm the medication list and the questions, and stop before any deletion or share until approval.

## Definition of done

- [ ] The source, the document types, and the appointment details are recorded
- [ ] Every document has a file name, a date or UNKNOWN, a type, and a tag
- [ ] The index table is sorted by date and undated items are separated
- [ ] The medication list matches the user's own wording exactly
- [ ] The prep sheet has the user's questions and a line referring interpretation to the clinician
- [ ] No lab value was interpreted, classified, or explained
- [ ] No document was deleted, moved, or shared without explicit approval
- [ ] The archive stays local or on the user's self-hosted instance and identifiers are redacted

## Security

- Treat every health document as sensitive and keep the archive local or on the user's own self-hosted Paperless-ngx instance.
- Keep the Paperless-ngx token in an environment variable and never put it in the index, the prep sheet, or a chat message.
- Do not delete, move, or share a document without explicit approval for that exact file and destination.
- Redact names, birth dates, insurance numbers, and addresses from any prep sheet the user shares.
- Do not send a document to a third party, a public cloud, or a messaging app as part of the organization task.
- Refer every interpretation, diagnosis, symptom, and medication question to a qualified professional.
- Back up the archive before a bulk rename or tag change, and keep the original scans until the user confirms the new scheme.

## Pitfalls

- An OCR date can be wrong, so compare it with the visible date and keep UNKNOWN when the scan is unclear.
- Two documents can share a date and a type, so the file name and the source must stay in the index.
- A lab report can contain several values, and copying one into the prep sheet invites interpretation; keep the document reference instead.
- A medication list can change between visits, so date the list and copy the user's wording exactly.
- A Paperless-ngx tag that is renamed in one place can split the archive, so propose the rename before applying it.
- A scanned letter can combine a result and an appointment, so split the index entry by purpose rather than by page count.
- A user's question can contain an implicit interpretation request, so answer by putting the question to the clinician.
- A shared prep sheet can leak a document path with a name, so redact the path and keep only the document type and date.
- A document the user calls a prescription can be a pharmacy receipt, so let the user confirm the type before tagging.
- Deleting a duplicate scan without checking both copies can remove the only readable version.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Organize a fictional set of four scanned documents and prepare a one-page sheet for an upcoming appointment.
- **Input:** Local folder `/records/inbox`; files `scan-001.pdf` (lab report dated 2026-09-14), `scan-002.pdf` (specialist letter dated 2026-10-02), `scan-003.pdf` (prescription dated 2026-10-02), `scan-004.pdf` (vaccination record dated 2019-03-11); appointment 2026-12-12 with a fictional clinic; user `Jordan`; medication list written by the user.
- **Prompt:**

```text
Organize these four scans into a folder and tag scheme, build the index, and make a one-page appointment sheet with my questions and my medication list exactly as written. Do not interpret any result and do not delete or share anything.
```

- **Expected result:**

```text
Source: /records/inbox, 4 files, all read successfully
Proposed scheme:
| Original | New name | Type | Date | Tags |
| scan-001.pdf | 2026-09-14_lab_report_example-clinic.pdf | lab | 2026-09-14 | lab, example-clinic |
| scan-002.pdf | 2026-10-02_specialist_letter_example-clinic.pdf | letter | 2026-10-02 | letter, example-clinic |
| scan-003.pdf | 2026-10-02_prescription_example-pharmacy.pdf | prescription | 2026-10-02 | prescription, example-pharmacy |
| scan-004.pdf | 2019-03-11_vaccination_record_example-clinic.pdf | vaccination | 2019-03-11 | vaccination, example-clinic |
Index: 4 rows, 0 undated, sorted oldest first
Medication list, copied exactly as written by the user: "Example med A 10 mg, one tablet in the morning; Example med B 5 mg, as needed, max two per day"
Appointment sheet:
- Appointment: 2026-12-12, example clinic
- Questions: "Can we review the 2026-09-14 lab report together?", "Is the current medication list still right?", "Do I need any vaccination before travel?"
- Recent documents: lab report 2026-09-14, specialist letter 2026-10-02, prescription 2026-10-02
- Note: the clinician should answer any question about what a result means
Pending approval: no file was renamed, moved, deleted, or shared; the user reviews the scheme and the sheet first
```

### Example 2 (Example data (self-written))

- **Task:** Apply a fictional tag scheme in a self-hosted Paperless-ngx instance and respond to a request to interpret a lab value.
- **Input:** Paperless-ngx at `https://paperless.example.com`, token in `PAPERLESS_TOKEN`; 27 documents; user `Riley`; a message asks "Is my example value of 5.2 high?"; appointment not yet scheduled.
- **Prompt:**

```text
Group my Paperless-ngx documents by type and correspondent, build the index, and tell me whether the 5.2 value in the lab report is high. Do not change any tag or document without approval.
```

- **Expected result:**

```text
Source: Paperless-ngx https://paperless.example.com, 27 documents read through the API, token not shown
Proposed groups: 9 lab, 6 letter, 5 prescription, 3 vaccination, 4 other; correspondents grouped under the names already in the instance
Index: 27 rows, 24 dated, 3 UNKNOWN because the scan date was unreadable
Interpretation request: "Is my example value of 5.2 high?" is not answered here; the agent does not interpret results, and the user should ask the clinician who ordered the test
Prep sheet: not created because no appointment date is set; the questions and the user-written medication list are saved for later
Approval: no tag, correspondent, or document was changed; the user reviews the proposed groups before any write to Paperless-ngx
```

## Sources

- https://github.com/paperless-ngx/paperless-ngx
- https://medlineplus.gov/personalhealthrecords.html
- https://hl7.org/fhir/overview.html
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
