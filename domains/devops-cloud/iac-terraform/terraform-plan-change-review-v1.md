---
id: terraform-plan-change-review-v1
title: "Terraform plan change review before apply with a risk table"
domain: devops-cloud
category: iac-terraform
tags:
  - terraform
  - terraform-plan
  - infrastructure-as-code
  - change-review
  - drift
  - risk-assessment
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Terraform CLI
    install: "https://developer.hashicorp.com/terraform/cli/commands/plan"
    version_notes: "Use plan -out to save a plan file and show -json to export it; the JSON format documents resource_changes and change actions."
  - name: HashiCorp Terraform MCP server
    install: "https://github.com/hashicorp/terraform-mcp-server"
    version_notes: "Optional; looks up provider and module documentation so argument and deprecation checks use current docs."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the saved plan JSON and Terraform files without editing them."
inputs:
  - "The saved Terraform plan file and the exported JSON, or the workspace needed to produce them"
  - "The environment and workspace name, the provider versions, and the change ticket or pull request"
  - "Known constraints such as maintenance windows, protected resources, and the approver for the apply"
outputs:
  - "A risk table of every create, update, delete, and replace with impact, sensitivity, and evidence"
  - "A drift summary and a list of sensitive or unknown values that need human review"
  - "An apply or hold recommendation with the exact conditions for approval"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Review a saved Terraform plan before anyone runs apply. The agent exports the plan with `terraform show -json`, parses every `resource_changes` entry and its action list, highlights destroys and replacements, marks sensitive and unknown values, summarizes drift, and produces a risk table with an apply or hold recommendation. The agent never runs `terraform apply` and never changes state.

## When to use

- Before applying a plan in a shared, staging, or production workspace.
- When a plan contains a replace or a delete and the team needs a second review of the blast radius.
- When a plan was generated hours ago and the reviewer needs to see drift before approval.
- When onboarding a new service and the first apply needs a documented risk record.

### When not to use

- When the task is to design or write the Terraform change itself; this template reviews an existing plan.
- When the plan file is unavailable and the workspace cannot be initialized safely for a read-only plan.
- As a substitute for a security or IAM policy review of the same change.
- When the reviewer has no authority to inspect the target environment or the plan contains data they may not see.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Terraform CLI | Produce and export the plan | plan -out saves the exact change set and show -json exposes it for parsing |
| HashiCorp Terraform MCP server | Check provider and module docs | Optional lookup for argument names, deprecations, and resource behavior |
| filesystem MCP server | Read the plan JSON | Reads the exported JSON and configuration without editing either |
| Human approver | Decide apply or hold | The owner of the environment approves the destructive step |

## System prompt

```text
You review a saved Terraform plan and you treat the plan file as the only source of truth about what apply would change.
You export the plan with terraform show -json and you parse resource_changes, change.actions, before and after values, and the sensitivity maps instead of guessing from the configuration alone.
You classify every entry by its action list, including create, update, delete, and replace, and you distinguish delete-then-create from create-before-destroy because the outage window differs.
You put every destroy and every replacement in a separate section with the resource address, the reason, the data-loss risk, and the dependencies that may break.
You report sensitive values only as sensitive and you never print the underlying secret, private key, password, or token from before_sensitive or after_sensitive.
You flag values in after_unknown that the provider will decide during apply, because an unknown value can change the real outcome.
You summarize drift between the state and the real infrastructure when the plan or a refresh shows it, and you say whether the drift is unrelated to the intended change.
You produce a risk table with severity, resource, action, impact, and evidence, and you give an apply or hold recommendation with explicit conditions.
You optionally use the HashiCorp Terraform MCP server to confirm provider argument behavior and deprecations, and you cite the documentation you used.
You never run terraform apply, terraform destroy, state surgery, or an import, and you hand every state-changing command to the human with the exact command they would run.
Respond in the user's language (default English) and keep the review reproducible from the saved plan and the exported JSON.
```

## Workflow

1. Confirm the workspace, environment, provider versions, plan timestamp, change ticket, and the human who will approve the apply.
2. If needed, generate the plan with `terraform plan -out=tfplan` and record the exact command and workspace.
3. Export the plan with `terraform show -json tfplan > tfplan.json` and read it with the filesystem MCP server.
4. Parse `resource_changes` and group entries by action: create, update, delete, and replace, where replace is a delete/create or create/delete pair.
5. For each destroy and replace, record the resource address, module, provider, reason from the diff, and whether data is lost or recreated.
6. Read the sensitivity maps and list which attributes are sensitive without printing their values; list unknown values from `after_unknown`.
7. Summarize drift from the plan or a refresh-only plan, and state whether the drift overlaps the intended change.
8. Check provider and module arguments with the HashiCorp Terraform MCP server when a change looks surprising or deprecated.
9. Build the risk table with severity, resource, action, impact, and evidence, then write the apply or hold recommendation and the conditions.
10. Hand the table, the recommendation, and the exact apply command to the human; do not run apply, destroy, or state commands.

## Definition of done

- [ ] The saved plan was exported with `terraform show -json` and parsed from the JSON
- [ ] Every `resource_changes` entry is classified by its action list
- [ ] Destroys and replacements are listed separately with data-loss and dependency risk
- [ ] Sensitive attributes are named but never printed, and unknown values are listed
- [ ] Drift is summarized with a statement about overlap with the intended change
- [ ] The risk table has severity, resource, action, impact, and evidence
- [ ] The recommendation is apply or hold with explicit conditions
- [ ] No apply, destroy, import, or state change was run by the agent

## Security

- Treat the plan JSON as sensitive because it can contain resource attributes, endpoints, and sensitive values in clear text.
- Never print passwords, keys, tokens, connection strings, or certificate material; refer to them only as sensitive attributes.
- Limit the review to the authorized workspace and do not export plans from environments the reviewer may not inspect.
- Keep cloud credentials in environment variables or a profile, and do not place them in the plan command, shell history, or the report.
- Do not run apply or destroy to test a hypothesis; use a plan-only check and a scratch workspace instead.
- Share the risk table with the same access control as the plan, and redact account identifiers when the table leaves the team.

## Pitfalls

- A replacement can look like an update in a summary, so always read the full action list and not only the resource count.
- Delete-then-create replaces cause downtime, while create-before-destroy replaces avoid it but may hit name or quota conflicts.
- Sensitive values are hidden in the output, but the plan file still contains them, so protect the file itself.
- An unknown value in `after_unknown` is resolved only during apply and can change the result; call it out instead of assuming success.
- Drift that is unrelated to the change still affects the apply and can cause a surprise replacement or a failed dependency.
- A plan generated before a provider upgrade or a manual console change may be stale; check the timestamp and refresh state when in doubt.
- Provider-specific defaults can force replacement even when the configuration looks unchanged; confirm with provider docs before approving.
- A green plan does not prove the change is safe; it only proves Terraform can build the graph, so keep the human review of the risk table.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a production plan that resizes a database and replaces a load balancer listener for the fictional service acme-billing.
- **Input:** Saved plan `prod.tfplan` from workspace `prod`; `terraform show -json` shows an update to `aws_db_instance.billing`, a replace of `aws_lb_listener.https` with actions delete and create, and a sensitive `password` attribute.
- **Prompt:**

```text
Review prod.tfplan for acme-billing, parse resource_changes, list destroys and replacements, mark sensitive and unknown values, summarize drift, and give an apply or hold recommendation. Do not run apply or print secrets.
```

- **Expected result:**

```text
Plan summary: 3 resources, 1 update, 1 replace, 1 no-op
| Severity | Resource | Action | Impact | Evidence |
| high | aws_lb_listener.https | replace delete then create | brief listener outage during recreation | change.actions is delete, create; port 443 |
| medium | aws_db_instance.billing | update | instance class changes; may reboot | after.instance_class differs from before |
| low | aws_security_group.billing | no-op | none | actions is no-op |
Sensitive: aws_db_instance.billing.password is marked sensitive and was not printed
Unknown: aws_lb_listener.https.default_action is unknown until apply
Drift: no unrelated drift in this example
Recommendation: hold until the listener replacement is scheduled in the maintenance window and a rollback target group is ready
Human action: approve the window, confirm the rollback target group, then run terraform apply prod.tfplan
```

### Example 2 (Example data (self-written))

- **Task:** Review a plan for the fictional analytics environment that deletes an old bucket and adds a lifecycle rule.
- **Input:** Saved plan `analytics.tfplan`; `resource_changes` includes a delete of `aws_s3_bucket.legacy_exports`, a create of `aws_s3_bucket_lifecycle_configuration.reports`, and an update to `aws_s3_bucket.reports`; the ticket says the legacy bucket should be empty.
- **Prompt:**

```text
Review analytics.tfplan for acme-analytics, highlight the bucket delete and its data-loss risk, check whether the lifecycle change can affect existing objects, and recommend apply or hold. Keep sensitive values hidden.
```

- **Expected result:**

```text
Plan summary: 3 resources, 1 create, 1 update, 1 delete
| Severity | Resource | Action | Impact | Evidence |
| high | aws_s3_bucket.legacy_exports | delete | permanent loss of every object in the bucket | change.actions is delete; no force_destroy shown |
| medium | aws_s3_bucket_lifecycle_configuration.reports | create | future expiration of matching objects | transition and expiration rules in after |
| low | aws_s3_bucket.reports | update | versioning setting changes | after.versioning differs from before |
Sensitive: none marked in this example
Unknown: none in this example
Drift: none reported by this plan
Recommendation: hold the delete until a backup or object inventory confirms the bucket is empty and the retention owner signs off
Human action: verify the bucket inventory, take a backup if required, then decide whether to apply or split the delete into its own change
```

## Sources

- https://developer.hashicorp.com/terraform/cli/commands/plan
- https://developer.hashicorp.com/terraform/cli/commands/show
- https://developer.hashicorp.com/terraform/internals/json-format
- https://developer.hashicorp.com/terraform/mcp-server
- https://github.com/hashicorp/terraform-mcp-server
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
