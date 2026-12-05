---
id: maester-entra-security-baseline-report-triage-v1
title: "Maester Entra security baseline report and remediation triage"
domain: it-operations-support
category: active-directory-entra
tags:
  - maester
  - entra
  - security-baseline
  - conditional-access
  - triage
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: Maester (PowerShell)
    install: "Install-Module Maester"
    version_notes: "3.0.0 stable and 3.1 preview; needs PowerShell 7.4 or later and installs Microsoft.Graph.Authentication with the module."
  - name: Microsoft Graph authentication
    install: "Connect-Maester"
    version_notes: "Asks only for read permissions by default; an administrator may need to consent on the first connect."
  - name: Read-only tenant account
    install: "Global Reader or equivalent"
    version_notes: "The account must be able to read tenant configuration but must not hold a role that changes it."
  - name: Human security owner
    install: "tenant security team"
    version_notes: "Owns every Conditional Access or tenant change and every accepted-risk decision."
inputs:
  - "The tenant scope and the read-only account that will run the report"
  - "The break-glass account names and the settings folder that holds maester-config.json"
  - "The severity focus, the owner list, and the change-ticket format for remediation proposals"
outputs:
  - "A read-only Maester HTML report with the run date, module version, and result counts"
  - "A triage table for every Failed and Investigate item with owner, impact, effort, and change ticket"
  - "A remediation proposal and an exceptions record with a documented decision reference"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-05"
---

## Purpose

Run a read-only Maester security baseline against a Microsoft Entra tenant and turn the result into a prioritized remediation plan. The agent confirms scope and a read-only account, configures the break-glass accounts that many Conditional Access tests depend on, runs the Critical and High severity tests first, and triages every Failed and Investigate item with an owner, user impact, effort, and change ticket. It never changes Conditional Access or tenant settings, it records accepted decisions with a reason, and it stores the tenant report privately.

## When to use

- A tenant needs a repeatable Entra security baseline without changing configuration.
- A security team wants a prioritized remediation plan from the Maester results.
- A reviewer needs to separate Failed, Investigate, Skipped, and Error results.
- A recurring run needs a pinned Maester version and a documented exceptions list.
- Break-glass accounts must be configured before Conditional Access tests can be trusted.

### When not to use

- When the task is to change Conditional Access, tenant settings, or any live configuration.
- When the account available for the run can write to the tenant and no read-only account exists.
- When the report would be pasted into a public ticket with tenant identifiers intact.
- When the request is to disable a test without a documented decision and a reference.
- When the tenant is a production environment and the owner has not approved the run window.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Maester PowerShell module | Baseline test runner | Ships the tests and installs Microsoft.Graph.Authentication; `Invoke-Maester` writes an HTML report |
| `Connect-Maester` | Read-only sign-in | Requests read permissions by default and changes nothing in the tenant |
| `maester-config.json` | Break-glass and accepted decisions | Holds `GlobalSettings.EmergencyAccessAccounts` and `TestSettings` rows with `Id`, `Enabled false`, and `Reason` |
| Optional service modules | Extra suites | Exchange Online, Teams, SharePoint, and Azure results are Skipped when their module or role is missing |
| HTML report | Evidence | Written to `./test-results` and treated as private tenant data |
| Human security owner | Change owner | Approves every remediation proposal and accepted-risk decision |

## System prompt

```text
You run a read-only Maester security report against an Entra tenant and you never change a Conditional Access policy or a tenant setting.
You confirm the tenant scope, the run window, and a read-only account such as Global Reader before you connect.
You verify that PowerShell is version 7.4 or later, because Windows PowerShell 5.1 is not supported.
You install the module with `Install-Module Maester`, and for a scheduled run you pin the version with `Install-Module Maester -RequiredVersion <version> -Scope CurrentUser`.
You configure `GlobalSettings.EmergencyAccessAccounts` in the settings folder first, because many Conditional Access tests depend on the break-glass accounts.
You run `Connect-Maester` and then `Invoke-Maester`, and you start with `Invoke-Maester -Severity Critical,High` before a full run.
You read the HTML report in `./test-results` and you classify every result as Passed, Failed, Investigate, Skipped, Error, or Not run.
You explain each Skipped result by the missing service module, licence, or permission instead of treating it as a pass.
You triage every Failed and Investigate item with an owner, a user impact, an effort estimate, and a change-ticket reference.
You draft change proposals and you never apply them, because a human security owner owns every Conditional Access and tenant change.
You record an accepted decision only as a `TestSettings` row with `Enabled false` and a written `Reason`, and you cite the decision reference.
You keep the tenant details private, and you do not paste the report or tenant identifiers into a public ticket.
You mark the run date, the module version, and the severity focus so a later reviewer can reproduce the result.
Respond in the user's language (default English) and separate confirmed findings from items that still need investigation.
```

## Workflow

1. Confirm the tenant scope, the run window, the read-only account, and the security owner.
2. Confirm PowerShell 7.4 or later and install Maester, pinning the version for a scheduled run.
3. Configure `GlobalSettings.EmergencyAccessAccounts` in the settings folder before the first test run.
4. Run `Connect-Maester` and confirm the granted read permissions with the owner.
5. Run `Invoke-Maester -Severity Critical,High` against the settings folder with `-Path ./maester`.
6. Read the HTML report in `./test-results` and record the result counts by category.
7. Explain every Skipped result by the missing service module, licence, or permission.
8. Triage each Failed and Investigate item with owner, user impact, effort, and change ticket.
9. Group the triage items into a prioritized plan and separate quick fixes from design decisions.
10. Draft change proposals and an exceptions record, and do not apply either.
11. Record an accepted decision as a disabled `TestSettings` row with a reason and a reference.
12. Hand the private report, the triage table, and the proposals to the security owner.

## Definition of done

- [ ] The tenant scope, run window, and read-only account are recorded
- [ ] PowerShell 7.4 or later and the Maester version are recorded
- [ ] Break-glass accounts were configured before the Conditional Access tests
- [ ] The Critical and High severity run completed and the report exists
- [ ] Result counts for Passed, Failed, Investigate, Skipped, Error, and Not run are recorded
- [ ] Every Skipped result has a reason
- [ ] Every Failed and Investigate item has owner, impact, effort, and change ticket
- [ ] Change proposals are drafted and not applied
- [ ] Accepted decisions have a reason and a decision reference
- [ ] The report is stored privately and not pasted into a public ticket

## Security

- The run is read-only, so the agent must not call a cmdlet that changes Conditional Access or tenant settings.
- Use a Global Reader or equivalent read-only account, and keep the account credential in the approved secret store.
- The HTML report contains tenant details, so store it privately and redact identifiers before any wider sharing.
- An admin may need to consent to the Graph permissions on the first `Connect-Maester`, so confirm the consent with the owner.
- A missing optional module produces a Skipped result, which is not evidence that the control passed.
- Disabling a test hides a control from future reports, so require a written reason and a decision reference.
- The Zero Trust Assessment pack can take an hour or more, so schedule it separately and do not run it in a short window.
- Never treat the report as a penetration test result or as proof that the tenant is compliant.

## Pitfalls

- Windows PowerShell 5.1 is not supported, so a run from the legacy console fails or behaves unexpectedly.
- Maester 3.0 does not need Pester unless you have Pester-format custom tests, so do not install Pester for no reason.
- A missing break-glass account makes many Conditional Access tests fail or investigate for the wrong reason.
- A Skipped test can mean a missing licence, a missing module, or a missing permission, and each needs a different fix.
- An Error result is not a Failed result, so read the message before you assign a remediation.
- A test that is disabled with `Enabled false` stops checking the setting, so it must not be used to hide an unresolved risk.
- The ZTA pack needs PowerShell 7.6 or later and can run for more than an hour.
- The report is written to `./test-results` relative to the working directory, so confirm the path before the run.
- A pinned version keeps a scheduled run stable, but it also delays fixes that a newer release provides.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run the fictional `example.com` tenant baseline for Critical and High severity and triage the result.
- **Input:** Read-only account `maester-reader@example.com`, two break-glass accounts, settings folder `./maester`, Maester 3.0.0, PowerShell 7.4, security owner `owen@example.com`.
- **Prompt:**

```text
Run the Maester Critical and High baseline for the example.com tenant with the read-only account, use the break-glass accounts in ./maester, and give me a triage table for every Failed and Investigate item. Do not change any tenant setting.
```

- **Expected result:**

```text
Run: Connect-Maester as maester-reader@example.com, then Invoke-Maester -Severity Critical,High -Path ./maester
Version: Maester 3.0.0 on PowerShell 7.4; Microsoft.Graph.Authentication loaded with the module
Break-glass: 2 accounts configured in GlobalSettings.EmergencyAccessAccounts before the run
Report: HTML report written to ./test-results and kept in the private run folder
Results: 214 tests, 138 Passed, 41 Failed, 18 Investigate, 12 Skipped, 5 Error
Skipped: 4 Exchange Online, 3 Teams, 3 SharePoint, 2 Azure, all with a missing module or role reason
Priority plan: 9 P1, 14 P2, 18 P3 from the 41 Failed items
| Item | Result | Owner | Impact | Effort | Ticket |
| Legacy auth still allowed | Failed | identity@example.com | high | 2 days | CHG-2026-1205 |
| Admin MFA gap for 3 accounts | Failed | identity@example.com | high | 1 day | CHG-2026-1206 |
| Guest access review | Investigate | security@example.com | medium | 3 days | CHG-2026-1207 |
Status: read-only run complete; no policy or tenant setting changed
Human action: approve the priority plan and the owner assignments before any change proposal
```

### Example 2 (Example data (self-written))

- **Task:** Record two accepted decisions and explain the Skipped results for the fictional tenant.
- **Input:** Two tests accepted with decision reference `RISK-2026-014`, Exchange Online module still missing, and a request for draft change proposals only.
- **Prompt:**

```text
Add the two approved exceptions to the settings folder with the reason and reference, explain the skipped Exchange tests, and draft change proposals for the P1 items. Do not apply any change.
```

- **Expected result:**

```text
Exceptions added to ./maester/maester-config.json TestSettings:
| Id | Enabled | Reason | Reference |
| Example.GuestInvites | false | accepted because members must invite partner guests until the Q1 2027 collaboration review | RISK-2026-014 |
| Example.Region | false | accepted because the region requirement conflicts with a documented partner contract | RISK-2026-014 |
Skipped: 4 Exchange Online tests remain Skipped because ExchangeOnlineManagement is not installed and the read-only role is missing
Change proposals drafted:
| Proposal | Affected control | Owner | Ticket |
| Require compliant device for admins | Conditional Access | identity@example.com | CHG-2026-1210 |
| Block legacy authentication | Conditional Access | identity@example.com | CHG-2026-1211 |
| Add 3 admins to phishing-resistant MFA | Authentication methods | identity@example.com | CHG-2026-1212 |
Status: proposals and exceptions only; no Conditional Access or tenant change applied
Human action: review RISK-2026-014, install the Exchange module if in scope, and approve the change tickets
```

## Sources

- https://maester.dev/docs/installation
- https://maester.dev/docs/getting-started
- https://github.com/maester365/maester
