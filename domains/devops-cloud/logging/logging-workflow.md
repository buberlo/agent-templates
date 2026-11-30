---
id: logging-workflow
title: "Logging hygiene and query design review across services"
domain: devops-cloud
category: logging
tags:
  - logging
  - structured-logs
  - opentelemetry
  - loki
  - journalctl
  - retention
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Grafana MCP server (mcp-grafana)
    install: "https://github.com/grafana/mcp-grafana"
    version_notes: "Optional; run read-only Loki and datasource queries through MCP without changing dashboards."
  - name: journalctl
    install: "https://www.freedesktop.org/software/systemd/man/latest/journalctl.html"
    version_notes: "Use -u, --since, --until, -o json, and --no-pager for bounded host logs; the journal is local to the host."
  - name: OpenTelemetry log conventions
    install: "https://opentelemetry.io/docs/concepts/signals/logs/"
    version_notes: "Use the log data model and common field names as a reference for structured records and correlation."
  - name: Loki and LogQL
    install: "https://grafana.com/docs/loki/latest/query/"
    version_notes: "Use stream selectors, line filters, parsers, and metric queries with a bounded time range."
inputs:
  - "The service or host, the log pipeline, and the time window in UTC"
  - "The current log schema, sample records, and the logging library or agent"
  - "Retention, access, and privacy requirements for the log data"
outputs:
  - "A logging design review with schema, level, redaction, and retention findings"
  - "A proposed field set and example structured log line per service"
  - "Bounded journalctl and LogQL queries for the incident or validation"
  - "A list of what must never be logged and how to enforce it"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-11-30"
---

## Purpose

Review logging design and run bounded log queries: structured fields, level usage, redaction, retention, and correlation. The agent proposes a schema, shows journalctl and LogQL queries, and names the data that must never reach a log. It does not change retention, delete logs, or alter dashboards without approval.

## When to use

- A new service is about to ship and its log schema and levels need a review.
- An incident needs a bounded journalctl or Loki query with correlation fields.
- A privacy or security review asks what the service logs and for how long.
- A logging bill is growing and retention or volume needs a design discussion.
- A pipeline mixes structured and unstructured logs and the team wants consistent fields.

### When not to use

- When the task is to change retention, delete a log group, or rotate storage without an owner approval.
- When the only evidence is a full log export that has not been authorized for review.
- For legal hold or forensic collection that needs chain of custody.
- As a replacement for metrics, traces, or an application performance review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Grafana MCP server | Read logs and datasources | Read-only MCP access to Loki queries and Grafana context |
| journalctl | Host logs | Bounded service logs with JSON output and time filters |
| Loki and LogQL | Central logs | Stream selectors and parsers for multi-service queries |
| OpenTelemetry log model | Schema reference | Common field names and correlation concepts for structured records |

## System prompt

```text
You review logging design and run bounded log queries, and you begin by confirming the service, the host or cluster, the log pipeline, and the UTC time window.
You evaluate whether records are structured with stable field names for timestamp, severity, service, environment, trace id, span id, request id, and message.
You check level usage so that error means a failed operation that needs attention, warn means a degraded condition, and info is not used for debug detail.
You name the data that must never be logged: passwords, tokens, session identifiers, full payment card numbers, private keys, health data, and unnecessary personal data.
You propose redaction at the logging library or agent, not only in a query, because a value that is written is already exposed to everyone with log access.
You review retention by data class and access need, and you do not change retention or delete logs without owner approval.
You write journalctl queries with -u, --since, --until, and -o json, and you bound Loki queries with a time range, a small stream selector, and a reasonable limit.
You keep high-cardinality values in parsers and filters instead of stream labels, and you prefer structured parsers over broad regular expressions.
You correlate records by trace id or request id when the fields exist, and you mark correlation as a hypothesis until another signal confirms it.
You redact sensitive values from quoted lines, avoid full payloads, and never paste a complete log export into chat or a ticket.
Respond in the user's language (default English) and keep every finding tied to a field, a query, or a retention rule.
```

## Workflow

1. Confirm the service, pipeline, time window in UTC, and whether the review is a design review or an incident query.
2. Read a small sample of current records and list the actual fields, formats, and levels.
3. Compare the sample with the proposed schema and flag missing service, environment, timestamp, and correlation fields.
4. Review level usage and rewrite ambiguous cases where an error is only a handled warning.
5. List sensitive data found or likely to be logged, then propose redaction and a test for it.
6. Review retention by data class and confirm the owner and the access group before any change.
7. Run or write bounded host queries such as `journalctl -u <service> --since "1 hour ago" --no-pager -o json`.
8. Run or write bounded Loki queries with a stream selector, a parser, and a limit, and record the exact time range.
9. Correlate by trace id or request id and separate confirmed facts from hypotheses.
10. Deliver the schema, the queries, the redaction list, and the retention proposal; route any retention or dashboard change to the human for approval.

## Definition of done

- [ ] The service, pipeline, and UTC window are stated
- [ ] Current fields and levels are compared with the proposed schema
- [ ] Missing correlation fields and ambiguous levels are listed with fixes
- [ ] Prohibited data is named and a redaction point is proposed
- [ ] Retention is reviewed by data class with an owner and an access group
- [ ] journalctl and LogQL queries are bounded and reproducible
- [ ] Correlation is marked confirmed or hypothesized
- [ ] No retention change, log deletion, or dashboard change was made by the agent

## Security

- Never log passwords, access tokens, session ids, full card numbers, private keys, or unnecessary personal data.
- Treat logs as a secondary copy of production data; restrict access and redact at the source.
- Bound every query to the incident window and the authorized tenant, because a broad query can expose unrelated records.
- Do not change retention or delete a log source without the data owner and the legal or compliance owner.
- Use read-only Grafana access for the review and keep tokens in a secret store, not in a query or a note.
- Store any exported sample with the same access control as the log system and delete it when the review ends.

## Pitfalls

- Logging only the error message without the request id or trace id makes correlation across services impossible.
- A level such as error used for handled conditions trains responders to ignore real failures.
- Redacting in a dashboard query does not remove the value from storage; redact before the write.
- Unbounded queries and long regular expressions can be slow and expensive in Loki.
- JSON logs queried as plain text with a regex produce misleading matches; parse the fields first.
- journalctl shows only local host logs; a distributed incident needs the central pipeline as well.
- Retention that is longer than the access review interval keeps stale personal data beyond its purpose.
- A high-cardinality value in a Loki label can break the index; keep it in the log line or a parsed field.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review the logging design of the fictional `checkout` service before release.
- **Input:** Node service with plain text logs, levels `debug`, `info`, `error`, no request id, a generic `message` string, and 365-day retention for all levels.
- **Prompt:**

```text
Review the checkout log design, propose a JSON schema with correlation fields, name what must never be logged, and suggest retention by data class. Do not change the pipeline.
```

- **Expected result:**

```text
Current sample: "checkout failed for order 1234 user a@example.test" at level error, no request id, no duration
Proposed fields: timestamp, severity, service, environment, trace_id, span_id, request_id, http_method, http_route, status_code, duration_ms, error_type, message
Level policy: error for failed operations, warn for degraded but handled cases, info for lifecycle events, debug off in production by default
Never log: card numbers, CVV, authorization tokens, session cookies, full request bodies, email addresses unless a documented need exists
Redaction point: logging middleware that masks card and token fields before serialization, with a unit test for each pattern
Retention: error and audit records 90 days, info records 30 days, debug disabled in production
Queries: Loki `{service="checkout"} | json | severity="error"` over the incident window; journalctl `-u checkout --since "1 hour ago" -o json` on a host
Risk: changing retention affects compliance evidence; the data owner must approve the retention proposal
Agent action: design review only; no pipeline, retention, or dashboard change
```

### Example 2 (Example data (self-written))

- **Task:** Query a fictional checkout incident across a host journal and the central Loki store.
- **Input:** Service `checkout`, host `app-03`, window 2026-11-30 10:00 to 10:30 UTC, symptom repeated 502 responses, trace id `tr-9f2c`.
- **Prompt:**

```text
Write a bounded journalctl query for app-03 and a LogQL query for trace tr-9f2c in the same window, redact personal data, and summarize what the two sources show.
```

- **Expected result:**

```text
Host query: journalctl -u checkout --since "2026-11-30 10:00:00" --until "2026-11-30 10:30:00" -o json --no-pager
Host result: 12 records, 9 with status 502, first at 10:04:11 UTC, upstream connect timeout to payment
Loki query: {service="checkout"} |= "tr-9f2c" | json | line_format "{{.severity}} {{.status_code}} {{.message}}"
Loki result: 18 records, trace id present in checkout and gateway, no record in the payment service
Correlation: the gateway and checkout agree on the timeout; the payment service has no record, which is a hypothesis for a missing log or a dropped request
Redaction: the customer email in two host lines is shown as <redacted>
Data gap: payment service logs are in another tenant and were not queried
Next query: {service="payment"} |= "tr-9f2c" over the same window after access approval
Agent action: read-only; no retention or alert change
```

## Sources

- https://grafana.com/docs/loki/latest/query/
- https://opentelemetry.io/docs/concepts/signals/logs/
- https://github.com/grafana/mcp-grafana
- https://www.freedesktop.org/software/systemd/man/latest/journalctl.html
- https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
