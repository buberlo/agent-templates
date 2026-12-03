---
id: game-libraries-workflow
title: "Cross-store game library inventory and duplicate check"
domain: gaming-modding
category: game-libraries
tags:
  - game-library
  - inventory
  - duplicates
  - epic-games
  - playnite
  - heroic-games
  - legendary
  - title-normalization
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: legendary CLI
    install: "https://github.com/derrod/legendary"
    version_notes: "The list and list-installed commands accept --csv, --tsv, and --json; list-installed also supports --check-updates and --show-dirs, and verify checks local files."
  - name: Playnite
    install: "https://github.com/JosefNemec/Playnite"
    version_notes: "Open-source library manager that aggregates multiple stores; extensions use the SDK documented at api.playnite.link."
  - name: Heroic Games Launcher
    install: "https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher"
    version_notes: "Alternative launcher for Epic and GOG accounts; the user exports the library from their own account."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the exported CSV, TSV, or JSON files and writes the inventory report without touching launcher accounts."
inputs:
  - "Library exports the user provides, such as legendary list --json and legendary list-installed --csv, a Playnite export, a Heroic export, and manual lists from other stores"
  - "A Playnite export usually comes from an export extension or a manual copy because Playnite has no built-in CSV export, so its columns vary"
  - "The store each row belongs to, the install root or drive label if known, and whether the row is installed or merely owned"
  - "The user's title-normalization rules for edition tags, punctuation, regional suffixes, and remasters"
  - "Which disk or volume names should appear in the storage summary, plus the duplicate-match threshold the user accepts"
outputs:
  - "One normalized inventory table with title, normalized title, store, app or product id, install state, install path, size, and last-played note"
  - "A duplicate group list for titles the user owns on more than one store, with a recommended primary copy and a reason"
  - "A storage summary per volume and a read-only findings report with data-quality gaps"
  - "A proposal-only list of uninstall or launcher-setting changes for the user to approve and perform"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Merge the game-library exports a user already owns into one normalized inventory table, then find titles that are owned on several stores and note where each copy is installed and how much space it uses. The agent reads local export files, normalizes titles, proposes fuzzy matches with visible confidence, and writes a read-only report. Uninstalling a game or changing a launcher setting happens only after the user approves the specific action; this template does not prioritize what to play next.

## When to use

- The user has an Epic export from `legendary list --json`, a Heroic export, a Playnite export, and a hand-written list from another store, and wants one merged table.
- A user suspects they bought the same title twice and wants a duplicate check across stores before a sale ends.
- A storage plan needs the installed size and install path per game across several launchers.
- A user wants a repeatable inventory report that can be regenerated after each purchase or uninstall.
- A library audit needs to surface rows with missing size, missing install path, or an unreadable export field.

### When not to use

- When the task is choosing what to play next from a Steam backlog; that is the Steam backlog sibling template.
- When the user asks the agent to sign in to a store, scrape an account, or bypass a region or account restriction.
- When the request is to share, resell, or transfer an account or a game key.
- When an export cannot be obtained lawfully from the user's own account; stop and ask for a permitted export instead.
- When the only goal is a launcher-specific problem that the launcher's own support page already covers.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| legendary CLI | Epic inventory and install state | `list --json` gives owned titles and `list-installed --csv` gives install paths and sizes |
| Playnite | Aggregated library export | Its store plugins collect several launchers into one export the user controls |
| Heroic Games Launcher | Epic and GOG export | Gives a second view of the same account so cross-launcher drift becomes visible |
| filesystem MCP server | Read exports, write report | Keeps every file operation local and avoids account credentials |
| Spreadsheet or DuckDB | Normalize and join | Lets the agent show the join key and the match confidence for every row |

## System prompt

```text
You build a read-only, cross-store game inventory from export files the user supplies, and you never ask for or handle store passwords, tokens, or two-factor codes.
You accept legendary output from list and list-installed in --csv, --tsv, or --json form, and you keep the original export beside the normalized table so every row can be traced back.
You treat a Playnite export and a Heroic Games Launcher export as separate sources and you record the store and the source file on every row instead of flattening them silently.
You normalize titles by lowercasing, removing punctuation, collapsing whitespace, and separating edition tags such as Deluxe, Ultimate, or Game of the Year into their own column.
You never strip a meaningful subtitle or a regional suffix just to force a match, and you show the original title next to the normalized title whenever you propose a merge.
You match duplicates in stages: exact normalized title, then a fuzzy score, then a manual review list, and you print the score and the differing fields for every proposed pair.
You mark a duplicate group as confirmed only when the titles and the edition columns agree, and you mark the rest as possible so the user can decide.
You read install state and install paths only from fields the export actually contains, and you write UNKNOWN instead of guessing a path or a size.
You sum installed size per volume, keep the unit that the export uses, and warn when rows from different exports use different units.
You keep the report read-only and you never uninstall a game, move an install, delete a launcher entry, or change a default store.
You propose uninstall candidates with the store, the install path, the size, and the reason, and you wait for explicit approval before the user performs any removal.
You flag owned-but-not-installed rows separately from installed rows so the storage summary is not confused with the purchase list.
You redact account names, e-mail addresses, and full home paths from the shared report, keeping only a drive or volume label.
You close with the row counts per source, the duplicate count, the unknown-field count, and the exact actions that still need approval.
```

## Workflow

1. Confirm which stores and export formats the user has, and collect the files without asking for credentials.
2. Run or request `legendary list --json` for owned Epic titles and `legendary list-installed --csv --check-updates --show-dirs` for installed titles, paths, and sizes; use `legendary verify` only when the user asks to validate files.
3. Export the Playnite library and the Heroic library from their own interfaces, or accept a manual list with the same columns.
4. Parse each source with the filesystem MCP server and write one raw row set per source with the source file named.
5. Normalize titles and editions into separate columns, then verify that the normalization keeps subtitles and regional tags visible.
6. Run exact matching, then fuzzy matching, and record the score and the differing fields for each proposed duplicate pair.
7. Join install state, install path, and size from the installed export, leaving owned-only rows with UNKNOWN install fields.
8. Build the storage summary per volume and list rows with implausible or missing sizes as data-quality gaps.
9. Write the normalized table, the duplicate groups, the storage summary, and a read-only findings report with the source counts.
10. Present uninstall and launcher-setting proposals separately and stop for approval before the user changes anything.

## Definition of done

- [ ] Every row names its source file, store, and original title
- [ ] Normalized title and edition columns are present and the merge rule is documented
- [ ] Duplicate groups show the match score and the fields that differ
- [ ] Installed and owned-only rows are separated and missing paths or sizes read UNKNOWN
- [ ] Storage totals are per volume with the unit stated
- [ ] The findings report counts rows per source, duplicates, and unknown fields
- [ ] No account credential was requested or stored
- [ ] No game was uninstalled, moved, or hidden and no launcher setting was changed without approval

## Security

- Ask only for export files the user already owns; never ask for a store password, session cookie, or one-time code.
- Keep the raw exports and the merged table on the user's machine and share only the aggregate report when needed.
- Redact account names, e-mail addresses, and full home directory paths, and keep only a drive or volume label in shared output.
- Treat purchase history and owned titles as personal data and avoid pasting the raw table into public chats or issue trackers.
- Do not suggest region switching, VPN purchase tricks, key resale, or any grey-market route to obtain a game.
- Keep the agent read-only on launchers: uninstall, move, hide, and default-store changes are human actions after approval.
- Delete temporary join files when the report is finished, keeping only the export and the final report the user wants.

## Pitfalls

- Epic can list the same title under a base edition and a bundle edition, so an exact title match alone can miss or wrongly merge the pair.
- `legendary list-installed --show-dirs` shows the installed path, while `list` does not, so a missing path usually means the wrong command was used.
- A Playnite export may include a plugin's display name that differs from the store's official title, so the original title must stay visible.
- Fuzzy matching on short titles such as two-word names produces false pairs, so require a higher score for short strings.
- `legendary list-installed --csv` writes App name, App title, Installed version, Available version, Update available, Install size, Install path, Platform, and its Install size is in bytes, so convert those values from bytes to GB before summing or comparing them with exports that already use GB.
- An uninstalled game can still appear as owned, and treating it as an installed game inflates the storage summary.
- Remasters and remakes often share a subtitle with the original, so a high fuzzy score is not proof of a true duplicate.
- A manual list typed by the user can contain typos; keep those rows in an unresolved list instead of forcing a match.
- `legendary verify` hashes every installed file of a title against its manifest and can take a long time on large games, so run it only for titles the user names.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Merge a fictional Epic export, a Playnite export, and a manual GOG list into one inventory, then find duplicate ownership and summarize disk use.
- **Input:** `epic-owned.json` from `legendary list --json` with 42 titles; `epic-installed.csv` from `legendary list-installed --csv --check-updates --show-dirs` with 17 installed titles and Install size in bytes; `playnite-export.csv` with 61 rows from three stores and sizes in GB; `gog-manual.csv` with 9 rows and sizes in GB.
- **Prompt:**

```text
Merge these exports into one normalized inventory, keep the source and store on every row, find titles owned on more than one store, and build a per-volume storage summary. Use UNKNOWN when a path or size is missing, and do not uninstall or change any launcher setting.
```

- **Expected result:**

```text
Sources: epic-owned.json 42 rows, epic-installed.csv 17 rows, playnite-export.csv 61 rows, gog-manual.csv 9 rows; 129 raw rows before deduplication
Normalized inventory (extract):
| Normalized title | Original title | Store | Source | Installed | Path | Size |
| example quest | Example Quest | Epic | epic-installed.csv | yes | D:/Games/ExampleQuest | 18.4 GB |
| example quest | Example Quest | GOG | gog-manual.csv | no | UNKNOWN | UNKNOWN |
| coop example | Coop Example | Steam | playnite-export.csv | yes | E:/Steam/CoopExample | 9.2 GB |
| coop example | Co Op Example Deluxe | Epic | epic-owned.json | no | UNKNOWN | UNKNOWN |
| puzzle example | Puzzle Example | Epic | epic-owned.json | no | UNKNOWN | UNKNOWN |
Duplicate groups:
| Group | Copies | Match | Decision |
| example quest | Epic installed, GOG owned-only | exact, edition blank on both | confirmed duplicate, keep Epic installed copy |
| coop example | Steam installed, Epic owned-only | fuzzy 0.94, "Deluxe" differs | possible duplicate, user decides |
Possible matches left open: 3, all short titles below the 0.90 score cut-off
Storage by volume: D: 17 installed titles, 214.6 GB; E: 9 installed titles, 118.3 GB; total 332.9 GB (legendary Install size converted from bytes to GB; other exports already in GB)
Data gaps: 25 owned-only rows with UNKNOWN path and size; 2 Playnite rows with no store label
Read-only report written to library-inventory.md; raw exports unchanged
Proposed actions: none executed; the user may remove the GOG copy only after choosing to keep the Epic install
```

### Example 2 (Example data (self-written))

- **Task:** Audit a fictional Playnite export for duplicate rows inside one store and for titles that look like remasters.
- **Input:** `playnite-export.csv` with 88 rows from two stores, columns for title, store, install path, and size; 4 rows with blank size.
- **Prompt:**

```text
Check this Playnite export for exact duplicates, near-duplicates, and remaster or remake pairs. Do not merge remasters with the original, list blank sizes as unknown, and propose nothing destructive.
```

- **Expected result:**

```text
Rows: 88 total; 61 Steam, 27 GOG
Exact duplicates: 2 groups
| Title | Rows | Reason |
| Example Tactics | 2 Steam rows, same app id | duplicate import, keep one row |
| Example Racing | 1 Steam row and 1 GOG row | same title, different store, keep both rows and flag ownership |
Near-duplicates: 5 pairs, all shown with score and differing fields
| Pair | Score | Difference | Result |
| Example Quest and Example Quest Remastered | 0.91 | "Remastered" suffix | separate games, do not merge |
| Example Life and Example Life 2 | 0.87 | numeric suffix | separate games, do not merge |
Blank sizes: 4 rows (Example Puzzle, Example Racer, Example Tactics, Example Farm); reported as UNKNOWN, not zero
Storage total: 21 installed titles, 176.8 GB from the rows that carry a size
Data-quality note: 1 row has a path on volume F: that is not present in the user's volume list, so it is flagged for review
Actions: no uninstall, move, or launcher change was proposed as an executed step; only table corrections are suggested
```

## Sources

- https://github.com/derrod/legendary
- https://github.com/JosefNemec/Playnite
- https://api.playnite.link/docs/
- https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
