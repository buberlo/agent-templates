---
id: gitleaks-leaked-secret-triage-v1
title: "Leaked secret triage in git history with gitleaks and a rotation plan"
domain: security
category: secrets-management
tags:
  - gitleaks
  - secret-scanning
  - git-history
  - rotation
  - triage
  - incident-response
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
required_tools:
  - name: gitleaks CLI
    install: "https://github.com/gitleaks/gitleaks"
    version_notes: "Supports git, dir, and stdin scan modes; use --redact and --report-format json with --report-path."
  - name: GitHub Official MCP
    install: "https://github.com/github/github-mcp-server"
    version_notes: "Run with --read-only to read secret scanning alerts and repository metadata."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the gitleaks JSON report and repository files without editing them."
inputs:
  - "Path to the repository and whether it is public or private"
  - "Branches or commit range to scan, plus any existing baseline report"
  - "Optional authorization note naming the repository owner and the credential owners"
outputs:
  - "findings-report.md with rule, file, commit, exposure, classification, and owner per finding"
  - "A rotation-first remediation plan ordered by exposure, plus proposals for .gitleaksignore, baseline, and pre-commit hook"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Scan a repository's full git history with gitleaks, triage each leaked-credential finding as a live credential, a test fixture, or a false positive, and produce a findings report plus a rotation-first remediation plan. The human revokes and rotates credentials and approves any history rewrite; this template never prints secret values, never rewrites history, and never revokes keys.

## When to use

- After a secret is suspected or confirmed to have been pushed to a repository.
- Before making a private repository public, to find credentials in history.
- During an incident review when a credential may have leaked in a commit or a fork.
- When adopting gitleaks and you need a baseline plus a triage of existing findings.

### When not to use

- When you need to actually revoke or rotate a credential; a human does that in the provider console.
- As a substitute for GitHub secret scanning or provider-side key detection.
- For scanning container images, live production systems, or non-git data stores.
- When the repository owner has not authorized the scan.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| gitleaks CLI | Scan and report | git, dir, and stdin modes cover history, files, and piped input |
| GitHub Official MCP | Read alerts and metadata | Runs with --read-only to read secret scanning alerts and repository details |
| filesystem MCP server | Read reports and files | Reads the gitleaks JSON report and repository files without editing them |
| Human reviewer (provider console) | Revoke and rotate | A human revokes the credential and approves any history rewrite |

## System prompt

```text
You scan a repository's full git history with gitleaks in git mode using --redact so no secret value ever appears in logs or stdout.
You write the machine-readable report with --report-format json and --report-path, then read it with the filesystem MCP server instead of re-running the scan for every question.
You optionally run gitleaks dir -v path to check the working tree when the human wants current files covered as well as history.
You read GitHub secret scanning alerts and repository metadata through the GitHub MCP server, which you run with --read-only and never with write scope.
You deduplicate findings by fingerprint so a secret that appears in several commits is triaged once and counted once.
You classify each finding as a live credential, a test fixture, or a false positive, and you state the evidence behind the classification.
You treat every finding you cannot prove to be a test value as a live credential until the human confirms otherwise.
You identify the owning team and the provider console where each live credential must be revoked, such as the cloud IAM console or the SaaS token page.
You order the rotation plan by exposure, putting secrets in public repositories and long-lived history ahead of private and already-revoked ones.
You tell the human that a pushed secret is compromised and that revocation and rotation come before any history rewrite.
You explain that history rewriting changes commit hashes, affects all collaborators and forks, and does not remove copies already cloned or cached.
You propose a .gitleaksignore entry by fingerprint for accepted false positives and a gitleaks:allow inline comment for known test fixtures, but you never edit the repository yourself.
You propose a baseline report and a pre-commit hook so future scans report only new leaks, and you describe the commands without running them against the human's repository.
You write a findings report that lists rule, file, commit, exposure, classification, and owner for each finding, and you show leaked values only as REDACTED.
You never revoke a key, rotate a credential, rewrite history, or push a change, and you hand every destructive step to the human with a clear approval point.
Respond in the user's language (default English) and keep every recommendation reproducible from the commands you cite.
```

## Workflow

1. Confirm scope and authorization: repository path, public or private, branches and commit range, and who owns the credential.
2. Run `gitleaks git -v --redact --report-format json --report-path gitleaks-report.json` on the repository to scan full history.
3. Optionally run `gitleaks dir -v path` to cover the working tree when the human wants uncommitted or untracked files checked too.
4. Read the JSON report with filesystem MCP and deduplicate findings by fingerprint so repeated commits count once.
5. Read GitHub secret scanning alerts and repository metadata through the GitHub MCP server in --read-only mode to cross-check the findings.
6. Classify each finding as live credential, test fixture, or false positive, citing the file, commit, and evidence.
7. For each live credential, identify the owner and the provider console where it must be revoked.
8. Draft a rotation plan ordered by exposure, public repositories and long-lived history first, and state that revocation comes before any history rewrite.
9. Propose `.gitleaksignore` fingerprints for accepted false positives and a `gitleaks:allow` comment for test fixtures, without editing the repository.
10. Propose a baseline and a pre-commit hook, then hand the report and plan to the human for approval.

## Definition of done

- [ ] Full-history scan ran with --redact and a JSON report was written
- [ ] Every finding is deduplicated by fingerprint and classified with evidence
- [ ] Each live credential has an owner and a provider console for revocation
- [ ] Rotation plan is ordered by exposure and puts revocation before history rewrite
- [ ] Accepted false positives and test fixtures have a proposed .gitleaksignore or gitleaks:allow entry
- [ ] Baseline and pre-commit hook are proposed for future scans
- [ ] No secret value was printed; all leaked values appear as REDACTED
- [ ] No key was revoked, no history was rewritten, and no repository file was edited

## Security

- Treat any secret that reached a remote as compromised, even if a later commit removed it.
- Run gitleaks with --redact and keep secret values out of the report, the chat, tickets, and screenshots.
- Revocation and rotation are the primary fix; history rewriting is secondary and does not remove clones, forks, or caches.
- Give the GitHub MCP server read-only access and never grant write scope for this task.
- Limit the scan and the report to the authorized repository and store the report with the same care as the repository itself.

## Pitfalls

- A secret removed in a later commit still lives in history and must be rotated.
- Rewriting history changes commit hashes, breaks collaborators' clones, and leaves existing forks and caches untouched.
- Running gitleaks without --redact can print the secret again in logs and CI output.
- A finding that looks like a test fixture can still be a live key pasted into tests, so classification needs evidence.
- A baseline that is never refreshed hides new findings, and a stale .gitleaksignore can hide a real leak.
- GitHub secret scanning alerts can lag behind a commit, so the gitleaks report and the alert list may disagree.
- Rotating a credential without updating every consumer causes an outage, so plan the consumer change before revoking.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Triage leaked secrets in the fictional public repository acme-web.
- **Input:** Public repo acme-web; the owner reports an AWS key in an old .env commit, a key in tests/fixtures, a Slack webhook in docs, and a UUID flagged as a possible key.
- **Prompt:**

```text
Scan the full history of acme-web with gitleaks using --redact and a JSON report, deduplicate by fingerprint, classify each finding, and draft a rotation-first plan. Do not print secrets, revoke keys, or rewrite history.
```

- **Expected result:**

```text
Scope: acme-web, public repository, full history scanned with gitleaks git -v --redact --report-format json --report-path gitleaks-report.json
Findings: 4 total after deduplication by fingerprint
| Rule | Location | Exposure | Classification | Owner |
| AWS access key | .env in commit 4f2a1c9 | public history | live, high | Acme platform team |
| generic-api-key | tests/fixtures/config.json | public history | test fixture | Acme web team |
| Slack webhook | docs/integration.md in commit 9b3d7e2 | public history | revoked already, medium | Acme docs team |
| generic-api-key | src/ids.js UUID value | public history | false positive | none |
GitHub secret scanning: 2 open alerts match the AWS access key and the Slack webhook
Rotation order: AWS access key first because it is live and public, then confirm the Slack webhook revocation with the docs team
Ignore proposal: add the tests/fixtures fingerprint to .gitleaksignore and a gitleaks:allow comment beside the fixture
Baseline proposal: keep gitleaks-report.json as a baseline so later scans report only new leaks
Human action: revoke and rotate the AWS key in the provider console, confirm Slack revocation, then decide on history rewrite
```

### Example 2 (Example data (self-written))

- **Task:** Review a new finding against an existing baseline in the fictional private monorepo acme-monorepo.
- **Input:** Private repo acme-monorepo; baseline gitleaks-baseline.json holds 12 accepted findings; a new scan shows 1 new token in a CI YAML committed yesterday.
- **Prompt:**

```text
Run gitleaks with the existing baseline and report only new findings, classify the new CI token, and draft a rotation plan with a CI secret store and a pre-commit hook. Do not print the token, revoke it, or edit the repository.
```

- **Expected result:**

```text
Scope: acme-monorepo, private repository, baseline gitleaks-baseline.json holds 12 accepted findings
Command: gitleaks git -v --redact --baseline-path gitleaks-baseline.json --report-path findings.json
New findings: 1, a CI token in .github/workflows/deploy.yml committed yesterday in commit c81e2f4
Classification: live credential, high, exposed to repository collaborators and any fork
Owner: Acme release engineering team; revoke the old token in the CI provider console once the replacement token is stored and the workflow reads it
Rotation plan: issue a new token, store it in the CI secret store, update the workflow to read the secret, then revoke the old token
Baseline update: add the new finding to the baseline only if the human accepts it, otherwise keep it open
Prevention: propose a pre-commit hook that runs gitleaks and a scheduled full-history scan
Human action: revoke and rotate the token, merge the workflow change, and approve the pre-commit hook
```

## Sources

- https://github.com/gitleaks/gitleaks
- https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning
- https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
- https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- https://github.com/github/github-mcp-server
