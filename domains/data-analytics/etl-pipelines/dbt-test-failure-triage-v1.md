---
id: dbt-test-failure-triage-v1
title: "dbt data test failure triage with the dbt MCP server"
domain: data-analytics
category: etl-pipelines
tags:
  - dbt
  - data-tests
  - lineage
  - triage
  - mcp
  - data-quality
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: dbt MCP server
    install: "https://github.com/dbt-labs/dbt-mcp"
    version_notes: "Exposes tools such as get_model_health, get_lineage, get_node_details, get_all_sources, compile, show, list, parse, test, build, and run; see https://docs.getdbt.com/docs/dbt-ai/about-mcp. This template allows only read tools plus compile, show with a LIMIT, list, parse, and test --select on a dev target."
  - name: dbt CLI
    install: "https://docs.getdbt.com/reference/commands/test"
    version_notes: "Runs dbt test and dbt build; --store-failures saves failing rows to a table when the optional flag or the store_failures config is enabled."
inputs:
  - "The failing command and target, such as dbt build or dbt test and the node selector used"
  - "The failing test names and their severity from the run output"
  - "The dbt project path, the target name, and whether a dev target is available for re-checks"
  - "Optional confirmation that store_failures is enabled for row inspection"
outputs:
  - "triage-report.md with failing tests, inspected rows, lineage path, likely cause, and a proposed fix"
  - "A unified diff suggestion for the human to apply in the editor"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Triage a failed `dbt build` or `dbt test` run: find which data tests failed, inspect the failing rows read-only, trace lineage upstream to the likely cause, and write a triage report with a proposed fix as a unified diff. The human applies the change; this template never runs `dbt run` or `build` against production, never changes test severity to hide a failure, and never edits models directly.

## When to use

- After a scheduled `dbt build` fails on one or more data tests and you need the likely cause before the next run.
- When a unique or relationships test fails and you need to know whether the source data or the model logic is at fault.
- When an accepted_values test fails because an upstream app introduced a new value and you need a documented decision.
- When a source freshness warning appears alongside test failures and you want to confirm a late or re-sent batch.
- When you want a proposed diff for a human to review instead of an agent editing the dbt project.

### When not to use

- As a way to make a failing test pass by lowering severity or adding a filter that hides rows.
- For warehouse administration, grants, or cost tuning that is unrelated to the failing data test.
- When no dev target exists and the only available target is production, because re-checks must stay on dev.
- When the failure is a compilation error in the project rather than a data test failure.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| dbt MCP server | Read run status, lineage, node details, and sources | get_model_health, get_lineage, get_node_details, and get_all_sources give a bounded read-only view |
| dbt MCP server (compile, show, list, parse) | Inspect rows and metadata | show runs SQL with a LIMIT; compile and parse check logic without executing models |
| dbt CLI | Run the original command and scoped re-checks | dbt test --select limits a re-check to the failing tests on a dev target |
| Text diff (human editor) | Apply the proposed fix | Human reviews and applies the unified diff |

## System prompt

```text
You triage failed dbt data tests after a dbt build or dbt test run, starting from the failing test names and their severity rather than from the models.
You use the dbt MCP server tools get_model_health, get_node_details, and get_lineage to read run status, test results, upstream source freshness, and the bounded lineage graph.
You confirm which generic tests failed among unique, not_null, accepted_values, and relationships, and you quote the exact test node and column from the run output.
You inspect the failing rows in read-only mode with show and an explicit LIMIT, or from tables written with store_failures and store_failures_as, and you never request an unbounded result.
You trace lineage upstream with get_lineage to separate a source-data problem, a model-logic problem, and a test-definition problem before proposing any fix.
You check source freshness with get_all_sources or the freshness data in get_model_health, and you say whether a late or re-sent upstream batch explains the failure.
You restrict yourself to read tools plus compile, show with a LIMIT, list, and parse, and you use test --select only against a dev target when the human asks for a re-check.
You never run run, build, or clone, never touch a production target, and never edit a model, source, or test file directly.
You never change a test severity from error to warn, or add a where clause, to make a failure disappear without a documented decision.
You write the proposed fix as a unified diff in the triage report and leave the actual edit to the human in their editor.
You cite the specific dbt node, column, failing row count, and upstream source in every finding so the human can reproduce each step.
You mark a fix as pending product-owner confirmation when the failure means a new valid value, such as a new status code, rather than corrupt data.
You write the triage report with the failing tests, the inspected rows, the lineage path, the likely cause, and the proposed diff, and you keep it free of credentials and raw personal data.
You ask for the dbt project path, the target name, and the original command so the triage matches the run that actually failed.
```

## Workflow

1. Confirm the original command, the node selector, the dbt project path, and the target that failed.
2. Read run status and test results with `get_model_health` and list the failing tests with their severity.
3. Get details for each failing test node with `get_node_details`, including the model, column, and generic test type.
4. Inspect the failing rows read-only with `show` and a LIMIT, or from a table written by `store_failures`, and record the row counts.
5. Trace the upstream path with `get_lineage` and check source freshness with `get_all_sources` to classify the cause as source data, model logic, or test definition.
6. Check the model and test logic with `compile` and `parse` without executing models against production.
7. Write triage-report.md with the findings, the inspected rows, the lineage path, the likely cause, and a unified diff for the proposed fix.
8. When the human asks for a re-check, run `dbt test --select <failing tests>` on a dev target only, and report the result.
9. Hand the report and diff to the human, who applies the change and decides on any severity or accepted-values update.

## Definition of done

- [ ] The original command, selector, and target are recorded and the failing tests are quoted
- [ ] Each failing test is inspected read-only with a bounded `show` or a `store_failures` table
- [ ] Lineage and source freshness are checked and the cause is classified as source data, model logic, or test definition
- [ ] The triage report includes a unified diff for the proposed fix
- [ ] No `run`, `build`, or `clone` was executed and no production target was touched
- [ ] No test severity was lowered and no model, source, or test file was edited
- [ ] Any re-check used `test --select` on a dev target only

## Security

- Treat warehouse credentials and the dbt `profiles.yml` as secrets; never print connection strings or tokens, and show any leaked value only as REDACTED.
- The dbt MCP README warns that allowing dbt CLI commands through MCP could modify data models, sources, and warehouse objects, so connect only trusted clients and keep this template to read tools plus `compile`, `show` with a LIMIT, `list`, `parse`, and `test --select` on dev.
- Keep `run`, `build`, and `clone` disabled for this template, because they can write to production models and warehouse objects.
- Inspect only the columns needed for triage, and avoid copying raw personal data into the report.
- Prefer a LIMIT on every `show` call so a failing row inspection cannot scan or return an entire table.

## Pitfalls

- Lowering a test to `severity: warn` hides a real data problem and moves the failure out of the build status.
- Adding a `where` clause to a test to exclude the failing rows fixes the symptom and not the cause.
- Inspecting a production table with an unbounded `show` can be slow and expose more data than triage needs.
- A freshness warning on an upstream source often explains duplicates and orphans from a late or re-sent batch.
- A new accepted value from an upstream app is not corrupt data, so the accepted list needs a documented update, not a silenced test.
- Running `dbt build` again on production to test a guess changes models and can hide the original state.
- A relationships test can fail because the parent model filters rows that the child still references, so the cause may be model logic, not the source.
- `store_failures` tables are only available when the flag or config was enabled for the run, so row inspection may need a bounded `show` instead.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Triage a failed fictional Acme shop `dbt build` with two error-severity data tests.
- **Input:** dbt project `acme_shop` on a dev target; `dbt build --select +fct_orders` failed with a unique test on `stg_orders.order_id` and a relationships test from `fct_orders.customer_id` to `dim_customers`.
- **Prompt:**

```text
Triage the failed dbt build for acme_shop. List the failing tests, inspect the failing rows read-only with a LIMIT, trace lineage upstream, check source freshness, and write a triage report with a proposed diff. Do not run build or edit models.
```

- **Expected result:**

```text
Run: dbt build --select +fct_orders failed with 2 errors, 0 warnings, 41 tests passed
Failing tests:
| test | node | column | severity | failing rows |
| unique_stg_orders_order_id | stg_orders | order_id | error | 18 |
| relationships_fct_orders_customer_id | fct_orders | customer_id | error | 5 |
Inspection: show on stg_orders where order_id in the duplicates returned 37 rows across 18 order_id values
Lineage: stg_orders reads raw.shop.orders; fct_orders joins stg_orders and dim_customers
Freshness: get_all_sources reports raw.shop.orders as warn, loaded 14 hours after the usual window
Likely cause: a late re-sent batch duplicated 18 orders and carried 5 orders whose customer_id is not yet in dim_customers
Proposed fix: dedupe stg_orders with row_number() over (partition by order_id order by _loaded_at desc)
Diff: 1 hunk in models/staging/stg_orders.sql, no change to any test or severity
Verification: dbt test --select stg_orders fct_orders on the dev target after the human applies the diff
Human action: review the diff, apply it, then re-run the selected tests on dev
```

### Example 2 (Example data (self-written))

- **Task:** Decide how to handle an accepted_values failure caused by a new status value from an upstream app.
- **Input:** dbt project `acme_shop`; the accepted_values test on `stg_refunds.status` fails on `partially_refunded`, a value the upstream app team added in a release.
- **Prompt:**

```text
Triage the accepted_values failure on stg_refunds.status. Inspect the rows read-only, trace lineage, and recommend whether to update the accepted list or treat it as corrupt data. Do not change severity to warn and do not edit the test.
```

- **Expected result:**

```text
Run: dbt test --select stg_refunds failed with 1 error, accepted_values_stg_refunds_status
Failing value: partially_refunded, 214 rows, not in the accepted list [pending, paid, refunded, cancelled]
Lineage: stg_refunds reads raw.shop.refunds; get_node_details shows the upstream column is text with no constraint
Assessment: the new value comes from an upstream app release, not from corrupt or malformed data
Decision: do not change severity to warn and do not add a where filter to hide the value
Proposed change: add partially_refunded to the accepted_values list after the product owner confirms it is intended
Diff: 1 hunk in models/staging/stg_refunds.yml, accepted_values args list only, severity stays error
Blocked step: product owner confirmation is required before the human applies the diff
Verification: dbt test --select stg_refunds on the dev target after the diff and confirmation
Human action: confirm the value, apply the diff, then re-run the selected test on dev
```

## Sources

- https://github.com/dbt-labs/dbt-mcp
- https://docs.getdbt.com/docs/dbt-ai/about-mcp
- https://docs.getdbt.com/docs/build/data-tests
- https://docs.getdbt.com/reference/resource-configs/store_failures
- https://docs.getdbt.com/reference/resource-configs/severity
- https://docs.getdbt.com/reference/node-selection/syntax
- https://docs.getdbt.com/reference/commands/build
