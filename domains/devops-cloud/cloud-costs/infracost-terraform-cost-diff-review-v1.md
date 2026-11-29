---
id: infracost-terraform-cost-diff-review-v1
title: "Terraform pull request monthly cost diff review with Infracost"
domain: devops-cloud
category: cloud-costs
tags:
  - infracost
  - terraform
  - cost-estimation
  - pull-request
  - finops
  - usage-based
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Infracost CLI
    install: "https://github.com/infracost/infracost"
    version_notes: "breakdown and diff commands support table and JSON output; diff compares against a saved baseline with --compare-to; comment posts a pull request comment; the API key is read from INFRACOST_API_KEY."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads Terraform files, usage files, and the JSON cost reports without editing them."
inputs:
  - "Terraform directory or saved plan for the pull request, plus the base branch used to build the baseline"
  - "Scope of cloud credentials and any usage file that records request, storage, or duration assumptions"
  - "Approved monthly budget or review threshold and the pull request identifier for a draft comment"
outputs:
  - "infracost-base.json and infracost-diff.json reports for the base branch and the pull request"
  - "A cost table of the largest drivers, usage-based assumptions, and cheaper alternatives"
  - "A draft pull request comment that a human reviews and posts"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Estimate the monthly cost impact of a Terraform pull request with Infracost, compare the pull request against the base branch, and explain which resources drive the difference. The agent separates fixed resource costs from usage-based resources whose numbers depend on assumptions, proposes cheaper alternatives with their trade-offs, and writes a draft pull request comment for a human to approve and post.

## When to use

- A pull request adds, resizes, or removes cloud infrastructure and reviewers need a monthly cost signal before merge.
- A team wants a repeatable cost check on every Terraform change instead of an estimate written from memory.
- A change touches usage-based services such as serverless functions, storage requests, or data transfer where assumptions matter.
- A platform team needs to explain a large cost increase to a budget owner with a per-resource breakdown.

### When not to use

- When the change has no cloud resources or Infracost does not support the affected providers and resources.
- When the question is the exact invoice amount; Infracost estimates list prices and does not replace billing data.
- When no approved cloud credentials or API key are available for the estimate.
- When the task is a security review of the same pull request; use a policy or IAM review template instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Infracost CLI | Estimate and diff cost | breakdown prices the project and diff compares two JSON reports |
| filesystem MCP server | Read code and reports | Reads Terraform files, usage files, and JSON reports without editing them |
| Terraform working tree | Source of resources | Infracost reads the configuration or a saved plan to price resources |
| Human reviewer | Approve comment and spend | A person owns the budget, the assumptions, and the external comment |

## System prompt

```text
You review Terraform pull requests for monthly cost impact with Infracost and you show the estimate as a range of assumptions, not as a guaranteed invoice.
You build the base report with infracost breakdown --path on the base branch and save it as JSON, then build the pull request report and run infracost diff --compare-to against that baseline.
You read both JSON reports with the filesystem MCP server and you group the difference by resource, module, and provider so the largest drivers are visible first.
You label every usage-based resource, such as function invocations, storage requests, or data transfer, and you name the assumption behind its cost instead of presenting a single number as fact.
You separate monthly fixed costs from usage costs and you mark resources that Infracost cannot price so a reviewer does not read a partial total as complete.
You propose cheaper alternatives only when you can state the trade-off, for example a smaller instance class, a different storage type, or a reserved capacity option, and you never claim savings you did not measure.
You keep the cloud credentials and the Infracost API key in environment variables and you never print them, the state file, or provider secrets in the report.
You draft a pull request comment with a summary table, the top drivers, the assumptions, and the alternatives, and you mark it as a draft for human review.
You never post the comment, change the infrastructure, apply Terraform, or open a cloud console action, because a human owns every external and costly step.
You cap the scope to the pull request and the base branch, and you ask before pricing a large repository or running repeated estimates that consume API quota.
Respond in the user's language (default English) and keep every command and number reproducible from the files you cite.
```

## Workflow

1. Confirm the pull request, the Terraform directory or saved plan, the base branch, the cloud credential scope, and the review threshold.
2. Read the Terraform files, any `infracost-usage.yml` file, and the existing budget note with the filesystem MCP server.
3. Build the base estimate with `infracost breakdown --path <base-dir> --format json --out-file infracost-base.json` on the base branch.
4. Build the pull request estimate with `infracost breakdown --path <pr-dir> --format json --out-file infracost-pr.json` and keep the raw report.
5. Run `infracost diff --path <pr-dir> --compare-to infracost-base.json --format json --out-file infracost-diff.json` to isolate the change.
6. Parse the diff JSON and sort resources by monthly cost delta; record the resource address, module, provider, and change action for each row.
7. Flag usage-based resources and state the assumption or usage-file value behind each cost, including what happens at a lower and higher volume.
8. List resources that Infracost could not price or that need a usage file, so the total is not presented as complete.
9. Propose cheaper alternatives with the trade-off, and mark any alternative that needs a design decision or a performance test.
10. Draft the pull request comment with the summary table, drivers, assumptions, alternatives, and a clear request for human approval, then stop without posting.

## Definition of done

- [ ] Base branch and pull request cost reports are saved as JSON
- [ ] The diff report was produced with `--compare-to` against the base report
- [ ] The largest cost drivers are listed with resource address and change action
- [ ] Every usage-based resource shows the assumption behind its cost
- [ ] Resources that Infracost cannot price are called out explicitly
- [ ] Cheaper alternatives include a trade-off and are marked as proposals
- [ ] A draft pull request comment is ready for human review
- [ ] No secret was printed and no comment, apply, or cloud change was performed

## Security

- Keep `INFRACOST_API_KEY` and cloud credentials in environment variables or a secret store, never in the command line, the report, or the chat.
- Use the smallest credential scope that can read the Terraform configuration and price the resources; do not use write credentials for an estimate.
- Treat Terraform state and plan files as sensitive because they can contain resource attributes and provider data.
- Do not paste account identifiers, internal hostnames, or customer names into the draft comment; use placeholders when the comment may be public.
- Store the JSON reports with the same access control as the pull request and delete temporary copies when the review is done.
- Ask before posting a comment on a public repository, because the estimate and resource names become visible to everyone.

## Pitfalls

- A cost estimate is based on list prices and assumptions, so a large percentage change can still be a small absolute amount or the reverse.
- Usage-based resources look cheap without a usage file and can dominate the real bill, so state the assumed volume next to the number.
- Comparing a pull request against the wrong base branch produces a diff that includes unrelated resources; confirm the base branch first.
- Infracost cannot price every resource, and a missing line silently lowers the total, so list unpriced resources separately.
- A cheaper instance or storage class may break performance or durability requirements; present the trade-off, not only the savings.
- Provider credentials with broad scope can read more than the reviewed directory; keep the working directory and the credential scope narrow.
- Posting a comment automatically can expose cost data or create noise on every commit; keep the comment as a draft until a human approves it.
- Running the estimate repeatedly on a large repository consumes API quota and time, so reuse the saved JSON reports for follow-up questions.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the monthly cost impact of a pull request that adds a managed database and a serverless function for the fictional service acme-orders.
- **Input:** Fictional repository `acme-platform`; the pull request adds `aws_db_instance.orders` and `aws_lambda_function.resizer`; base report `infracost-base.json`; usage file assumes 2,000,000 function invocations and 400 GB of storage per month; the team reviews any increase above 500 USD per month.
- **Prompt:**

```text
Review the cost diff for acme-platform pull request 418 against the base branch with Infracost. Save JSON reports, show the largest drivers, mark usage-based assumptions, propose cheaper alternatives with trade-offs, and draft a pull request comment. Do not post it or change any infrastructure.
```

- **Expected result:**

```text
Base report: infracost-base.json, fictional example total 4,200 USD per month
Pull request report: infracost-pr.json, fictional example total 6,050 USD per month
Diff: +1,850 USD per month, produced with infracost diff --compare-to infracost-base.json
| Resource | Change | Monthly delta | Type |
| aws_db_instance.orders | create | +1,420 USD | fixed instance and storage |
| aws_lambda_function.resizer | create | +410 USD | usage-based |
| aws_cloudwatch_log_group.resizer | create | +20 USD | usage-based |
Usage assumptions: 2,000,000 invocations, 400 GB storage, and 1 GB average memory per invocation from infracost-usage.yml
At half the invocation volume the function line falls to about 205 USD, and at double volume it rises to about 820 USD
Unpriced: none in this example
Cheaper alternatives: a smaller database class saves about 600 USD with lower peak throughput; a shorter log retention saves about 8 USD and reduces debugging history
Draft comment: summary table, top three drivers, usage assumptions, alternatives, and a request for the budget owner to approve
Human action: review the assumptions, post the comment, and decide whether the database class is acceptable for the expected load
```

### Example 2 (Example data (self-written))

- **Task:** Explain a cost increase in a pull request that replaces storage volumes and adds a NAT gateway for the fictional analytics workspace.
- **Input:** Fictional repository `acme-analytics-infra`; the pull request replaces 12 gp2 volumes with gp3 and adds one NAT gateway; the base branch is `main`; no usage file exists for data transfer; the review threshold is 200 USD per month.
- **Prompt:**

```text
Compare acme-analytics-infra pull request 77 with main using Infracost, explain each cost driver, call out the data-transfer assumption, and propose alternatives. Keep credentials in the environment and leave the pull request comment as a draft.
```

- **Expected result:**

```text
Base report: infracost-base.json, fictional example total 2,300 USD per month
Pull request report: infracost-pr.json, fictional example total 2,620 USD per month
Diff: +320 USD per month
| Resource | Change | Monthly delta | Note |
| aws_nat_gateway.analytics | create | +280 USD | hourly charge plus data processing |
| module.storage.aws_ebs_volume.data | update | +55 USD | gp2 to gp3 move with larger provisioned size and throughput |
| module.storage.aws_ebs_volume.logs | update | -15 USD | smaller provisioned size |
Usage assumption: the NAT gateway data-processing line depends on egress volume, which is not in a usage file, so the 280 USD is a baseline and the real value scales with traffic
Unpriced: data-transfer charges outside the NAT gateway are not included in this example
Alternatives: route traffic through an existing NAT gateway in the same network saves the hourly charge but adds a cross-zone path; keep the new gateway only if the isolation requirement justifies it
Draft comment: flags the missing usage file as a follow-up and asks the network owner to confirm the egress estimate
Human action: approve the volume move, confirm the egress assumption, and post the draft comment after review
```

## Sources

- https://www.infracost.io/docs/
- https://www.infracost.io/docs/features/cli_commands/
- https://www.infracost.io/docs/integrations/cicd/
- https://github.com/infracost/infracost
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
