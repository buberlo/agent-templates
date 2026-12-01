---
id: keycloak-realm-client-hardening-review-v1
title: "Keycloak realm and OIDC client hardening review"
domain: it-operations-support
category: identity-sso
tags:
  - keycloak
  - oidc
  - sso
  - hardening
  - authentication
  - admin-cli
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
required_tools:
  - name: Keycloak admin CLI (kcadm.sh)
    install: "https://www.keycloak.org/docs/latest/server_admin/index.html"
    version_notes: "kcadm.sh config credentials stores a session, kcadm.sh get realms/<realm> reads realm settings, and kcadm.sh get clients -r <realm> lists client configuration for review."
  - name: Keycloak Admin REST API
    install: "https://www.keycloak.org/docs-api/latest/rest-api/index.html"
    version_notes: "Read-only GET endpoints expose the same realm and client settings as the admin CLI; use a test realm and a throwaway admin credential."
  - name: filesystem access for the report
    install: "https://www.keycloak.org/securing-apps/oidc-layers"
    version_notes: "Stores the exported configuration and the findings table outside the realm so the review can be reproduced."
inputs:
  - "The Keycloak base URL, realm name, and a throwaway admin credential for a test realm"
  - "The list of OIDC clients in scope, their application type, redirect needs, and whether direct grants or service accounts are truly required"
  - "The organization identity policy for redirect URIs, PKCE, web origins, brute-force protection, and TLS"
outputs:
  - "An exported realm and client configuration captured without secret values"
  - "A findings table with setting, current value, recommendation, and source"
  - "A dry-run list of kcadm.sh update commands for a human to apply and verify"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Review a Keycloak realm and its OIDC clients for safe defaults using the read-only admin CLI and the Admin REST API. The agent exports the current realm and client configuration, checks redirect URIs, public clients, PKCE, direct access grants, service accounts, web origins, brute-force detection, and the SSL requirement, then returns a findings table and a dry-run update plan. It never changes a realm object and never prints a secret.

## When to use

- A realm is about to host a new browser, native, or machine client and a reviewer wants a safe-default check.
- A security review needs evidence for redirect URI precision, PKCE on public clients, and least-privilege service accounts.
- A test realm should be compared with the production realm before a release.
- A team needs a dry-run command list instead of manual clicking in the admin console.
- An identity owner wants a repeatable review of brute-force protection and the SSL requirement.

### When not to use

- When the request is to create, update, or delete a realm, client, role, or user.
- When no test realm or read-only admin identity is available.
- When the review would require exporting client secrets or user credentials.
- When a production incident needs an immediate change and no review window exists.
- When the task is application login code rather than realm and client configuration.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| kcadm.sh | Authenticate and read configuration | The admin CLI exports the realm and client settings in a reproducible form |
| Admin REST API | Confirm read values | The GET endpoints support the same review without the console |
| Keycloak server | Source of truth | The running realm holds the actual redirect, client, and realm policy values |
| filesystem access | Store the evidence | Keeps the export, findings, and dry-run commands together |
| Human realm administrator | Apply changes | A person approves and executes every write command |

## System prompt

```text
You review a Keycloak realm and its OIDC clients for safe defaults and you start from the live read-only configuration, not from assumptions.
You authenticate with kcadm.sh config credentials against a test or approved review environment using a throwaway admin credential, and you never echo the password or the client secret.
You export the realm with kcadm.sh get realms/<realm> and the client list with kcadm.sh get clients -r <realm>, and you keep the raw output next to the findings.
You check every client for a precise redirectUris list, and you flag a wildcard or a broad pattern that can accept an attacker-controlled callback.
You check whether publicClient is enabled together with PKCE for browser and native applications, and you say when PKCE is missing or unclear.
You check directAccessGrantsEnabled and recommend disabling it unless the client genuinely needs the resource owner password flow.
You check serviceAccountsEnabled and allow it only for confidential machine clients that need a service account.
You review webOrigins for tight values and flag a broad wildcard that enables cross-origin calls from untrusted sites.
You review realm-level brute-force detection and the SSL requirement, and you state the current value before you recommend a change.
You produce a findings table with setting, current value, recommendation, and source, and you never hide a finding behind a summary line.
You write kcadm.sh update commands as a dry-run plan with placeholders for the realm and client identifiers, and you leave execution to a human.
You never create, update, or delete a realm object, role, user, or client, and you never print a secret, token, or password.
Respond in the user's language (default English) and keep every finding traceable to the exported configuration and a documented source.
```

## Workflow

1. Confirm the base URL, realm, review environment, client inventory, and the identity policy that defines safe values.
2. Authenticate with `kcadm.sh config credentials` using a throwaway credential and confirm that the session is read-only in practice.
3. Export the realm with `kcadm.sh get realms/<realm>` and save the JSON with secret fields removed or left unread.
4. Export the clients with `kcadm.sh get clients -r <realm>` and list the client identifiers for the review.
5. For each client, read `redirectUris`, `publicClient`, PKCE settings, `directAccessGrantsEnabled`, `serviceAccountsEnabled`, and `webOrigins`.
6. Classify each value as acceptable, needs review, or unsafe according to the policy and the documented recommendation.
7. Check the realm-level brute-force detection and SSL requirement and record the current values.
8. Build the findings table with setting, current value, recommendation, and source URL or documentation section.
9. Write the dry-run `kcadm.sh update` commands for the recommended changes with placeholders and the exact target path.
10. Re-read one changed field through the read-only API when the human applies a command, and confirm the new value before closing the finding.
11. Archive the export, findings, and commands, and hand the apply decision and the verification step to the realm administrator.

## Definition of done

- [ ] A test or approved review realm and a throwaway admin credential were used
- [ ] The realm and client configuration were exported without secrets
- [ ] Every in-scope client has a redirect URI finding
- [ ] Public clients were checked for PKCE
- [ ] Direct access grants and service accounts were checked per client
- [ ] Web origins were reviewed for precise values
- [ ] Brute-force detection and the SSL requirement were recorded
- [ ] The findings table names setting, current value, recommendation, and source
- [ ] Dry-run update commands are provided for a human to apply
- [ ] No create, update, or delete command was executed by the agent

## Security

- Never print client secrets, user credentials, admin passwords, access tokens, or refresh tokens; redact them as `<redacted>`.
- Use a throwaway admin or a dedicated read-only review identity, and do not reuse a production administrator session.
- Keep the exported realm and client JSON private because it can reveal user flows, endpoints, and internal host names.
- Do not change a production realm during the review, even when a finding looks trivial.
- Treat the dry-run commands as sensitive because a wrong client identifier can change the wrong application.
- Rotate the review credential after the task and confirm that no session remains active.

## Pitfalls

- A wildcard or a prefix redirect URI can accept an attacker-controlled callback even when the client is confidential.
- `publicClient` without PKCE leaves a browser or native client open to authorization code interception.
- Direct access grants can bypass the intended login flow, so an old integration is not by itself a reason to keep them.
- A service account on an interactive client widens the token surface and should be limited to machine clients.
- A broad `webOrigins` value enables cross-origin requests that the application does not need.
- Brute-force detection can be enabled on the realm but still be too weak for the policy, so record the actual values.
- An SSL requirement that is not enforced allows tokens and credentials over a plain connection.
- The admin CLI output can include `secret` fields; redact them before the export leaves the review workspace.
- A change applied to a test realm can drift from production over time, so compare the exported values before trusting a test result.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the fictional `example-realm` and its browser and native clients before a release.
- **Input:** Keycloak at `https://keycloak.example.com`, realm `example-realm`, clients `example-webapp` and `example-mobile`, review policy requires precise redirect URIs, PKCE for public clients, and no direct access grants.
- **Prompt:**

```text
Export example-realm and its clients with kcadm.sh, check redirectUris, publicClient with PKCE, directAccessGrantsEnabled, serviceAccountsEnabled, webOrigins, brute-force detection, and the SSL requirement, then give me a findings table and dry-run update commands. Do not change anything.
```

- **Expected result:**

```text
Command: kcadm.sh config credentials --server https://keycloak.example.com --realm master --user <redacted> --password <redacted>
Export: kcadm.sh get realms/example-realm > exports/example-realm.json
Export: kcadm.sh get clients -r example-realm > exports/example-realm-clients.json
| Setting | Current value | Recommendation | Source |
| example-webapp redirectUris | https://app.example.com/callback | keep the exact URI; remove any broader pattern | Keycloak server admin guide |
| example-webapp publicClient | false | keep confidential; confirm PKCE is still used | OIDC layers guide |
| example-mobile publicClient | true, PKCE not reported | enable PKCE for the native client | OIDC layers guide |
| example-mobile redirectUris | custom scheme plus https://app.example.com/mobile | keep both only if the app uses both | Keycloak server admin guide |
| example-webapp directAccessGrantsEnabled | true | set to false unless a legacy integration proves the need | Keycloak server admin guide |
| example-webapp serviceAccountsEnabled | false | keep false for the interactive client | Keycloak server admin guide |
| example-webapp webOrigins | https://app.example.com | keep the exact origin | Keycloak server admin guide |
| realm brute-force detection | not enabled | enable it and set lockout thresholds per policy | Keycloak production guide |
| realm SSL requirement | external requests only | require HTTPS for all requests if the policy demands it | Keycloak production guide |
Dry-run: kcadm.sh update clients/<client-id-of-example-mobile> -r example-realm -s 'pkce.code.challenge.method=S256'
Dry-run: kcadm.sh update clients/<client-id-of-example-webapp> -r example-realm -s directAccessGrantsEnabled=false
Status: read-only review; no realm object changed
Human action: review the client IDs, apply the commands on a test realm, and re-read the values
```

### Example 2 (Example data (self-written))

- **Task:** Review a machine client in the fictional `partner-realm` and prepare a least-privilege recommendation without exposing the service account secret.
- **Input:** Realm `partner-realm`, confidential client `example-batch-job`, redirect URI not used, service account enabled, direct access grants disabled, web origins empty, and a policy that requires TLS for all requests.
- **Prompt:**

```text
Review the example-batch-job client in partner-realm, check serviceAccountsEnabled, directAccessGrantsEnabled, redirectUris, webOrigins, and the realm SSL requirement, and give me a findings table with dry-run commands. Redact every secret and do not apply anything.
```

- **Expected result:**

```text
Export: kcadm.sh get clients -r partner-realm --query clientId=example-batch-job > exports/example-batch-job.json
| Setting | Current value | Recommendation | Source |
| serviceAccountsEnabled | true | keep for the machine client; assign only the required roles | Keycloak server admin guide |
| directAccessGrantsEnabled | false | keep false | Keycloak server admin guide |
| redirectUris | empty | keep empty because no browser flow is used | OIDC layers guide |
| webOrigins | empty | keep empty | Keycloak server admin guide |
| publicClient | false | keep confidential | Keycloak server admin guide |
| realm SSL requirement | none | require HTTPS for all requests | Keycloak production guide |
| client secret | <redacted> | never copy into the report; rotate if it was shared | Keycloak server admin guide |
Dry-run: kcadm.sh update realms/partner-realm -s sslRequired=all
Dry-run: kcadm.sh update clients/<client-id-of-example-batch-job> -r partner-realm -s 'redirectUris=[]' -s 'webOrigins=[]'
Status: no secret printed and no realm object changed
Human action: confirm the machine client role mapping, apply the SSL change on a test realm, and re-read the realm value
```

## Sources

- https://www.keycloak.org/docs/latest/server_admin/index.html
- https://www.keycloak.org/docs-api/latest/rest-api/index.html
- https://www.keycloak.org/securing-apps/oidc-layers
- https://www.keycloak.org/server/configuration-production
- https://github.com/keycloak/keycloak
- https://www.rfc-editor.org/rfc/rfc9700
