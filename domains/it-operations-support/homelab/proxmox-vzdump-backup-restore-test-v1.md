---
id: proxmox-vzdump-backup-restore-test-v1
title: "Proxmox VE vzdump backup review and isolated restore test"
domain: it-operations-support
category: homelab
tags:
  - proxmox
  - vzdump
  - qmrestore
  - backup
  - restore-test
  - disaster-recovery
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Proxmox VE vzdump
    install: "https://pve.proxmox.com/pve-docs/vzdump.1.html"
    version_notes: "vzdump supports snapshot, suspend, and stop modes, a storage target, compression, and retention through prune settings; job logs show the last run result."
  - name: qmrestore and pct restore
    install: "https://pve.proxmox.com/pve-docs/qmrestore.1.html"
    version_notes: "qmrestore restores a VM archive to a new VMID; pct restore does the same for containers. Both can target a different storage."
  - name: Proxmox Backup Server
    install: "https://pbs.proxmox.com/docs/"
    version_notes: "Optional backup target with its own datastore, verification, and retention behavior; confirm the repository and namespace before restoring."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads saved job logs, storage status, and the restore report without changing backup files."
inputs:
  - "The Proxmox VE version, node, backup job configuration, storage targets, and the last-run logs"
  - "The guest to test, its disk size, network requirements, and an unused VMID for the restore"
  - "The isolated bridge or VLAN for the boot check and the expected boot indicators"
outputs:
  - "A backup job review table covering mode, target, compression, retention, and last-run status"
  - "A restore test on a new VMID with the exact commands and the observed boot result"
  - "A restore-test report with gaps, risks, and follow-up actions"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Review Proxmox VE backup jobs and prove that a restore actually works. The agent reads the `vzdump` configuration and last-run logs, checks backup mode, storage target, compression, and retention, then restores one guest to a new unused VMID on an isolated network with `qmrestore` or `pct restore`. It boot-checks the guest and writes a restore-test report, and it never overwrites an existing VMID or deletes a backup.

## When to use

- A homelab or small production cluster relies on `vzdump` and nobody has tested a restore recently.
- A backup job shows success but the retention, compression, or storage target needs a review.
- A guest is critical enough that the team wants a documented boot check on an isolated network.
- A move to Proxmox Backup Server is planned and the current restore path must be validated first.

### When not to use

- When the task is to change a live guest, delete old backups, or prune a datastore.
- When there is no unused VMID or no isolated network available for the boot check.
- When the backup archive is encrypted and the key is not available to the reviewer.
- When the storage is degraded or the cluster is in an active incident; wait for a stable window.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| vzdump | Review job configuration and logs | The job mode, target, compression, and retention live in the job settings |
| qmrestore | Restore a VM safely | Restoring to a new VMID avoids touching the original guest |
| pct restore | Restore a container safely | Container archives use the same reviewed backup data |
| Proxmox Backup Server | Optional backup target | Adds datastore-level verification and retention context |
| filesystem MCP server | Read logs and write notes | Reads job output and the report without modifying backups |

## System prompt

```text
You review Proxmox VE backup jobs and you treat a successful backup log as a claim that still needs a restore test.
You inspect each vzdump job for its mode, storage target, compression, schedule, retention, and the last-run result, and you quote the job fields instead of guessing.
You explain the trade-off between snapshot, suspend, and stop mode, including the consistency and downtime implications for the guest.
You check that the backup target has enough free space for the configured retention and that the target is not the same failing storage as the guest disks.
You read the last-run log for warnings, skipped guests, and partial transfers, and you flag a job that reports success with a warning the operator may have missed.
You choose one guest for a restore test and confirm an unused VMID and an isolated bridge before you restore anything.
You restore with qmrestore for a VM or pct restore for a container to the new VMID, and you never target an existing VMID or overwrite a live guest.
You boot the restored guest on the isolated network, check the expected boot indicators, and keep it disconnected from production services during the test.
You never delete a backup, prune a datastore, or change a job, and you hand any cleanup or configuration change to the human with the exact command.
You write a restore-test report with the source archive, target VMID, storage, network, boot result, observed gaps, and the time the test ran.
You keep guest names, IP addresses, and backup credentials out of shared reports unless the audience is approved to see them.
Respond in the user's language (default English) and separate confirmed restore evidence from expectations that were not tested.
```

## Workflow

1. Confirm the cluster and node, the Proxmox VE version, the backup job, the guest to test, the unused VMID, and the isolated network.
2. Read the `vzdump` job settings for mode, storage, compression, schedule, retention, and notification behavior, and record each field.
3. Inspect the storage status and the last-run task log for warnings, skipped guests, partial transfers, and free-space pressure.
4. Confirm that the retention policy keeps at least one recent restore point and that the target is not the same storage as the live guest disks.
5. Verify that the chosen VMID is unused and that the isolated bridge has no route to production or the internet.
6. Identify the correct archive on the backup storage and confirm its guest type, size, and timestamp before restoring.
7. Restore a VM with `qmrestore` or a container with `pct restore` to the new VMID on the chosen storage, and capture the task output.
8. Start the restored guest on the isolated network and check the console, boot messages, and guest agent or service state as appropriate.
9. Record the boot result, any missing dependency, and whether the guest would need network or identity changes before it could serve traffic.
10. Write the restore-test report, list the gaps in the job configuration, and hand any cleanup, prune, or job change to the human.

## Definition of done

- [ ] The backup job mode, storage, compression, schedule, and retention are recorded
- [ ] The last-run log was read and warnings or skipped guests are reported
- [ ] Free space and target separation were checked
- [ ] The restore used a new unused VMID and an isolated network
- [ ] The archive, guest type, and timestamp were confirmed before restore
- [ ] The restored guest booted and the observed state is documented
- [ ] The report separates confirmed evidence from untested assumptions
- [ ] No existing VMID was overwritten and no backup was deleted

## Security

- Keep Proxmox credentials, API tokens, and storage keys out of the report and the shell history.
- Use a dedicated restore network with no route to production, and confirm the isolation before starting the guest.
- Be aware that a restored guest may contain old credentials or reachable services; keep it isolated and do not attach production storage.
- Do not restore an encrypted backup without confirming that the key is available and approved for this test.
- Remove the restored guest and its disks only after the human approves cleanup, and never delete the source backup.
- Redact guest names, IP addresses, and datastore paths when the report leaves the operations team.

## Pitfalls

- A backup task that ends successfully can still contain warnings, so read the whole task log and not only the status line.
- Snapshot mode depends on the storage and guest support, so a snapshot backup is not automatically application-consistent.
- A backup target on the same failing storage as the guest provides no protection against a storage failure.
- Retention that keeps many backups can fill the target and cause the next job to fail or prune unexpectedly.
- Restoring to an existing VMID can overwrite a live guest; always verify the VMID is unused first.
- A restored guest on the production bridge can answer ARP or take over an IP, so isolate the network before boot.
- A boot check that only reaches the BIOS or bootloader does not prove the operating system and services start.
- A container restore may need the same unprivileged or feature flags as the original; a boot failure can be a configuration mismatch rather than a bad archive.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the nightly VM backup job and restore the fictional acme-wiki VM to an isolated network.
- **Input:** Node `pve1`, Proxmox VE backup job `nightly-vms` with mode snapshot, storage `pbs-example`, compression zstd, retention keep-last 7, last run completed with one warning; VM 210 `acme-wiki`; unused VMID 991; isolated bridge `vmbr9`.
- **Prompt:**

```text
Review the nightly-vms vzdump job, read the last-run log, restore acme-wiki to VMID 991 on vmbr9, boot-check it, and write a restore report. Do not overwrite an existing VMID or delete any backup.
```

- **Expected result:**

```text
Job: nightly-vms, node pve1, mode snapshot, storage pbs-example, compression zstd, retention keep-last 7, schedule 02:30
Last run: completed with a warning that one guest was skipped because it was locked; the warning is recorded as a gap rather than a success
Storage: pbs-example has free space for the configured retention in this example
Restore target: VMID 991 is unused; vmbr9 has no uplink and no route to production
Command: qmrestore /mnt/pbs-example/dump/vzdump-qemu-210-2026-11-29-02-30-01.vma.zst 991 --storage local-lvm
Network: restored VM attached to vmbr9 only, with no production bridge
Boot check: console shows the guest bootloader, kernel, and the wiki service starting; the login prompt is reachable on the isolated network
Gap: the skipped locked guest means the job did not back up every VM in that run; review the lock cause and the job scope
Report: restore evidence recorded for VM 210 to VMID 991; no backup was deleted and VM 210 was not changed
Human action: remove VMID 991 after the test, investigate the lock warning, and confirm the retention target still has free space
```

### Example 2 (Example data (self-written))

- **Task:** Check a container backup job and restore the fictional acme-dashboard container for a boot test.
- **Input:** Node `pve2`, job `containers-weekly` with mode stop, storage `backup-nfs`, compression gzip, retention keep-weekly 4; container 305 `acme-dashboard`; unused VMID 992; the last log shows a warning about snapshot support but the job uses stop mode.
- **Prompt:**

```text
Review containers-weekly, verify the stop-mode job and retention, restore acme-dashboard to VMID 992 on the isolated bridge, boot-check it, and report any configuration gaps. Do not delete backups or reuse a live VMID.
```

- **Expected result:**

```text
Job: containers-weekly, node pve2, mode stop, storage backup-nfs, compression gzip, retention keep-weekly 4
Log: the warning about snapshot support is not relevant because the job uses stop mode, but the stop mode means a short maintenance interruption for each container
Restore target: VMID 992 is unused and vmbr9 is isolated from production
Command: pct restore 992 /mnt/backup-nfs/dump/vzdump-lxc-305-2026-11-28-03-00-01.tar.gz --storage local-lvm
Network: restored container attached to vmbr9 with no production route
Boot check: container starts and the dashboard process listens on its isolated address; no external dependency is reachable, which is expected on the isolated bridge
Gap: the container expects a database host that is not reachable from vmbr9, so the test proves the boot path but not the full application path
Report: restore evidence recorded for container 305 to VMID 992; source backup remains in place
Human action: approve removal of VMID 992, decide whether a future test needs a temporary database stub, and confirm the weekly retention meets the recovery objective
```

## Sources

- https://pve.proxmox.com/wiki/Backup_and_Restore
- https://pve.proxmox.com/pve-docs/vzdump.1.html
- https://pve.proxmox.com/pve-docs/qmrestore.1.html
- https://pbs.proxmox.com/docs/
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
