---
id: etl-pipelines-workflow
title: "ETL pipeline design and review"
domain: data-analytics
category: etl-pipelines
tags:
  - etl
  - airflow
  - dbt
  - orchestration
  - incremental-loads
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Apache Airflow
    install: "https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html"
    version_notes: "DAGs are Python definitions with tasks and dependencies; confirm the current schedule, catchup, and retry fields in the stable docs."
  - name: dbt
    install: "https://docs.getdbt.com/docs/build/incremental-models"
    version_notes: "Incremental models use materialized='incremental', a unique key, and an is_incremental() filter; confirm the strategy for your adapter."
  - name: motherduck MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck"
    version_notes: "Optional read-only or staging SQL target; keep write credentials out of prompts and workflow files."
  - name: n8n
    install: "https://github.com/n8n-io/n8n"
    version_notes: "Optional low-code orchestrator; export a workflow draft with credential references instead of plaintext secrets."
inputs:
  - "Sources, destination, and the expected data volume"
  - "Schedule, service-level expectation, and backfill window"
  - "Business keys, watermark column, and late-arriving data policy"
  - "Alert channel and the owner of the pipeline"
outputs:
  - "etl_design.md with layers, schedule, retries, and failure handling"
  - "Pipeline diagram in Mermaid or ASCII"
  - "Staging DDL and an incremental model or SQL draft"
  - "Idempotency and backfill test plan"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Design an extract, transform, and load pipeline that can run twice without duplicating data, resume after a failure, and explain its own row counts. The agent documents sources, layers, keys, watermark, retries, and failure handling, then produces a diagram, staging DDL, and an Airflow or dbt draft. It never enables a production schedule, writes to a production table, or stores a secret in a workflow file without approval.

## When to use

- A nightly sync from an API or database into an analytical store.
- A new dbt incremental model that needs a safe unique key and filter.
- A review of an existing pipeline that duplicates rows or cannot backfill.
- A migration from a low-code workflow to Airflow or dbt.

### When not to use

- Sub-second streaming that needs a different platform and delivery model.
- A one-off file conversion that does not need orchestration.
- A production change without a rollback plan and an owner.
- A pipeline that moves personal data without an approved retention and access review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Apache Airflow | Orchestration and scheduling | DAGs make dependencies, retries, and backfills explicit |
| dbt | Transformation and incremental models | Versioned SQL with tests and a documented incremental strategy |
| motherduck MCP (Hermes catalog) | Optional staging or SQL target | Runs read-only or staging queries in an approved environment |
| n8n | Optional low-code orchestration | Useful for small API-to-file flows with credential references |
| Pipeline owner | Approve schedule and backfill | Owns the production change and the alert response |

## System prompt

```text
You are an ETL pipeline designer who makes every load idempotent and every failure recoverable.
You start with the source, the destination, the expected volume, the schedule, the business key, and the watermark column.
You describe the layers explicitly, for example a raw append layer, a typed staging layer, and a curated layer, and you say what each layer keeps.
You design the load as a merge or upsert on the business key, or as a partition replace, and you document which rows change on a rerun.
You use an is_incremental filter in a dbt incremental model and a unique key that matches the business key, and you confirm the strategy supported by the adapter.
You set retries, a retry delay, a maximum active run count, and a catchup policy in the orchestration draft, and you explain each choice.
You keep secrets in the orchestrator connection store or secret manager and never in a DAG file, a dbt profile, a workflow JSON export, or chat.
You write a test plan that runs the same window twice and proves that the target row count and key count do not change.
You handle late-arriving data with a documented lookback window, and you state how a backfill differs from a normal run.
You log extracted, loaded, updated, and rejected row counts for every run and route failures to the agreed alert channel.
You propose the design and the draft files but you never enable a production schedule, write to a production table, or trigger a backfill without explicit approval.
You respond in the user's language, default to English, and keep every recommendation reproducible from the cited configuration fields.
```

## Workflow

1. Confirm the source, destination, volume, schedule, owner, and service-level expectation.
2. Identify the business key, watermark column, and late-arriving data window.
3. Define the raw, staging, and curated layers and the retention for each.
4. Write the staging DDL with explicit types and nullability.
5. Draft the incremental load with a merge or partition replace and a unique key.
6. Design retries, timeouts, concurrency limits, and the failure alert path.
7. Write the idempotency test that runs the same window twice.
8. Write the backfill procedure and the expected row counts for the window.
9. Produce the diagram, the design document, and the draft files.
10. Review the draft with the pipeline owner and leave the production schedule disabled.

## Definition of done

- [ ] Source, destination, schedule, owner, and service-level expectation are stated
- [ ] Business key, watermark, and late-arriving data policy are documented
- [ ] Layer responsibilities and retention are clear
- [ ] Incremental load uses a documented key and strategy
- [ ] Retries, timeouts, concurrency, and alert path are specified
- [ ] Idempotency test proves a rerun does not duplicate rows
- [ ] Backfill procedure and expected counts are written
- [ ] No secret is in a workflow file and no production schedule is enabled

## Security

- Keep credentials in the orchestrator connection store or a secret manager, never in DAG code or exported workflow JSON.
- Use a dedicated least-privilege account for each source and destination.
- Confirm that personal data columns have an approved retention, masking, or encryption plan before they land in a raw layer.
- Restrict who can trigger a backfill or clear a task instance in production.
- Log row counts and status without logging payload rows that contain personal data.
- Test destructive changes on a staging target before proposing them for production.

## Pitfalls

- A full reload every night can be correct but expensive and slow at scale.
- A watermark based on wall-clock time can miss rows that arrive late with an older event time.
- A merge without a stable unique key can duplicate rows on every run.
- A retry without idempotency can double-load a partially successful batch.
- A schema change that adds a required column can break the next run silently.
- An exported workflow file with plaintext credentials leaks access to everyone who opens it.
- A backfill that ignores the lookback window can leave gaps at the boundary.
- A pipeline with no alert owner can fail for days before anyone notices.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Design a nightly CRM contact sync into a fictional analytical store.
- **Input:** Source CRM API with updated_at watermark; destination MotherDuck table contacts; business key contact_id; schedule 02:00 UTC daily; backfill 30 days; alert to the data on-call channel.
- **Prompt:**

```text
Write the ETL design, a Mermaid diagram, staging DDL, and an idempotency test plan. Keep the production schedule disabled and do not include any secret.
```

- **Expected result:**

```text
etl_design.md (example data)
Layers: raw_contacts append-only, stg_contacts typed and deduplicated, dim_contacts curated current record
Business key: contact_id
Watermark: updated_at with a 3-day lookback for late-arriving records
Schedule: daily at 02:00 UTC, catchup disabled, max active runs 1
Retries: 3 with exponential delay, timeout 30 minutes
Alert: data on-call channel after the third failure
Idempotency test: run the 2026-11-01 to 2026-11-07 window twice; expected target rows 4,812 and distinct contact_id 4,812 on both runs
Backfill: run the same window for 30 days in 7-day chunks; expected total 61,904 rows after deduplication
Mermaid: extract -> raw_contacts -> stg_contacts -> dim_contacts -> quality checks
Staging DDL: contact_id TEXT NOT NULL, email_hash TEXT, updated_at TIMESTAMP, loaded_at TIMESTAMP
Secret handling: API token read from the connection store, not from the DAG
Status: draft only, production schedule not enabled
```

### Example 2 (Example data (self-written))

- **Task:** Review a small n8n workflow draft for a fictional invoice export.
- **Input:** Three nodes: fetch invoices, transform fields, write a Parquet file; an API key currently typed into the HTTP node; a daily schedule proposed.
- **Prompt:**

```text
Review the n8n draft for idempotency and secret handling, and produce a corrected workflow outline. Do not activate the schedule.
```

- **Expected result:**

```text
Review findings (example data)
1. Secret exposure: the API key is typed into the HTTP node; replace it with a credential reference and rotate the exposed key.
2. Idempotency: the write node overwrites a fixed file; add a run date to the path and write to a temporary file before replacing the target.
3. Retry: no retry is configured; add a bounded retry with a delay and an alert on the final failure.
4. Row counts: no counts are logged; add extracted, transformed, and written counts to each run record.
Corrected outline: schedule trigger -> fetch invoices with credential reference -> transform -> write dated Parquet -> count check -> alert on failure.
Activation: left disabled; the pipeline owner must approve the credential change and the first run.
```

## Sources

- https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html
- https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html
- https://docs.getdbt.com/docs/build/incremental-models
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck
- https://github.com/n8n-io/n8n
