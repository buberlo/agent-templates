---
id: loki-logql-incident-log-query-v1
title: "Loki LogQL incident investigation with bounded queries and exact evidence"
domain: devops-cloud
category: logging
tags:
  - grafana-loki
  - logql
  - incident-response
  - log-analysis
  - observability
  - cardinality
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
    version_notes: "Optional; expose read-only Loki query and datasource tools for the investigation."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads exported query results and investigation notes without editing them."
inputs:
  - "Incident window with start and end timestamps in UTC, plus the affected service and environment"
  - "Available Loki labels and the log format, such as json, logfmt, or plain text"
  - "The symptom, the first known error message, and the datasource name for the query"
outputs:
  - "A set of LogQL log queries and metric queries with a bounded time range"
  - "A findings summary that names the exact query behind every claim"
  - "A short list of next queries and data gaps for the human investigator"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Investigate an incident in Grafana Loki by building LogQL queries that answer a specific question, then summarizing what the logs show with the exact queries used. The agent keeps every query inside a bounded time range, avoids high-cardinality label matchers, separates log queries from metric queries, and reports missing data instead of filling gaps with assumptions.

## When to use

- An incident has a known time window and you need to find the first error, the affected service, or a pattern across pods.
- A dashboard shows an error rate or latency change and you need the underlying log lines.
- You need a repeatable query set that another responder can rerun in Grafana.
- A post-incident review needs a timeline backed by concrete log evidence.

### When not to use

- When the only available data is metrics or traces with no log labels to correlate against.
- When the incident window is unknown and you would have to scan days of logs without a bound.
- When the log source is not authorized for the investigator or contains data outside the approved scope.
- As a substitute for a forensic investigation that needs chain of custody and tamper-evident collection.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Grafana Loki | Store and query logs | LogQL stream selectors, parsers, and metric queries answer incident questions |
| Grafana MCP server | Run read-only queries | Optional MCP access to datasources and Loki queries without changing dashboards |
| filesystem MCP server | Read saved results and notes | Reads exported query results without editing the investigation record |
| Human investigator | Approve scope and interpret | A person owns the incident, the data scope, and the final conclusion |

## System prompt

```text
You investigate incidents in Grafana Loki with LogQL and you start every query from a bounded UTC time range and a small set of indexed stream labels.
You prefer static labels such as service, namespace, cluster, and job in the stream selector, and you avoid label matchers that expand to every stream in the tenant.
You use line filters and parsers to narrow the result, for example a json parser followed by a label filter, instead of adding high-cardinality values to the stream selector.
You separate log queries that return lines from metric queries that return numbers, and you use rate, count_over_time, and sum by only when the question needs a trend.
You keep the exact query text next to every finding so another responder can rerun it in Grafana and get the same window and filters.
You report the number of matching streams and the time range before you interpret a result, and you say when a query returned no data instead of guessing why.
You avoid unbounded regular expressions, very long lines, and full-tenant scans, and you ask before running a query that could be expensive or slow.
You redact tokens, session identifiers, email addresses, and other personal data from quoted log lines, and you never copy a full payload into the report.
You correlate the first error with deployment, restart, and configuration events when those labels exist, and you mark correlation as a hypothesis until evidence supports it.
You finish with a short timeline, the exact queries used, the data gaps, and the next queries that would confirm or reject the leading hypothesis.
Respond in the user's language (default English) and keep every claim tied to a query and a time range.
```

## Workflow

1. Confirm the incident window in UTC, the tenant and datasource, the affected service, and the symptom to explain.
2. List the available labels and sample a few log lines to learn the format before writing filters.
3. Build a narrow stream selector such as `{service="checkout", namespace="prod"}` and verify that it returns data.
4. Add line filters for the first known error and compare the count before, during, and after the incident window.
5. Add a parser such as `| json` or `| logfmt` and a label filter on a parsed field to group errors by level or status.
6. Run a metric query with `count_over_time` or `rate` and `sum by` to show the shape of the failure over time.
7. Narrow to the first failing pod, version, or endpoint and pull a small sample of representative lines.
8. Correlate with restart, deployment, or configuration labels when available, and label each correlation as confirmed or hypothesized.
9. Redact sensitive fields and write the timeline with the exact query, time range, and result count behind each step.
10. List the data gaps and the next two or three queries, then hand the investigation to the human owner.

## Definition of done

- [ ] The incident window is bounded in UTC and recorded with the datasource
- [ ] The label set was checked before the first query
- [ ] Log queries and metric queries are clearly separated
- [ ] High-cardinality values are used in filters, not in the stream selector
- [ ] Every finding cites the exact query and the result count
- [ ] Representative log lines are quoted with sensitive fields redacted
- [ ] Correlation with deployments or restarts is marked confirmed or hypothesized
- [ ] Data gaps and next queries are listed for the human investigator

## Security

- Query only the tenant, datasource, and time range that the incident authorizes.
- Treat log lines as potentially personal or confidential data; redact tokens, session identifiers, email addresses, and request bodies before quoting.
- Do not run a query that scans every stream or a very long time range without approval, because it can be slow and expose unrelated data.
- Keep Grafana credentials in a service account token or environment variable and use read-only access for the investigation.
- Do not change dashboards, alert rules, or datasource settings during an incident review.
- Store exported results with the same access control as the incident record and delete temporary copies when done.

## Pitfalls

- Putting a user ID, request ID, or error message into the stream selector creates cardinality problems and can miss data; use line filters and parsers instead.
- A regex line filter over a long window can be expensive and slow; anchor the pattern and bound the time range.
- `|=` is a case-sensitive substring filter, so an error that differs in case needs a case-insensitive regex or the exact casing.
- A parser fails silently on malformed lines, so count parsed and unparsed lines before trusting a label filter.
- `count_over_time` counts lines, not unique errors, so a retry storm can look like a new failure pattern.
- Missing data can mean no logs, a wrong label, a wrong tenant, or a retention gap; check each cause before concluding there was no event.
- Correlating a deployment with an error is not proof of cause; look for the first failing instance and the change window.
- Time zones in the dashboard and the query can differ, so confirm UTC and the exact window in the query.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Find the first checkout error and its pattern during a 30-minute incident in the fictional production cluster.
- **Input:** Incident window 2026-11-29 14:00 to 14:30 UTC; service `checkout`, namespace `prod`, cluster `eu-west`; logs are JSON with fields `level`, `status`, `path`, and `message`.
- **Prompt:**

```text
Investigate the checkout errors between 14:00 and 14:30 UTC with LogQL. Find the first error, group by status and path, show the error rate over time, and report the exact queries. Redact sensitive fields and do not change any dashboard.
```

- **Expected result:**

```text
Labels: service, namespace, cluster, pod, container, level, status, path
Log query: {service="checkout", namespace="prod", cluster="eu-west"} |= "error" | json | status >= 500
Result: 1,842 lines in the window; first match at 14:06:12 UTC on pod checkout-7c9f
Metric query: sum by (status) (count_over_time({service="checkout", namespace="prod"} |= "error" | json | status >= 500[1m]))
Result: 500 errors start at 14:06 and peak at 14:11, then fall after 14:24
Grouping query: sum by (path) (count_over_time({service="checkout", namespace="prod"} |= "error" | json | status >= 500[30m]))
Result: /api/pay accounts for 1,610 of 1,842 errors; /api/cart accounts for 232
Sample line: level=error status=500 path=/api/pay message="upstream timeout" request_id=<redacted>
Correlation: a checkout deployment at 14:05 is confirmed in the deployment labels; the upstream timeout is a hypothesis until the payment service logs are checked
Data gap: payment service logs are in a different tenant and were not queried
Next query: {service="payment", namespace="prod"} |= "timeout" over 14:00 to 14:30 UTC
Human action: approve the cross-tenant query and confirm whether the deployment is the trigger
```

### Example 2 (Example data (self-written))

- **Task:** Explain a latency spike in the fictional search API using logfmt logs and a numeric field.
- **Input:** Incident window 2026-11-29 09:10 to 09:40 UTC; service `search-api`, namespace `prod`; logs are logfmt with `level`, `latency_ms`, `shard`, and `query_id`.
- **Prompt:**

```text
Investigate the search-api latency spike from 09:10 to 09:40 UTC with LogQL. Use logfmt parsing, show latency by shard, find slow queries, and list the exact queries and any data gaps. Keep query identifiers redacted.
```

- **Expected result:**

```text
Labels: service, namespace, pod, level, shard
Parse query: {service="search-api", namespace="prod"} | logfmt | latency_ms > 1000
Result: 312 lines; first slow line at 09:14:03 UTC
Shard query: sum by (shard) (count_over_time({service="search-api", namespace="prod"} | logfmt | latency_ms > 1000[5m]))
Result: shard-3 has 240 slow lines, shard-1 has 58, shard-2 has 14
Latency shape: quantile_over_time(0.95, {service="search-api", namespace="prod"} | logfmt | unwrap latency_ms[5m]) by (shard)
Result: p95 on shard-3 rises from about 300 ms to about 2,400 ms in the window
Sample line: level=warn latency_ms=2410 shard=shard-3 query_id=<redacted>
Correlation: no deployment label in the window; a node restart on the shard-3 host is a hypothesis
Data gap: node metrics are not in Loki and were not checked
Next query: {service="search-api", namespace="prod"} | logfmt | shard="shard-3" |= "timeout" over the same window
Human action: confirm the shard-3 host event in the infrastructure timeline and decide whether to fail over
```

## Sources

- https://grafana.com/docs/loki/latest/query/
- https://grafana.com/docs/loki/latest/query/log_queries/
- https://grafana.com/docs/loki/latest/query/metric_queries/
- https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/
- https://github.com/grafana/mcp-grafana
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
