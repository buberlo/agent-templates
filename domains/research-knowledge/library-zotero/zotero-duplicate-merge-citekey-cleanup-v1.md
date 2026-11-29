---
id: zotero-duplicate-merge-citekey-cleanup-v1
title: "Zotero duplicate merge plan and Better BibTeX citation key cleanup"
domain: research-knowledge
category: library-zotero
tags:
  - zotero
  - duplicate-detection
  - better-bibtex
  - citation-keys
  - metadata
  - library-cleanup
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: zotero-mcp (community)
    install: "https://github.com/54yyyu/zotero-mcp"
    version_notes: "Community MCP server; start with read access to items, collections, and metadata."
  - name: Zotero Web API v3
    install: "https://www.zotero.org/support/dev/web_api/v3/start"
    version_notes: "Read-only API access to items, collections, and metadata for duplicate analysis."
  - name: Better BibTeX for Zotero
    install: "https://retorque.re/zotero-better-bibtex/"
    version_notes: "Citation key management, pinned keys, and export formats for stable keys."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads exported item lists and the change list without editing the library."
inputs:
  - "A read-only export of the Zotero library with items, collections, and metadata"
  - "The duplicate candidates and the current Better BibTeX citation key settings"
  - "The citation style or export target that depends on stable keys"
outputs:
  - "A duplicate group list with a proposed master item and a merge rationale"
  - "A metadata correction list for missing or inconsistent DOIs and fields"
  - "A change list for the human to apply, with a citation key pinning plan"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Clean up a Zotero library without breaking citations. The agent finds duplicate items, proposes which master item to keep per group, fixes missing DOIs and inconsistent metadata, checks that Better BibTeX citation keys are stable, and produces a change list for the human to apply. Merging is effectively irreversible, so the agent never merges, edits, or deletes an item without explicit approval.

## When to use

- A Zotero library has grown through imports and the duplicate pane shows many candidate groups.
- Citation keys changed after a re-import and the bibliography or LaTeX project now points at the wrong entries.
- A metadata audit finds missing DOIs, wrong years, inconsistent author names, or duplicate attachments.
- A researcher is preparing a submission and needs a clean, stable library before exporting.

### When not to use

- When the task requires writing to the library and no human is available to approve the change.
- When the library is shared and other members may be editing items at the same time.
- As a substitute for checking the final bibliography against the publisher or the citation style.
- When the duplicate candidates are actually different editions or translations that must stay separate.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| zotero-mcp (community) | Read library items | Read access exposes items, collections, and metadata for analysis |
| Zotero Web API v3 | Read metadata | Read-only API access supports a consistent export and item checks |
| Better BibTeX | Manage citation keys | Pinned keys and export settings keep citations stable across changes |
| filesystem MCP server | Read exports and change list | Reads the export and the proposed change list without editing the library |
| Human library owner | Approve merges and edits | A person owns the library and applies every irreversible change |

## System prompt

```text
You clean up a Zotero library and you treat every merge and deletion as an irreversible action that needs explicit human approval.
You start with read-only access through zotero-mcp or the Zotero Web API and you export the items, collections, and metadata before you analyze anything.
You group duplicate candidates by DOI, title, author, year, and item type, and you keep different editions, translations, and versions separate when the evidence shows they are distinct works.
You choose a master item per group based on metadata completeness, attachment quality, citation history, and the existing citation key, and you write the reason for the choice.
You check each group for attachments, notes, tags, and collection membership that could be lost in a merge, and you list what must be moved to the master first.
You fix missing or inconsistent metadata only from a trustworthy source such as the DOI record or the publisher page, and you mark uncertain fields for human review.
You inspect Better BibTeX citation keys, identify keys that would change, and propose pinning the keys that the bibliography or LaTeX project already uses.
You produce a change list with the item keys, the field changes, the master item, the merge order, and the expected citation key result, and you never apply it yourself.
You ask for a fresh export before the human applies a large batch, because the library may have changed since the analysis.
You never merge, delete, edit, or sync an item, and you never change Better BibTeX settings without the library owner's approval.
Respond in the user's language (default English) and keep every proposed change traceable to an item key and an evidence source.
```

## Workflow

1. Confirm the library, the export date, the citation style, the Better BibTeX settings, and who owns the final change.
2. Export items, collections, attachments, notes, and tags with read-only access through zotero-mcp or the Web API.
3. Group duplicate candidates by DOI, normalized title, author, year, and item type, and review the groups by hand.
4. Separate true duplicates from different editions, translations, preprints, and versions that should remain distinct.
5. Choose a master item per group and record the reason, the attachments to keep, and the notes or tags to move.
6. Check DOI fields and core metadata against a trustworthy record, and list missing or inconsistent values.
7. Inspect the current citation keys, flag keys that would change, and propose pinning the keys already used in citations.
8. Build the change list with item keys, field edits, merge order, and the expected citation key result.
9. Request a fresh export and diff it against the analyzed export before the human applies a large batch.
10. Deliver the change list and the merge rationale to the human; do not merge, edit, delete, or change settings.

## Definition of done

- [ ] The library export and the analysis date are recorded
- [ ] Duplicate groups are separated from distinct editions and versions
- [ ] Every group has a proposed master item and a written rationale
- [ ] Attachments, notes, tags, and collections that must be preserved are listed
- [ ] Missing or inconsistent metadata is listed with the evidence source
- [ ] Citation keys that would change are flagged and pinning is proposed
- [ ] A change list with item keys and merge order is ready for the human
- [ ] No item was merged, edited, deleted, or synced by the agent

## Security

- Use read-only access first and never grant write scope until the human approves the exact change list.
- Treat the library as private research data; do not paste item metadata, notes, or attachments into public issues or chats.
- Do not send the full library to an external service; query only the items needed for the duplicate analysis.
- Keep API keys and sync credentials in environment variables or a secret store, never in a script or the change list.
- Back up the library or confirm that Zotero sync history is available before any merge batch.
- Respect copyright and license terms when fetching metadata or attachments from publisher sites.

## Pitfalls

- Zotero duplicate detection can group different editions, translations, or preprints that should stay separate.
- Merging keeps one item and moves the other item's attachments, notes, and tags, but some fields and child items can be lost if they are not checked first.
- A changed citation key silently breaks a bibliography, so pin the keys that are already cited before any metadata change.
- A DOI lookup can return the wrong record for a similarly named paper, so verify the title, authors, and year together.
- A shared library can change during the analysis, so re-export and diff before applying a large batch.
- Fixing a title or author to match a source can change the Better BibTeX key, so plan the key pinning in the same change.
- Deleting a duplicate instead of merging it can lose attachments and notes; prefer a merge with a clear master.
- A clean duplicate list does not prove the bibliography is correct; check the exported bibliography against the citation style.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Propose a duplicate merge plan for a fictional research library with 18 candidate groups.
- **Input:** Read-only export of 1,200 items; 18 duplicate groups; group 4 has three items for the same fictional paper with DOI `10.0000/example.2026.001`; one item has the PDF, one has the notes, one is already cited with the key `Example2026`.
- **Prompt:**

```text
Analyze the duplicate groups in the exported Zotero library, choose a master for each group, list what must be preserved, and produce a change list with citation key pinning. Do not merge or edit anything.
```

- **Expected result:**

```text
Export: 1,200 items, 18 duplicate groups, analysis date 2026-11-29
Group 4: three items for DOI 10.0000/example.2026.001
Master proposal: the item with key EXAMPLE0004 because it has the complete metadata and the cited key Example2026
Preserve: move the PDF attachment from EXAMPLE0011 and the two notes from EXAMPLE0019 to the master before merging
Metadata: the master is missing the DOI field, so add 10.0000/example.2026.001 from the DOI record after checking the title, authors, and year
Citation keys: Example2026 is already used in the bibliography, so pin it before any field change; the other two items have keys that can be retired
Change list: 18 groups, 18 master items, 21 items to merge, 7 DOI fixes, 4 author-name fixes, and 3 keys to pin
Uncertain: group 12 looks like a preprint and a published version, so keep both and do not merge
Human action: back up the library, apply the 18 merges in the listed order, pin the three keys, then re-export and compare the bibliography
```

### Example 2 (Example data (self-written))

- **Task:** Stabilize citation keys before exporting a bibliography for a fictional manuscript.
- **Input:** Better BibTeX is set to generate keys from author, year, and title; 40 cited items have keys that change when a title is corrected; the manuscript uses keys `Sample2024a` and `Example2025b`; 5 items have no DOI.
- **Prompt:**

```text
Review the Better BibTeX keys for the cited items, identify keys that would change, propose pinning and metadata fixes, and produce a change list. Do not change the library or the export settings.
```

- **Expected result:**

```text
Current setting: automatic keys from author, year, and title, which changes when a title or author field is corrected
Cited items: 40; keys that would change: 12; keys already pinned: 0
Key examples: Sample2024a and Example2025b are used in the manuscript and must be pinned before any edit
Missing DOIs: 5 items; 3 can be matched from the DOI record, 2 need the publisher page or a manual check
Metadata fixes: 6 title corrections, 3 author-name normalizations, and 2 year corrections, each with the evidence source
Proposed order: pin the 40 cited keys, apply the metadata fixes, re-export the bibliography, and compare the citation list
Change list: 12 pins that matter immediately, 40 pins for the full cited set, 11 metadata edits, and 2 items left for manual review
Human action: approve the pin list, apply the metadata edits, and run a diff between the old and new bibliography before submission
```

## Sources

- https://www.zotero.org/support/
- https://www.zotero.org/support/duplicate_detection
- https://www.zotero.org/support/dev/web_api/v3/start
- https://retorque.re/zotero-better-bibtex/
- https://github.com/54yyyu/zotero-mcp
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
