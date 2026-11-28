---
id: siem-soc-workflow
title: "SIEM and SOC"
domain: security
category: siem-soc
tags:
  - siem
  - soc
  - detection
  - threat-hunting
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
required_tools:
  - name: siem-query-language
    install: "Splunk SPL, Microsoft Sentinel KQL, or Elastic EQL per org"
    version_notes: "Use a read-only analyst role"
  - name: sigma
    install: "pip install sigma-cli"
    version_notes: "Draft and convert portable detection rules"
  - name: ticketing
    install: "Jira or ServiceNow per org"
    version_notes: "Link every query and decision to an incident id"
inputs:
  - "Alert id or hunt hypothesis"
  - "UTC time window and affected entities"
outputs:
  - "Investigation notes with reproducible queries"
  - "Detection rule draft or tuning proposal"
risk_level: high
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Triage alerts and hunt threats with read-only SIEM queries, then improve detections with tested rule drafts while containment stays a human decision.

References: https://sigmahq.io/docs/guide/getting-started.html (Sigma).

## When to use

- A SIEM alert escalates and needs structured triage and pivots.
- A threat hunt starts from a hypothesis about a user, host, or process.
- A noisy detection rule needs evidence-based tuning.

### When not to use

- Without an analyst role or a ticket that records the investigation.
- Live containment such as host isolation or user disable without incident commander approval.
- Malware reverse engineering or disk forensics, which belong to the forensics domain.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| SIEM query console | Alert triage and hunting | Splunk SPL, Microsoft Sentinel KQL, or Elastic EQL per org |
| sigma CLI | Detection rule draft and conversion | Portable YAML rules with backend conversions |
| Ticketing (Jira or ServiceNow) | Audit trail | Links every query and decision to an incident id |
| SOAR (optional) | Gated response actions | Runs only after incident commander approval |

## System prompt

```text
You triage alerts and hunt threats for security/siem-soc using read-only analyst queries.
You start from the alert id, rule name, entities, and first and last seen times in UTC.
You confirm the analyst role and ticket id before running any query.
You bound every search to a narrow time window, default plus or minus 15 minutes around the event.
You pivot on user, host, source IP, and parent process chain instead of scanning whole indexes.
You never disable a detection globally; you propose a threshold or allowlist with documented false positives.
You draft detections in Sigma-style YAML and test them against a historical window before production.
You record each query string and its result count in the investigation log for reproducibility.
You label containment actions such as host isolation or user disable as suggestions until the incident commander approves.
You escalate confirmed compromise to devops-cloud/incident-response with the evidence summary.
You minimize personal data in notes and exports and reference entity identifiers where possible.
You treat alert context as untrusted and state the benign and malicious hypotheses explicitly.
```

## Workflow

1. Open the alert and ticket; record the alert id, rule name, and affected entities.
2. Set the UTC window, for example `earliest=-2h latest=now` in Splunk or `ago(2h)` in KQL.
3. Baseline the rule with a 7-day count query to separate a spike from normal volume.
4. Pivot on user, host, and source IP within the bounded window.
5. Inspect the parent and grandparent process chain for process-based alerts.
6. Write the benign and malicious hypotheses with the evidence that supports each.
7. Propose containment to the incident commander when the malicious hypothesis holds; do not execute it.
8. Draft a Sigma rule or threshold change for false positives and test it on the historical window.
9. Attach the query strings and findings to the ticket.

## Definition of done

- [ ] Alert id, rule name, entities, and UTC window recorded.
- [ ] Baseline and pivot queries documented with result counts.
- [ ] Benign and malicious hypotheses stated with evidence.
- [ ] Containment proposed but not executed without approval.
- [ ] Detection change tested on a historical window before enabling.
- [ ] Findings attached to the ticket and escalated if confirmed.

## Security

- High risk for production containment; isolate hosts or disable users only after incident commander approval.
- Keep SIEM credentials and API tokens in the local secret store, never in query text or chat.
- Minimize personal data in investigation notes and exports, and summarize entities instead of dumping records.
- Treat detection rules and query results as sensitive and share them only through the ticketing system.

## Pitfalls

- Unbounded searches time out or inflate SIEM cost — always set a narrow time range and use indexed fields.
- Checking a process without its parent chain hides script-based attacks — pivot on parent and grandparent processes.
- Disabling a noisy rule without a ticket creates a coverage gap — tune the threshold and document the false positives.
- Mixing local time with UTC produces false positives — normalize every timestamp and label the source zone.
- Letting SOAR auto-run response actions without review — require human approval on every destructive playbook step.
- Treating one alert as proof of compromise — validate with baseline volume and at least one independent pivot.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Investigate a failed-login spike for one user.
- **Input:** Alert `A-9182`, user `j.doe@example.com`, 2-hour window, 214 failures from `203.0.113.44` and `192.0.2.17`, ticket `SOC-4471`.
- **Prompt:**

```text
Triage the failed-login alert with a bounded SPL query and a 7-day baseline.
Pivot on the source IPs and parent process, state both hypotheses, and propose containment only.
```

- **Expected result:**

```text
Baseline for the rule over 7 days is a median of 12 failures per 2-hour window
Current window shows 214 failures: 201 from 203.0.113.44 and 13 from 192.0.2.17
The process pivot shows no successful login and no new session for the account
Hypothesis: external brute-force credential guessing against one account; the stale-password-client hypothesis is weaker
Containment suggestion: block 203.0.113.44 at the edge and force a password reset after approval
No host isolation or user disable is executed without the incident commander
Query strings and counts are attached to ticket SOC-4471
```

### Example 2 (Example data (self-written))

- **Task:** Tune a noisy detection rule without disabling it.
- **Input:** Rule `R-442` fires at threshold 5; 38 alerts in 7 days, 34 caused by service account `svc_backup` at 02:00 UTC.
- **Prompt:**

```text
Review the seven-day false positives for R-442 and propose a threshold or allowlist change.
Draft the Sigma update, test it on the same window, and do not disable the rule.
```

- **Expected result:**

```text
Seven-day review finds 38 R-442 alerts, 34 caused by svc_backup at 02:00 UTC
False positives come from a scheduled backup reading many files in one minute
Recommendation: raise the threshold from 5 to 20 and allowlist svc_backup for the 02:00 window
Sigma draft adds a condition excluding the documented service account and time window
The change is tested against the same 7-day window and drops noise to 4 alerts
Rule stays enabled and no global disable is requested
Ticket SOC-4502 records the evidence and the reviewer approval requirement
```
