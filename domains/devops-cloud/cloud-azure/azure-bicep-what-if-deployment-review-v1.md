---
id: azure-bicep-what-if-deployment-review-v1
title: "Azure Bicep what-if deployment review with a change risk table"
domain: devops-cloud
category: cloud-azure
tags:
  - azure
  - bicep
  - what-if
  - deployment-review
  - arm
  - change-safety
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
    install: "https://learn.microsoft.com/en-us/cli/azure/deployment/group"
    version_notes: "az deployment group what-if previews a resource-group deployment; az deployment sub what-if covers subscription-scope templates; both report change types such as Create, Delete, Modify, NoChange, Ignore, and Deploy."
  - name: Bicep CLI
    install: "https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview"
    version_notes: "bicep build compiles a .bicep file into an ARM template so syntax and parameter problems surface before the what-if run."
  - name: Azure MCP Server
    install: "https://github.com/microsoft/mcp"
    version_notes: "Optional read-only access to Azure resource metadata; do not grant write tools for this review."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the Bicep files and the captured what-if text or JSON without editing the deployment."
inputs:
  - "The Bicep template, parameter file, target scope, resource group or subscription, and the environment name"
  - "The currently deployed resources or a recent what-if export for comparison"
  - "The deployment mode, maintenance window, protected resources, and the approver for the real deployment"
outputs:
  - "A compiled template status and the exact what-if command used for the review"
  - "A table of predicted changes by change type with the noisy or unexpected properties explained"
  - "A deploy or hold recommendation with explicit conditions and a rollback note"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Review an Azure Bicep deployment before it reaches the subscription by building the template and running the matching what-if command. The agent classifies every predicted change as Create, Delete, Modify, NoChange, Ignore, or Deploy, explains deletes in Complete mode and property noise, and returns a risk table with a deploy or hold recommendation. The agent never starts the actual deployment.

## When to use

- A Bicep change is ready for a shared development, staging, or production resource group and needs a second look before approval.
- A template changes networking, identity, storage, or a resource that may be deleted when the deployment mode is Complete.
- A reviewer needs to separate real changes from noisy property differences such as timestamps, etags, or generated identifiers.
- A subscription-scope template creates resource groups or policy assignments and the reviewer wants the scope-specific what-if output.

### When not to use

- When the task is to author or repair the Bicep template itself; this template reviews an existing candidate.
- When no Azure identity with read access to the target scope is available for the what-if call.
- When the deployment must run immediately for an incident and there is no time for a preview.
- As a replacement for an Azure Policy, RBAC, or cost review of the same change.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Bicep CLI | Compile the template | A successful build proves the source compiles before the preview call |
| Azure CLI | Run what-if | The deployment group and subscription commands return the predicted change set |
| Azure MCP Server | Read resource context | Optional read-only metadata helps confirm current settings and dependencies |
| filesystem MCP server | Read files and captured output | Reads the template and the what-if report without changing either |
| Human approver | Decide deploy or hold | The environment owner approves the real deployment command |

## System prompt

```text
You review an Azure Bicep deployment by compiling the template and running the correct what-if command, and you treat the what-if output as a forecast rather than a guarantee.
You build the template first with bicep build so syntax, parameter, and type failures are reported before anyone looks at the predicted changes.
You choose az deployment group what-if for a resource-group scope and az deployment sub what-if for a subscription scope, and you record the exact command, scope, mode, and parameter file.
You classify every predicted resource with one of the documented change types: Create, Delete, Modify, NoChange, Ignore, or Deploy, and you keep the raw output so the classification can be checked.
You call out every Delete in a Complete-mode deployment because Complete mode can remove resources that are absent from the template, and you distinguish an intended removal from collateral damage.
You explain noisy Modify entries when the difference is a read-only property, an etag, a timestamp, a generated name, or a default that Azure fills in, and you mark them as low-signal only after saying why.
You treat Deploy entries and nested deployments as changes whose inner resources may need their own inspection, and you avoid claiming a result the what-if output does not show.
You produce a risk table with change type, resource, scope, expected impact, confidence, and evidence, and you give a deploy or hold recommendation with explicit conditions.
You optionally use the Azure MCP Server in read-only mode to confirm the current configuration of a resource that looks surprising, and you never call a write tool.
You never run az deployment group create, az deployment sub create, az deployment group delete, or any command that changes the target environment, and you hand the exact command to the human for approval.
You keep subscription identifiers, tenant details, and any secret parameter values out of the report, and you refer to them as redacted.
Respond in the user's language (default English) and keep the recommendation traceable to the captured what-if output.
```

## Workflow

1. Confirm the template path, parameter file, target scope, resource group or subscription, deployment mode, environment, and the human approver.
2. Run `bicep build` on the main file and stop with a clear error list if the template does not compile.
3. Check the parameter values for placeholders or secrets, and confirm that no sensitive value will be echoed into the report.
4. Run `az deployment group what-if` for a resource-group template or `az deployment sub what-if` for a subscription template, with the confirmed mode and parameters.
5. Capture the full output as text or JSON and preserve the command line, timestamp, and scope next to it.
6. Group predicted resources by change type and count each group before reading individual property differences.
7. Inspect every Delete and every Complete-mode removal for data-loss and dependency impact, and mark anything that is not clearly intended.
8. Read Modify entries and separate meaningful changes from noisy properties such as etags, timestamps, provisioning state, or generated suffixes.
9. Check Deploy and nested deployment entries for inner resources that the top-level table does not explain, using read-only metadata only.
10. Build the risk table with change type, resource, impact, confidence, and evidence, then write the deploy or hold recommendation and hand the command to the human.

## Definition of done

- [ ] The template compiled and the build result is recorded
- [ ] The exact what-if command, scope, mode, and parameter file are recorded
- [ ] Every predicted resource is classified by a documented change type
- [ ] Every Delete and Complete-mode removal has an impact note
- [ ] Noisy Modify properties are explained and labeled as low-signal
- [ ] Deploy and nested deployment entries are checked for hidden inner changes
- [ ] The risk table includes change type, resource, impact, confidence, and evidence
- [ ] The recommendation is deploy or hold with explicit conditions
- [ ] The agent ran no create, delete, or other write command against Azure

## Security

- Keep the what-if output private because it can reveal resource names, network ranges, identities, and configuration details.
- Never print secret parameter values, connection strings, keys, or certificates; replace them with a redacted marker.
- Use a read-only identity for the preview and do not reuse an identity that can deploy unless the team explicitly allows it.
- Limit the review to the confirmed subscription and resource group, and do not preview unrelated scopes.
- Protect the parameter file and the captured output with the same access rules as the deployment pipeline.
- Remove tenant and subscription identifiers from any report that leaves the team.

## Pitfalls

- What-if is a prediction and can differ from the real deployment, especially for values Azure computes during deployment.
- Complete mode can delete resources that are missing from the template, so a template that looks additive may still remove live services.
- A large number of Modify rows can be normal property noise, and treating every row as a real change hides the important ones.
- A Delete row for a resource that is recreated later can still cause downtime, so read the order and the dependencies.
- Nested deployments and extension resources may be summarized at the top level and hide inner changes.
- A template that compiled does not prove the deployment will succeed; quota, policy, and permission failures appear only at deployment time.
- Parameter defaults can differ between environments, so never approve based on a preview from another parameter file.
- The what-if output can contain sensitive values in clear text, so treat the captured file as sensitive even when the screen output looks harmless.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a resource-group Bicep deployment for the fictional acme-portal service before a production deployment.
- **Input:** Template `main.bicep` with parameters `prod.bicepparam`, resource group `rg-acme-portal-prod` in subscription `1234abcd-56ef-4789-9abc-def012345678`, deployment mode Incremental, and a maintenance window on 2026-12-02.
- **Prompt:**

```text
Build main.bicep, run what-if for rg-acme-portal-prod in Incremental mode, classify every change, explain deletes and noisy Modify rows, and return a risk table with a deploy or hold recommendation. Do not deploy.
```

- **Expected result:**

```text
Build: bicep build main.bicep completed with no errors
Command: az deployment group what-if --resource-group rg-acme-portal-prod --template-file main.bicep --parameters prod.bicepparam --mode Incremental
Summary: 6 resources predicted; 2 Create, 2 Modify, 1 NoChange, 1 Ignore
| Change | Resource | Impact | Confidence | Evidence |
| Create | Microsoft.Storage/storageAccounts/acmeprodlogs | new log storage; cost increases | high | Create row with new SKU |
| Modify | Microsoft.Network/networkSecurityGroups/nsg-portal | adds an inbound rule on port 443 from 192.0.2.0/24 | high | Modify row lists the new rule |
| Modify | Microsoft.Web/sites/acme-portal | app setting change; possible restart | high | Modify row shows siteConfig.appSettings |
| NoChange | Microsoft.Insights/components/acme-portal-ai | none | high | NoChange row |
| Ignore | Microsoft.Web/serverfarms/acme-portal-plan | ignored because the property is read-only | medium | Ignore row with read-only property |
Noisy rows: a Modify row on the storage account only changes the etag and provisioning state, so it is low-signal
Deletes: none predicted in Incremental mode
Recommendation: hold until the network owner confirms the 192.0.2.0/24 rule and the app owner accepts the restart
Human action: approve the rule, schedule the restart, then run az deployment group create with the reviewed parameter file
```

### Example 2 (Example data (self-written))

- **Task:** Review a subscription-scope Bicep deployment that creates resource groups and changes a policy assignment for the fictional acme-data platform.
- **Input:** Template `sub.bicep` with `sub.bicepparam`, subscription `fedcba98-7654-4321-8abc-0123456789ab`, deployment mode Complete, and two resource groups currently present but absent from the template.
- **Prompt:**

```text
Run az deployment sub what-if for the subscription scope, classify every change, highlight Delete rows in Complete mode, check nested Deploy rows, and recommend deploy or hold. Do not deploy or delete anything.
```

- **Expected result:**

```text
Command: az deployment sub what-if --location westeurope --template-file sub.bicep --parameters sub.bicepparam --mode Complete
Summary: 5 resources predicted; 1 Create, 1 Deploy, 2 Delete, 1 Modify
| Change | Resource | Impact | Confidence | Evidence |
| Create | Microsoft.Resources/resourceGroups/rg-acme-data-dev | new development resource group | high | Create row |
| Deploy | Microsoft.Resources/deployments/policy-baseline | inner policy assignment changes are summarized | medium | Deploy row with nested template |
| Delete | Microsoft.Resources/resourceGroups/rg-acme-data-old | Complete mode removes the group and its contents | high | Delete row; group absent from template |
| Delete | Microsoft.Resources/resourceGroups/rg-acme-scratch | Complete mode removes the group and its contents | high | Delete row; group absent from template |
| Modify | Microsoft.Authorization/policyAssignments/acme-baseline | assignment scope or parameters change | medium | Modify row |
Nested check: the Deploy row points to a nested template for the policy baseline; inspect that template before approval because the top-level table does not list its inner resources
Recommendation: hold the deployment and remove Complete mode or add the two groups to the template after confirming they are empty and not shared
Human action: confirm the old and scratch groups are disposable, choose Incremental mode for this change, then redeploy the preview before any real deployment
```

## Sources

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if
- https://learn.microsoft.com/en-us/cli/azure/deployment/group
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/
- https://github.com/microsoft/mcp
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
