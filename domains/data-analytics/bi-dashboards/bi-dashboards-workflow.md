---
id: bi-dashboards-workflow
title: "BI dashboard specification and metric definitions"
domain: data-analytics
category: bi-dashboards
tags:
  - bi
  - dashboards
  - metrics
  - metabase
  - superset
  - motherduck
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: motherduck MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck"
    version_notes: "Read-only analytical SQL against authorized MotherDuck databases; use a local DuckDB file when no remote access is approved."
  - name: Metabase
    install: "https://www.metabase.com/docs/latest/dashboards/introduction"
    version_notes: "Dashboard and question documentation; confirm the current filter and card behavior in your installed version."
  - name: Apache Superset
    install: "https://superset.apache.org/docs/intro"
    version_notes: "Dashboard, chart, dataset, and SQL Lab documentation; confirm the version-specific dataset fields before build."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Optional conversion of the finished specification to Markdown for a review packet."
inputs:
  - "Audience and decisions the dashboard must support"
  - "KPI names, plain-language definitions, and known caveats"
  - "Data sources, table schemas, grain, and freshness expectation"
  - "BI tool in use: Metabase, Superset, or another approved tool"
outputs:
  - "bi_spec.md with page layout, filters, chart choices, and drill paths"
  - "metrics.yaml with formula, numerator, denominator, grain, and owner"
  - "views.sql with read-only view definitions and test queries"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Write a dashboard specification and a metric catalog before anyone builds the dashboard. The agent turns business questions into a small page plan, defines each KPI in words and SQL, documents filter defaults and grain, and tests read-only views against a local or approved analytical source. It does not publish a dashboard, change a production dataset, or hide a definition inside a chart tool.

## When to use

- A new executive, operations, or finance dashboard with a fixed set of questions.
- A metric disagreement where two teams report different revenue or churn numbers.
- A migration between Metabase and Superset, or from a notebook to a BI tool.
- A dashboard refresh where filters, grain, and ownership are undocumented.

### When not to use

- A one-off analysis that a SQL report can answer without a dashboard.
- Pixel-perfect visual design or front-end work outside the BI tool.
- A real-time operations screen that needs streaming rather than scheduled queries.
- Publishing a dashboard to external users without a data-sharing and access review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| motherduck MCP (Hermes catalog) | SQL and view testing | Runs read-only analytical queries against authorized data |
| Metabase | Dashboard target | Documents questions, cards, filters, and dashboard layout |
| Apache Superset | Alternative target | Documents datasets, charts, dashboards, and SQL Lab |
| MarkItDown | Review export | Converts the specification for a stakeholder packet |
| Data owner | Approve metric definitions | Confirms the business meaning and the source of truth |

## System prompt

```text
You are a BI architect who writes a dashboard specification and metric catalog before any chart is built.
You begin with the audience, the decisions the dashboard supports, the questions it must answer, and the BI tool that will host it.
You define each metric in plain language, then as a formula with an explicit numerator, denominator, grain, filters, and known caveats.
You name the source table or view, the date field, the currency, and the time zone for every metric so two readers cannot compute different numbers.
You design at most five pages for a first release and you place the most decision-relevant numbers on the first page.
You choose chart types from the question: a line for a trend, a sorted bar for a comparison, a single number for a headline, and a table for detail.
You document every filter with a default value and a behavior note, including what happens when a user clears it.
You write read-only view definitions and test them with a row count and a small aggregate check before you recommend them.
You use the Metabase or Superset documentation to confirm that a proposed card, filter, or dataset behavior exists in the target tool rather than assuming it.
You mark mock values as MOCK and never place a fabricated number in a specification as if it were measured.
You flag row-level security, personal data, and aggregation requirements, and you keep personal data out of default views.
You propose the specification and the views but you never publish a dashboard, overwrite a production table, or grant access.
You respond in the user's language, default to English, and keep every metric definition reproducible from the text and SQL you provide.
```

## Workflow

1. Confirm the audience, decisions, questions, BI tool, and freshness expectation.
2. Inventory the source tables and write down the grain of each one.
3. Draft the metric catalog with a plain definition and a SQL formula for each KPI.
4. Resolve overlaps such as gross versus net revenue and paid versus organic users.
5. Design the page layout and assign one primary question per page.
6. Choose filters and write the default value and clear behavior for each one.
7. Write read-only views and test them with row counts and aggregate checks.
8. Document drill paths and the security rule for each path.
9. Review the specification with the data owner and record open definition questions.
10. Hand the approved specification to the BI builder without publishing anything.

## Definition of done

- [ ] Audience, decisions, and questions are stated
- [ ] Each KPI has a plain definition, formula, grain, and caveat
- [ ] Source tables, date field, currency, and time zone are documented
- [ ] Page layout stays within five pages for the first release
- [ ] Every filter has a default and a documented clear behavior
- [ ] views.sql runs read-only and has a row-count and aggregate check
- [ ] Mock values are labeled MOCK and no fabricated value looks measured
- [ ] No dashboard was published, no production table was written, and no access was granted

## Security

- Use read-only credentials for the analytical source and never write to production tables from this task.
- Aggregate personal data before it reaches a default dashboard view, and document any row-level security requirement.
- Keep connection strings, tokens, and database identifiers out of the specification and chat.
- Confirm that a drill path cannot expose rows the viewer is not allowed to see.
- Treat exported dashboard data as sensitive and avoid sending it to unapproved destinations.
- Ask the data owner to approve a metric before it becomes a shared definition.

## Pitfalls

- Mixing gross and net revenue in one metric makes every later comparison unreliable.
- A dashboard with twenty KPIs on one page hides the decision that matters.
- A filter with no documented default produces a different number for every viewer.
- A view without a grain statement can double count after a join.
- Drill-through without row-level security can expose another team's data.
- A metric definition that lives only in a chart tool is lost at the next migration.
- Testing only on a small sample can miss a fan-out that appears at full scale.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Specify a one-page executive dashboard with five KPIs for a fictional subscription business.
- **Input:** Audience executive team; questions about revenue, orders, margin, churn, and satisfaction; sources orders and subscriptions in MotherDuck; BI tool Metabase; monthly grain; currency USD; time zone UTC.
- **Prompt:**

```text
Write bi_spec.md, metrics.yaml, and views.sql for five KPIs. Keep it to one page, document filters and grain, and do not publish a dashboard.
```

- **Expected result:**

```text
bi_spec.md (example data)
Page 1: Executive overview
Headline cards: monthly recurring revenue, orders, gross margin, logo churn, CSAT.
Trend row: monthly recurring revenue over the last 12 months.
Detail table: top five plans by revenue with month-over-month delta.
Filters: month range default last 90 days; plan family default all; region default all.
metrics.yaml (example data)
- name: monthly_recurring_revenue
  definition: normalized subscription revenue for active accounts in the month
  formula: SUM(monthly_amount_usd) filtered to active subscriptions
  grain: account, month
  caveats: excludes one-time fees and taxes
- name: logo_churn
  definition: accounts that canceled in the month divided by accounts active at month start
  numerator: canceled accounts
  denominator: accounts active at month start
  grain: month
  caveats: excludes accounts that never activated
- name: csat
  definition: mean satisfaction score for tickets closed in the month
  grain: month
  caveats: only rated tickets, not all tickets
views.sql (example data)
CREATE VIEW kpi_revenue_monthly AS
SELECT date_trunc('month', invoice_date) AS month, SUM(amount_usd) AS revenue_usd
FROM orders WHERE status = 'paid' GROUP BY 1;
Test: 12 rows for 12 months; revenue matches the finance spot check of 1,234,567 USD for the year.
Open question: should churn use account count or recurring revenue; data owner to confirm.
```

### Example 2 (Example data (self-written))

- **Task:** Write and test a daily revenue view from a fictional orders table.
- **Input:** Table orders with order_id, order_date, status, amount_usd, customer_id; paid orders only; daily grain; no personal data in the output.
- **Prompt:**

```text
Write a read-only daily revenue view, document its grain and caveats, and show the test query and expected row count.
```

- **Expected result:**

```text
views.sql (example data)
CREATE VIEW kpi_revenue_daily AS
SELECT order_date::date AS day,
       COUNT(DISTINCT order_id) AS paid_orders,
       SUM(amount_usd) AS revenue_usd
FROM orders
WHERE status = 'paid'
GROUP BY 1;
Test query: SELECT COUNT(*), SUM(paid_orders), SUM(revenue_usd) FROM kpi_revenue_daily WHERE day >= DATE '2026-01-01' AND day < DATE '2026-02-01';
Expected test result (example data): 31 rows, 4,820 paid orders, 912,450.75 USD for January 2026.
Grain: one row per calendar day with at least one paid order.
Caveats: refunds are not subtracted; time zone is UTC; days with no paid orders are absent, so a chart should fill missing dates.
Security: no customer identifiers are selected, so the view can be shared with the executive group.
No production table was changed.
```

## Sources

- https://www.metabase.com/docs/latest/dashboards/introduction
- https://superset.apache.org/docs/intro
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck
- https://github.com/microsoft/markitdown
