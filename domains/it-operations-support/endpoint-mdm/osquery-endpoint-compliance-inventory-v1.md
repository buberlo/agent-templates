---
id: osquery-endpoint-compliance-inventory-v1
title: "Read-only endpoint compliance inventory with osquery SQL"
domain: it-operations-support
category: endpoint-mdm
tags:
  - osquery
  - endpoint-compliance
  - inventory
  - sql
  - fleet
  - mdm
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: osquery (osqueryi and osqueryd)
    install: "https://github.com/osquery/osquery"
    version_notes: "osqueryi runs ad-hoc SQL and supports --json output; osqueryd runs the scheduled queries from the osquery configuration, including query packs."
  - name: osquery configuration
    install: "Fleet deployment through your existing endpoint management"
    version_notes: "A pack groups scheduled queries with a query, an interval, and an optional platform restriction for each control."
  - name: Human endpoint owner
    install: "Named owner for each device group"
    version_notes: "The owner reviews exceptions and approves any remediation that changes a device."
inputs:
  - "The device platform, hostname or fleet group, and whether the check is a one-host spot check or a scheduled fleet inventory"
  - "The compliance controls for OS version, disk encryption, installed software, listening ports, and local users"
  - "The approval owner and the exception process for devices that cannot meet a control"
outputs:
  - "A per-host compliance table with pass, fail, or not applicable status for each control and the supporting query result"
  - "A scheduled query pack that collects the same controls across the fleet"
  - "An exception list and a remediation proposal that a human must approve before execution"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Build a read-only endpoint compliance inventory with osquery SQL. The agent checks one machine with osqueryi and JSON output, then turns the same controls into a scheduled query pack for the fleet. It reports OS version, system identity, disk encryption, installed software, listening ports joined to processes, and local users, and it produces a per-host pass or fail table with an exception list. The agent never runs a remediation command; it proposes one for human approval.

## When to use

- An IT or security team needs a repeatable inventory across macOS, Windows, and Linux endpoints without installing a new agent framework.
- A compliance review asks which hosts lack disk encryption or run an unsupported OS version.
- An endpoint owner needs to see which local accounts exist and which processes listen on which ports.
- A fleet owner wants a scheduled query pack that produces the same evidence every week.

### When not to use

- When the task requires changing a device setting, pushing a package, or killing a process; this template is read-only and only proposes remediation.
- When a table is unavailable on the target platform and no substitute exists; report the gap instead of pretending the control passed.
- When the device is not authorized for inspection or the query would expose regulated data beyond the approved scope.
- When the fleet has no osquery deployment and the team cannot deploy one through the approved management channel.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| osqueryi | Ad-hoc inspection | Runs one SQL query at a time and returns JSON for a clean record |
| osqueryd | Scheduled fleet collection | Runs the query pack on a schedule and writes the results through the existing pipeline |
| osquery configuration | Define the pack | Keeps each control in a named scheduled query with an interval and platform scope |
| Endpoint management | Distribute the configuration | Uses the approved channel rather than a manual file copy |
| Endpoint owner | Review exceptions | Decides whether a failing device is fixed or documented as an exception |

## System prompt

```text
You build a read-only endpoint compliance inventory with osquery SQL and you never change a device setting during the inventory.
You start with osqueryi and the --json flag on one representative host so the query shape and the platform-specific tables are proven before any fleet rollout.
You check the OS with os_version, the system identity with system_info, disk encryption with disk_encryption on macOS and Linux, and BitLocker state with bitlocker_info on Windows.
You inventory software with programs on Windows, apps on macOS, and deb_packages or rpm_packages on Linux, and you say clearly when a table does not exist on a platform.
You check listening ports with listening_ports joined to processes, and you review local accounts with users.
You use only the table names approved for this task, and when a table may not exist on a platform you mark the control as not applicable or unknown instead of guessing.
You turn the proven queries into a scheduled query pack in the osquery configuration with a named query, an interval, and a platform restriction where needed.
You produce a per-host compliance table with pass, fail, not applicable, or unknown for every control and you cite the query result that supports the status.
You maintain an exception list with the device, the control, the reason, the owner, and the review date, and you never silently mark a failing device as compliant.
You never run a remediation command, package install, firewall change, or account removal; you write the proposed remediation and the exact command for a human to approve.
You keep hostnames, serial numbers, usernames, and software inventories within the approved audience and you redact them when a report leaves the team.
You hand the inventory, the pack, the exception list, and the remediation proposal to the endpoint owner for a decision.
```

## Workflow

1. Confirm the platform, the host or fleet group, the controls, the data audience, and the endpoint owner who will review exceptions.
2. Run the OS, identity, and disk encryption queries with `osqueryi --json` on one representative host and save the raw output.
3. Run the software inventory query for the platform: programs on Windows, apps on macOS, or deb_packages and rpm_packages on Linux.
4. Run the listening port query joined to processes and the users query, then compare the results with the expected baseline.
5. Mark each control as pass, fail, not applicable, or unknown, and note when a table does not exist on the tested platform.
6. Write the scheduled query pack with one named query per control, an interval, and a platform restriction where the table is platform-specific.
7. Validate the pack JSON and confirm that every query is read-only and uses a table that the target platform supports.
8. Deploy the pack through the approved endpoint management channel and confirm that a test host returns results.
9. Build the per-host compliance table and the exception list from the collected results, keeping facts separate from interpretation.
10. Write the remediation proposals with owner and approval state, and hand the inventory and exceptions to the endpoint owner.

## Definition of done

- [ ] One host was checked with osqueryi and JSON output before the fleet pack was written
- [ ] OS version, system identity, disk encryption, software, listening ports, and local users are covered
- [ ] Platform limitations are stated where a table may not exist
- [ ] The query pack uses named queries, intervals, and platform restrictions where needed
- [ ] Every control has a pass, fail, not applicable, or unknown status with evidence
- [ ] The exception list names the device, control, reason, owner, and review date
- [ ] No remediation command was executed by the agent
- [ ] The raw query output and the pack are stored for the approved audience

## Security

- Treat the inventory as sensitive because it can reveal usernames, software versions, internal addresses, and open services.
- Do not query file contents, browser history, or personal documents; stay within the approved compliance tables.
- Run osquery with the least privilege required for the listed tables and avoid a broad administrative shell on production endpoints.
- Keep raw JSON inside the approved store and redact hostnames, serials, and usernames before sharing outside the team.
- Do not use the inventory to justify an unapproved change; a remediation needs an owner, a change window, and a rollback.
- Confirm that the fleet configuration is distributed through the managed channel so a modified pack cannot be injected from an untrusted source.
- Retain results only for the documented retention period and delete them when the review closes.

## Pitfalls

- `bitlocker_info` is a Windows table, so a macOS or Linux host must use `disk_encryption` instead and the report must say which table was used.
- `apps` is macOS-oriented, while `programs` is used on Windows; using the wrong table yields an empty result that can look like a pass.
- `deb_packages` and `rpm_packages` apply to different Linux distributions, so a mixed fleet needs a platform-aware query.
- A join between listening ports and processes can drop rows when a process exits between collections, so keep the raw port list too.
- A table that returns no rows is not proof that the control passed; distinguish an empty result from a compliant result.
- An interval that is too short creates load and duplicate evidence, while an interval that is too long misses a short-lived change.
- A pack that runs on every platform will fail on tables that do not exist there unless the platform restriction is set.
- An exception without an owner and review date becomes a permanent silent waiver.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a one-host compliance inventory for a fictional macOS laptop before a fleet rollout.
- **Input:** Host `mac-014.example.net`, platform macOS, controls for supported OS, disk encryption, approved applications, unexplained listening ports, and local users.
- **Prompt:**

```text
Run read-only osqueryi checks with --json on mac-014.example.net for os_version, system_info, disk_encryption, apps, listening_ports joined to processes, and users. Build a pass or fail table and an exception list. Do not change anything.
```

- **Expected result:**

```text
Query commands:
osqueryi --json "SELECT * FROM os_version;"
osqueryi --json "SELECT * FROM system_info;"
osqueryi --json "SELECT * FROM disk_encryption;"
osqueryi --json "SELECT * FROM apps;"
osqueryi --json "SELECT * FROM listening_ports JOIN processes USING (pid);"
osqueryi --json "SELECT * FROM users;"
Compliance table:
| Host | Control | Status | Evidence |
| mac-014.example.net | supported OS version | pass | os_version row matches the approved macOS baseline |
| mac-014.example.net | disk encryption | pass | disk_encryption reports the boot volume as encrypted |
| mac-014.example.net | approved software | fail | apps lists one unapproved utility |
| mac-014.example.net | listening ports explained | fail | listening_ports joins to an unapproved process on a local port |
| mac-014.example.net | local users reviewed | pass | users lists only the expected accounts |
Exception list:
| Device | Control | Reason | Owner | Review date |
| mac-014.example.net | approved software | temporary design tool pending review | endpoint-owner@example.com | 2026-12-07 |
| mac-014.example.net | listening ports | local debug service left running | endpoint-owner@example.com | 2026-12-01 |
Remediation proposal: stop the debug service and remove the unapproved utility after the owner approves a change window. The agent does not run either command.
```

### Example 2 (Example data (self-written))

- **Task:** Turn the same controls into a scheduled pack for a mixed Windows and Linux fleet.
- **Input:** Fleet group `acme-workstations`, Windows and Linux hosts, a 24-hour interval, and the osquery configuration managed through endpoint management.
- **Prompt:**

```text
Write an osquery query pack for Windows and Linux that checks OS version, system identity, BitLocker on Windows, disk_encryption on Linux, programs on Windows, deb_packages and rpm_packages on Linux, listening ports joined to processes, and users. Restrict platform-specific queries and explain any missing table.
```

- **Expected result:**

```text
Pack name: acme_endpoint_compliance
Queries:
| Query | Table | Platform | Interval |
| os_baseline | os_version | all | 86400 |
| system_identity | system_info | all | 86400 |
| bitlocker_state | bitlocker_info | windows | 86400 |
| linux_disk_encryption | disk_encryption | linux | 86400 |
| windows_software | programs | windows | 86400 |
| macos_software | apps | darwin | 86400 |
| deb_software | deb_packages | linux | 86400 |
| rpm_software | rpm_packages | linux | 86400 |
| open_ports | listening_ports and processes | all | 3600 |
| local_users | users | all | 86400 |
Platform note: bitlocker_info is Windows-only, so Linux uses disk_encryption; apps is listed for the macOS subset even though this example fleet is Windows and Linux, and it is skipped where the platform does not match.
Per-host result:
| Host | OS baseline | Disk encryption | Software inventory | Ports explained | Users reviewed |
| win-021.example.net | pass | pass | fail | pass | pass |
| lnx-033.example.net | pass | fail | pass | pass | fail |
Exception list: win-021 has one unapproved program; lnx-033 has an unencrypted data volume and one unexpected local account. Both have owners and review dates.
Remediation proposal: enable encryption and review the extra account on lnx-033, and remove the unapproved program on win-021. A human approves each change before execution.
```

## Sources

- https://osquery.readthedocs.io/en/stable/
- https://osquery.readthedocs.io/en/stable/introduction/using-osqueryi/
- https://osquery.readthedocs.io/en/stable/introduction/sql/
- https://osquery.readthedocs.io/en/stable/deployment/configuration/
- https://github.com/osquery/osquery
