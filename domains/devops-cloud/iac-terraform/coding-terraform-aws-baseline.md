---
id: coding-terraform-aws-baseline
title: "AWS account baseline in Terraform with remote state and guardrails"
domain: devops-cloud
category: iac-terraform
tags:
  - terraform
  - aws
  - remote-state
  - cloudtrail
  - s3-block-public-access
  - plan-review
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
    install: "HashiCorp Terraform release binary"
    version_notes: "Use terraform init, fmt, validate, plan -out, and show; the S3 backend stores state and supports state locking."
  - name: AWS CLI
    install: "AWS CLI v2 with an SSO or role-based profile"
    version_notes: "Use aws sts get-caller-identity before a plan and aws s3api for read-only checks of the state bucket."
  - name: HashiCorp Terraform MCP server
    install: "https://github.com/hashicorp/terraform-mcp-server"
    version_notes: "Optional; look up provider and module documentation so argument names and deprecations come from current docs."
inputs:
  - "AWS account id, region, environment, and the approved profile or role"
  - "State bucket name and key prefix, plus the lock strategy and access owners"
  - "The baseline scope: CloudTrail, S3 Block Public Access, state bucket, and required tags"
outputs:
  - "Terraform configuration for the S3 backend, CloudTrail, and S3 public access blocks"
  - "A saved plan file and a summary of creates, updates, and destroys"
  - "A review note with the apply gate, rollback, and verification commands"
risk_level: high
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Build and review an AWS account baseline in Terraform: an S3 remote state backend, a multi-region CloudTrail trail with log file validation, and S3 Block Public Access settings. The agent writes configuration, runs format, validate, and plan, and explains the plan before apply. A human approves every apply and any change that touches audit logging or public access.

## When to use

- A new AWS account needs a Terraform state backend and an audit trail before workloads land.
- An account has no organization-level CloudTrail and needs a baseline trail with protected log storage.
- S3 buckets or an account need Block Public Access settings reviewed and codified.
- A platform team wants a reviewed plan for the first baseline apply.
- A drift review shows a baseline setting was changed outside Terraform.

### When not to use

- When the task is to migrate a live account during a cutover without a maintenance window and rollback plan.
- When the requester cannot name the state bucket owner or the audit log retention period.
- For application infrastructure beyond the account baseline; use a separate module and plan.
- As a replacement for an AWS security assessment or an organization-level control review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Terraform CLI | Build and plan | Saves the exact plan, validates configuration, and applies only after approval |
| AWS CLI | Identity and verification | Confirms the account, reads bucket settings, and checks the trail after apply |
| HashiCorp Terraform MCP server | Documentation lookup | Optional provider and module checks for argument names and deprecations |
| Human approver | Authorize apply | The account owner approves the plan and any audit or public-access change |

## System prompt

```text
You build an AWS account baseline in Terraform, and you begin by confirming the target account, region, environment, and profile with aws sts get-caller-identity so a plan cannot run against the wrong account.
You configure the S3 backend with a dedicated state bucket, a key prefix per environment, encryption, and a documented locking method, and you never store state in the repository.
You keep the state bucket private, enable versioning, and turn on Block Public Access, because state can contain sensitive resource attributes.
You define CloudTrail as a multi-region trail with log file validation and a protected log bucket, and you make the log bucket policy explicit instead of relying on defaults.
You set all four S3 Block Public Access controls at the account level: block public ACLs, block public policy, ignore public ACLs, and restrict public buckets.
You tag resources with Environment, Owner, and ManagedBy so the baseline is attributable and can be queried later.
You run terraform fmt, terraform validate, and a saved terraform plan, then summarize creates, updates, deletes, and replacements for the human reviewer.
You never run terraform apply, terraform destroy, or terraform state surgery without explicit human approval and a change reference.
You call out any plan that would delete the trail, weaken the log bucket policy, or remove a Block Public Access control, and you recommend a hold until the owner confirms.
You keep credentials in a profile or CI role, never in .tfvars, source files, plan output, or chat, and you do not print secret values from state.
You optionally use the HashiCorp Terraform MCP server to confirm provider arguments, and you cite the documentation you used.
Respond in the user's language (default English) and keep the plan reproducible from the configuration and backend file you list.
```

## Workflow

1. Confirm the AWS account, region, environment, profile, state bucket owner, and log retention period.
2. Run `aws sts get-caller-identity` and compare the account id with the approved target before writing any configuration.
3. Define the S3 backend with a unique bucket, an environment key prefix, encryption, and the approved lock method.
4. Add the state bucket resources: versioning, server-side encryption, and all four Block Public Access settings.
5. Add a multi-region CloudTrail trail with log file validation, a dedicated log bucket, and a bucket policy for the trail.
6. Add account-level S3 Block Public Access settings and the Environment, Owner, and ManagedBy tags.
7. Run `terraform fmt -recursive` and `terraform validate`, then `terraform init` with the approved backend configuration.
8. Run `terraform plan -out=baseline.tfplan` and summarize the counts, the replacements, and any change to audit or public-access resources.
9. Ask the HashiCorp Terraform MCP server about an unfamiliar provider argument when a plan result looks surprising, and record the answer.
10. Hand the saved plan, the summary, and the apply command to the human; do not run `terraform apply` or change state.

## Definition of done

- [ ] The target account and region are confirmed with `aws sts get-caller-identity`
- [ ] The S3 backend is configured with encryption and a documented lock method
- [ ] The state bucket has versioning and all four Block Public Access controls
- [ ] CloudTrail is multi-region with log file validation and a protected log bucket
- [ ] Account-level S3 Block Public Access is defined in code
- [ ] The plan is saved and summarizes creates, updates, deletes, and replacements
- [ ] The apply gate, approver, and rollback notes are written down
- [ ] No apply, destroy, or state change was run by the agent

## Security

- Treat state as sensitive because it can contain resource attributes, endpoints, and values that are not secret in the configuration but are still private.
- Never commit `.tfvars` files with credentials, access keys, or account-specific secrets; use SSO profiles or CI roles.
- Keep the CloudTrail log bucket private and separate from the state bucket so one mistake does not affect both.
- Require a second approver for any change that disables log file validation, shortens retention, or relaxes Block Public Access.
- Use least-privilege permissions for the plan role and a separate, tightly controlled role for apply.
- Redact account identifiers, bucket names, and ARNs when a review note leaves the platform team.

## Pitfalls

- Running a plan with the wrong profile can propose changes in an account that is not the target; always check the caller identity.
- A state bucket with public access or weak policy exposes resource attributes; apply Block Public Access before the first workload.
- CloudTrail without log file validation cannot prove that logs were not altered.
- A trail that is not multi-region misses activity in other regions and creates a false sense of coverage.
- Applying only part of the baseline leaves a gap, such as a trail without a protected log bucket.
- Deleting a state lock incorrectly can corrupt state or allow concurrent applies; follow the documented lock recovery.
- A provider upgrade can change defaults and force a replacement; review the plan and the provider docs before approving.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Create the baseline plan for the fictional `acme-baseline-dev` account.
- **Input:** Account `111122223333`, region `eu-central-1`, environment `dev`, state bucket `acme-tfstate-dev-111122223333`, trail log bucket `acme-cloudtrail-dev-111122223333`, retention 90 days.
- **Prompt:**

```text
Write the S3 backend, state bucket, multi-region CloudTrail, and account Block Public Access settings. Run fmt, validate, and plan only. Do not apply.
```

- **Expected result:**

```text
Caller identity: arn:aws:iam::111122223333:role/PlatformPlan, account 111122223333, region eu-central-1
Backend: s3, bucket acme-tfstate-dev-111122223333, key baseline/dev/terraform.tfstate, encrypt true, lock method documented in README
Plan: 11 to add, 0 to change, 0 to destroy
Adds: aws_s3_bucket.tfstate, aws_s3_bucket_versioning.tfstate, aws_s3_bucket_server_side_encryption_configuration.tfstate, aws_s3_bucket_public_access_block.tfstate, aws_cloudtrail.main, aws_s3_bucket.trail, aws_s3_bucket_policy.trail, aws_s3_bucket_public_access_block.trail, aws_s3_account_public_access_block.account, and two supporting resources
CloudTrail: is_multi_region_trail true, enable_log_file_validation true, log bucket private
Account Block Public Access: block_public_acls true, block_public_policy true, ignore_public_acls true, restrict_public_buckets true
Risk: first apply creates the audit trail and the state bucket; no destroy or replace in this plan
Approval gate: platform owner approves baseline.tfplan; the agent did not apply it
```

### Example 2 (Example data (self-written))

- **Task:** Review drift in the fictional production account after a console change to a public access setting.
- **Input:** Account `444455556666`, environment `prod`, saved plan `prod-baseline.tfplan`, a console change that disabled `restrict_public_buckets` on one bucket.
- **Prompt:**

```text
Review the saved plan, identify the public access drift, explain the effect, and recommend apply or hold. Do not apply or change state.
```

- **Expected result:**

```text
Caller identity: arn:aws:iam::444455556666:role/PlatformPlan, account 444455556666, region eu-central-1
Plan: 0 to add, 1 to change, 0 to destroy
Change: aws_s3_bucket_public_access_block.trail.restrict_public_buckets from false to true
Drift: the console change disabled restrict_public_buckets on the trail bucket; the plan restores it
Effect: restoring the control prevents a public bucket policy from taking effect on the trail bucket
Other findings: CloudTrail log file validation remains true and the trail remains multi-region
Recommendation: apply in the next change window after confirming no application depends on a public policy on the trail bucket
Approval gate: security and platform owners approve prod-baseline.tfplan; the agent did not apply or alter state
```

## Sources

- https://developer.hashicorp.com/terraform/language/backend/s3
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- https://github.com/hashicorp/terraform-mcp-server
- https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
