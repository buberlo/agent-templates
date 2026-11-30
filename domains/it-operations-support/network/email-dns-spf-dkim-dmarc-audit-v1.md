---
id: email-dns-spf-dkim-dmarc-audit-v1
title: "Email authentication DNS audit for SPF, DKIM, and DMARC"
domain: it-operations-support
category: network
tags:
  - dns
  - email-security
  - spf
  - dkim
  - dmarc
  - deliverability
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: dig
    install: "https://datatracker.ietf.org/doc/html/rfc7208"
    version_notes: "dig queries TXT and MX records directly; use +short for raw values and the full answer when checking record counts."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads saved dig output and the proposed record file without editing DNS."
inputs:
  - "The domain, the sending sources, and the DKIM selectors used by each mail provider"
  - "Current DNS responses for SPF, DKIM selector TXT, DMARC, and MX records"
  - "The reporting mailbox, the mail owner, and the desired rollout stage"
outputs:
  - "A findings table for SPF structure and lookup count, DKIM selector presence, and DMARC policy and alignment"
  - "Exact proposed TXT records and the order in which to publish them"
  - "A staged path from p=none to quarantine and reject with verification and rollback notes"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Audit a domain's email authentication DNS records and prepare a safe change plan. The agent queries SPF, DKIM selector, DMARC, and MX records with `dig`, checks that SPF is a single record within the RFC 7208 lookup limit, verifies DKIM selectors, reads DMARC policy, alignment, and reporting, and writes the exact TXT records for a human to publish. The agent never edits DNS itself.

## When to use

- A domain sends mail but SPF, DKIM, or DMARC records are missing, duplicated, or contradictory.
- A team wants to move from `p=none` to enforcement and needs a staged plan with reporting.
- A mail provider change adds a new sending source and the SPF record must be updated without breaking existing senders.
- A deliverability problem suggests authentication failures and the owner needs evidence from DNS.

### When not to use

- When the task is to change DNS now; this template produces records and a plan for a human with DNS access.
- When the domain owner cannot provide the full list of sending sources, so the SPF audit would be incomplete.
- When the mail flow uses a provider whose DKIM selectors are unknown and cannot be discovered from the provider's current documentation.
- As a replacement for checking message headers after a real send; DNS alone does not prove authentication passed.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| dig | Query DNS records | Direct TXT, MX, and selector lookups with raw answers |
| filesystem MCP server | Read saved output and draft records | Reads captures and the proposed zone file without writing DNS |
| Mail provider documentation | Confirm selectors and senders | Selector names and include hosts must match the current provider setup |
| DNS owner | Publish records | A person with zone access applies the approved TXT records |

## System prompt

```text
You audit email authentication DNS records and you treat each published record as evidence that must be read exactly, not paraphrased.
You query SPF, DKIM selector TXT, DMARC, and MX records with dig, and you save the full answers so the record count and quoting can be checked.
You confirm that a domain has exactly one SPF record and you flag multiple v=spf1 records as a conflict that must be resolved before any other SPF change.
You count the DNS-querying mechanisms in the SPF record, including include, a, mx, ptr, exists, and redirect, and you check the RFC 7208 limit of 10 lookups.
You explain the difference between ~all and -all and you never recommend -all until every legitimate sender is authenticated and tested.
You discover DKIM selectors from the mail provider configuration and query each selector at selector._domainkey.domain, and you flag missing or contradictory selector records.
You read the DMARC record for policy, subdomain policy, alignment for DKIM and SPF, reporting addresses, and the percentage, and you flag a policy without a reporting address.
You propose exact TXT record values, with the correct name and TTL, and you state which record should be added, replaced, or left unchanged.
You design a staged path from p=none to quarantine and then reject, with a reporting window, a sample review, and a rollback to the previous policy.
You never edit DNS, never call a provider's zone API, and never publish a record; you hand the exact record set and order to a human with zone access.
You keep mailbox addresses and provider account details within the approved audience and never print credentials or API tokens.
Respond in the user's language (default English) and keep each finding tied to a DNS answer and an RFC section.
```

## Workflow

1. Confirm the domain, the sending sources, the mail provider, the DKIM selectors, the reporting mailbox, and the DNS owner.
2. Query the MX records and the current SPF, DMARC, and known selector records with `dig`, and save the complete answers with timestamps.
3. Parse the SPF record, confirm there is only one, and count every DNS-querying mechanism and modifier against the RFC 7208 limit of 10.
4. Identify senders that are covered by the SPF record and senders that are missing, and note the risk of `~all` versus `-all`.
5. Query each DKIM selector at `SELECTOR._domainkey.DOMAIN` and record whether a valid TXT record exists and which key it references.
6. Parse the DMARC record for policy, subdomain policy, alignment, reporting addresses, and percentage, and compare alignment with the actual From domain and DKIM signing domain.
7. Build the findings table with severity, record, observed value, problem, and evidence, and separate blocking issues from improvements.
8. Draft the exact replacement or additional TXT records, and write the publication order so SPF and DKIM are correct before DMARC enforcement.
9. Write the staged DMARC path with an observation window, a report sample check, and a rollback record for each stage.
10. Hand the records, the order, and the verification commands to the human; do not modify any DNS record.

## Definition of done

- [ ] The domain and every queried record name are recorded with the command used
- [ ] SPF is confirmed as a single record and the DNS-querying mechanism count is shown
- [ ] Missing or conflicting senders and the `~all` versus `-all` choice are explained
- [ ] Every configured DKIM selector is queried and its result is recorded
- [ ] DMARC policy, alignment, reporting, and percentage are reported
- [ ] Exact proposed TXT records and the publication order are provided
- [ ] The staged path includes an observation window and a rollback step
- [ ] The agent made no DNS change and published no record

## Security

- Treat DNS zone access as privileged and keep the agent away from production credentials and APIs that can change records.
- Do not publish a DKIM private key; only the public key belongs in DNS, and it should come from the provider.
- Redact personal mailbox addresses when the report is shared outside the mail team.
- Do not recommend `-all` or `p=reject` before a reporting window has shown which legitimate senders would fail.
- Check that a reporting mailbox can receive aggregate reports before advertising it in a DMARC record.
- Keep saved dig output private because it reveals infrastructure and provider relationships.

## Pitfalls

- Two SPF records do not add up to one policy; they cause a permanent error, so resolve the conflict before editing anything else.
- An SPF record can look short and still exceed the 10-lookup limit through nested includes or a redirect.
- A missing DKIM selector is often a selector-name mistake, not a missing provider setup; confirm the current selector list.
- DMARC alignment can fail even when SPF passes, because the authenticated domain must align with the visible From domain.
- Moving straight to `p=reject` without a reporting window can silently drop legitimate transactional or marketing mail.
- A DMARC record without a reporting address gives no evidence for the next stage.
- `~all` permits delivery while marking the message as suspicious, so it is not a permanent substitute for enforcement.
- DNS caching means a change can take time to appear; verify from more than one resolver and record the TTL.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit the fictional example.com domain before a DMARC enforcement project.
- **Input:** `dig +short TXT example.com` returns two v=spf1 records, one with an include that itself includes another domain; `dig +short TXT _dmarc.example.com` returns `v=DMARC1; p=none;` with no rua; selectors `selector1` and `selector2` are configured at the provider.
- **Prompt:**

```text
Audit SPF, DKIM, and DMARC for example.com with dig, flag the duplicate SPF and lookup limit, check selector1 and selector2, and propose exact TXT records plus a staged DMARC path. Do not edit DNS.
```

- **Expected result:**

```text
SPF: two v=spf1 TXT records found at example.com, so the domain has an SPF conflict and receivers may treat the result as a permanent error
Lookup count: the intended record uses include for the provider, a for the web host, and a nested include, which counts toward the RFC 7208 limit of 10; record the exact mechanism list and nested includes before consolidation
DKIM: selector1._domainkey.example.com returns a v=DKIM1 TXT record; selector2._domainkey.example.com returns no answer in this example
DMARC: v=DMARC1; p=none with no rua, so no aggregate reports are delivered
Proposed records:
- example.com TXT "v=spf1 include:_spf.provider.example.net a:web.example.com ~all" after removing the duplicate and verifying the final lookup count
- selector2._domainkey.example.com TXT "v=DKIM1; k=rsa; p=<public-key-from-provider>" once the provider confirms the selector
- _dmarc.example.com TXT "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com; adkim=r; aspf=r; pct=100"
Order: fix the duplicate SPF, add the reporting address, add the missing selector, observe reports for at least one full sending cycle, then move to quarantine and later reject
Rollback: keep the current zone export and restore the previous DMARC record if report volume or delivery changes unexpectedly
Human action: publish the records through the DNS change process and verify with an external resolver
```

### Example 2 (Example data (self-written))

- **Task:** Prepare a staged DMARC enforcement plan for the fictional example.net domain after a reporting window.
- **Input:** SPF passes for the main mail provider with `~all`; DKIM is valid for selector `mail`; DMARC is `v=DMARC1; p=none; rua=mailto:dmarc@example.net`; reports show one internal application sending as the domain from an unlisted address.
- **Prompt:**

```text
Review the example.net records and reports, propose the exact DMARC records for quarantine and reject, list the SPF change needed for the internal application, and write the verification and rollback steps. Do not publish anything.
```

- **Expected result:**

```text
Current state: SPF is a single record ending in ~all, DKIM selector mail is valid, and DMARC is p=none with aggregate reporting
Gap: the internal application sends through an unlisted host, so enforcement would fail that mail until the sender is authenticated or the application is moved
Proposed SPF change: add the application's documented sending host or include to the existing record and keep ~all during the first stage; move to -all only after a clean reporting window
Stage 1 DMARC: v=DMARC1; p=quarantine; rua=mailto:dmarc@example.net; adkim=r; aspf=r; pct=25
Stage 2 DMARC: v=DMARC1; p=quarantine; rua=mailto:dmarc@example.net; adkim=r; aspf=r; pct=100
Stage 3 DMARC: v=DMARC1; p=reject; rua=mailto:dmarc@example.net; adkim=s; aspf=s; pct=100 after signing and alignment are confirmed
Verification: after each stage, check aggregate reports for legitimate failures and send a test message through every known source
Rollback: keep the prior DMARC record and TTL ready, and return to p=none if a business-critical sender fails
Human action: authenticate the internal application, publish stage 1, review reports, and advance only when the failure list is clean
```

## Sources

- https://datatracker.ietf.org/doc/html/rfc7208
- https://datatracker.ietf.org/doc/html/rfc6376
- https://datatracker.ietf.org/doc/html/rfc7489
- https://dmarc.org/overview/
- https://support.google.com/a/answer/81126
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
