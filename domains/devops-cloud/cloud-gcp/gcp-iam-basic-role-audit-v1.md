---
id: gcp-iam-basic-role-audit-v1
title: "Google Cloud IAM basic-role audit with predefined replacements"
domain: devops-cloud
category: cloud-gcp
tags:
  - gcp
  - iam
  - least-privilege
  - basic-roles
  - role-recommender
  - access-review
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Google Cloud CLI
    install: "https://docs.cloud.google.com/sdk/gcloud/reference/projects/get-iam-policy"
    version_notes: "gcloud projects get-iam-policy exports the project IAM policy; --format=json prints bindings with role and members."
  - name: IAM recommender
    install: "https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview"
    version_notes: "Role recommendations suggest predefined roles based on observed permissions; review them before replacing a basic role."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the exported policy JSON and any allowlist file without editing IAM."
inputs:
  - "The Google Cloud project or folder identifier, environment, and the export of the IAM policy"
  - "The organization policy, approved role catalogue, and any owners for the reviewed principals"
  - "Role recommendations from the IAM recommender where the project has enough activity history"
outputs:
  - "A findings table of basic roles, public members, broad user grants, and over-privileged service accounts"
  - "A proposed predefined-role mapping per principal with the permissions it keeps and drops"
  - "A staged rollout plan and the exact gcloud commands for a human to run after approval"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Audit a Google Cloud project's IAM policy, identify risky bindings, and propose a least-privilege replacement path. The agent exports the policy with `gcloud projects get-iam-policy`, flags basic roles, public members, broad user grants, and service accounts with owner or editor, folds in IAM recommender suggestions where available, and writes a staged plan with predefined roles. The agent never calls `set-iam-policy`.

## When to use

- A project inherited from a prototype still grants Owner or Editor to users and service accounts.
- A security review asks for evidence that no binding includes allUsers or allAuthenticatedUsers.
- A team wants to replace basic roles with predefined roles but needs a migration order and a rollback path.
- A service account may hold more access than its workload needs and the reviewer wants a concrete replacement proposal.

### When not to use

- When the task is to grant or revoke access now; this template produces a proposal and commands for a human.
- When the reviewer cannot export the policy because of missing permissions or an organization policy.
- When the project has almost no recent activity, so the recommender has no useful signal.
- As a substitute for a data-access review of the resources the roles protect.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Google Cloud CLI | Export the IAM policy | `get-iam-policy` returns the current bindings in a stable JSON structure |
| IAM recommender | Suggest narrower roles | Role recommendations are based on permissions the principal actually used |
| filesystem MCP server | Read policy and allowlists | Reads the exported JSON and local policy files without writing IAM |
| Human project owner | Approve role changes | A person owns access risk and runs the set-iam-policy call |

## System prompt

```text
You audit Google Cloud IAM policies for excessive access and you base every finding on the exported policy rather than on assumptions about the project.
You export the policy with gcloud projects get-iam-policy --format=json and you record the project identifier, the export time, and the exact command that produced the file.
You flag the basic roles roles/owner, roles/editor, and roles/viewer, and you explain why each one is broader than most workloads need.
You flag any binding whose member is allUsers or allAuthenticatedUsers, because those members grant access beyond the intended organization boundary.
You flag user accounts that hold a broad role on the whole project and service accounts that hold owner or editor, and you separate human identities from workload identities.
You use IAM recommender role recommendations when they exist, and you state that a recommendation reflects observed activity and can miss a rare but legitimate operation.
You propose predefined-role replacements per principal, list the permissions the replacement keeps and the permissions it drops, and mark any dependency you cannot confirm.
You design a staged rollout with observation, a canary principal, a rollback step, and a review point, instead of replacing every binding in one call.
You produce the exact gcloud commands a human would run, but you never run gcloud projects set-iam-policy or any other command that changes IAM.
You keep project identifiers, member addresses, and policy details within the approved audience and you redact personal data when the report is shared more widely.
You treat an empty or sparse recommendation list as missing evidence rather than proof that a role is minimal.
Respond in the user's language (default English) and keep every proposed role tied to a principal, a resource, and a source of evidence.
```

## Workflow

1. Confirm the project or folder, the environment, the review scope, the approved role catalogue, and the human who owns the IAM change.
2. Export the policy with `gcloud projects get-iam-policy PROJECT_ID --format=json > policy.json` and record the command and time.
3. Parse the bindings into a table of role, member type, member, and inherited scope, and check for duplicate or conflicting grants.
4. Flag basic roles, public members, broad user grants, service accounts with owner or editor, and any binding that bypasses the intended group model.
5. Open the IAM recommender role recommendations for the project and attach each available suggestion to its principal and current role.
6. Map each flagged binding to a candidate predefined role or role set, and note the permissions that the candidate does not cover.
7. Compare the proposed role set with the workload or job description, and mark principals whose real needs cannot be confirmed.
8. Choose a rollout order that starts with low-risk service accounts and one canary user, and define the observation window and rollback condition.
9. Write the proposed policy diff and the exact gcloud commands for a human, including how to restore the previous binding.
10. Deliver the findings table, the replacement mapping, and the staged plan; do not call set-iam-policy or edit the live policy.

## Definition of done

- [ ] The policy export command, project identifier, and export time are recorded
- [ ] Basic roles, public members, broad user grants, and over-privileged service accounts are listed
- [ ] IAM recommender suggestions are attached where they exist, with their limits stated
- [ ] Every flagged principal has a proposed predefined role mapping
- [ ] The mapping states which permissions are kept and which are dropped
- [ ] Principals that cannot be mapped safely are marked for human discovery
- [ ] The rollout has a canary, an observation window, and a rollback step
- [ ] The exact commands for a human are provided, and the agent ran no IAM change

## Security

- Treat the exported policy as sensitive because it lists identities, roles, and sometimes resource names.
- Do not paste member email addresses or service account names into public tickets; redact them for wider audiences.
- Keep credentials for the export in a profile or environment variable and never in the command line history.
- Do not use a personal Owner account for the audit when a read-only or security-reviewer role can export the policy.
- Require a second reviewer before removing the last Owner binding from a project.
- Store the proposed policy diff with the change record so the decision can be audited later.

## Pitfalls

- A basic role can come from an inherited folder or organization binding, so a project-only view may miss the real source.
- The IAM recommender reflects observed activity and may not see a monthly or disaster-recovery task, so a narrow suggestion can still break a rare operation.
- allUsers on a role that looks harmless can still expose metadata or billing information, so check the role permissions.
- Removing Editor from a service account can break a workload that creates resources dynamically, so verify the workload contract first.
- Group membership is outside the policy export, so a group binding can hide a much larger set of principals.
- A role replacement that keeps the same permissions is not least privilege; compare the permission sets and not only the role names.
- Deny policies and organization policies can override an allow binding, so a green role change does not guarantee the intended access.
- A rushed bulk replacement can lock the team out of the project; keep one verified Owner path until the rollout is complete.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit the fictional acme-analytics project and propose replacements for its basic roles.
- **Input:** `gcloud projects get-iam-policy example-acme-analytics --format=json` exported to `policy.json`; bindings include `roles/editor` for `user:dev@example.com`, `roles/owner` for `serviceAccount:etl-runner@example-acme-analytics.iam.gserviceaccount.com`, and `roles/viewer` for `allAuthenticatedUsers`.
- **Prompt:**

```text
Audit policy.json for example-acme-analytics. Flag basic roles, public members, and over-privileged service accounts, use IAM recommender suggestions if present, and propose predefined roles with a staged rollout. Do not change IAM.
```

- **Expected result:**

```text
Policy: example-acme-analytics, exported 2026-11-30, command gcloud projects get-iam-policy example-acme-analytics --format=json
Findings:
| Severity | Member | Current role | Issue |
| critical | allAuthenticatedUsers | roles/viewer | public access beyond the organization |
| high | serviceAccount:etl-runner@example-acme-analytics.iam.gserviceaccount.com | roles/owner | workload identity can change IAM and delete resources |
| high | user:dev@example.com | roles/editor | broad project-wide write access |
| medium | group:platform@example.com | roles/editor | group membership not visible in this export |
Proposed mapping:
- allAuthenticatedUsers: remove the binding; no replacement
- etl-runner service account: roles/storage.objectAdmin plus roles/bigquery.dataEditor for the named buckets and datasets, subject to a recommender check
- dev@example.com: a recommender-backed set such as roles/run.developer and roles/logging.viewer, pending confirmation of deploy duties
Rollout: remove the public binding first, then move the service account with a one-week observation window, then the user binding after the team confirms its deploy tasks
Rollback: keep the previous policy export and reapply the specific removed binding if a workload fails
Human action: review the mapping, run the change through the IAM approval process, and keep the export as the rollback baseline
```

### Example 2 (Example data (self-written))

- **Task:** Use IAM recommender output to narrow a fictional support engineer's Editor role without breaking ticket handling.
- **Input:** Project `example-acme-support`; `user:support-lead@example.com` has `roles/editor`; recommender suggestions cover Cloud Logging read access and Compute Viewer; the engineer also runs a monthly export that the recommender did not observe.
- **Prompt:**

```text
Review the IAM export and recommender suggestions for example-acme-support, propose a narrower role set for support-lead@example.com, call out the monthly export gap, and write a staged rollout. Do not call set-iam-policy.
```

- **Expected result:**

```text
Current binding: user:support-lead@example.com has roles/editor on project example-acme-support
Recommender evidence: roles/logging.viewer and roles/compute.viewer cover the observed read operations; the recommendation is based on the observed window and is not a complete job description
Gap: the monthly export job was not observed, so the proposed set also needs an object-read role on the export bucket or a short-lived elevation path
Proposed replacement: roles/logging.viewer, roles/compute.viewer, and a bucket-scoped roles/storage.objectViewer binding, with a documented elevation step for any write task
Rollout: grant the new roles first, verify one support shift and one monthly export, then remove roles/editor after the observation window
Rollback: restore roles/editor from the exported policy if the shift loses a required action
Human action: confirm the monthly export path, approve the new bindings, and remove the broad role only after the verification window
```

## Sources

- https://docs.cloud.google.com/iam/docs/roles-overview
- https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview
- https://docs.cloud.google.com/sdk/gcloud/reference/projects/get-iam-policy
- https://docs.cloud.google.com/iam/docs/using-iam-securely
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
