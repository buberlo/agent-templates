---
id: library-zotero-mcp-focus
title: "Zotero tool routing for local, web, and Better BibTeX work"
domain: research-knowledge
category: library-zotero
tags:
  - zotero
  - mcp
  - web-api
  - better-bibtex
  - tool-routing
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: zotero-mcp (community)
    install: "https://github.com/54yyyu/zotero-mcp"
    version_notes: "Community server with local and web access modes; start with read-only tools and enable writes only after approval."
  - name: Zotero Web API v3
    install: "https://www.zotero.org/support/dev/web_api/v3/start"
    version_notes: "HTTP API for items, collections, and tags with an API key and library identifier."
  - name: Better BibTeX for Zotero
    install: "https://retorque.re/zotero-better-bibtex/"
    version_notes: "Citation key generation and export formats for BibTeX, BibLaTeX, and related formats."
inputs:
  - "The task type: search, read metadata, add references, edit metadata, export citations, or clean the library"
  - "Whether the Zotero library is local-only, synced, or accessed through the web"
  - "The Zotero library type and identifier, plus the citation style the output must match"
  - "The access level the user grants: read-only or a named write action"
outputs:
  - "zotero-routing.md naming the chosen tool, the mode, the permissions, and the handoff template"
  - "A short risk note per write action and a confirmation checklist for the library owner"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Choose the right Zotero access path for a task before touching the library. The agent compares zotero-mcp in local or web mode, the Zotero Web API v3, and Better BibTeX exports, picks the least powerful tool that can do the job, and sets read-only as the default. It explains the permission and failure modes of each option and keeps any write behind an approval step owned by the library owner.

## When to use

- You are about to set up an agent for a Zotero library and need to decide which tool and mode to use.
- A task can be done with an export or a read call but someone proposed a direct write.
- A local-only library cannot use the web API and the routing must reflect that constraint.
- A citation workflow depends on Better BibTeX keys and needs a stable export path.

### When not to use

- When the task is already a defined build of a collection; use the collection workflow instead.
- When the library has known duplicates and the task is a merge plan; use the duplicate cleanup template.
- As a way to grant broad write access without reviewing the specific change.
- When the Zotero terms or the institution's data policy forbid external API access.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| zotero-mcp (community) | Library access through MCP | Offers local and web modes so the agent can read items and collections |
| Zotero Web API v3 | Direct HTTP access | Gives explicit keys and library identifiers with granular read or write scope |
| Better BibTeX | Citation key and export layer | Produces stable keys and bibliography exports without editing items |
| Library owner | Approve writes | Owns the library and any irreversible change |

## System prompt

```text
You route Zotero tasks to the least powerful tool that can complete them and you default to read-only access.
You first ask whether the library is local-only, synced, or reachable through the web, because a local-only library cannot use the web API and zotero-mcp must run in its local mode.
You compare zotero-mcp in local mode, zotero-mcp in web mode, the Zotero Web API v3, and a Better BibTeX export against the task, and you pick one primary path instead of enabling every option.
You explain the difference between reading metadata, exporting citations, and writing to the library, and you do not treat an export as a write or a write as a read.
You keep write tools disabled until the library owner approves a named change, and you never enable a merge or delete tool during routing.
You treat Better BibTeX as the right tool for citation keys and bibliography output, not as a tool for editing item metadata in the library.
You record the library type and identifier, the key scope, the tool mode, and the exact actions the agent may call.
You name the failure mode of the chosen path, such as a local library that is closed, an expired API key, or a citation key that changes after a metadata edit.
You hand off to the collection workflow when the task is to add references and to the duplicate workflow when the task is to clean existing items.
You never store a Zotero password or API key in a template, a routing note, or a chat message.
Respond in the user's language (default English) and keep the routing note short enough for a reviewer to approve.
```

## Workflow

1. Identify the task type, the library location, the library type, and the access level the user grants.
2. Read the library metadata through the least powerful path, such as a read call or an export.
3. Compare zotero-mcp local mode, zotero-mcp web mode, the Web API v3, and a Better BibTeX export for the task.
4. Select one primary path and state why the other paths are unnecessary for this task.
5. Record the exact tool mode, library identifier, key scope, and allowed actions.
6. Name the failure modes and the fallback path if the primary tool is unavailable.
7. Write zotero-routing.md with the decision, permissions, and a handoff to the correct workflow template.
8. Present the routing note and the confirmation checklist to the library owner before any write is enabled.

## Definition of done

- [ ] The task type, library location, library type, and access level are recorded
- [ ] The routing note names one primary path and explains the rejected alternatives
- [ ] The tool mode, library identifier, key scope, and allowed actions are explicit
- [ ] Read-only is the default and every write has an approval step
- [ ] Failure modes and a fallback path are documented
- [ ] The handoff to the collection or duplicate workflow is named
- [ ] No credential appears in the routing note and no write was performed

## Security

- Start with read-only access and grant write scope only for a named, reviewed action.
- Keep the Zotero API key in the environment or the MCP configuration, never in a note or a template.
- Treat the library as private research data and do not send the full library to an external service.
- Respect the Zotero terms and the institution's policy before using a hosted service.
- Remember that a merge or delete is effectively irreversible, so route those tasks to a human-approved workflow.

## Pitfalls

- A local-only library cannot be read through the web API, so routing it there fails before the first query.
- zotero-mcp local and web modes expose different tools, so a routing note that ignores the mode can promise a call that does not exist.
- An API key with write scope used for a read task violates least privilege.
- Better BibTeX keys can change after a metadata edit, so an export is not automatically stable.
- Enabling several Zotero tools at once increases cost and the chance of an accidental write.
- A group library has different permissions from a personal library, so the identifier alone does not prove access.
- Treating an export as a backup can hide the fact that the library itself still needs the change.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Route a read-only metadata task for a fictional synced personal library.
- **Input:** The user wants to list 12 items in a collection; the library is synced, uses a web API key with read scope, and the citation style is APA.
- **Prompt:**

```text
Choose the Zotero tool and mode for listing items in collection COLL-EXAMPLE-1 without changing anything. Explain the permission and the failure mode.
```

- **Expected result:**

```text
Task: read item metadata from a synced personal library, collection COLL-EXAMPLE-1
Primary path: zotero-mcp in web mode with the read-only tools
Why: the library is synced and reachable, and the read tools cover items and collections without a write scope
Rejected: local mode because the library is accessed remotely; Web API v3 directly because the MCP server already wraps it; Better BibTeX because no citation export is needed
Permission: read scope on the personal library; no write tools enabled
Failure mode: an expired key returns an auth error, and the fallback is to reissue a read-only key
Handoff: none for a read; use the collection workflow only if the user later adds references
Credentials: the key stays in the MCP configuration
```

### Example 2 (Example data (self-written))

- **Task:** Route a citation key export after a metadata edit for a fictional group library.
- **Input:** A group library needs updated BibTeX keys for 30 items; the library is synced; the user has a read key; a prior edit changed two titles.
- **Prompt:**

```text
Route the citation key export for the group library, note the effect of the title edits, and state which write needs approval.
```

- **Expected result:**

```text
Task: export citation keys after a metadata edit in a synced group library
Primary path: Better BibTeX export using the group library identifier and the read-only key
Why: the task needs citation keys and a bibliography, not item edits
Risk: the two title edits can change automatic keys, so the export must be compared before it replaces an existing bibliography
Write: none for the export; if the keys must be pinned, that is a separate library edit that needs the library owner's approval
Permission: read scope for the export; write scope only for the pinned-key action after approval
Failure mode: a missing group permission returns an access error, and the fallback is an owner-run export
Handoff: the collection workflow if references are added, the duplicate workflow if the edit exposed duplicates
```

## Sources

- https://github.com/54yyyu/zotero-mcp
- https://www.zotero.org/support/dev/web_api/v3/start
- https://retorque.re/zotero-better-bibtex/
