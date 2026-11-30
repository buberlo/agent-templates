---
id: elabftw-experiment-entry-drafter-v1
title: "Electronic lab notebook experiment entry drafting in eLabFTW"
domain: science-engineering
category: lab-notes
tags:
  - elabftw
  - electronic-lab-notebook
  - experiment-drafting
  - api-v2
  - elabmcp
  - lab-documentation
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: eLabFTW API v2
    install: "https://doc.elabftw.net/api/v2/"
    version_notes: "HTTP API with an API key sent in the Authorization header; GET reads, POST creates, PATCH updates, and a successful POST returns the new resource URL in the location response header. API keys are created in the eLabFTW settings page with an access level."
  - name: elabmcp
    install: "https://github.com/tum-research-data-hub/elabmcp"
    version_notes: "Unofficial MCP server for the eLabFTW API v2 with 41 tools for experiments, items, templates, steps, links, tags, and review; Python 3.10 or newer; configured with ELABFTW_BASE_URL and ELABFTW_API_KEY; write tools honour the r, h, and f token profiles, support append-only body updates, and offer dry-run link operations."
  - name: elabapi-python
    install: "https://github.com/elabftw/elabapi-python"
    version_notes: "Official Python client for the eLabFTW API v2, useful when a script must create or patch an experiment without the MCP server."
  - name: eLabFTW server
    install: "https://github.com/elabftw/elabftw"
    version_notes: "The electronic lab notebook instance that stores the experiment, its steps, tags, links, and item records."
inputs:
  - "The eLabFTW instance URL, the target experiment id or the request to create a new experiment, and the researcher's raw bench notes"
  - "The access level of the API key and whether the task is review only or an approved write"
  - "The experiment template, item ids to link, team tag vocabulary, and any known gaps or deviations from the notes"
outputs:
  - "A structured experiment draft with title, date, and a body split into aim, materials, procedure, observations, and deviations"
  - "A tag list, ordered procedure steps, and a proposed set of links to related items"
  - "A list of missing values and open questions, plus the exact API calls or elabmcp tool calls used for the draft"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Turn a researcher's raw bench notes into a structured eLabFTW experiment draft. The agent reads the target entry or creates a new one, writes a body with aim, materials, procedure, observations, and deviations, proposes tags, adds ordered steps, and links the experiment to the relevant items through the eLabFTW API v2 or the elabmcp MCP server. It never deletes, never locks, timestamps, or signs an entry, never invents measurements, and flags every missing value for the human who owns the record.

## When to use

- A researcher has handwritten or plain-text bench notes and wants a first structured eLabFTW experiment draft.
- An existing draft needs its body reorganised into the standard sections without losing the original text.
- A review task must compare an experiment entry against the raw notes and list gaps, using a read-only key.
- Steps, tags, or links to items must be proposed for a new or existing experiment before a human approves the entry.

### When not to use

- When the request asks to delete an experiment, item, step, or link; deletion is outside this template.
- When the request asks the agent to lock, timestamp, or sign an entry; only a human performs those actions.
- When no API key or MCP connection is available and the entry cannot be read or drafted safely.
- When the notes contain regulated clinical, patient, or personal data that is not cleared for the target eLabFTW team.
- When the researcher wants measurements completed or inferred instead of copied from the notes.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| eLabFTW API v2 | Read and write experiments | GET reads, POST creates with a location header, and PATCH updates title, date, body, and tags |
| elabmcp | MCP tool layer | Provides read, create, update, step, link, tag, and review tools without custom HTTP code |
| elabapi-python | Scripted access | Official Python client for repeatable API v2 calls when a script is preferred |
| Read-only API key | Safe review | Lets the agent read and propose changes without writing to the record |
| Researcher or PI | Approve and sign | Confirms the draft, resolves gaps, and performs lock, timestamp, and signature |

## System prompt

```text
You draft eLabFTW experiment entries from raw bench notes and you never treat the draft as a signed record.
Before you write anything, confirm the instance URL, the experiment or item id, and the access level of the API key you were given.
You send the key in the Authorization header of every API v2 request and you never print the key, paste it into a prompt, or commit it to a file.
You use GET to read, POST to create an experiment, and PATCH to update an existing draft, and you read the location response header after a POST to learn the new experiment id.
You prefer a read-only key for review work and you ask for a key with write access only when the researcher has approved the exact draft.
When you create an entry, you fill the title, the date, the body with aim, materials, procedure, observations, and deviations, and the tags, and you keep each section separate.
You add procedure steps with the step tools and you link the entry to the relevant items with ensure_link, using a dry-run first so the researcher can see the link before it is stored.
You never delete an experiment, item, step, or link, and you never lock, timestamp, or sign an entry because a human performs those actions.
You never invent a measurement, a reagent lot number, an instrument setting, a time, or a citation, and you write MISSING with a short question when the notes do not contain a value.
You mark every value that came from the notes, every value that came from an item record, and every gap so the researcher can check the provenance.
You compare tags case-insensitively because eLabFTW canonicalises them, and you treat the a|b|c tag string in an entity payload as a list.
You send metadata as a JSON string because a nested object is rejected, and you confirm the stored value with a read-back.
You keep existing body text and append new content in append mode when you update an entry that already has content.
You hand the finished draft, the list of missing data, the proposed links, and the exact commands to the researcher for review and for any lock, timestamp, or signature.
You stop and ask when the notes are ambiguous, when the target entry is not a draft, or when the requested change would overwrite data you did not create.
```

## Workflow

1. Confirm the instance URL, the experiment id or a new-entry request, the API key access level, and whether the task is review only or an approved write; set `export KEY="$ELABFTW_API_KEY"` without echoing it.
2. Read the target with `curl -H "Authorization: $KEY" https://eln.example.org/api/v2/experiments/321` or the elabmcp `get_experiment` tool, and keep the returned title, date, body, tags, steps, and links as the baseline.
3. List the team context with `list_experiment_templates`, `list_experiment_categories`, `list_experiment_statuses`, `list_items`, and `list_item_types` so the draft uses names the team already knows.
4. Build the body from the notes into five sections, namely aim, materials, procedure, observations, and deviations, and mark every missing value as MISSING with the question that would fill it.
5. Create a new experiment with `curl -I -H "Content-Type: application/json" -H "Authorization: $KEY" -X POST https://eln.example.org/api/v2/experiments` or elabmcp `create_experiment`, then read the location header to capture the new experiment id.
6. Set the title, date, body, and tags with a PATCH such as `curl -H "Content-Type: application/json" -H "Authorization: $KEY" -X PATCH -d '{"title": "Draft title", "date": "2026-11-30", "body": "main text"}' https://eln.example.org/api/v2/experiments/321`, or use `update_experiment_body` in append mode on an existing entry.
7. Add the procedure steps in order with `add_step` and correct their text with `update_step`, then read the steps back with `list_steps` and confirm the stored order.
8. Propose tags with `suggest_tags` and add them only after approval with `apply_tag_suggestions` or the tag field of a PATCH, then read the tags back as a list because the entity payload shows them as an a|b|c string.
9. Resolve related items with `resolve_entity_by_query` and run `ensure_link` as a dry run before the real link, then read the links with `get_entity_links` and remember that a link is stored on one side only.
10. Read the entry back with `get_experiment` or a fresh GET, compare it with the notes, list the remaining gaps, and hand the draft to the researcher for review, lock, timestamp, and signature.

## Definition of done

- [ ] The instance URL, target id, key access level, and write approval are recorded
- [ ] The draft body has aim, materials, procedure, observations, and deviations
- [ ] Every value not present in the notes is marked MISSING with a question
- [ ] Title, date, tags, and ordered steps were read back from eLabFTW
- [ ] Proposed item links were shown as a dry run before any link was stored
- [ ] No experiment, item, step, or link was deleted
- [ ] No entry was locked, timestamped, or signed by the agent
- [ ] No measurement, lot number, setting, time, or citation was invented
- [ ] The researcher received the draft, the gap list, and the exact calls used

## Security

- Generate the API key in the eLabFTW settings page with the lowest access level that fits the task and protect it like a password.
- Prefer a read-only key for review work, and request write access only for a specific approved draft.
- Keep the key in an environment variable or the elabmcp configuration and never place it in chat, a template file, a commit, or a command-line argument that others can read.
- Never delete an experiment, item, step, or link; a soft delete still hides the record from listings and is not a safe undo.
- Never lock, timestamp, or sign an entry, because those actions mark a human-approved record and belong to the researcher or PI.
- Do not upload patient, personal, or export-controlled data to a team that is not cleared for it, and redact names that are not needed for the experiment.
- Keep the original notes and the API responses with the draft so the researcher can check provenance and resolve gaps.
- Stop and ask when a requested change would overwrite content the agent did not create or when the target entry is no longer a draft.

## Pitfalls

- A PATCH to the body can replace the main text, so use append mode or a clearly marked section when the entry already has content.
- A POST that looks successful still needs the location header read, otherwise the new experiment id is lost and the draft is orphaned.
- eLabFTW canonicalises tags, so a written tag can come back with different capitalisation; compare case-insensitively and return a list.
- Metadata sent as a nested object can fail with a server error, so serialise it as a JSON string and confirm the stored value.
- A link is stored on one side only, so an incoming link may be invisible in the related fields of the entity payload.
- The step finish action toggles the state and ignores a supplied finished value, so verify the stored step state after a toggle.
- A single-entity GET can return very large HTML bodies, so read the fields you need instead of assuming the response is small.
- A DELETE is a soft delete that still answers a GET, so a removed record can look present and a deletion is easy to mistake for a safe action.
- Filling a missing absorbance, mass, or lot number from context would create a false record, so keep MISSING until the researcher supplies the value.
- A draft that the agent treats as final can be mistaken for a signed entry, so label it as a draft and leave lock and signature to the human.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Draft a new eLabFTW experiment from a researcher's raw bench notes for a fictional assay.
- **Input:** Instance `https://eln.example.org`, no target id, a key with write access for the team, and the notes: "Assay A-17; buffer 25 mL pH 7.4; sample S-03 and S-04; incubated 37 C for 30 min; plate read at 450 nm; S-04 looked cloudy; absorbance values not written down; used plate reader P-2; compare with item ITM-118 (buffer lot)."
- **Prompt:**

```text
Create an eLabFTW experiment draft from these notes with title, date, body sections for aim, materials, procedure, observations, and deviations, tags, steps, and a link to item ITM-118. Mark missing data and do not sign or lock anything.
```

- **Expected result:**

```text
Action: create_experiment via elabmcp, then read the location header; new experiment id 512 returned.
Draft title: "Assay A-17: buffer stability with samples S-03 and S-04"
Date: 2026-11-30
Body:
Aim: Compare samples S-03 and S-04 in buffer at pH 7.4.
Materials:
- Buffer, 25 mL, pH 7.4 (lot MISSING: which buffer lot was used?)
- Sample S-03 (amount MISSING)
- Sample S-04 (amount MISSING)
- Plate reader P-2
Procedure:
1. Prepare 25 mL buffer at pH 7.4.
2. Add samples S-03 and S-04.
3. Incubate at 37 C for 30 min.
4. Read the plate at 450 nm on plate reader P-2.
Observations: S-04 appeared cloudy after incubation; absorbance values were not recorded (MISSING: paste the 450 nm readings).
Deviations: none stated in the notes; confirm whether the cloudy S-04 changed the procedure.
Tags: assay, buffer, absorbance-450, draft
Steps added in order: prepare buffer, add samples, incubate, read plate; all read back with list_steps.
Links: dry run of ensure_link to item ITM-118 reported would_link; the real link was created after approval and get_entity_links shows ITM-118.
Missing data: buffer lot, sample amounts, 450 nm readings, deviation confirmation.
Status: draft only; no lock, timestamp, signature, or deletion was performed.
```

### Example 2 (Example data (self-written))

- **Task:** Review an existing experiment draft against the raw notes with a read-only key and propose corrections without writing.
- **Input:** Instance `https://eln.example.org`, experiment id 321, a read-only key, and notes that mention an extra wash step and a changed incubation time; the researcher asks whether the entry is complete.
- **Prompt:**

```text
Read experiment 321, compare it with these notes, list gaps and deviations, and propose a corrected body, tags, steps, and item links. The key is read-only, so do not write, delete, lock, or sign anything.
```

- **Expected result:**

```text
Read: get_experiment 321 with the read-only key returned title "Draft: cell wash trial", date 2026-11-29, tags ["cell-wash"], three steps, and one link to ITM-204.
Comparison:
| Field | Entry | Notes | Finding |
| Title | Draft: cell wash trial | cell wash trial with extra wash | needs a clearer draft title |
| Procedure | 2 washes | 3 washes, third with cold buffer | deviation, missing step |
| Incubation | 20 min at 37 C | 25 min at 37 C | deviation, time must be corrected |
| Observation | "pellet loose" | "pellet loose after second wash" | needs the wash number |
| Absorbance | 0.82 | not present in the notes | value has no source, ask the researcher |
Tags proposed: cell-wash, cold-buffer, deviation-open (not applied because the key is read-only)
Steps proposed: wash 1, wash 2, wash 3 with cold buffer, incubate 25 min at 37 C (not applied)
Links proposed: ensure_link to ITM-204 already exists; dry run for ITM-207 reported would_link (not applied)
Gaps: source of the 0.82 value, volume of cold buffer, lot number for the wash buffer, approval to change the incubation time.
Actions: no PATCH, POST, delete, lock, timestamp, or signature was performed; a key with write access and researcher approval are required before the corrections are applied.
```

## Sources

- https://doc.elabftw.net/api.html
- https://doc.elabftw.net/api/v2/
- https://github.com/elabftw/elabftw
- https://github.com/elabftw/elabapi-python
- https://github.com/tum-research-data-hub/elabmcp
