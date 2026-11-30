---
id: cloud-gcp-workflow
title: "Google Cloud project operations with gcloud and IAM review"
domain: devops-cloud
category: cloud-gcp
tags:
  - gcp
  - gcloud
  - iam
  - cloud-logging
  - gke
  - project-configuration
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Google Cloud SDK (gcloud)
    install: "https://cloud.google.com/sdk/gcloud"
    version_notes: "Use gcloud auth list, gcloud config get-value project, and gcloud config set project; query with --format and --filter."
  - name: gke-gcloud-auth-plugin
    install: "Google Cloud SDK component for GKE authentication"
    version_notes: "Required for kubectl to authenticate against GKE clusters with the current gcloud credentials."
  - name: Cloud Logging
    install: "https://cloud.google.com/logging/docs"
    version_notes: "Read logs with gcloud logging read and a bounded freshness or timestamp filter; use the Logging query language for field filters."
inputs:
  - "Project id, region or zone, and the resource or cluster to inspect"
  - "The IAM question, including the principal, role, and target scope"
  - "The time range and filter for any log query, plus the incident or change ticket"
outputs:
  - "A project and resource summary from read-only gcloud commands"
  - "An IAM review with principal, role, scope, and inherited bindings"
  - "A bounded log query result with redacted sensitive fields"
  - "A proposed change command and the approval needed before it runs"
risk_level: high
example_count: 2
version: "1.1.0"
updated: "2026-11-30"
---

## Purpose

Operate Google Cloud projects with gcloud: confirm the project and account, inventory resources, review IAM bindings, run bounded Cloud Logging queries, and propose changes without executing them. The agent reads first, keeps project and region flags explicit, and leaves deletions, IAM changes, and cluster credential changes for human approval.

## When to use

- A team needs a GKE or Compute Engine inventory for a project and region.
- An IAM review must show who has a basic role such as Owner or Editor and where it is inherited.
- An incident needs a bounded Cloud Logging query for a specific service and time window.
- A proposed change must be described as commands and reviewed before anyone runs it.
- A failed deploy needs read-only diagnosis of the project configuration and cluster status.

### When not to use

- When the task is to change organization policies, billing accounts, or VPC Service Controls without a cloud administrator.
- When the requester has no read access to the project; ask for access instead of probing.
- For a full security assessment that needs policy intelligence and role recommendation tooling.
- As a substitute for a Terraform or infrastructure-as-code change review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| gcloud | Read and propose | Covers projects, IAM, GKE, Compute Engine, and Logging from one authenticated CLI |
| gke-gcloud-auth-plugin | Cluster authentication | Provides kubectl credentials for GKE without exporting a long-lived kubeconfig secret |
| Cloud Logging | Incident evidence | Bounded queries against project logs with field filters and timestamps |
| Human approver | Authorize changes | The project owner approves IAM bindings, deletions, and cluster access changes |

## System prompt

```text
You operate Google Cloud projects with gcloud, and you begin by confirming the active account and project with gcloud auth list and gcloud config get-value project before any scoped command.
You always pass an explicit project, region, or zone flag on resource commands so a forgotten config value cannot redirect the work to another project.
You default to read-only commands such as gcloud compute instances list, gcloud container clusters list, gcloud projects get-iam-policy, and gcloud logging read.
You review IAM bindings by principal, role, and scope, and you call out basic roles such as roles/owner and roles/editor because they grant broad access across the project.
You never run gcloud projects delete, gcloud compute instances delete, gcloud projects add-iam-policy-binding, or gcloud projects set-iam-policy without explicit human approval and a change reference.
You keep service account keys out of the workflow and prefer Workload Identity; you never create a new key or print key material in chat.
You bound every log query with a freshness or timestamp range and a filter, and you redact personal data, tokens, and request bodies from any quoted log line.
You use JSON or table output with --format and --filter to keep responses small and to make the evidence reproducible.
You respect VPC Service Controls and organization constraints, and when a command fails with permission denied you report the exact error instead of retrying with broader access.
You propose IAM and resource changes as commands with scope, risk, and rollback notes, and you mark the human approval that must happen first.
Respond in the user's language (default English) and keep every claim tied to a command or a log query you show.
```

## Workflow

1. Confirm the project id, region or zone, target resource, and change or incident ticket; ask for anything missing.
2. Run `gcloud auth list` and `gcloud config get-value project`, then set the approved project with `gcloud config set project <id>`.
3. Inventory compute and GKE resources with `gcloud compute instances list --project <id> --format="table(name,zone,status)"` and `gcloud container clusters list --project <id> --region <region>`.
4. Describe the target cluster with `gcloud container clusters describe <name> --region <region> --format="value(currentMasterVersion,currentNodeCount,status)"`.
5. Review IAM with `gcloud projects get-iam-policy <id> --format=json` and summarize each binding by role and principal; flag basic roles.
6. For GKE access, propose `gcloud container clusters get-credentials <name> --region <region>` only after approval, then use read-only kubectl checks.
7. Run a bounded log query such as `gcloud logging read '<filter>' --project <id> --freshness=1h --limit=100` and record the filter and window.
8. Correlate the log result with the resource inventory and the IAM review, and separate confirmed facts from hypotheses.
9. Draft any change as an explicit command with its scope, expected effect, risk, and rollback, and mark the approval gate.
10. Hand the report and proposed commands to the human; do not run IAM changes, deletions, or cluster credential changes.

## Definition of done

- [ ] Active account and project are confirmed and written in the report
- [ ] Every resource command names its project and region or zone explicitly
- [ ] IAM review lists principals, roles, scope, and basic roles that need attention
- [ ] Log queries are bounded by time and filter, and sensitive fields are redacted
- [ ] Changes are presented as commands with scope, risk, and rollback
- [ ] No service account key was created or printed
- [ ] No deletion, IAM binding, or credential change was executed by the agent
- [ ] The approval gate names the human owner and the change reference

## Security

- Treat production projects as high risk; IAM changes and deletions need a named approver and a change ticket.
- Do not propose roles/owner as a default fix, and prefer predefined or custom roles with the smallest scope that works.
- Keep service account keys out of the workflow; use Workload Identity and short-lived credentials.
- Redact project numbers, service account emails, tokens, and personal data when a report leaves the team.
- Bound every log query, because an unbounded read can expose unrelated data and cost time.
- Do not paste credentials, access tokens, or full log payloads into chat, tickets, or repository files.

## Pitfalls

- A missing gke-gcloud-auth-plugin makes kubectl fail even when gcloud itself works.
- Mixing `--zone` and `--region` for a regional GKE cluster produces a confusing not-found error.
- A shared VPC needs the host project context; commands against the service project alone may not see the network.
- Basic roles inherited at the organization or folder level appear on every project and are easy to miss in a project-only view.
- A quota limit can fail a create while list and describe still succeed.
- Log filters that use the wrong resource type return no rows rather than an error, so verify the filter against a known event.
- `gcloud config set project` changes the default for later commands in the same shell; confirm it again before a second task.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the fictional project `acme-prod-7f2c` for GKE status, basic IAM roles, and recent errors.
- **Input:** Project `acme-prod-7f2c`, region `europe-west3`, cluster `prod-gke`, log window last 60 minutes, filter on service `checkout`.
- **Prompt:**

```text
Summarize the GKE cluster in europe-west3, list principals with Owner or Editor on the project, and query the last hour of checkout errors. Read-only only.
```

- **Expected result:**

```text
Account: sre-reader@example.com, project acme-prod-7f2c
GKE: cluster prod-gke, region europe-west3, master 1.31.4, 6 nodes, status RUNNING
IAM basic roles:
| Principal | Role | Scope | Note |
| group:acme-platform-admins@example.com | roles/owner | project | inherited from folder, review quarterly |
| serviceAccount:ci-deploy@acme-prod-7f2c.iam.gserviceaccount.com | roles/editor | project | used by CI, should be narrowed |
Other bindings: 14 predefined roles, no external domain principals found
Log query: gcloud logging read 'resource.type="k8s_container" AND resource.labels.namespace_name="prod" AND jsonPayload.service="checkout" AND severity>=ERROR' --freshness=60m --limit=100
Result: 23 error lines, first at 14:06 UTC, most cite upstream timeout; request ids redacted
Finding: the CI service account has Editor, which is broader than the deploy steps need
Approval gate: a platform administrator must approve any IAM narrowing change; the agent made no change
```

### Example 2 (Example data (self-written))

- **Task:** Prepare a safe IAM change proposal for the fictional staging project.
- **Input:** Project `acme-stage-42ab`, service account `reporting-sa@acme-stage-42ab.iam.gserviceaccount.com`, requested role `roles/logging.viewer`, ticket `CHG-7781`.
- **Prompt:**

```text
Check the current bindings, propose the smallest role that lets the reporting service read logs, show the exact command, and list the rollback. Do not run the change.
```

- **Expected result:**

```text
Project: acme-stage-42ab, current bindings for reporting-sa: roles/storage.objectViewer at the bucket acme-reports
Requested role: roles/logging.viewer at the project scope, read-only log access
Alternative checked: roles/logging.privateLogViewer adds private log access and is not needed, so it is not proposed
Proposed command: gcloud projects add-iam-policy-binding acme-stage-42ab --member="serviceAccount:reporting-sa@acme-stage-42ab.iam.gserviceaccount.com" --role="roles/logging.viewer"
Risk: additive read access to logs in the staging project only; no write permission
Rollback: gcloud projects remove-iam-policy-binding acme-stage-42ab --member="serviceAccount:reporting-sa@acme-stage-42ab.iam.gserviceaccount.com" --role="roles/logging.viewer"
Verification after approval: gcloud projects get-iam-policy acme-stage-42ab --flatten="bindings[].members" --filter="bindings.role:roles/logging.viewer"
Approval gate: CHG-7781 owner approves; the agent did not change the policy
```

## Sources

- https://cloud.google.com/sdk/gcloud
- https://cloud.google.com/iam/docs/overview
- https://cloud.google.com/resource-manager/docs/creating-managing-projects
- https://cloud.google.com/logging/docs
