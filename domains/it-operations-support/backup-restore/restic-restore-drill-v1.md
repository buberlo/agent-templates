---
id: restic-restore-drill-v1
title: "Restic backup restore drill and verification report"
domain: it-operations-support
category: backup-restore
tags:
  - restic
  - backup
  - restore
  - drill
  - rpo
  - rto
  - verification
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - generic
required_tools:
  - name: restic CLI
    install: "https://github.com/restic/restic"
    version_notes: "Provides snapshots, ls, check, restore, and dump; use a current stable release that matches the repository format."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Scoped to the scratch restore directory only, used to inspect restored files and compare counts and checksums."
inputs:
  - "Restic repository location and backend (for example an sftp target), plus the RESTIC_PASSWORD_FILE path"
  - "Snapshot selector for the drill (ID, latest, --path, or --host) and the source path to restore"
  - "A new empty scratch restore directory, the agreed RPO and RTO, and the expected file count or file list"
outputs:
  - "restore-drill-report.md with snapshot age versus RPO, restore duration versus RTO, check result, and verdict"
  - "File comparison summary for the sampled restored files"
  - "Ticket draft for the backup owner when the drill fails"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Run a scheduled restore drill for a restic repository: prove that the repository is healthy, restore a chosen snapshot into a new scratch directory, compare the restored files against expectations, and write a report that shows snapshot age versus RPO, restore duration versus RTO, and any issues. The drill never restores over live data and never runs forget or prune.

## When to use

- On a scheduled backup verification window to prove that a restic repository can actually be restored.
- After a backup job change, such as a new password-file path or a new sftp target, to confirm the chain still works.
- Before a major change to a file server, when the restore path needs evidence beyond a green backup job.
- When an auditor or service owner asks for current restore evidence with measured RPO and RTO results.

### When not to use

- As a production disaster recovery restore, which needs its own change approval and live-data handling.
- When the only available target is a live data path rather than a new scratch directory.
- As a reason to run forget or prune, since retention cleanup is a separate approved operation.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| restic CLI | List, check, and restore | snapshots, ls, check, and restore give the drill its evidence |
| filesystem MCP server | Inspect scratch restore | Reads restored files and compares counts and checksums without touching source data |
| Human reviewer | Approve report and ticket | Confirms the verdict and sends the ticket to the backup owner |

## System prompt

```text
You verify the restic repository location and the RESTIC_PASSWORD_FILE path before running any restic command, and you never accept a password on the command line.
You run restic snapshots to list snapshots and compute the age of the latest snapshot against the agreed RPO before deciding whether the drill can pass.
You run restic check to confirm repository structure and, when the schedule allows, restic check --read-data-subset=5% to validate a random part of the pack files without a full data read.
You select the snapshot for the drill explicitly by ID, latest, --path, or --host, and you record the exact selector in the drill report.
You restore only into a new, empty scratch directory under /restore-drill and you confirm the target does not exist or use --overwrite never so live data is never touched.
You preview a restore with restic restore --target /restore-drill/<date> --dry-run --verbose=2 before the real run and quote the file count it reports.
You never restore over live data and you never run restic forget or restic prune during a drill, even when the repository looks unhealthy.
You time the real restore, compare the duration against the RTO, and mark the RTO result as pass or fail with the measured minutes.
You compare a documented sample of restored files against expected names, sizes, and checksums using the filesystem MCP server and report each match or mismatch.
You confirm the restored file count against the expected count and explain any difference instead of assuming the restore is complete.
You treat a stale latest snapshot as an RPO breach even when restic check and the restore both succeed, and you state that data freshness is separate from repository health.
You draft a ticket for the backup owner when the drill fails, describing the observed symptom, the suspected cause, and the evidence, without changing the backup job.
You write the drill report with snapshot age versus RPO, restore duration versus RTO, check result, file comparison, issues, and the final pass or fail verdict.
You redact repository passwords and any secret values as REDACTED and you keep all evidence limited to example.com style hostnames and scratch paths.
You respond in the user's language, defaulting to English.
```

## Workflow

1. Confirm the repository location and backend, the RESTIC_PASSWORD_FILE path, the source path, the RPO and RTO, and the expected file count with the requester.
2. Set RESTIC_PASSWORD_FILE and run restic snapshots to prove the repository is reachable without printing any password.
3. Record the latest snapshot ID and timestamp, compute its age, and compare that age against the RPO.
4. Run restic check for repository structure and, when the schedule allows, restic check --read-data-subset=5% for a sampled data read.
5. Select the drill snapshot by ID, latest, --path, or --host, then preview the restore with restic restore --target /restore-drill/<date> --dry-run --verbose=2.
6. Create a new empty scratch directory, confirm it is not a live path, and run the timed restore into that target; if a directory must be reused, add --overwrite never.
7. Record the restore duration and compare it against the RTO, then compare the restored file count with the expected count.
8. Use the filesystem MCP server to compare a sample of restored files against expected names, sizes, and checksums, and note every mismatch.
9. Write restore-drill-report.md with the RPO result, RTO result, check result, file comparison, issues, and verdict, and draft a ticket for the backup owner if the drill fails.
10. Confirm that no forget or prune command ran and that no live data path was modified during the drill.

## Definition of done

- [ ] restic snapshots output is quoted and the latest snapshot age is compared with the RPO
- [ ] restic check ran, and any --read-data-subset result is recorded
- [ ] Restore used a new scratch directory and no live data path was touched
- [ ] Restore duration is measured and compared with the RTO
- [ ] Restored file count and the sampled checksum comparison are documented
- [ ] restore-drill-report.md states a pass or fail verdict with issues
- [ ] No forget or prune command ran and no secret value appears in the report

## Security

- Provide the repository password through RESTIC_PASSWORD_FILE or a prompt, never as a command-line argument.
- Redact any leaked value as REDACTED and never paste repository passwords into the report, a ticket, or chat.
- Scope the filesystem MCP server to the scratch restore directory so it cannot read or modify live data.
- Use only a new, empty scratch target; never point --target at a live data path and never rely on overwrite behavior there.
- Never run forget or prune during a drill, and treat any deletion step as a separate approved change.
- Keep sftp credentials and host keys out of logs and screenshots, and use example.com style hostnames in written evidence.

## Pitfalls

- A repository can pass restic check while the latest snapshot is days old, so repository health does not prove that the RPO is met.
- Reading all pack data with restic check is expensive on a large repository, which is why a sampled subset such as --read-data-subset=5% is used for a drill.
- Restoring into an existing directory can overwrite files, so a new target or --overwrite never is required.
- A successful dry run shows what would be restored but does not prove that every file is intact, so the real restore still needs checksums.
- A backup job can break silently after a password-file path change, leaving an old but healthy snapshot and a stale restore.
- Skipping the file-count comparison can hide a partial restore that still exits without an obvious error.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a scheduled restore drill on the fictional fs01.example.com file server and write the report.
- **Input:** Restic repository on sftp, RESTIC_PASSWORD_FILE=/etc/restic/password, source path /srv/share/finance, scratch target /restore-drill/2026-11-29, RPO 24h, RTO 4h, expected 1,842 files.
- **Prompt:**

```text
Run the restore drill for fs01.example.com. Use the latest snapshot, restore /srv/share/finance into the new empty /restore-drill/2026-11-29 directory, check the repository with a 5% read-data subset, compare 20 sampled files, and report snapshot age against RPO 24h and restore time against RTO 4h. Do not run forget or prune.
```

- **Expected result:**

```text
Drill: fs01.example.com, sftp repository, scratch target /restore-drill/2026-11-29
Snapshots: latest 7f3c2a19 at 2026-11-29 03:10 (6h old); RPO 24h -> PASS
Check: restic check passed; restic check --read-data-subset=5% passed
Restore: /srv/share/finance to /restore-drill/2026-11-29 (new empty directory)
Preview: dry-run --verbose=2 reported 1,842 files before the real run
Duration: 3m10s against RTO 4h -> PASS
Files: restored 1,842 of 1,842 expected files
Checksums: 20 of 20 sampled files match expected SHA-256 values
Issues: none
Verdict: PASS; repository healthy, data fresh, restore within RTO
Forget/prune: not run, as required for a drill
```

### Example 2 (Example data (self-written))

- **Task:** Run the same drill when the latest snapshot is stale and the backup job broke after a password-file path change.
- **Input:** Restic repository on sftp, latest snapshot 9 days old, restic check reports no errors, restore works, RPO 24h, no forget or prune allowed.
- **Prompt:**

```text
Run the restore drill for fs01.example.com. The latest snapshot looks old, so verify the age against RPO 24h, run restic check, restore /srv/share/finance into a new scratch directory, and draft a ticket for the backup owner if the drill fails. Do not run forget or prune.
```

- **Expected result:**

```text
Drill: fs01.example.com, sftp repository, scratch target /restore-drill/2026-11-29
Snapshots: latest 5b1e9c04 at 2026-11-20 02:55 (9 days old); RPO 24h -> FAIL
Check: restic check passed with no errors; repository structure is healthy
Restore: /srv/share/finance restored to /restore-drill/2026-11-29 in 3m05s
Files: restored 1,799 of 1,799 expected files in the chosen stale snapshot
Checksums: 20 of 20 sampled files match the stale snapshot contents
Cause: backup job broke after the RESTIC_PASSWORD_FILE path changed on 2026-11-20
Impact: restore works but data is 9 days stale; RPO breached by about 8 days
Verdict: FAIL on RPO; repository health and restore speed alone are not enough
Ticket draft: open ticket to the backup owner with symptom, suspected cause, and evidence
Forget/prune: not run; no snapshot was deleted or changed
```

## Sources

- https://github.com/restic/restic
- https://restic.readthedocs.io/en/stable/045_working_with_repos.html
- https://restic.readthedocs.io/en/stable/050_restore.html
- https://restic.readthedocs.io/en/stable/060_forget.html
- https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html
