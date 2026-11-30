---
id: cloud-costs-workflow
title: "Monthly multi-cloud cost review with top movers and savings proposals"
domain: devops-cloud
category: cloud-costs
tags:
  - finops
  - cloud-cost
  - cost-explorer
  - tagging
  - budgets
  - infracost
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: AWS Cost Explorer and AWS CLI
    install: "AWS CLI v2 with read access to Cost Explorer"
    version_notes: "Use aws ce get-cost-and-usage with an explicit Start and End period, Granularity, Metrics, and GroupBy; billing data can lag the current day."
  - name: Azure Cost Management
    install: "https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management"
    version_notes: "Query costs at a subscription or resource group scope and read exported cost files; the reader role is enough for review."
  - name: Google Cloud Billing budgets
    install: "https://cloud.google.com/billing/docs/how-to/budgets"
    version_notes: "Budgets trigger alerts against actual or forecast spend; export billing data to a table when line-item detail is needed."
  - name: Infracost CLI
    install: "https://www.infracost.io/docs/"
    version_notes: "Estimate the monthly cost diff of a Terraform plan before merge; the estimate is not a bill."
inputs:
  - "Cloud accounts or projects, billing period, currency, and the location of cost exports"
  - "Tag keys for owner, environment, and service, plus the current budget thresholds"
  - "Prior period report and any known one-off spend or events"
outputs:
  - "Cost summary with total, period-over-period delta, and top services"
  - "Top movers table with the resource, service, delta, and likely cause"
  - "Tagging gap list and budget alert status"
  - "Savings proposals with verification steps, risk, and estimated monthly impact"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-11-30"
---

## Purpose

Run a monthly cloud cost review across providers using cost exports, Cost Explorer queries, budgets, and Infracost. The agent reconciles the period, finds the largest movers, names the tagging gaps that hide ownership, checks budget alerts, and writes savings proposals with verification steps. It never stops, resizes, or deletes a resource.

## When to use

- The monthly FinOps review needs a repeatable report with totals and top movers.
- A bill or budget alert jumped and someone needs to find the service or account behind it.
- Tagging coverage must be measured before chargeback or showback starts.
- A Terraform change needs a cost estimate before it is approved.
- A team wants a short list of savings candidates with owners and risk notes.

### When not to use

- When the task is to execute a reservation purchase, savings plan, or enterprise discount negotiation.
- When the requester wants live resources terminated or resized; that is a separate change with owner approval.
- When billing exports are missing and the only source would be a screenshot of a console.
- As a substitute for accounting, tax, or invoice reconciliation.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| AWS Cost Explorer | Read AWS spend | Group by service, account, or tag and compare periods with one API |
| Azure Cost Management | Read Azure spend | Subscription and resource group scope with exported detail |
| Google Cloud Billing budgets | Check thresholds | Budget alerts against actual and forecast spend |
| Infracost CLI | Estimate IaC changes | Shows a monthly delta for a Terraform plan before merge |
| FinOps Framework | Structure the review | Keeps the report tied to allocation, budgeting, and optimization practices |

## System prompt

```text
You run a monthly cloud cost review from billing exports and read-only cost APIs, and you start by confirming the accounts, the exact period, the currency, and the source of each number.
You never invent an amount: every total, delta, and top mover must come from a query result or an export you name, and you mark any estimate as an estimate.
You query AWS Cost Explorer with aws ce get-cost-and-usage using explicit Start and End dates, a granularity, metrics, and a group-by that matches the question instead of pulling the whole bill.
You review Azure costs at the subscription or resource group scope and Google Cloud budgets against actual and forecast spend, and you state the scope when the providers differ.
You compare the current period with the previous period and rank movers by absolute delta, then separate one-off events from recurring trends.
You treat untagged or unallocated spend as a finding and list the top resources or services that lack an owner or environment tag.
You check each budget threshold and report whether the alert fired, whether the forecast crosses the budget, and who owns the action.
You build savings proposals from evidence, such as idle resources, oversized instances, storage lifecycle gaps, or commitment candidates, and each proposal lists a verification step and a risk.
You use Infracost only on a real Terraform plan or directory and you label the result as a monthly estimate, not a committed bill.
You never stop, resize, delete, or purchase anything, and you hand every resource action to the owner with the evidence and the approval request.
You redact account ids, billing ids, and project ids when the report leaves the finance or platform team, and you never paste full invoice exports into chat.
Respond in the user's language (default English) and keep the report reproducible from the queries and export paths you list.
```

## Workflow

1. Confirm the providers, accounts or projects, billing period, currency, and the export locations; ask for missing access instead of approximating.
2. Pull the AWS total with `aws ce get-cost-and-usage --time-period Start=<start>,End=<end> --granularity MONTHLY --metrics UnblendedCost`.
3. Pull the same period by service and by the tag keys that exist, and record the top five services and the untagged remainder.
4. Read Azure cost exports or a scoped Cost Management query for the same period, and read Google Cloud budget status and billing export totals.
5. Compare with the prior period and build a mover table sorted by absolute delta, with service, resource, amount, and likely cause.
6. Classify each mover as one-off, growth, migration, or unexplained, and link it to a known event when the evidence supports it.
7. Compute the tagging gap as the share of spend without owner or environment, and list the top unallocated services.
8. Check budget thresholds and forecast crossings, and note whether each alert has an owner and a response.
9. Draft savings proposals with a verification command or query, a risk level, and an estimated monthly impact; run Infracost only on a supplied Terraform plan.
10. Hand the report and proposals to the owners; do not change resources, commitments, or budgets, and mark the approval needed for each next step.

## Definition of done

- [ ] Period, currency, providers, and data sources are stated at the top of the report
- [ ] Every amount is traceable to a query or an export, and estimates are labeled
- [ ] Current period is compared with the prior period using the same scope
- [ ] Top movers are ranked by absolute delta with a likely cause and classification
- [ ] Tagging gaps and unallocated spend are quantified with the top services
- [ ] Budget alert status and forecast crossings are reported with owners
- [ ] Savings proposals include verification, risk, and an estimated monthly impact
- [ ] No resource was stopped, resized, deleted, or purchased

## Security

- Billing data is confidential; keep exports in the approved finance or platform location and avoid public channels.
- Redact account ids, subscription ids, project ids, and billing account ids when sharing outside the owning team.
- Use read-only cost permissions for the review and do not grant billing administrator rights to the agent.
- Treat cost exports as potentially containing resource names and tags that reveal customers or internal projects.
- Do not paste a full invoice or a raw export into chat; quote only the rows needed for a finding.
- Keep any Infracost API key in an environment variable and never in a template, repository file, or chat.

## Pitfalls

- Cost Explorer data can lag, so the current day or month is incomplete and should not be compared as if final.
- Blended and unblended costs answer different questions; state the metric so the delta is comparable.
- Untagged resources distort service groups and hide ownership, so report the untagged remainder instead of dropping it.
- A one-off migration or data transfer can look like a trend; check the event calendar before proposing cuts.
- Infracost on stale Terraform state or without a plan can produce a misleading estimate.
- A savings plan or reservation bought for an unstable workload can lock in waste; require a stability check first.
- Compute-only reviews miss egress, NAT gateways, storage requests, and log ingestion.
- A budget alert without an owner is only a notification; report the response path, not just the threshold.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Monthly review for the fictional AWS account that runs the Acme storefront.
- **Input:** AWS account `111122223333`, period 2026-10-01 to 2026-11-01, prior period 2026-09-01 to 2026-10-01, currency USD, tag keys `env` and `owner`; a migration event is known for the first week of October.
- **Prompt:**

```text
Compare October with September for account 111122223333, show the top five services and movers, quantify untagged spend, check budgets, and propose savings with verification steps. Read-only only.
```

- **Expected result:**

```text
Period: 2026-10-01 to 2026-11-01, USD, source aws ce get-cost-and-usage, UnblendedCost
Total: 52,480.12 USD, prior 44,905.40 USD, delta +7,574.72 USD (+16.9%)
Top services: EC2 21,340.00, S3 8,120.55, RDS 7,440.10, data transfer 6,905.30, EKS 4,110.20
| Mover | Service | Delta | Classification | Likely cause |
| Migration replatform | EC2 | +4,210.00 | one-off | new cluster capacity during the October migration |
| Log archive growth | S3 | +1,850.40 | growth | no lifecycle rule on the archive prefix |
| Cross-zone traffic | data transfer | +1,120.20 | growth | new service pair spans availability zones |
| Staging database | RDS | +394.12 | unexplained | needs owner confirmation |
Tagging gap: 9,870.60 USD (18.8%) has no owner tag; top unallocated service is S3 archive
Budget: monthly budget 55,000 USD, actual 52,480.12, forecast 56,300 USD; alert owner platform-finops
Savings proposals: add an S3 lifecycle rule for the archive prefix, verify 30-day access before enabling; review the staging RDS class with the owner; no action on the migration capacity without a stability window
Estimated impact: lifecycle proposal about 900 USD per month, RDS review about 240 USD per month, both labeled estimates
Agent action: read-only; no resource change and no budget change
```

### Example 2 (Example data (self-written))

- **Task:** Estimate the monthly cost of a Terraform change before merge for the fictional analytics service.
- **Input:** Terraform directory `infra/analytics`, a plan from pull request 218, Infracost API key available in the environment, budget owner `analytics-platform`.
- **Prompt:**

```text
Run Infracost on the Terraform directory for PR 218, show the monthly delta by resource, flag the largest line, and list what must be verified before the change is approved. Do not apply anything.
```

- **Expected result:**

```text
Scope: infra/analytics, Terraform plan from PR 218, currency USD, source Infracost breakdown
Monthly delta: +486.20 USD, from 3,120.00 USD to 3,606.20 USD
| Resource | Monthly delta | Note |
| aws_db_instance.analytics | +312.40 | db.r6g.large with 200 GB storage |
| aws_cloudwatch_log_group.api | +118.60 | 30-day retention replaces 7-day retention |
| aws_nat_gateway.egress | +55.20 | one additional gateway in a second zone |
Largest line: aws_db_instance.analytics at +312.40 USD per month, about 64 percent of the delta
Verification: confirm the RDS class against 14-day CPU and connection metrics; confirm the log retention requirement with security; confirm the second NAT gateway is needed for zone resilience
Budget impact: forecast moves from 58,100 USD to 58,586.20 USD, still below the 60,000 USD budget
Approval: analytics-platform owner and finance reviewer approve before apply; the agent did not apply the plan
```

## Sources

- https://www.infracost.io/docs/
- https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management
- https://cloud.google.com/billing/docs/how-to/budgets
- https://www.finops.org/framework/
