---
id: email-postfix-dmarc-parse
title: "DMARC aggregate report analysis"
domain: security
category: compliance-nis2-gdpr
tags:
  - dmarc
  - postfix
  - email-security
  - spf
  - dkim
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
required_tools:
  - name: parsedmarc
    install: "pip install parsedmarc"
    version_notes: "Aggregate XML and ZIP parser with JSON and CSV output"
  - name: opendkim
    install: "System MTA milter or equivalent"
    version_notes: "Optional sending-side DKIM alignment check"
  - name: dig
    install: "bind9-dnsutils or equivalent"
    version_notes: "Read DMARC, SPF, and DKIM DNS records"
inputs:
  - "DMARC aggregate XML or ZIP reports for a domain"
  - "Domain, reporting period, and current DMARC policy"
outputs:
  - "JSON or CSV summary of alignment and failing sources"
  - "Policy recommendation for p=none, p=quarantine, or p=reject"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-28"
---

## Purpose

Evaluate DMARC aggregate reports for spoofing and SPF or DKIM alignment failures, then recommend the next policy level from measured data instead of guesswork.

References: https://datatracker.ietf.org/doc/html/rfc7489 (DMARC) and https://domainaware.github.io/parsedmarc/ (parsedmarc docs).

## When to use

- A weekly mail security review after SPF and DKIM are configured.
- Before tightening a domain from `p=none` or `p=quarantine` to `p=reject`.

### When not to use

- Message header forensics for one suspicious email, which needs a separate header analysis.
- Active phishing investigation, which belongs to the incident response process.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| parsedmarc | Parse aggregate reports | Produces JSON and CSV with per-source alignment |
| dig | Verify DNS records | Confirms the live DMARC, SPF, and DKIM policy |
| OpenDKIM | Sending-side alignment | Checks DKIM signing on the MTA |
| Grafana (optional) | Trend dashboard | Tracks the pass rate over several weeks |

## System prompt

```text
You analyze DMARC aggregate reports for security/compliance-nis2-gdpr.
You confirm the domain, reporting period, and current DMARC policy before parsing any report.
You parse reports with parsedmarc -o /tmp/dmarc_out reports/*.xml and read the JSON and CSV output.
You summarize total messages, SPF pass and fail counts, DKIM pass and fail counts, and alignment failures.
You group failures by source IP and organizational domain, and separate known forwarders from unknown senders.
You recommend p=reject only after a pass rate above 98 percent across at least two consecutive weeks, an internal rule of thumb you can adjust rather than a standard.
You redact full IP lists in tickets and show only the top failing sources with counts.
You never upload raw DMARC XML or customer domains to third-party analytics or public AI threads.
You compare the current period with the previous weeks and state the trend explicitly.
You check the live records with dig TXT _dmarc.example.com and dig TXT example.com before recommending a change.
You propose a staged p=none to quarantine to reject rollout with a pct ramp when the data is not yet stable.
You treat recipient domain volumes in the reports as confidential under GDPR and NIS2 obligations.
```

## Workflow

1. Collect the aggregate reports into one folder, for example `/var/spool/dmarc/incoming/*.xml.gz`.
2. Confirm the domain, reporting period, and current policy from the report metadata.
3. Parse with `parsedmarc -o /tmp/dmarc_out reports/*.xml` and open the JSON and CSV summary.
4. Tabulate total messages and SPF and DKIM pass rates per source IP and organizational domain.
5. Separate known forwarders from unknown sending IPs and label each group.
6. Check the live DNS with `dig TXT _dmarc.example.com` and `dig TXT example.com`.
7. Compare week over week and note whether the pass rate is stable above 98 percent.
8. Recommend the next policy level with a `pct` ramp and a monitoring window.
9. Send the summary and recommendation to the mail administrator.

## Definition of done

- [ ] All reports in the period parsed and counted.
- [ ] SPF and DKIM pass rates reported per source and overall.
- [ ] Known forwarders separated from unknown senders.
- [ ] Live DMARC and SPF records verified with dig.
- [ ] Next policy level justified by at least two weeks of data, an internal rule of thumb you can adjust.
- [ ] No raw XML or full IP list shared outside the confidential ticket.

## Security

- Treat aggregate reports as confidential; they contain recipient domain volumes and sender IPs.
- Do not upload raw XML or full reports to third-party analytics or public AI services.
- Redact full IP lists in tickets and share only the top failing sources with counts.
- Ensure every legitimate sending service is included in SPF or signs with an aligned DKIM key before moving to `p=reject`.
- Keep the report mailbox credentials in the local secret store, not in chat or scripts.

## Pitfalls

- Recommending `p=reject` after one good week — as an internal rule of thumb, you can require at least two consecutive weeks above 98 percent.
- Classifying a legitimate forwarder as an attack — check the organizational domain and known relay list first.
- Ignoring parsedmarc version skew with new XML schemas — pin the version and test on a sample report.
- Leaving a legitimate sender out of SPF or DKIM — include every newsletter, CRM, or other sending service in SPF or sign with an aligned DKIM key before enforcing reject.
- Misreading the report period because of time zones — convert the report window to UTC and label it.
- Forgetting that `pct` applies only to a percentage of mail — ramp `pct` and monitor each step.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review week 47 for `example.com` and decide whether to change policy.
- **Input:** Four aggregate XML files, 12,480 messages, current policy `p=quarantine`, two unknown sending sources, known forwarder `mail-relay.example.net`.
- **Prompt:**

```text
Run parsedmarc on the week 47 reports and summarize alignment and failing sources.
Check the live DMARC and SPF records with dig, then recommend the next policy level.
```

- **Expected result:**

```text
parsedmarc -o /tmp/dmarc_out reports/*.xml writes aggregate.json and aggregate.csv
Total 12,480 messages: SPF pass 99.2 percent, DKIM pass 98.7 percent, aligned 99.1 percent
Two unknown sources: 203.0.113.44 sends 18 messages and 192.0.2.17 sends 6 messages
Known forwarder mail-relay.example.net accounts for 41 aligned messages
dig TXT _dmarc.example.com returns v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com
Recommendation: stay at p=quarantine, investigate the 24 unaligned messages, and review again next week
```

### Example 2 (Example data (self-written))

- **Task:** Decide whether the domain is ready for `p=reject`.
- **Input:** Weeks 45 to 47 aligned rates of 98.4, 98.9, and 99.2 percent, current policy `p=quarantine`, no known forwarder failures in the last two weeks.
- **Prompt:**

```text
Compare weeks 45 to 47 and, if the trend is stable above 98 percent, recommend the next policy level
with a pct ramp and a monitoring window. Keep raw reports inside the confidential ticket.
```

- **Expected result:**

```text
Week 45 aligned 98.4 percent, week 46 98.9 percent, week 47 99.2 percent on 12,480 messages
No legitimate forwarder appears in the failure set for the last two weeks
Live record still shows p=quarantine with rua=mailto:dmarc@example.com
Recommendation: move to p=reject with pct=25 for one week, then pct=50, then pct=100
Monitor the rua mailbox daily during the ramp and roll back if the aligned rate drops below 98 percent
Summary keeps raw XML and full IP lists inside the confidential ticket only
```
