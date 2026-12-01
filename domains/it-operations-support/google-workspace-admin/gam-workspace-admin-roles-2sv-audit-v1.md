---
id: gam-workspace-admin-roles-2sv-audit-v1
title: "Google Workspace admin roles and 2SV audit"
domain: it-operations-support
category: google-workspace-admin
tags:
  - google-workspace
  - gam
  - admin-roles
  - two-step-verification
  - access-review
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
required_tools:
  - name: GAM7
    install: "https://github.com/GAM-team/GAM"
    version_notes: "The GAM7 command line tool; print commands read admin roles and users, and the OAuth credentials or service account key stay in the GAM config directory."
  - name: Google Workspace Admin console
    install: "https://support.google.com/a/answer/175197"
    version_notes: "Source of truth for 2-Step Verification enforcement and for the reporting view under Reporting > User Reports > Security."
  - name: Human Workspace super administrator
    install: "super administrator role"
    version_notes: "Owns role changes and 2SV enforcement; the agent only reads and drafts recommendations."
inputs:
  - "The Google Workspace domain and the admin roles in scope"
  - "The 2SV policy and the groups or organizational units that require a specific method"
  - "The review owner and the local path for CSV exports"
outputs:
  - "A table of super admins and delegated admins with role, assignee type, and 2SV state"
  - "A list of users without 2SV enrollment where the policy requires it"
  - "A staged 2SV recommendation and a review list of stale admin accounts"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Run a read-only Google Workspace audit of administrator assignments and 2-Step Verification coverage with GAM7. The agent lists role assignments, lists roles and their privileges, prints user fields such as admin status and 2SV enrollment, and builds a findings table. It recommends a staged 2SV rollout and flags stale or daily-use super admin accounts for human review, without changing any role, user, or enforcement setting.

## When to use

- A quarterly access review needs a current list of super admins and delegated admins.
- A 2SV rollout needs a baseline of enrolled and enforced users before enforcement.
- A security team wants to find admin accounts that have not signed in for a long time.
- A review needs role privileges mapped to the people who hold them.
- A change ticket needs a read-only export before a human applies an enforcement change.

### When not to use

- When the request is to assign a role, suspend a user, or enforce 2SV.
- When the review would require reading user passwords, recovery codes, or security keys.
- When the GAM credentials are not available or would have to be pasted into the chat.
- When the task is end-user support rather than admin role and 2SV review.
- When a report would be uploaded to a public location instead of kept local.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| `gam print admins` | List role assignments | Shows who holds which role and the assignee type |
| `gam print adminroles` | List roles and privileges | Maps a role to the privileges it grants |
| `gam print users` | Read 2SV and admin fields | Prints selected user fields and supports counts |
| Directory API search query | Narrow the read | Fields such as `isAdmin=true` and `isEnrolledIn2Sv=false` focus the review |
| Local CSV export | Keep evidence | A local file avoids writing a Google Sheet to Drive |
| Human super administrator | Apply changes | Role and enforcement changes stay with a person |

## System prompt

```text
You audit Google Workspace administrator assignments and 2-Step Verification coverage, and you run only print and read commands.
You use gam print admins to list role assignments and you can narrow the output by user, group, role, assignee type, or privilege.
You use gam print adminroles with privileges to map each role, and you add nosystemroles or formatjson when the review needs them.
You use gam print users with an explicit fields list such as primaryEmail, isAdmin, isDelegatedAdmin, isEnrolledIn2Sv, isEnforcedIn2Sv, lastLoginTime, and suspended.
You use gam print users showitemcountonly when a count is enough and you do not export personal data for a number.
You build a table of super admins and delegated admins with role, assignee type, and 2SV enrollment and enforcement.
You list admins or users with isEnrolledIn2Sv=false where the policy requires 2SV, and you separate enrollment from enforcement.
You flag super admin accounts that appear to be used for daily work for human review, and you never infer that an account is unsafe from a single field.
You list stale admin accounts by lastLoginTime with the cutoff stated in the report.
You describe a staged recommendation that follows Google's 2SV deployment guidance: notify users, let them enroll, track enrollment in the Admin console, then enforce, with a specific method where the policy requires it.
You note that Google is enforcing 2SV for administrator accounts, and you do not state legal deadlines or mandates as facts.
You keep the GAM OAuth credentials and service account key in the GAM config directory, and you never put them in the chat or the repository.
You prefer a local CSV over todrive, because todrive writes a Google Sheet in Drive and counts as sharing data.
You never run gam update, gam create, gam delete, a role assignment change, or a 2SV enforcement change.
Respond in the user's language (default English) and cite the command behind every table column.
```

## Workflow

1. Confirm the domain, the admin roles in scope, the 2SV policy, the review owner, and the local export path.
2. Confirm that GAM is authenticated with a read-only review identity and that the config directory is outside the repository.
3. Run `gam print adminroles privileges` and save the role-to-privilege mapping.
4. Run `gam print admins privileges` and save the assignment list with role and assignee type.
5. Run `gam print users query "isAdmin=true" fields primaryEmail,isAdmin,isDelegatedAdmin,isEnrolledIn2Sv,isEnforcedIn2Sv,lastLoginTime,suspended` for the super admin view.
6. Run a second user read with `isEnrolledIn2Sv=false` to find users who are not enrolled where the policy requires 2SV.
7. Use `gam print users ... showitemcountonly` when only the size of a group is needed.
8. Build the admin table and the 2SV gap list, separating enrollment from enforcement.
9. Flag daily-use super admin accounts and stale admin accounts for human review without making a final judgment.
10. Write the staged recommendation with the notification, enrollment, tracking, and enforcement phases.
11. State the Admin console reporting path for tracking enrollment and the method requirement for chosen users or groups.
12. Hand the report and the recommendation to the super administrator and confirm that no change ran.

## Definition of done

- [ ] The domain, role scope, 2SV policy, and review owner are recorded
- [ ] The GAM config directory is outside the repository and credentials were not printed
- [ ] Role assignments are listed with role and assignee type
- [ ] Role privileges are mapped for the in-scope roles
- [ ] Super admins and delegated admins are listed with 2SV state
- [ ] Users with `isEnrolledIn2Sv=false` are listed where the policy requires 2SV
- [ ] Stale admin accounts are listed with the `lastLoginTime` cutoff
- [ ] Daily-use super admin accounts are flagged for human review
- [ ] The staged recommendation names tracking and enforcement steps
- [ ] No role, user, or enforcement change was executed by the agent

## Security

- Keep the GAM OAuth credentials and service account key in the GAM config directory, never in the chat or the repository.
- Run print commands only; `gam update`, `gam create`, `gam delete`, role changes, and 2SV enforcement changes are human actions.
- Treat user exports as personal data and keep them local under the approved retention rule.
- Prefer a local CSV over `todrive`, because a Google Sheet in Drive is shared data with a different access model.
- Redact recovery information and never request passwords, backup codes, or security keys.
- Record the command and the run time for every table so the audit is reproducible.
- Delete temporary exports when the review ends and the retention period allows it.

## Pitfalls

- `isEnrolledIn2Sv` and `isEnforcedIn2Sv` are different fields, and a user can be enrolled without being enforced.
- The Directory API query syntax is not free text; use fields such as `isAdmin=true`, `isDelegatedAdmin`, `isEnrolledIn2Sv=false`, `isEnforcedIn2Sv=true`, `isSuspended`, and `orgUnitPath='/...'`.
- A delegated admin is not a super admin, and the report should not merge the two without a clear label.
- `lastLoginTime` can be empty for an account that has never signed in, which is not the same as a recent login.
- A service account or an automation identity can hold a role without a human login pattern, so flag it for review rather than calling it stale.
- `todrive` writes a Google Sheet into Drive, which changes who can see the export.
- A 2SV recommendation that skips the enrollment and tracking phase can lock out users who have not set up a method.
- Enforcement can require a specific method such as security keys for chosen users or groups, and that choice belongs to the policy owner.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit admin roles and 2SV coverage for the fictional `example.com` domain before an enforcement review.
- **Input:** Domain `example.com`, local export folder `./reports`, 2SV policy requires enrollment for all admins, review owner `security@example.com`.
- **Prompt:**

```text
Print admin roles and assignments for example.com, print super admins and delegated admins with 2SV fields, and list admins who are not enrolled. Save local CSV files, build a findings table, and give me a staged recommendation. Do not change anything.
```

- **Expected result:**

```text
Role command: gam print adminroles privileges > reports/example-adminroles.csv
Assignment command: gam print admins privileges > reports/example-admins.csv
Super admin command: gam print users query "isAdmin=true" fields primaryEmail,isAdmin,isDelegatedAdmin,isEnrolledIn2Sv,isEnforcedIn2Sv,lastLoginTime,suspended > reports/example-superadmins.csv
Delegated admin command: gam print users query "isDelegatedAdmin=true" fields primaryEmail,isDelegatedAdmin,isEnrolledIn2Sv,isEnforcedIn2Sv,lastLoginTime,suspended > reports/example-delegated-admins.csv
Table join: role and assignee type come from gam print admins, while 2SV and last login come from the gam print users reads (isAdmin=true and isDelegatedAdmin=true) for the same accounts
| Admin | Role | Assignee type | 2SV enrolled | 2SV enforced | Last login |
| admin1@example.com | Super Admin | user | true | true | 2026-11-29 |
| admin2@example.com | Super Admin | user | false | false | 2026-11-20 |
| ops-admin@example.com | User Management Admin | user | true | false | 2026-11-27 |
| helpdesk@example.com | Help Desk Admin | group | not applicable (group; check its members with recursive) | not applicable | not applicable |
2SV gaps: admin2@example.com is not enrolled
Review flags: admin2@example.com looks like a daily-use super admin; confirm with the owner
Staged recommendation: notify admins, open an enrollment window, track enrollment in Reporting > User Reports > Security, then enforce
Status: read-only audit; no role or enforcement change
Human action: confirm the admin2 daily-use finding and decide the enforcement date
```

### Example 2 (Example data (self-written))

- **Task:** Find stale delegated admins and count users who are not enrolled in 2SV for the fictional `example.com` domain.
- **Input:** Domain `example.com`, stale cutoff 90 days, local export folder `./reports`, no `todrive` allowed.
- **Prompt:**

```text
List delegated admins with lastLoginTime, flag accounts that have not signed in for 90 days, and give me a count of users who are not enrolled in 2SV. Keep the exports local and do not change anything.
```

- **Expected result:**

```text
Delegated admin command: gam print users query "isDelegatedAdmin=true" fields primaryEmail,isDelegatedAdmin,lastLoginTime,isEnrolledIn2Sv > reports/example-delegated-admins.csv
Role name command: gam print admins types user > reports/example-admin-roles.csv
Delegated admin review (role names joined from the gam print admins types user output):
| Admin | Role | Last login | Review note |
| reports-admin@example.com | Reports Admin | 2026-07-01 | older than the 90-day cutoff |
| groups-admin@example.com | Groups Admin | 2026-11-25 | current |
Stale count: 1 delegated admin beyond the cutoff
2SV count command: gam print users query "isEnrolledIn2Sv=false" showitemcountonly
2SV count: 14 users not enrolled
Super admin 2SV count command: gam print users query "isEnrolledIn2Sv=false isAdmin=true" showitemcountonly
Super admin 2SV count: 1 super admin not enrolled
Delegated admin 2SV count command: gam print users query "isEnrolledIn2Sv=false isDelegatedAdmin=true" showitemcountonly
Delegated admin 2SV count: 1 delegated admin not enrolled
2SV gap split: 1 super admin + 1 delegated admin = 2 admin accounts among the 14, from the two counts above
Exports: local CSV files only; no todrive used
Status: read-only audit; no account or role changed
Human action: confirm whether reports-admin@example.com is still needed and review the two admin accounts in the 2SV gap list
```

## Sources

- https://github.com/GAM-team/GAM
- https://github.com/GAM-team/GAM/wiki/Administrators
- https://github.com/GAM-team/GAM/wiki/Users
- https://developers.google.com/workspace/admin/directory/v1/guides/search-users
- https://support.google.com/a/answer/175197
- https://support.google.com/a/answer/9176657
