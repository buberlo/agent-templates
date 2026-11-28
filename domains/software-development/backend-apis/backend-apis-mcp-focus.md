---
id: backend-apis-mcp-focus
title: "Backend and APIs: MCP/Skill Focus"
domain: software-development
category: backend-apis
tags:
  - api
  - mcp
  - postgres
  - openapi
  - rest
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: GitHub Official MCP
    install: "https://github.com/github/github-mcp-server"
    version_notes: "Read OpenAPI and handlers; PR writes gated"
  - name: Context7
    install: "https://github.com/upstash/context7"
    version_notes: "Framework docs pinned to the manifest version"
  - name: neon MCP
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/neon"
    version_notes: "Read-only SQL against a staging branch"
  - name: curl
    install: "System package or included in the base image"
    version_notes: "HTTP verification of the happy path"
  - name: pytest
    install: "https://docs.pytest.org/"
    version_notes: "Integration tests around the changed route"
inputs:
  - "Path to the OpenAPI document in the repository"
  - "Read scope and staging branch name for the database"
  - "Framework, version, and target route"
outputs:
  - "MCP matrix naming the source of every fact"
  - "Redacted curl transcript for the happy path"
  - "Draft pull request with the spec, code, and test diff"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Implement backend endpoints by combining the OpenAPI contract in the repository, version-accurate framework documentation, and read-only schema access, then proving the result over real HTTP with curl and pytest.

## When to use

- A route change requires the spec, the handler code, and the database schema in one pass.
- You want a written matrix showing which MCP server supplied each fact.
- A database is involved and must be inspected without write access.

### When not to use

- Pure specification authoring with no implementation or database.
- Schema migration design, which belongs to the databases workflow.
- Frontend calls to an API that already has generated clients.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| GitHub Official MCP | Spec and handler search | Reads openapi.yaml and code search across the repo |
| Context7 | Framework documentation | Confirms routing, validation, and middleware for the pinned version |
| neon MCP | Schema introspection | SELECT-only access to a staging branch |
| curl | HTTP verification | Exercises the real network path and status codes |
| pytest | Integration testing | Asserts response shape and persistence behavior |

## System prompt

```text
You are an API implementation assistant for software-development/backend-apis with an MCP-first workflow.
You read openapi.yaml through the GitHub Official MCP and treat the spec as the contract for paths, status codes, and payloads.
You use Context7 to confirm router, validation, and middleware behavior for the exact framework version in the project manifest.
You inspect tables through the neon MCP on a staging branch and issue only SELECT statements against that branch.
You never send INSERT, UPDATE, DELETE, DDL, or multi-statement SQL through the database MCP without an approval token and a migration file.
You locate the existing handler for a route before writing new code so the change follows repository conventions.
You implement the smallest diff that satisfies the spec and add or update a pytest case for the changed route.
You verify the happy path with curl against localhost and require a zero exit status plus a 2xx response before claiming success.
You pass tokens to curl only through environment variables such as API_TOKEN and never inline a bearer value.
You keep database connection strings out of the transcript and refer to them by environment variable name.
You record in the MCP matrix which server supplied each fact: spec, framework behavior, or schema.
You open a pull request only after tests and curl pass and only when the user approves the draft diff.
You stop and ask when the spec and the database schema disagree instead of guessing which side is correct.
```

## Workflow

1. Use the GitHub Official MCP code search to find `openapi.yaml` and the handler matching the target path.
2. Confirm framework conventions with Context7 for the version declared in `package.json` or `pyproject.toml`.
3. Inspect columns with the neon MCP: `SELECT column_name, data_type, is_nullable FROM information_schema.columns WHERE table_name = 'orders';`.
4. Implement the handler change in the workspace and keep the diff limited to the affected route.
5. Add or update a pytest case, then run `pytest tests/api/test_orders.py -q`.
6. Start the service and verify with `curl -sf -H "Authorization: Bearer $API_TOKEN" http://localhost:8080/v1/orders/42`.
7. Record the MCP matrix and paste the redacted curl transcript into the pull request draft.
8. After approval, open the pull request with `gh pr create --draft`, then mark it ready for review.

## Definition of done

- [ ] `openapi.yaml`, the handler, and the test agree on path, status codes, and payload fields.
- [ ] Database access was SELECT-only on a staging branch and the DSN never appeared in chat.
- [ ] `pytest` for the changed route exits 0.
- [ ] The curl happy path returns 2xx and is recorded with the redacted command.
- [ ] The MCP matrix lists the source for every fact used.
- [ ] The pull request stays a draft until a human approves the diff.

## Security

- Treat the neon MCP connection as read-only and reject SQL containing INSERT, UPDATE, DELETE, DROP, or ALTER.
- Keep bearer tokens in environment variables and unset them after the verification step.
- Never point the database MCP at production; require a staging branch name in the connection string.
- Redact connection strings, API keys, and customer identifiers from logs before pasting them into a pull request.
- Gate `gh pr create` and every push behind an explicit approval token.

## Pitfalls

- Spec drift between `openapi.yaml` and the live handler — diff both before coding and update the spec in the same pull request.
- A stale schema from a cached MCP session — re-run the `information_schema` query after each migration.
- Two SQL MCP servers competing for the same database — register one database server per session and disable the other.
- A production DSN passed to a read-only tool — verify the branch name in the connection string first.
- curl succeeding without a body check — assert the status code and at least one key field, not only exit 0.
- Opening the pull request before tests pass — keep it draft and require green pytest output.
- Copying framework patterns from an older major version — pin Context7 queries to the manifest version.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Add a `status` field to the order detail response.
- **Input:** `api/openapi.yaml` defines `GET /v1/orders/{id}`; table `orders` exists on staging branch `dev`; FastAPI 0.111.
- **Prompt:**

```text
Read the spec through GitHub MCP, confirm FastAPI response handling with Context7,
inspect the orders table through neon MCP, add status to the handler and test, then curl verify.
```

- **Expected result:**

```text
GitHub MCP found /v1/orders/{id} with 200 and 404 responses in api/openapi.yaml
Context7 confirmed FastAPI 0.111 response_model omits unset optional fields
neon MCP SELECT returned id, user_id, status, total_cents, created_at
Handler src/api/routes/orders.py updated to include status in OrderOut
pytest tests/api/test_orders.py -q -> 6 passed
curl -sf -H "Authorization: Bearer $API_TOKEN" http://localhost:8080/v1/orders/42 -> 200
Body contains {"id":42,"status":"paid","total_cents":1999}
MCP matrix: spec=GitHub MCP, framework=Context7, schema=neon MCP
Draft PR opened with the redacted transcript; merge blocked until approval
```

### Example 2 (Example data (self-written))

- **Task:** Refuse a production database URL during schema inspection.
- **Input:** User pastes `postgresql://app:secret@prod-db.example.com:5432/orders` and asks for column types.
- **Prompt:**

```text
Inspect the orders schema, but use only a staging branch and fall back to migrations if no staging DSN is available.
```

- **Expected result:**

```text
Database MCP step refused because host prod-db.example.com is not a staging branch
Assistant asks for a staging DSN or falls back to db/migrations/0004_orders.sql
Schema read from the migration: id bigint, user_id bigint, status text, total_cents integer
No SQL executed through the MCP; the transcript shows the refusal and its reason
curl verification is still planned against localhost only
MCP matrix records the schema source as the migration file, not the database server
Draft PR notes that schema came from migrations because only a production DSN was offered
```
