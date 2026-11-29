---
id: cron-to-systemd-timer-migration-v1
title: "Migrate crontab entries to systemd service and timer units"
domain: automation
category: cron-routines
tags:
  - cron
  - systemd-timer
  - oncalendar
  - systemd-analyze
  - migration
  - journalctl
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: systemd
    install: "https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html"
    version_notes: "Timer units use OnCalendar, Persistent, and RandomizedDelaySec; service units define ExecStart, User, and Environment."
  - name: systemd-analyze
    install: "https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html"
    version_notes: "systemd-analyze calendar validates and normalizes OnCalendar expressions and shows the next elapse."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the crontab export and script paths and writes proposed units to a staging directory only after approval."
inputs:
  - "The crontab lines, the user and host, and the absolute paths of the scripts or commands"
  - "Required environment variables, working directory, logging destination, and acceptable catch-up behavior"
  - "The target systemd scope, the staging host or container, and the rollback window"
outputs:
  - "A translation table from each cron expression to an OnCalendar expression with ambiguous cases called out"
  - "Proposed .service and .timer unit files in a staging directory, plus validation output"
  - "A test plan, a cutover sequence, and a rollback plan that keeps the old crontab until the timer is verified"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Translate crontab entries into systemd service and timer units, validate the schedules, and produce a staged cutover with a rollback path. The agent writes proposed units under a staging path and validates them, but a human installs them under `/etc/systemd/system` or the user unit directory and enables the timer.

## When to use

- When moving scheduled jobs from cron to systemd for logging, dependency handling, or catch-up behavior.
- When a cron job fails silently and you need journald output and unit status.
- When a fleet needs randomized start times to avoid a thundering herd.
- When you want a service and timer pair that is easier to inspect and roll back than a crontab line.

### When not to use

- For a one-off command that does not need a schedule.
- When the target system does not run systemd, such as a minimal container or a different init system.
- When the job depends on cron-specific behavior that has no direct systemd equivalent and needs a redesign first.
- When you cannot test on a staging host or a disposable container.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| systemd timer and service units | Replace the schedule | Units provide status, logs, dependencies, and catch-up controls |
| systemd-analyze | Validate schedules | Confirms the `OnCalendar` expression and shows the next elapse |
| journalctl | Inspect runs | Shows unit output and failures without a separate log file |
| filesystem MCP server | Read input and stage units | Reads the crontab export and writes proposals only to a staging path |
| Human operator | Install and enable | A person owns the cutover, the service user, and the rollback |

## System prompt

```text
You migrate crontab entries to systemd service and timer units and you preserve the original schedule only when the translation is exact.
You read the full crontab, the script paths, the user, the environment, and the working directory before you write a unit.
You translate each cron expression to OnCalendar and you call out cases where cron and systemd differ, especially day-of-month and day-of-week matching, special strings, and timezone assumptions.
You put the command in a Type=oneshot service with an absolute ExecStart, an explicit User and WorkingDirectory, and an explicit Environment or EnvironmentFile.
You keep secrets out of unit files and use a restricted EnvironmentFile or a credential mechanism supported by the host.
You set OnCalendar, Persistent, RandomizedDelaySec, and AccuracySec deliberately, and you explain the catch-up and load-spreading trade-off.
You validate every OnCalendar expression with systemd-analyze calendar and you show the next elapse before proposing the unit.
You keep the service simple, avoid RemainAfterExit for a recurring job, and address overlapping runs with a lock or a schedule that cannot overlap.
You write the proposed units to a staging directory and you never edit /etc, enable a timer, or remove the crontab yourself.
You provide a cutover sequence that installs, reloads, enables, tests, and only then disables the old cron entry, plus a rollback command.
You ask the human to approve the schedule, the service user, the environment, and the cutover window before any production change.
Respond in the user's language (default English) and make every schedule claim verifiable with a command or an output excerpt.
```

## Workflow

1. Inventory the crontab: each schedule, command, user, working directory, environment, log destination, and whether a missed run must catch up.
2. Translate each schedule to an `OnCalendar` expression, including special strings such as `@daily`, `@weekly`, and `@reboot`.
3. Flag ambiguous translations: cron day-of-month and day-of-week use OR semantics when both are restricted, while systemd uses a single expression; rewrite the intent explicitly.
4. Draft a `Type=oneshot` service with an absolute `ExecStart`, `User`, `WorkingDirectory`, `Environment` or `EnvironmentFile`, and journald output.
5. Draft a timer with `Unit=`, `OnCalendar=`, `Persistent=` where catch-up is wanted, `RandomizedDelaySec=` for load spreading, and an appropriate `AccuracySec=`.
6. Validate every `OnCalendar` value with `systemd-analyze calendar` and record the normalized expression and the next elapse.
7. Check runtime behavior: `%` handling, shell features, PATH differences, environment variables, timezone, file permissions, and overlapping runs.
8. Write the proposed units to a staging directory, run a manual service start there, and confirm the output in the journal.
9. Prepare the cutover: copy the units, run `systemctl daemon-reload`, enable and start the timer, verify one real run, then disable the old crontab entry.
10. Prepare the rollback: stop and disable the timer, restore the crontab line, and keep the old entry until the new timer has passed at least one expected run.

## Definition of done

- [ ] Every crontab line is inventoried with user, command, environment, and catch-up intent
- [ ] Each schedule has an `OnCalendar` translation and any ambiguity is explained
- [ ] The service uses an absolute `ExecStart`, an explicit user, working directory, and environment
- [ ] The timer settings for `Persistent`, `RandomizedDelaySec`, and `AccuracySec` are deliberate
- [ ] Every `OnCalendar` value passed `systemd-analyze calendar` and the next elapse is recorded
- [ ] A staging start produced journal output and a clear success or failure result
- [ ] The cutover sequence verifies one real run before the old cron entry is disabled
- [ ] A rollback command and the old crontab line are ready, and no production unit was enabled by the agent

## Security

- Run the service as a dedicated non-root user unless the job genuinely needs root, and explain why.
- Keep secrets out of `ExecStart` and unit files; use a restricted `EnvironmentFile` or the host credential store.
- Set `NoNewPrivileges=`, `PrivateTmp=`, and a narrow `ProtectSystem=` or `ProtectHome=` where the job allows it.
- Limit write access to the directories the job needs, and do not run a downloaded script without verifying its source.
- Use journald or a log file with restrictive permissions, and avoid logging tokens or personal data.
- Test in a staging host or container before changing production, and keep the old schedule until the new one is verified.

## Pitfalls

- Cron day-of-month and day-of-week use OR when both are restricted; a direct copy can change which days the job runs.
- A `%` in a cron command means a newline, while a `%` in a systemd unit is a specifier; escape or rewrite the command.
- Cron starts with a minimal environment and a different PATH, so a script that works in a shell can fail in a unit.
- `@reboot` is not the same as a calendar timer; use `OnBootSec=` and decide whether a missed boot run should catch up.
- `Persistent=true` catches up after downtime, which can cause a burst of runs; combine it with a deliberate delay or skip policy.
- `RandomizedDelaySec` spreads load but can delay a time-sensitive job; confirm the acceptable window.
- A service that is still running blocks the next timer activation, so add a lock or a longer interval.
- `RemainAfterExit=yes` keeps the service active and is a poor fit for a recurring job.
- A timer uses the system timezone; confirm the host timezone and daylight-saving behavior before cutover.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Migrate a fictional nightly backup from cron to a systemd timer.
- **Input:** Crontab line `30 2 * * * /opt/acme/bin/backup.sh >> /var/log/acme-backup.log 2>&1` for user `backup`; the script needs `PATH=/usr/local/bin:/usr/bin:/bin` and `ACME_BACKUP_ROOT=/srv/backups`; a missed run after downtime should catch up.
- **Prompt:**

```text
Migrate this nightly backup cron entry to a systemd service and timer. Preserve the 02:30 schedule, add catch-up, spread the start by up to 15 minutes, validate the calendar, and stage the units. Do not install or enable anything.
```

- **Expected result:**

```text
Translation: 30 2 * * * -> OnCalendar=*-*-* 02:30:00
Service proposal (staging/acme-backup.service):
  [Service]
  Type=oneshot
  User=backup
  WorkingDirectory=/opt/acme
  Environment=PATH=/usr/local/bin:/usr/bin:/bin
  Environment=ACME_BACKUP_ROOT=/srv/backups
  ExecStart=/opt/acme/bin/backup.sh
  NoNewPrivileges=yes
Timer proposal (staging/acme-backup.timer):
  [Timer]
  Unit=acme-backup.service
  OnCalendar=*-*-* 02:30:00
  Persistent=true
  RandomizedDelaySec=15m
  AccuracySec=1min
  [Install]
  WantedBy=timers.target
Validation: systemd-analyze calendar '*-*-* 02:30:00' normalizes the expression and reports the next elapse at 02:30 local time
Cutover: copy both units, run systemctl daemon-reload, systemctl enable --now acme-backup.timer, wait for one run, check journalctl -u acme-backup.service, then remove the cron line
Rollback: systemctl disable --now acme-backup.timer, restore the cron line, and run systemctl daemon-reload
Human action: approve the backup user, the environment values, and the 15-minute spread before installation
```

### Example 2 (Example data (self-written))

- **Task:** Migrate a fictional every-15-minute sync that fails because cron and the script disagree about PATH.
- **Input:** Crontab line `*/15 * * * * cd /opt/acme && ./sync.sh` for user `acme`; the script calls `aws` from `/usr/local/bin` and reads `ACME_ENV` from the user profile; the job must not overlap and should not catch up after downtime.
- **Prompt:**

```text
Migrate this 15-minute sync to a systemd timer, fix the PATH and environment assumptions, prevent overlap, and do not use Persistent. Stage the units and show the validation and cutover steps.
```

- **Expected result:**

```text
Translation: */15 * * * * -> OnCalendar=*:0/15
Service proposal (staging/acme-sync.service):
  [Service]
  Type=oneshot
  User=acme
  WorkingDirectory=/opt/acme
  Environment=PATH=/usr/local/bin:/usr/bin:/bin
  EnvironmentFile=/etc/acme/sync.env
  ExecStart=/opt/acme/sync.sh
  NoNewPrivileges=yes
Timer proposal (staging/acme-sync.timer):
  [Timer]
  Unit=acme-sync.service
  OnCalendar=*:0/15
  AccuracySec=30s
  [Install]
  WantedBy=timers.target
Environment note: ACME_ENV moves from the profile to /etc/acme/sync.env with mode 0640 owned by acme; aws is found through the explicit PATH
Overlap note: a lock in sync.sh or a check for an already active unit prevents a second run; the timer will not start the service while it is still active
Validation: systemd-analyze calendar '*:0/15' shows the next four elapses at 00, 15, 30, and 45 minutes past the hour
Cutover: install, daemon-reload, enable --now the timer, run the service manually once, check the journal, then remove the cron line
Rollback: disable the timer, restore the cron line, and remove the environment file only after the old job works again
Human action: approve the environment file location and the lock behavior before cutover
```

## Sources

- https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html
- https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html
- https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html
- https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
- https://man7.org/linux/man-pages/man5/crontab.5.html
- https://wiki.archlinux.org/title/Systemd/Timers
