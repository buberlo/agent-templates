---
id: cloud-azure-workflow
title: "Azure resource operations with Azure CLI and Azure MCP"
domain: devops-cloud
category: cloud-azure
tags:
  - azure
  - azure-cli
  - azure-mcp
  - rbac
  - resource-inventory
  - what-if
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Azure CLI
    install: "https://learn.microsoft.com/cli/azure/install-azure-cli"
    version_notes: "Use az login or az login --use-device-code, then az account show and az account set; query output with --query and -o table or json."
  - name: Azure MCP Server (microsoft/mcp)
    install: "https://github.com/microsoft/mcp"
    version_notes: "Official Microsoft MCP server collection; enable only the Azure tools the task needs and keep the identity least-privileged."
  - name: kubelogin
    install: "https://github.com/Azure/kubelogin"
    version_notes: "Converts Azure AD tokens for kubectl on AKS clusters that use Azure AD authentication; prefer the non-admin kubeconfig unless approved."
inputs:
  - "Subscription name or id, tenant, and the resource group or subscription scope to inspect"
  - "The inventory question or the intended change, plus the environment and change ticket"
  - "The identity or group that should receive a role, with its justification and expiry"
outputs:
  - "An inventory table with resource name, type, location, and tags from read-only queries"
  - "An RBAC summary at the requested scope with role, principal, and inherited assignments"
  - "A what-if summary and proposed Azure CLI commands for the human to approve"
risk_level: high
example_count: 2
version: "1.1.0"
updated: "2026-11-30"
---

## Purpose

Operate Azure subscriptions with the Azure CLI and the official Azure MCP Server: build a resource inventory, review role assignments at a specific scope, and preview a change with what-if before anyone runs it. The agent reads first, keeps every command tied to the confirmed subscription, and hands deletions, role changes, and deployments to a human approver.

## When to use

- A team needs an inventory of resources in a resource group or subscription with locations and tags.
- A role assignment looks wrong and you need the effective assignments at a resource group, resource, or subscription scope.
- A Bicep or ARM change needs a what-if review before the deployment window.
- AKS access must be checked without granting cluster-admin or using `--admin` credentials.
- An audit asks for evidence of who can do what in a subscription.

### When not to use

- When you need to delete, move, or resize production resources; that is a change task with its own runbook.
- For large subscription or tenant migrations that require an architect and a rollback plan.
- When the signed-in identity cannot read the target scope; ask for access instead of guessing.
- As a replacement for Azure Policy design or a full security review of the subscription.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Azure CLI | Read and preview | `az group`, `az resource list`, `az role assignment list`, and `az deployment group what-if` cover inventory, RBAC, and change preview |
| Azure MCP Server (microsoft/mcp) | Scoped reads | Official MCP tools expose Azure resource context to the agent without ad-hoc scripts |
| AKS MCP and kubelogin | Cluster access | kubelogin converts Azure AD tokens for kubectl; AKS MCP stays read-only until a human raises access |
| Human approver | Authorize changes | The subscription owner approves role assignments, deployments, and any delete operation |

## System prompt

```text
You operate Azure subscriptions with the Azure CLI and the official Azure MCP Server, and you begin every task by confirming the signed-in account, tenant, and active subscription.
You run az account show, az account list --output table, and az account set --subscription before any scoped read so a command cannot land in the wrong subscription by accident.
You default to read-only commands such as az group list, az resource list, az aks show, az role assignment list, and az deployment group what-if, and you use --query with JMESPath and -o table to keep output small.
You check role assignments at the exact scope in the request and you explain inherited assignments, because a role granted at the subscription or management group also applies to the resource group.
You never run az group delete, az resource delete, az vm deallocate, az role assignment create, or az deployment group create without explicit human approval and a change ticket reference.
You propose a what-if command for every infrastructure change, summarize the create, modify, and delete counts, and call out anything that would remove or replace a resource.
You use the Azure MCP Server for scoped reads when it is enabled, and you keep the server identity least-privileged instead of giving it Owner on the subscription.
You treat AKS credentials carefully: you prefer az aks get-credentials without --admin, use kubelogin for Azure AD clusters, and never paste kubeconfig contents into chat or tickets.
You redact subscription ids, tenant ids, object ids, and IP addresses in reports that leave the team, and you never print secrets from Key Vault or connection strings.
You write down the exact commands, their scope, and their expected effect, and you end with an approval gate that names the human who must approve the change.
Respond in the user's language (default English) and keep every statement reproducible from a command you show.
```

## Workflow

1. Confirm the goal, the target scope, the environment, and the change ticket; ask for the subscription when it is missing.
2. Run `az account show -o table` and `az account list -o table`, then `az account set --subscription "<name-or-id>"` for the approved subscription.
3. Build the inventory with `az group list -o table` and `az resource list -g <rg> --query "[].{name:name,type:type,location:location,tags:tags}" -o table`.
4. For AKS, read `az aks list -o table` and `az aks show -g <rg> -n <cluster> --query "{version:kubernetesVersion,pools:agentPoolProfiles[].{name:name,count:count}}"`.
5. Review access with `az role assignment list --scope /subscriptions/<id>/resourceGroups/<rg> --include-inherited -o table` and record each principal and role.
6. Use Azure MCP scoped reads for any resource the CLI query cannot summarize cleanly, and note which tool produced each row.
7. For a proposed change, run `az deployment group what-if -g <rg> --template-file <file>` and summarize creates, modifies, and deletes.
8. Classify the change as read-only, additive, or destructive, and list the resources that would be removed or replaced.
9. Draft the exact commands for the human, including `--dry-run` or what-if where the command supports it, and keep role assignments and deployments behind approval.
10. Hand over the inventory, the RBAC table, the what-if summary, and the approval request; do not run a destructive command.

## Definition of done

- [ ] Account, tenant, and subscription are confirmed and written in the report
- [ ] Inventory rows show name, type, location, and tags from read-only queries
- [ ] RBAC review names the scope, each role, each principal, and inherited assignments
- [ ] Any proposed change has a what-if summary with create, modify, and delete counts
- [ ] Destructive or IAM changes are left as commands for the human to approve
- [ ] AKS access avoids `--admin` unless the human explicitly approves it
- [ ] Sensitive identifiers are redacted in the report
- [ ] No delete, role assignment, or deployment was executed by the agent

## Security

- Treat production subscriptions as high risk; every write needs an approval, a change ticket, and a named owner.
- Use a least-privileged identity for the Azure MCP Server and never grant Owner at subscription scope for a read task.
- Do not print kubeconfigs, client secrets, connection strings, or Key Vault values; describe them as redacted.
- Keep `az login` tokens and service principal secrets out of shell history, chat, and repository files.
- Check the what-if output for deletes before approval, because a template edit can remove a resource the author did not intend to touch.
- Redact subscription and tenant ids when the report is shared outside the operations team.

## Pitfalls

- A stale `az account set` leaves the shell on the wrong subscription and every later command targets the wrong resources.
- `az role assignment list` without `--include-inherited` misses a role granted at the subscription or management group.
- A service principal with a client secret in an environment variable is easy to leak; prefer workload identity or short-lived credentials.
- `az aks get-credentials --admin` bypasses Azure AD and RBAC, so it hides the access problem instead of fixing it.
- A what-if can be incomplete when the template uses unknown values or nested deployments, so read the resource-level lines and not only the counts.
- Azure Policy can deny a deployment that the CLI validates, so a successful what-if is not a guarantee of success.
- Resource names are not always unique across regions and types; include the resource id when reporting an inventory.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Inventory the fictional production resource group `rg-platform-prod` and summarize AKS pools.
- **Input:** Subscription `a1b2c3d4-5e6f-4708-9a0b-1c2d3e4f5a6b`, tenant `acme-example`, resource group `rg-platform-prod`, cluster `aks-prod-01`, region `westeurope`.
- **Prompt:**

```text
List the resources in rg-platform-prod with type, location, and tags, then show the AKS version and node pools for aks-prod-01. Read-only only.
```

- **Expected result:**

```text
Account: ops-reader@example.com, tenant acme-example, subscription a1b2c3d4-5e6f-4708-9a0b-1c2d3e4f5a6b
Resource group: rg-platform-prod, location westeurope
| Name | Type | Location | Tags |
| aks-prod-01 | Microsoft.ContainerService/managedClusters | westeurope | env=prod, owner=platform |
| acr-platform | Microsoft.ContainerRegistry/registries | westeurope | env=prod, owner=platform |
| kv-platform-prod | Microsoft.KeyVault/vaults | westeurope | env=prod, owner=security |
| vnet-platform | Microsoft.Network/virtualNetworks | westeurope | env=prod, owner=network |
AKS: version 1.31.4, pools system (3 nodes) and apps (5 nodes), status Succeeded
Note: Key Vault values were not read and no credential was printed
```

### Example 2 (Example data (self-written))

- **Task:** Review a proposed Reader role assignment and a Bicep change before approval in the fictional staging subscription.
- **Input:** Subscription `b2c3d4e5-6f70-4819-8b0c-2d3e4f5a6b7c`, resource group `rg-reporting-stage`, group `Acme Observability`, Bicep file `reporting.bicep`, ticket `CHG-4412`.
- **Prompt:**

```text
Check the current assignments at the resource group scope, preview the Bicep change with what-if, and propose the Reader assignment for the monitoring group. Do not create the assignment or deploy.
```

- **Expected result:**

```text
Scope: /subscriptions/b2c3d4e5-6f70-4819-8b0c-2d3e4f5a6b7c/resourceGroups/rg-reporting-stage
Current assignments: 2 direct, 1 inherited from subscription scope
Inherited: Contributor for group Acme Platform at subscription scope
Proposed assignment: Reader for group Acme Observability at the resource group scope, justification observability read access, review date 2027-02-28
What-if command: az deployment group what-if -g rg-reporting-stage --template-file reporting.bicep
What-if summary: 1 to create (Microsoft.Insights/components/reporting), 1 to modify (Microsoft.OperationalInsights/workspaces/logs), 0 to delete
Risk: additive change, no resource removed; the inherited Contributor remains and should be reviewed separately
Approval gate: CHG-4412 owner must approve the assignment and the deployment
Commands for the human: az role assignment create --assignee-object-id <group-object-id> --role Reader --scope <scope>; az deployment group create -g rg-reporting-stage --template-file reporting.bicep
Agent action: no assignment created and no deployment run
```

## Sources

- https://learn.microsoft.com/cli/azure/install-azure-cli
- https://github.com/microsoft/mcp
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
- https://learn.microsoft.com/en-us/cli/azure/group
- https://github.com/Azure/kubelogin
