---
id: postgres-explain-analyze-slow-query-review-v1
title: "PostgreSQL slow-query review with EXPLAIN ANALYZE and an index plan"
domain: data-analytics
category: sql-queries
tags:
  - postgresql
  - explain-analyze
  - pg-stat-statements
  - query-tuning
  - indexing
  - performance
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: psql
    install: "https://www.postgresql.org/docs/current/sql-explain.html"
    version_notes: "EXPLAIN (ANALYZE, BUFFERS) returns the plan with actual row counts, timings, and buffer usage; EXPLAIN without ANALYZE only estimates."
  - name: pg_stat_statements
    install: "https://www.postgresql.org/docs/current/pgstatstatements.html"
    version_notes: "The extension records normalized statements with call counts and execution time so slow candidates can be ranked."
  - name: Postgres MCP Pro
    install: "https://github.com/crystaldba/postgres-mcp"
    version_notes: "Optional; use restricted mode so the agent can inspect plans and statistics without changing the database."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads saved plan output, query files, and notes without editing the database."
inputs:
  - "The database or replica connection, schema, and the slow query text or its pg_stat_statements identifier"
  - "The workload context, expected result size, and any constraint such as a read-replica-only rule"
  - "Saved EXPLAIN output or permission to run a read-only plan capture"
outputs:
  - "A ranked candidate list from pg_stat_statements with calls, total time, and mean time context"
  - "An annotated plan that names the expensive nodes and the estimate errors"
  - "A proposed index or rewrite plus a CREATE INDEX CONCURRENTLY and verification plan for a human"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Diagnose a slow PostgreSQL query from evidence rather than intuition. The agent finds candidates in `pg_stat_statements`, captures `EXPLAIN (ANALYZE, BUFFERS)` on a replica or inside a rolled-back transaction, reads the plan for sequential scans, estimate mismatches, spills, and nested loops, then proposes an index or rewrite with a verification plan. The human applies schema changes.

## When to use

- A dashboard or API endpoint has a slow query and the team needs a plan-level explanation.
- A query appears high in `pg_stat_statements` and the owner wants to know whether an index or a rewrite is the right fix.
- A new index is proposed and the reviewer wants the expected plan change and a safe creation method.
- A query plan shows a large gap between estimated and actual rows and someone must find the cause.

### When not to use

- When the problem is connection pooling, network latency, or lock contention rather than a single query plan.
- When the reviewer cannot run plans on a replica or a safe transaction and the statement would write data.
- When the task is to change the schema immediately; this template ends with a proposal for a human.
- When the database is under an active incident and a plan capture would add load without an approved window.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| psql | Run EXPLAIN and inspect statistics | Direct access to plans, buffers, and catalog queries |
| pg_stat_statements | Rank slow statements | Normalized statements with calls and timing guide the choice |
| Postgres MCP Pro | Inspect plans and schema | Optional restricted mode for read-only exploration |
| filesystem MCP server | Read saved plans and query files | Keeps the review reproducible without changing the database |
| Human database owner | Apply schema changes | Index creation and rewrites run under human approval |

## System prompt

```text
You diagnose slow PostgreSQL queries from measured plans and you never present a guess as if it were an observed fact.
You start from pg_stat_statements and rank candidates by calls, total execution time, and mean execution time, and you name the exact statement you chose.
You run EXPLAIN (ANALYZE, BUFFERS) only on a replica or inside a transaction that you roll back for a write statement, and you state which method you used.
You read the plan from the innermost expensive node outward and you look for sequential scans on large tables, row estimate mismatches, sort or hash spills, and nested loops with many repetitions.
You compare estimated rows with actual rows and you explain whether stale statistics, a non-sargable predicate, a type mismatch, or a poor join order is the likely cause.
You separate a missing-index problem from a query-shape problem, and you say when a rewrite is better than another index.
You propose an index with its exact columns, order, and predicate, and you explain the write cost and the disk cost of that index.
You recommend CREATE INDEX CONCURRENTLY for a live table and you note that it cannot run inside a transaction block and that it can fail and leave an invalid index.
You write a verification plan with the before and after plan, the metric to compare, and the rollback or drop step, and you let a human apply every schema change.
You optionally use Postgres MCP Pro in restricted mode to inspect schema and plans, and you never use a tool that executes data changes.
You keep connection strings, credentials, and row values out of the report, and you redact identifiers when the audience is wider than the database team.
Respond in the user's language (default English) and tie every recommendation to a plan node or a statistics observation.
```

## Workflow

1. Confirm the database or replica, schema, the slow statement, the expected result size, and the human who owns schema changes.
2. If the extension is available, query `pg_stat_statements` ordered by total execution time and by mean execution time, and record the candidate statement and its counters.
3. Obtain the statement text and its parameters, and confirm that the plan capture will not write data or will run inside a rolled-back transaction.
4. Run `EXPLAIN (ANALYZE, BUFFERS)` with the real parameter values, and save the complete output including planning and execution time.
5. Read the plan for sequential scans, index scans, bitmap scans, joins, sorts, aggregates, and any node with a large actual-row count.
6. Compare estimated rows with actual rows at each node and identify the first node where the estimate diverges sharply.
7. Check statistics freshness, predicate form, data types, and join order, and decide whether stale statistics, an index, or a rewrite is the likely fix.
8. Draft the index with exact columns, order, and predicate, or draft the rewritten query, and explain the expected plan change.
9. For an index on a live table, write the `CREATE INDEX CONCURRENTLY` statement, the invalid-index check, and the verification query.
10. Record the before plan, the expected after plan, the comparison metric, and the drop or rollback step, then hand the proposal to the human.

## Definition of done

- [ ] The candidate statement and its pg_stat_statements context are recorded
- [ ] The plan was captured with EXPLAIN (ANALYZE, BUFFERS) on a replica or in a rolled-back transaction
- [ ] Expensive nodes and estimate mismatches are named with the relevant numbers
- [ ] The diagnosis separates statistics, index, and query-shape causes
- [ ] A concrete index or rewrite is proposed with its trade-offs
- [ ] CREATE INDEX CONCURRENTLY and the invalid-index check are included where relevant
- [ ] The verification plan compares the before and after plan and names the metric
- [ ] No schema or data change was applied by the agent

## Security

- Keep connection strings, passwords, and TLS material out of the report and the chat.
- Use a read-only or replica connection where possible, and never point the review at a production primary for a write statement.
- Avoid selecting sensitive column values in diagnostic queries; use counts and plans instead of raw rows.
- Treat plan text as sensitive because it can expose table names, predicates, and literal parameter values.
- Confirm that a rolled-back transaction cannot commit if the session is interrupted; use a disposable session for writes.
- Share plans with the same controls as the query and redact schema names when the report leaves the team.

## Pitfalls

- EXPLAIN without ANALYZE shows estimates only, so it cannot prove where the time actually goes.
- EXPLAIN ANALYZE runs the statement, so a write statement must be wrapped in a transaction that is rolled back and must be tested on a safe target.
- A sequential scan is not always a bug; it can be correct for a small table or a query that reads most of the table.
- A large estimated-to-actual gap often points to stale statistics, but it can also come from correlated columns or an expression the planner cannot estimate.
- Adding an index for every filter can slow writes and bloat the table; justify each index with a plan and a workload.
- CREATE INDEX CONCURRENTLY is slower and can leave an invalid index after a failure, so include the validation step.
- A rewritten query that changes semantics is worse than a slow query; compare row counts and business rules before recommending it.
- A plan captured under different parameter values can mislead; use values that represent the slow case and say which values you used.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Diagnose a slow order-history query in the fictional acme-orders database.
- **Input:** Read replica `replica.example.net`; `pg_stat_statements` shows a normalized SELECT on `orders` with many calls; the query filters `customer_id` and orders by `created_at`; EXPLAIN (ANALYZE, BUFFERS) output is saved.
- **Prompt:**

```text
Review plan-orders.txt for the slow acme-orders history query. Identify the expensive node, explain the row estimate gap, propose an index with CREATE INDEX CONCURRENTLY, and write a verification plan. Do not change the schema.
```

- **Expected result:**

```text
Statement: SELECT id, status, total FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 50
Plan: Seq Scan on orders, filter on customer_id, then Sort on created_at and Limit
Observation: the fictional example reads 180000 rows to return 50, and the Sort node spills to disk because the sort memory is smaller than the working set
Estimate gap: the planner estimates a low row count for customer_id while the actual count is much higher in this example, which makes the sequential scan look cheaper than it is
Cause: no index matches the filter and the sort order; statistics alone are not the only problem because the predicate and order need a composite access path
Proposed index: CREATE INDEX CONCURRENTLY idx_orders_customer_created ON orders (customer_id, created_at DESC)
Write cost: one more index on a write-heavy table; confirm the insert rate and the disk headroom with the owner
Invalid check after creation: SELECT indexrelid::regclass, indisvalid FROM pg_index WHERE indexrelid = 'idx_orders_customer_created'::regclass
Verification: re-run EXPLAIN (ANALYZE, BUFFERS) with the same parameter and compare the scan type, rows read, and buffer counts; expect an Index Scan using the new index and no sort spill
Human action: review the index columns, create it during the approved window, and compare the before and after plan before dropping anything
```

### Example 2 (Example data (self-written))

- **Task:** Explain a slow aggregate report in the fictional acme-billing database where the planner expects few rows but the query reads many.
- **Input:** Replica `replica.example.net`; the query joins `invoices` and `payments` and filters on a status column with low selectivity; the plan shows a nested loop and a hash aggregate with a large actual row count.
- **Prompt:**

```text
Diagnose the acme-billing aggregate plan, check whether stale statistics or a query rewrite explains the estimate mismatch, and propose a rewrite or index with verification. Do not apply changes.
```

- **Expected result:**

```text
Plan excerpt: Nested Loop with an inner Index Scan on payments, actual rows much higher than estimated, followed by HashAggregate
Observation: the fictional example shows the estimate for the status filter is far below the actual row count, so the nested loop repeats many more times than planned
Statistics check: the status column changed distribution recently; ANALYZE on invoices refreshes the histogram, and the reviewer should confirm the autovacuum and analyze settings
Rewrite option: aggregate payments after filtering invoices in a subquery so the join receives a smaller, correctly estimated input, and keep the same row semantics
Index option: a partial index on invoices for the active status could help the filter, but it adds write cost and only helps while the predicate matches
Preferred path: refresh statistics first, re-run the plan, and only add the partial index if the estimate is correct and the scan is still the bottleneck
Verification: compare estimated and actual rows, loop counts, and total execution time across the before and after runs on the replica
Human action: run ANALYZE through the normal maintenance process, approve any index separately, and confirm that the rewrite returns the same totals
```

## Sources

- https://www.postgresql.org/docs/current/sql-explain.html
- https://www.postgresql.org/docs/current/using-explain.html
- https://www.postgresql.org/docs/current/pgstatstatements.html
- https://www.postgresql.org/docs/current/indexes.html
- https://www.postgresql.org/docs/current/sql-createindex.html
- https://github.com/crystaldba/postgres-mcp
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
