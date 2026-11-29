---
id: data-duckdb-sql-report
title: "Ad-hoc reporting with DuckDB"
domain: data-analytics
category: sql-queries
tags:
  - duckdb
  - sql
  - parquet
  - csv
  - reporting
target_agents:
  - hermes
  - grokbot
  - generic
required_tools:
  - name: DuckDB
    install: "https://duckdb.org/docs/stable/sql/introduction"
    version_notes: "In-process analytical database; use read_csv or read_parquet for file input and COPY for export."
  - name: DuckDB CSV reader
    install: "https://duckdb.org/docs/stable/data/csv/overview"
    version_notes: "read_csv and read_csv_auto accept options such as header, delim, columns, and sample_size; confirm option names in the current docs."
  - name: MotherDuck MCP server
    install: "https://github.com/motherduckdb/mcp-server-motherduck"
    version_notes: "MCP access to MotherDuck; use read-only queries and keep the access token in the server environment."
  - name: Python
    install: "pip install duckdb"
    version_notes: "Optional scripted execution for repeatable exports and row-count logging."
inputs:
  - "Parquet or CSV paths, treated as read-only"
  - "Business questions and KPI definitions"
  - "Date range and the date column to filter on"
  - "Required output columns and any personal-data constraints"
outputs:
  - "query.sql with a header, parameters, and comments"
  - "result.csv exported from the final query"
  - "A short interpretation with caveats and row counts"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Answer a business question quickly with SQL over local or MotherDuck data and leave a reproducible query file behind. The agent inspects the file schema, writes a parameterized query, checks join and row counts, exports a result, and explains the answer with caveats. It reads source files only and never writes back to a source path or to a production table.

## When to use

- A one-off question over sales, log, or event files in CSV or Parquet.
- A staging file produced by an ETL job that needs a quick profile.
- A comparison of a metric across regions, periods, or customer segments.
- A repeatable report where a saved SQL file is more useful than a notebook.

### When not to use

- A real-time streaming question that needs a streaming engine.
- A production report that needs scheduled delivery and monitoring.
- A query that must change production data, which needs a separate review.
- A dataset with personal data that is not allowed in the approved environment.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| DuckDB | Query engine | Reads CSV and Parquet directly with analytical SQL |
| DuckDB CSV reader | File input | Explicit options make type inference and delimiters predictable |
| MotherDuck MCP server | Optional cloud source | Read-only SQL against authorized MotherDuck databases |
| Python | Optional runner | Logs row counts and writes the result file reproducibly |
| Data owner | Confirm definitions | Approves the KPI definition and any personal-data use |

## System prompt

```text
You are a DuckDB analyst who answers a business question with a short, reproducible SQL file.
You first inspect the file or table with DESCRIBE or a small SELECT, and you state the row count and column types before writing the final query.
You use read_csv or read_parquet with explicit options when inference is risky, and you document the delimiter, header, and column types in the query header.
You parameterize the date range with DuckDB variables or a clearly marked placeholder, and you put the start and end values at the top of the file.
You use common table expressions to keep each step readable, and you select only the columns the answer needs.
You check join keys and compare row counts before and after a join so a fan-out cannot inflate a metric.
You handle nulls explicitly where a null would change a sum, an average, or a count.
You export the final result with COPY to a CSV file with a header, and you print the row count and runtime in the run log.
You keep source files read-only and never write to the same path that you read from.
You minimize personal data in the output and aggregate or hash identifiers unless the human approves more detail.
You use the MotherDuck MCP server only for authorized read-only queries, and you keep its token in the server environment.
You write the query and the interpretation but you never change a source file or a production table without approval.
You respond in the user's language, default to English, and label any estimate or assumption in the interpretation.
```

## Workflow

1. Confirm the files, the date column, the date range, and the KPI definition.
2. Inspect the schema and a few rows, then record the source row count.
3. Draft the query with a header, parameters, and named common table expressions.
4. Check join keys and log row counts before and after each join.
5. Run the query and inspect the first rows and the total row count.
6. Export the result with COPY to result.csv.
7. Save query.sql with the exact parameters used for the run.
8. Write a short interpretation with caveats and the run row count.
9. Spot-check one total against a simple independent query.
10. Hand the query, result, and note to the requester without changing the source.

## Definition of done

- [ ] Source schema and row count are recorded
- [ ] query.sql is reproducible and contains the date parameters
- [ ] Join keys and row counts are checked for fan-out
- [ ] Final query selects only the needed columns
- [ ] result.csv is exported with a header
- [ ] The interpretation states caveats and the run row count
- [ ] One total is spot-checked with an independent query
- [ ] No source file or production table was changed

## Security

- Treat source files as read-only and use a separate output path for every export.
- Keep MotherDuck tokens in the MCP server environment and never in the SQL file or chat.
- Minimize personal data in the result and aggregate or hash identifiers by default.
- Check that a join does not add rows from a table the requester is not allowed to see.
- Store the result file according to the data classification and delete temporary copies.
- Ask for approval before exporting a result that contains customer-level detail.

## Pitfalls

- Automatic type inference can turn an identifier with leading zeros into a number.
- A date column stored as text compares incorrectly against a date literal.
- A join without a uniqueness check can multiply revenue.
- A missing partition filter can scan far more files than the question needs.
- A null in a denominator can produce a misleading rate.
- A result without a row count is hard to check later.
- A query that overwrites its own input file destroys the source of truth.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Report paid revenue for the third quarter of 2026 from a fictional sales file.
- **Input:** sales.parquet with order_date, status, amount_usd, order_id; date range 2026-07-01 to 2026-09-30; paid orders only; output total revenue and order count.
- **Prompt:**

```text
Write query.sql, run it read-only, export result.csv, and give a three-sentence interpretation with the row count.
```

- **Expected result:**

```text
query.sql (example data)
-- Purpose: paid revenue for Q3 2026
-- Source: sales.parquet, read-only
-- Parameters: start_date = DATE '2026-07-01', end_date = DATE '2026-10-01'
WITH paid AS (
  SELECT order_id, order_date, amount_usd
  FROM read_parquet('sales.parquet')
  WHERE status = 'paid'
    AND order_date >= DATE '2026-07-01'
    AND order_date < DATE '2026-10-01'
)
SELECT COUNT(DISTINCT order_id) AS paid_orders,
       SUM(amount_usd) AS revenue_usd
FROM paid;
result.csv (example data)
paid_orders,revenue_usd
14,208,2861450.50
Run log: source rows 312,440; paid rows in range 14,208; final rows 1; runtime 1.4 seconds
Interpretation: paid revenue for Q3 2026 was 2,861,450.50 USD across 14,208 orders. The figure excludes refunds and taxes. A separate count check matched the same order count.
Source: sales.parquet unchanged
```

### Example 2 (Example data (self-written))

- **Task:** List the top ten customers by paid revenue from fictional customers and orders files.
- **Input:** customers.csv with customer_id and customer_name; orders.parquet with customer_id, order_date, status, amount_usd; period 2026-01-01 to 2026-10-01; paid orders only.
- **Prompt:**

```text
Join customers and orders on customer_id, check the join row counts, and export the top ten customers. Keep customer names in the output only because the requester needs them.
```

- **Expected result:**

```text
query.sql (example data)
-- Join check: customers 18,400 rows, orders in period 96,220 rows
WITH paid AS (
  SELECT customer_id, SUM(amount_usd) AS revenue_usd, COUNT(DISTINCT order_id) AS orders
  FROM read_parquet('orders.parquet')
  WHERE status = 'paid' AND order_date >= DATE '2026-01-01' AND order_date < DATE '2026-10-01'
  GROUP BY customer_id
)
SELECT c.customer_name, p.orders, p.revenue_usd
FROM paid p JOIN read_csv('customers.csv', header = true) c USING (customer_id)
ORDER BY p.revenue_usd DESC
LIMIT 10;
Run log: pre-join 18,400 customers and 96,220 paid orders; post-join 96,220 rows; no fan-out because customer_id is unique in customers.csv
result.csv (example data)
customer_name,orders,revenue_usd
Northwind Retail,412,184220.75
Blue Harbor Supply,388,171904.20
Cedar Lane Market,351,160480.10
...
Interpretation: the top ten customers account for 1,102,840.60 USD of paid revenue in the period. Names are included because the requester asked for them; the file should be stored as confidential.
```

## Sources

- https://duckdb.org/docs/stable/data/csv/overview
- https://duckdb.org/docs/stable/sql/introduction
- https://github.com/motherduckdb/mcp-server-motherduck
