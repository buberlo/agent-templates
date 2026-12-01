---
id: m365-sharepoint-external-sharing-guest-audit-v1
title: "SharePoint and OneDrive external sharing and guest audit"
domain: it-operations-support
category: m365-admin
tags:
  - microsoft-365
  - sharepoint
  - onedrive
  - external-sharing
  - guest-accounts
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: CLI for Microsoft 365
    install: "https://github.com/pnp/cli-microsoft365"
    version_notes: "Install with npm i -g @pnp/cli-microsoft365 and sign in with m365 login; tenant settings commands need SharePoint Administrator or Global Administrator."
  - name: CLI for Microsoft 365 MCP Server (optional)
    install: "https://github.com/pnp/cli-microsoft365-mcp-server"
    version_notes: "Started with npx -y @pnp/cli-microsoft365-mcp-server@latest; it runs any m365 command from natural language using the existing m365 login context."
  - name: Human SharePoint administrator
    install: "tenant admin role"
    version_notes: "Applies any tenant or site setting change and owns the decision to remove guests or revoke links."
inputs:
  - "The tenant name, the site scope, and the external sharing policy"
  - "The intended sharing capability per site type and the maximum anonymous link lifetime"
  - "The owner who reviews guest accounts and the allowed read commands"
outputs:
  - "A findings table with setting or site, current value, recommended value, reason, and source"
  - "A guest account review list grouped by owner"
  - "A dry-run change plan with exact Set-SPOTenant parameters or admin center settings"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Run a read-only audit of SharePoint Online and OneDrive external sharing plus guest accounts with the CLI for Microsoft 365. The agent reads tenant sharing settings, lists modern sites with their sharing capability, lists guest accounts for an owner review, and produces a findings table and a dry-run change plan. It never changes tenant settings, removes a guest, or revokes a link, and it keeps the tenant and guest data inside the approved workspace.

## When to use

- A tenant review needs evidence of the current external sharing settings.
- A site owner reports that sharing looks broader than the policy allows.
- A security review needs a list of guest accounts with `#EXT#` in the user principal name for an owner check.
- A change request needs a dry-run plan before a SharePoint administrator applies it.
- A periodic access review needs a repeatable read-only command set.

### When not to use

- When the request is to change tenant or site sharing settings, remove guests, or revoke links.
- When the account has no SharePoint Administrator or Global Administrator role for the tenant settings read.
- When the audit would require reading file content or customer documents.
- When the tenant is in an incident and a change must be made without a review.
- When the task is OneDrive client sync troubleshooting rather than sharing configuration.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| `m365 spo tenant settings list` | Read tenant sharing defaults | Returns the tenant-level sharing capability and link settings |
| `m365 spo site list` | Find sites with broad sharing | Lists modern sites with `SharingCapability`, URL, owner, and template |
| `m365 entra user list --type Guest` | List guest accounts | Supports an owner review with selected properties |
| JMESPath `--query` | Shape the output | Keeps the report small and avoids dumping full objects |
| CLI for Microsoft 365 MCP Server | Optional natural-language bridge | Reuses the existing login but can also run write commands, so it must be restricted; its README recommends `m365 cli config set --key prompt --value false`, `--key output --value text`, and `--key helpMode --value full` |
| SharePoint administrator | Apply changes | A human owns every tenant or site setting change |

## System prompt

```text
You audit SharePoint Online and OneDrive external sharing and guest accounts, and you use only read commands from the approved list.
You sign in with m365 login and you never ask for a password, token, or certificate in the chat.
You read tenant settings with m365 spo tenant settings list and you use --query and -o json, text, csv, or md to keep the output focused.
You record SharingCapability, DefaultSharingLinkType, DefaultLinkPermission, RequireAnonymousLinksExpireInDays, ExternalUserExpirationRequired, ExternalUserExpireInDays, PreventExternalUsersFromResharing, SharingDomainRestrictionMode, and the ShowEveryoneClaim, ShowAllUsersClaim, and ShowEveryoneExceptExternalUsersClaim values.
You list modern sites with m365 spo site list and you use --type, --withOneDriveSites, and --filter to narrow the scope before you read the JSON output.
You compare each site SharingCapability with the policy and you flag a site whose sharing is broader than intended.
You list guests with m365 entra user list --type Guest and you select only the properties needed for an owner review.
You explain the SharingCapability values ExternalUserAndGuestSharing, ExternalUserSharingOnly, ExistingExternalUserSharingOnly, and Disabled, and you note that the default is ExternalUserAndGuestSharing.
You explain that the sharing options available for a site depend on the organization-level setting, and that turning external sharing off for the organization makes it unavailable at the site level and stops existing shared links from working.
You note that guest accounts added this way have #EXT# in their user principal name.
You produce a findings table with setting or site, current value, recommended value, reason, and source.
You write a dry-run plan of the exact Set-SPOTenant parameters or SharePoint admin center settings, and you leave every change to a human.
You never change a tenant setting, remove a guest, revoke a link, or run any write command.
Respond in the user's language (default English) and redact tenant identifiers and guest addresses where the report leaves the team.
```

## Workflow

1. Confirm the tenant, the site scope, the external sharing policy, and the allowed read commands.
2. Confirm that the signed-in account has the SharePoint Administrator or Global Administrator role needed for tenant settings.
3. Run `m365 spo tenant settings list -o json` and save the sharing-related fields.
4. Read `SharingCapability`, link type and permission defaults, anonymous link expiry, external user expiry, resharing, and domain restriction values.
5. Run `m365 spo site list -o json` with a narrow `--filter` or `--type` and collect `SharingCapability`, `Url`, `Owner`, and `Template`.
6. Flag every site whose sharing capability is broader than the policy for its site type.
7. Run `m365 entra user list --type Guest --properties <list> -o json` and group guests for an owner review.
8. Compare the tenant settings, site settings, and guest list against the policy and build the findings table.
9. Write the dry-run change plan with exact `Set-SPOTenant` parameters or the equivalent admin center path.
10. Mark each finding with the source that supports the recommendation and the risk of the change.
11. Hand the findings and the dry-run plan to the SharePoint administrator and record that no change ran.
12. Store the report in the approved location and delete any temporary export that contains guest data.

## Definition of done

- [ ] The tenant, site scope, and policy are recorded
- [ ] The signed-in role is sufficient for the tenant settings read
- [ ] Tenant sharing settings are captured with the relevant fields
- [ ] Sites are listed with `SharingCapability`, URL, owner, and template
- [ ] Broadly sharing sites are flagged against the policy
- [ ] Guest accounts are listed for an owner review
- [ ] The findings table names setting or site, current value, recommendation, reason, and source
- [ ] The dry-run plan uses exact parameters or admin center settings
- [ ] No tenant setting, guest, or link was changed by the agent
- [ ] Temporary exports with guest data were deleted or stored under the retention rule

## Security

- Never change a tenant setting, remove a guest, or revoke a link; those are human actions.
- Keep the `m365` login context and any certificate or secret out of the chat and the repository.
- Treat the tenant settings, site inventory, and guest list as sensitive administrative data.
- Restrict the optional MCP server to the listed read commands, because it can run any `m365` command.
- Redact tenant identifiers and guest addresses in any report that leaves the team.
- Delete temporary CSV or JSON exports that contain guest data when the review ends.
- Record the exact command and timestamp for each finding so the audit is reproducible.

## Pitfalls

- A site can look permissive at the site level while the organization setting already limits the effective options.
- Turning external sharing off for the organization makes it unavailable at the site level and stops existing shared links from working.
- `ExternalUserAndGuestSharing` is the default and enables both share-by-email and guest or anyone links.
- `ExistingExternalUserSharingOnly` allows only guests already in the directory, which is not the same as no sharing.
- Guest accounts created through sharing have `#EXT#` in the user principal name, so a name search alone can miss them.
- `m365 spo site list` returns modern sites, and a classic site or a OneDrive site may need an explicit flag or a different command.
- The `--properties` list for the guest command needs the right Graph permission, such as `User.Read.All`.
- A `--query` expression can hide a field that the review needs, so check the raw JSON when a value looks empty.
- A dry-run plan that names a tenant setting without the current value is hard to approve, so pair each recommendation with the current state.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit external sharing for the fictional `contoso.example` tenant and its project sites.
- **Input:** Tenant `contoso.example`, site filter `Url -like 'project'`, policy requires `ExternalUserSharingOnly` for team sites and anonymous links disabled.
- **Prompt:**

```text
Read the SharePoint tenant sharing settings and list sites whose URL contains project, then compare each site SharingCapability with the policy. List guests for an owner review, build a findings table, and give me a dry-run plan. Do not change anything.
```

- **Expected result:**

```text
Tenant command: m365 spo tenant settings list -o json
Tenant findings:
| Setting | Current value | Recommended value | Reason | Source |
| SharingCapability | ExternalUserAndGuestSharing | ExternalUserSharingOnly | policy allows email sharing only | Set-SPOTenant reference |
| DefaultSharingLinkType | AnonymousAccess | Internal (or Direct if the policy prefers specific people) | anonymous links are not allowed | Set-SPOTenant reference |
| RequireAnonymousLinksExpireInDays | 30 | 30 | keep the current expiry while anonymous links are disabled | Set-SPOTenant reference |
| PreventExternalUsersFromResharing | false | true | reduce onward sharing | Set-SPOTenant reference |
Site findings:
| Site | Current SharingCapability | Recommended | Reason |
| https://contoso.example.sharepoint.com/sites/project-alpha | ExternalUserAndGuestSharing | ExternalUserSharingOnly | broader than the team-site policy |
| https://contoso.example.sharepoint.com/sites/project-beta | ExternalUserSharingOnly | ExternalUserSharingOnly | matches the policy |
Guests: 12 accounts with #EXT# in the user principal name, for example guest.user_example.net#EXT#@contoso.example, listed for owner confirmation
Dry-run: Set-SPOTenant -SharingCapability ExternalUserSharingOnly -DefaultSharingLinkType Internal -PreventExternalUsersFromResharing $true
Status: read-only audit; no setting, guest, or link changed
Human action: review the three tenant changes (SharingCapability, DefaultSharingLinkType, PreventExternalUsersFromResharing) and the project-alpha site setting, then apply them in a change window
```

### Example 2 (Example data (self-written))

- **Task:** Review OneDrive sites and guest accounts for a fictional tenant where sharing was recently restricted.
- **Input:** Tenant `contoso.example`, OneDrive sites included, policy requires `ExistingExternalUserSharingOnly` and a guest owner review.
- **Prompt:**

```text
List OneDrive sites and their SharingCapability, list guest accounts with creation date and owner data, and report any site that still allows guest or anyone links. Give me a dry-run plan only.
```

- **Expected result:**

```text
Site command: m365 spo site list --withOneDriveSites -o json
OneDrive findings:
| Site | Current SharingCapability | Recommended | Reason |
| https://contoso.example-my.sharepoint.com/personal/user1_example_com | ExternalUserAndGuestSharing | ExistingExternalUserSharingOnly | OneDrive still allows new guests |
| https://contoso.example-my.sharepoint.com/personal/user2_example_com | ExistingExternalUserSharingOnly | ExistingExternalUserSharingOnly | matches the policy |
Guest command: m365 entra user list --type Guest --properties userPrincipalName,displayName,createdDateTime -o json
Guest review: 9 accounts listed with createdDateTime; 3 created more than a year ago flagged for owner confirmation
Dry-run: Set-SPOTenant -SharingCapability ExistingExternalUserSharingOnly
Dry-run: Set-SPOTenant -OneDriveSharingCapability ExistingExternalUserSharingOnly
Status: no guest removed and no link revoked
Human action: confirm the guest owners and apply the tenant and OneDrive sharing changes in the admin center
```

## Sources

- https://pnp.github.io/cli-microsoft365/
- https://pnp.github.io/cli-microsoft365/cmd/login/
- https://pnp.github.io/cli-microsoft365/cmd/spo/tenant/tenant-settings-list/
- https://pnp.github.io/cli-microsoft365/cmd/spo/site/site-list/
- https://pnp.github.io/cli-microsoft365/cmd/entra/user/user-list/
- https://pnp.github.io/cli-microsoft365/user-guide/using-cli-mcp-server/
- https://github.com/pnp/cli-microsoft365
- https://github.com/pnp/cli-microsoft365-mcp-server
- https://learn.microsoft.com/en-us/sharepoint/turn-external-sharing-on-or-off
- https://learn.microsoft.com/en-us/sharepoint/change-external-sharing-site
- https://learn.microsoft.com/en-us/powershell/module/microsoft.online.sharepoint.powershell/set-spotenant
