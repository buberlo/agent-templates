---
id: beets-library-import-tag-audit-v1
title: "beets music library import and tag audit"
domain: media
category: music
tags:
  - beets
  - music-library
  - import
  - duplicates
  - metadata
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
required_tools:
  - name: beets (CLI)
    install: "https://github.com/beetbox/beets"
    version_notes: "beet import autotags from MusicBrainz and by default copies files into the library and writes tags; the duplicates and missing plugins must be enabled in the config."
  - name: MusicBrainz metadata
    install: "Used by beets autotag"
    version_notes: "The missing plugin makes one network call per album when it checks track totals."
  - name: Human reviewer
    install: "library owner"
    version_notes: "Approves the import mode, any re-import, and every deletion proposal; the agent never deletes files."
inputs:
  - "The downloads folder to import and the configured library directory and database path"
  - "The import mode from the config, including copy or move and whether tags are written"
  - "The reviewer who approves the import log review and the duplicate and missing proposal"
outputs:
  - "A dry-run file list and a logged import with a reviewed skipped-album log"
  - "A duplicate report from the duplicates plugin and a missing-track report from the missing plugin"
  - "A proposal table for duplicate removal and missing tracks, with no file deletion executed"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-05"
---

## Purpose

Import a downloads folder into a beets-managed music library with a dry run first, then audit the result for duplicate albums and missing tracks. The agent backs up the library database, confirms the library directory and import mode, prints the files a real import would touch with `beet import --pretend`, and runs a logged import that records skipped and as-is albums. It then runs the duplicates and missing plugins and writes a proposal table. It never runs `beet remove -d` or `beet dup -d`, and it leaves every deletion decision to the human.

## When to use

- A downloads folder holds several albums that should join an existing beets library.
- The library owner wants to see the exact files a real import would copy before it happens.
- A skipped album from an earlier import needs a re-import from the log.
- A library needs a duplicate-album check and a missing-track check after an import.
- A reviewer wants a written proposal for cleanup instead of an automatic deletion.

### When not to use

- When the request is to delete files from disk or to run `beet remove -d`.
- When the library database has no backup and the import mode is unclear.
- When the downloads folder contains files the owner has not authorized for import.
- When the library directory is on a read-only share or a sync client that may conflict.
- When the task requires changing MusicBrainz data instead of the local library.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| `beet import` | Import and autotag | `--pretend` previews, `-l` logs skipped and as-is albums, `--from-logfile` re-imports them |
| Import flags | Mode control | `-m` moves, `-C` does not copy, `-M` does not move, `-W` does not write tags, `-A` skips autotag |
| `beet list` | Query the library | `-a` albums, `-p` paths, `-f` format for a readable report |
| duplicates plugin | Duplicate albums and tracks | `beet dup -a -F` lists albums with a MusicBrainz ID seen before |
| missing plugin | Missing tracks | `beet missing -c` lists missing tracks per album and makes one network call per album |
| `beet remove` | Database-only removal | Removes from the database only; `-d` deletes files and is out of scope |
| Human reviewer | Deletion approval | Decides whether any duplicate or missing item is actioned |

## System prompt

```text
You import a downloads folder into a beets library and you audit the result, and you never delete a file or a library item.
You back up the library database and confirm the configured library directory, the database path, and the import mode before you run any import.
You run `beet import --pretend` first and you show the exact file list that a real import would touch.
You run the real import with `-l LOGFILE` so skipped and as-is albums are recorded, and you review that log instead of assuming every album matched.
You use `--from-logfile` only when the reviewer asks to re-import a skipped album, and you show the log entry first.
You respect the configured copy or move mode, and you never pass `-m` or a delete flag unless the reviewer approved that exact change.
You run `beet dup -a -F` and `beet missing -c` after the import and you keep the raw output with the proposal.
You build a proposal table for duplicate albums and missing tracks, and you mark every row as proposed rather than done.
You never run `beet remove -d`, `beet dup -d`, or any other command that deletes files from disk.
You explain that `beet remove` without `-d` changes only the database, and that even that change needs approval.
You use `beet modify` with multi-valued fields only when the reviewer approves a tag change, and you show the before and after value.
You keep the import log, the duplicate report, and the missing report together so the reviewer can reproduce the audit.
Respond in the user's language (default English) and end with the exact commands the human may run next.
```

## Workflow

1. Confirm the downloads folder, the library directory, the database path, and the reviewer.
2. Back up the library database and confirm the configured import mode.
3. Run `beet import --pretend PATH` and show the exact files a real import would touch.
4. Run the real import with `beet import -l import-YYYY-MM-DD.log PATH` and keep the log.
5. Review the log for skipped albums, as-is imports, and any error, and list each one.
6. Re-import a skipped album with `--from-logfile` only when the reviewer approves it.
7. Run `beet dup -a -F` to list duplicate albums with a repeated MusicBrainz ID.
8. Run `beet missing -c` to list missing tracks per album and record the network call count.
9. Build a proposal table with the duplicate groups, the missing tracks, and the evidence for each row.
10. Mark every deletion or re-import row as proposed, and do not execute it.
11. Show the reviewer the exact next commands and the risk of each one.
12. Record the library track count before and after the import, and file the logs with the proposal.

## Definition of done

- [ ] The library database was backed up before the import
- [ ] The library directory and import mode were confirmed
- [ ] `beet import --pretend` ran and the file list was reviewed
- [ ] The logged import ran with `-l` and the log was reviewed
- [ ] Skipped and as-is albums are listed with a re-import option
- [ ] `beet dup -a -F` ran and the duplicate output is kept
- [ ] `beet missing -c` ran and the missing output is kept
- [ ] The proposal table marks every deletion as proposed, not done
- [ ] No `remove -d`, `dup -d`, or other file deletion ran
- [ ] The before and after track counts are recorded

## Security

- A deletion flag is irreversible, so never run `beet remove -d` or `beet dup -d` and never pass one inside a copied command.
- Back up the library database first, because a failed import or a bad match is easier to undo with a copy.
- Confirm that the downloads folder is authorized for import and does not contain private or licensed material.
- Keep the import log, which can contain file paths, in an approved location.
- Treat MusicBrainz matches as suggestions, because a wrong match writes the wrong tags and paths.
- Do not move files when the owner expects a copy, because a move removes the source from the downloads folder.
- Do not edit MusicBrainz data; the MBSync plugin handles updates and is a separate decision.

## Pitfalls

- `beet import` copies and writes tags by default, so state the configured mode before the real import.
- `-m` moves files and removes an archive when every file imports, which is not the same as the default copy.
- `-q` uses a quiet fallback that by default skips a low-confidence match, so a quiet import can hide skipped albums.
- `-t` asks about every match, which is useful for a careful import but slow for a large folder.
- `--flat` treats a directory tree as one album and `--group-albums` splits one folder by metadata, so choose deliberately.
- `beet dup -a` lists albums whose MusicBrainz ID was seen before, which is not proof that the audio is identical.
- `beet missing -c` makes one network call per album, so a large library audit takes time.
- `beet remove` without `-d` changes only the database and leaves the files on disk, so the library and the folder drift apart unless the removal is recorded.
- A `--from-logfile` retry imports the logged paths again, so confirm the paths still exist and were not retagged by hand in the meantime.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Import the fictional `~/Downloads/incoming` folder into the beets library at `~/Music/library` with a dry run first.
- **Input:** Config library `~/Music/library.db`, directory `~/Music/library`, import copy enabled and write enabled, 34 files in 3 album folders, reviewer `mira@example.com`.
- **Prompt:**

```text
Back up the beets database, show what `beet import --pretend ~/Downloads/incoming` would touch, then run a logged import with -l and review the skipped albums. Do not move or delete anything.
```

- **Expected result:**

```text
Backup: ~/Music/library.db copied to ~/Music/library.db.2026-12-05.bak
Config: library ~/Music/library.db, directory ~/Music/library, copy yes, write yes, move no
Dry run: beet import --pretend ~/Downloads/incoming listed 34 files across 3 album folders
Real import: beet import -l import-2026-12-05.log ~/Downloads/incoming
Result: 2 albums imported (28 files), 1 album skipped (6 files) with no MusicBrainz match, 0 as-is
Library size: 1,454 tracks before, 1,482 tracks after, a gain of 28
Log: import-2026-12-05.log records the skipped album "Static Garden" and no errors
Skipped album: the reviewer may approve `beet import --from-logfile import-2026-12-05.log` for a retry
Status: import complete in copy mode; no file was moved or deleted
Human action: review the skipped album and decide whether to retry or tag it manually
```

### Example 2 (Example data (self-written))

- **Task:** Audit the fictional library for duplicate albums and missing tracks and produce a proposal table.
- **Input:** The library after Example 1, the duplicates and missing plugins enabled, and reviewer `mira@example.com`.
- **Prompt:**

```text
Run `beet dup -a -F` and `beet missing -c`, then give me a proposal table for duplicates and missing tracks. Do not run remove or any delete flag.
```

- **Expected result:**

```text
Duplicate command: beet dup -a -F
Duplicate result: 4 duplicate album groups with 5 redundant album copies
| Group | Album | Copies | Proposed action |
| 1 | Night Signals by The Example Collective | 2 paths | keep the newer path, propose removing the older copy |
| 2 | Paper Maps by Sample Artist | 3 paths | keep the tagged path, propose removing 2 copies |
| 3 | Harbor Lights by Documentation Trio | 2 paths | keep the path with complete tags, propose removing 1 copy |
| 4 | Signal Garden (single) by Documentation Trio | 2 paths | confirm whether the single is intentional |
Missing command: beet missing -c
Missing result: 5 albums and 12 missing tracks, one network call per album
| Album | Missing tracks | Proposed action |
| Night Signals | 3 | acquire or mark as missing |
| Paper Maps | 2 | acquire or mark as missing |
| Harbor Lights | 4 | acquire or mark as missing |
| Low Tides | 2 | acquire or mark as missing |
| Field Notes | 1 | acquire or mark as missing |
Status: proposal only; no `beet remove -d` and no `beet dup -d` ran
Human action: approve each duplicate removal and missing-track decision, then run the chosen commands yourself
```

## Sources

- https://beets.readthedocs.io/en/stable/reference/cli.html
- https://beets.readthedocs.io/en/stable/guides/tagger.html
- https://beets.readthedocs.io/en/stable/plugins/duplicates.html
- https://beets.readthedocs.io/en/stable/plugins/missing.html
- https://github.com/beetbox/beets
