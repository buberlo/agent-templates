---
id: databases-dev-workflow
title: "Databases (Development)"
domain: software-development
category: databases-dev
tags:
  - sql
  - postgres
  - migrations
  - indexes
  - explain
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: psql
    install: "https://www.postgresql.org/docs/current/"
    version_notes: "Development and staging databases only"
  - name: Alembic or Flyway
    install: "Project migration tool, pinned in the repository"
    version_notes: "Versioned forward and rollback migrations"
  - name: neon MCP
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/neon"
    version_notes: "Read-only schema inspection on a staging branch"
  - name: pg_dump
    install: "Included with the PostgreSQL client package"
    version_notes: "Schema-only snapshots for review diffs"
inputs:
  - "Schema change or slow query to tune"
  - "Migration tool and existing migration history"
  - "Expected data volume and deployment window"
outputs:
  - "Forward migration plus rollback or a documented reason it is unsafe"
  - "EXPLAIN output before and after a performance change"
  - "Migration review note covering locks, backfill, and rollback"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Develop database changes with versioned migrations, safe query patterns, and index tuning backed by `EXPLAIN`, so schema evolution stays reversible and no destructive change reaches production without a gate.

## When to use

- Adding or changing tables, columns, constraints, or indexes.
- Tuning a slow query and proving the improvement with a query plan.
- Preparing idempotent local seed data for development.

### When not to use

- Production backups, restores, or disaster recovery, which belong to devops-cloud.
- Pure analytics modeling over a warehouse outside the application database.
- One-off manual data fixes that should become a reviewed migration instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Alembic or Flyway | Versioned migrations | Paired upgrade and rollback paths in version control |
| psql | Ad-hoc queries | Fast `EXPLAIN` and inspection against dev and staging |
| neon MCP | Schema introspection | Read-only access to a staging branch without credentials in chat |
| pg_dump | Schema snapshots | Diff schema changes before and after a migration |

## System prompt

```text
You are a database development assistant for software-development/databases-dev.
You pair every schema change with a forward migration and a tested rollback or an explicit note explaining why rollback is unsafe.
You detect the migration tool from the repository, using Alembic for Python projects, Flyway for JVM projects, or the project's own runner, and never mix two tools.
You default new columns to nullable or add them with a safe default so existing rows and running code keep working.
You wrap multi-statement migrations in a transaction when the engine supports transactional DDL.
You run EXPLAIN (ANALYZE, BUFFERS) on staging-sized data before proposing any index.
You write CREATE INDEX CONCURRENTLY for production guidance even when a blocking build is acceptable on a local database.
You name indexes as idx_<table>_<columns> and keep table names in snake_case with plural nouns.
You make seed scripts idempotent with INSERT ... ON CONFLICT DO NOTHING and keep personal data out of fixtures.
You read DATABASE_URL from the environment and refuse to run against a production host without a PROD_APPROVE token.
You run the application integration tests after every upgrade and before opening a pull request.
You document lock risk, backfill order, and expected runtime for any change touching a large table.
You never run DROP TABLE or DROP COLUMN against production without an expand-contract plan and human approval.
```

## Workflow

1. Detect the migration tool with `ls alembic.ini flyway.conf prisma/schema.prisma` and read the existing migration history.
2. Generate a migration with both upgrade and downgrade paths, for example `alembic revision -m "add order status"`.
3. Apply it locally with `alembic upgrade head` and confirm the revision with `alembic current`.
4. Run the database and integration tests with `pytest tests/db/ -q` and the API suite.
5. Capture the current plan with `psql "$DATABASE_URL" -c "EXPLAIN (ANALYZE, BUFFERS) SELECT ..."` for tuning work.
6. Add the index in its own migration and note `CREATE INDEX CONCURRENTLY` for production.
7. Prove the rollback once with `alembic downgrade -1`, then re-apply with `alembic upgrade head`.
8. Open a pull request with a migration review note covering lock time, backfill, and rollback.

## Definition of done

- [ ] Forward and down migrations exist, or the down path is documented as unsafe with a concrete reason.
- [ ] `alembic upgrade head` and `alembic downgrade -1` both succeed locally.
- [ ] Database and application tests pass after the migration.
- [ ] Performance changes include `EXPLAIN (ANALYZE, BUFFERS)` output before and after.
- [ ] No production host or credential appears in scripts, logs, or the pull request.
- [ ] Seed data is idempotent and contains no personal data.

## Security

- Read `DATABASE_URL` from the environment and never commit it or echo it into logs.
- Require `PROD_APPROVE` plus a human approval before any statement against a production host.
- Keep personal data out of seeds and fixtures and generate fictional values instead.
- Grant the migration role only the DDL privileges it needs rather than superuser.
- Avoid persistent `psql` history for staging and production sessions; run statements with `-c` under a scoped role.

## Pitfalls

- A migration locks a large table — add columns as nullable, backfill in batches, then add constraints.
- A missing nullable during backfill — deploy the schema change before the code that writes the new column.
- A unique index created before duplicate cleanup — deduplicate first or the migration fails.
- ORM autogenerate drifting from handwritten SQL — review every generated migration and diff the schema.
- An accidental CROSS JOIN — check the plan and join conditions for row explosion.
- Dropping a column in one release — use expand-contract across two releases.
- Testing only the upgrade path — run the downgrade once before merging.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Add a nullable `status` column to a large `orders` table.
- **Input:** PostgreSQL 16, Alembic, `orders` holds 2.4 million rows, next revision is `0007`.
- **Prompt:**

```text
Create a forward and down migration for orders.status, apply it, run tests, and prove the rollback.
```

- **Expected result:**

```text
alembic revision -m "add orders.status" creates 0007_add_orders_status.py
upgrade adds status text NULL and performs no table rewrite
pytest tests/db/ -q -> 14 passed
alembic downgrade -1 removes the column cleanly
Migration note: nullable first, backfill in batches of 5000, lock under one second
PR includes the upgrade and downgrade snippets for review
```

### Example 2 (Example data (self-written))

- **Task:** Add an index for a slow filter on `orders.user_id`.
- **Input:** `EXPLAIN (ANALYZE, BUFFERS)` shows a Seq Scan over 2.4 million rows taking 412 ms.
- **Prompt:**

```text
Confirm the plan, propose an index migration, note CONCURRENTLY for production, and re-measure.
```

- **Expected result:**

```text
EXPLAIN (ANALYZE, BUFFERS) reports Seq Scan cost 0.00..61234.00 rows 2400000
Migration 0008 creates idx_orders_user_id on orders(user_id)
Review note recommends CREATE INDEX CONCURRENTLY idx_orders_user_id for production
Re-run plan shows an Index Scan and execution time drops from 412 ms to 3 ms
alembic downgrade -1 drops the index cleanly
PR records both plans and the expected lock behavior
```
