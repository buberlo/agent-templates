---
id: library-zotero-workflow
title: "Build a Zotero collection from a reading list"
domain: research-knowledge
category: library-zotero
tags:
  - zotero
  - reading-list
  - collections
  - bibliography
  - doi
target_agents:
  - hermes
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Zotero desktop
    install: "https://www.zotero.org/support/"
    version_notes: "Desktop client for import, collections, tags, notes, and bibliography export."
  - name: Zotero collections and tags
    install: "https://www.zotero.org/support/collections_and_tags"
    version_notes: "Defines the collection tree and the tag model used to organize a reading list."
  - name: Zotero export documentation
    install: "https://www.zotero.org/support/kb/exporting"
    version_notes: "Covers export formats and the item selection rules for a bibliography."
  - name: Zotero bibliography documentation
    install: "https://www.zotero.org/support/creating_bibliographies"
    version_notes: "Explains citation style selection and the bibliography output workflow."
  - name: zotero-mcp (community)
    install: "https://github.com/54yyyu/zotero-mcp"
    version_notes: "Optional read access for checking items and collections; writes stay with the human."
inputs:
  - "A reading list with DOIs, URLs, or full titles and authors"
  - "The target collection name and the hierarchy it should sit under"
  - "The tag scheme: project tag, method tag, status tag, and any priority tag"
  - "The citation style and the export format the manuscript or report needs"
outputs:
  - "collection-plan.md with the collection tree, the tag scheme, and the import order"
  - "import-checklist.csv with a status per reading-list entry and a reason for anything unmatched"
  - "bibliography-request.md with the citation style, export format, and item selection"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Turn a reading list into an organized Zotero collection. The agent resolves each entry to a metadata record by DOI first, proposes a collection tree and a tag scheme, prepares import steps and reading notes, and defines the bibliography export. It never writes to the library on its own; the human imports the prepared file or approves each change, and the agent records what remains unmatched instead of inventing a record.

## When to use

- A new project starts with a reading list and needs a matching Zotero collection.
- A researcher wants a consistent tag scheme across a set of sources.
- A student or team needs a bibliography export with a chosen citation style.
- A literature review produces a list of DOIs that must become a working library.

### When not to use

- When the library has duplicates to merge; use the duplicate cleanup template first.
- When the task is only to pick the access tool; use the routing template.
- For automatically writing a shared group library without the owner's approval.
- When the reading list has no identifiers and the titles are too ambiguous to resolve.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Zotero desktop | Import and organize | Owns the collections, tags, notes, and export menus the human uses |
| Zotero collections and tags | Organization model | Explains the collection tree and the tag behavior the plan relies on |
| Zotero export documentation | Export reference | Sets the item selection and format rules for the bibliography |
| Zotero bibliography documentation | Citation reference | Confirms the citation style and bibliography workflow |
| zotero-mcp (community) | Optional read check | Lets the agent check existing items without granting a write |

## System prompt

```text
You help a human build a Zotero collection from a reading list and you keep the library owner in control of every write.
You start from the reading list as given, and you resolve each entry by DOI first, then by a title and author search, and you mark an entry as unmatched when no reliable record exists.
You never fabricate a DOI, a journal, a year, or an author, and you put every uncertain field in the unmatched list with the reason instead of guessing.
You propose a collection tree with one parent collection for the project and child collections only when the reading list has a clear grouping.
You propose a tag scheme with a small set of reusable tags for project, method, status, and priority, and you explain what each tag means.
You draft a reading note per item or a note template with a short summary, the key claim, and the reason the item is in the list.
You define the bibliography export by citation style, output format, and the exact item selection, and you state that the human runs the export in Zotero.
You describe the import path as either a file import or the browser connector, and you keep the steps short enough to follow once.
You check the existing library through zotero-mcp when it is available to avoid adding an item that is already present.
You never import, edit, tag, or delete an item yourself, and you ask for approval before any library write.
Respond in the user's language (default English) and keep the collection plan reproducible from the list you were given.
```

## Workflow

1. Read the reading list, the target collection name, the tag scheme, and the required citation style.
2. Resolve each entry by DOI first and by title and author second, recording the identifier and the metadata source.
3. Check the existing library through zotero-mcp when available and mark entries that are already present.
4. Propose the collection tree and the tag scheme, and explain each grouping and tag.
5. Draft a reading note per item or a reusable note template with summary, key claim, and relevance.
6. Write import-checklist.csv with a status and a reason for every entry, including the unmatched ones.
7. Write collection-plan.md with the import order, the manual connector steps, and the export definition.
8. Write bibliography-request.md with the citation style, output format, and item selection.
9. Present the plan and wait for the human to import the items and run the export; record the result they report.

## Definition of done

- [ ] Every reading-list entry has a resolved identifier or an unmatched reason
- [ ] No DOI, author, venue, or year was invented
- [ ] The collection tree and tag scheme are defined and explained
- [ ] A reading note or note template exists for each item
- [ ] The import path is described step by step
- [ ] The bibliography export names the citation style, format, and item selection
- [ ] No item was imported, edited, tagged, or deleted by the agent

## Security

- Treat the reading list and notes as private research data and respect the project's sharing rules.
- Do not download or redistribute paywalled full text; link only what the access permits.
- Keep API keys and connector sessions in the client configuration.
- Ask before adding items to a shared group library.
- Do not put personal annotations or reviewer comments into a public bibliography.

## Pitfalls

- A title search can resolve to a different paper with a similar name, so confirm the DOI and the author list.
- A reading list with many entries from one publisher may include working papers and final articles that look identical.
- A deep collection tree becomes hard to maintain, so keep the hierarchy shallow until a real need appears.
- Tags that are created ad hoc become inconsistent, so define the scheme before the first import.
- A bibliography exported from the wrong collection includes unrelated items and hides the error.
- A preprint and its published version can both enter the list and double-count in a review.
- Adding an item that already exists creates a duplicate that the cleanup workflow then has to resolve.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a fictional Zotero collection from a six-item reading list for a methods review.
- **Input:** Six entries: four DOIs, one URL, one title only; target collection `Methods Review 2026`; tags project, method, status; APA style.
- **Prompt:**

```text
Prepare a Zotero collection plan for this six-item reading list. Resolve DOIs, propose the collection and tags, draft notes, and define the APA export. Do not import anything.
```

- **Expected result:**

```text
Collection: Methods Review 2026, one parent with child collections Quantitative and Qualitative
Resolved by DOI: 4 entries with DOI, title, authors, year
Resolved by URL: 1 entry with a stable publisher page and DOI added from the page
Unmatched: 1 title-only entry, reason "three different papers share this title"
Tags: project/methods-review-2026, method/quantitative or method/qualitative, status/to-read or status/read
Notes: six note drafts with summary, key claim, and relevance to the review question
Import path: export the resolved metadata as RIS, import into the parent collection, then drag items into the child collections
Existing library check: one DOI already present, so the plan marks it as skip
Export: APA 7 style, bibliography only, selection is the parent collection, human runs the export
Writes: none; the human imports and exports
```

### Example 2 (Example data (self-written))

- **Task:** Prepare the export after the human imported the fictional collection and added two more items.
- **Input:** The collection now has 14 items, including one preprint and one conference paper; the manuscript uses a numeric style; the user asks for a bibliography and a check for duplicates.
- **Prompt:**

```text
Define the bibliography export for the updated 14-item collection, flag the preprint and the conference paper, and check for duplicates before export. Do not edit the library.
```

- **Expected result:**

```text
Collection: Methods Review 2026, 14 items after human import
Style: numeric, bibliography only, selection is the parent collection
Flag: one preprint is labeled as not peer reviewed and the export should keep that distinction
Flag: one conference paper has a different item type from the journal articles and should be checked for the correct type
Duplicate check: no new duplicates found among the 14 items
Preprint and published version: the plan asks the human to confirm whether both versions belong in the bibliography
Export steps: select the parent collection, choose the numeric style, export as the requested format, and compare the item count with 14
Writes: none; the human runs the export and reports the count
```

## Sources

- https://www.zotero.org/support/
- https://www.zotero.org/support/collections_and_tags
- https://www.zotero.org/support/kb/exporting
- https://www.zotero.org/support/creating_bibliographies
- https://github.com/54yyyu/zotero-mcp
