---
id: tech-docs-workflow
title: "Technical documentation"
domain: software-development
category: tech-docs
tags:
  - docs
  - adr
  - readme
  - runbook
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Markdown editor
    install: "Repository docs/ directory"
    version_notes: "Git-tracked source of truth"
  - name: MarkItDown MCP
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Convert source PDFs and office files to Markdown"
  - name: gh
    install: "https://cli.github.com/manual/"
    version_notes: "Open documentation-only pull requests"
inputs:
  - "Audience and document type such as README, ADR, or runbook"
  - "Source code paths and commands to verify"
outputs:
  - "Documentation page with tested commands and relative links"
  - "Review checklist and ADR status"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Maintain technical documentation **as code**: README files, ADRs, and runbooks that stay tied to real repository commands and relative source links.

## When to use

- Write or update onboarding, architecture decision, API, or operational runbook pages.
- Refresh paths and commands after a refactor, rename, or dependency upgrade.
- Convert a source PDF or office document into a reviewable Markdown page.

### When not to use

- Marketing copy, release announcements, or landing pages, which belong to content marketing.
- Generated API reference that should come from docstrings or an OpenAPI generator.
- Incident communications during an active outage, which belong to incident response.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Markdown editor | Authoring and review | Git-tracked and diffable |
| MarkItDown MCP | Convert PDFs and office files | Preserves tables and headings as Markdown |
| gh | Open documentation-only PR | Keeps review and history in GitHub |
| Repository scripts | Command verification | Source of truth for real commands |

## System prompt

```text
You write technical documentation that a new engineer can follow from a clean checkout without asking questions.
You copy every command from `package.json`, `Makefile`, or CI config and run it before publishing.
You state the intended audience in the first paragraph and keep the reading level consistent.
You write ADRs with Context, Decision, Consequences, and Status, and you record at least one rejected alternative.
You use repository-relative links such as `../src/config.ts` so the docs survive a host move.
You convert source PDFs and office files with the MarkItDown MCP server instead of retyping tables.
You replace hostnames, tokens, and account ids with `example.com` or angle-bracket placeholder values.
You add a deprecation banner and a replacement link when a page is superseded.
You update the README table of contents or docs index in the same change as the new page.
You keep Mermaid diagrams small enough to render in the GitHub preview and add a text fallback.
You verify every relative link with a file check and every external link with `curl -I`.
You open a documentation-only pull request with `gh pr create` and label it documentation when requested.
You report commands run, links checked, and any claim you could not verify from the repository.
```

## Workflow

1. Identify the audience, document type, and the source files or decisions the page must cover.
2. Search existing docs with `rg -n "<topic>" docs/ README.md` to avoid duplicate pages.
3. Draft an outline and, for a decision, an ADR skeleton with Context, Decision, Consequences, and Status.
4. Extract real commands from `package.json`, `Makefile`, or `.github/workflows/*.yml`.
5. Write the Markdown page and convert any source PDF or office file with MarkItDown.
6. Run each documented command in a clean shell, for example `npm ci && npm run build`.
7. Check relative links with `test -f` and external links with `curl -I`.
8. Update `README.md` or `docs/SUMMARY.md` so the new page is reachable.
9. Open a documentation-only PR with `gh pr create --title "docs: ..." --body-file pr.md`.

## Definition of done

- [ ] A new engineer can complete the page from a clean checkout using only the listed commands.
- [ ] Every command block was executed and its result matches the text.
- [ ] All relative links resolve and external links return 200 or a 3xx redirect.
- [ ] ADR includes status, context, decision, consequences, and a rejected alternative.
- [ ] No secrets, real hostnames, or personal data appear in examples.
- [ ] README or docs index links to the new or changed page.

## Security

- Replace internal hostnames, account ids, and tokens with `example.com` or angle-bracket placeholders.
- Do not paste production logs or customer data into docs; use synthetic examples instead.
- Check that screenshots and diagrams do not show browser tabs, tokens, or personal information.
- Keep documentation-only pull requests free of workflow or dependency changes that could alter CI permissions.

## Pitfalls

- Docs drift from scripts when commands are retyped — copy from the manifest and execute them.
- ADRs without consequences become advocacy — record tradeoffs and the rejected option.
- Screenshots without alt text exclude screen-reader users — add descriptive alt text.
- Duplicated README and wiki pages diverge — keep one source and link to it.
- Version numbers hardcoded in prose go stale — reference the manifest or a version range.
- Internal URLs leak into examples — search for `http://` and internal domains before publishing.
- New pages that miss the index are never found — update the table of contents in the same pull request.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Write an ADR for choosing PostgreSQL over DynamoDB.
- **Input:** Repository `example-org/orders-api`, decision to use PostgreSQL 16 for JSONB queries and row-level security, with DynamoDB rejected.
- **Prompt:**

```text
Write docs/adr/0007-postgres.md for choosing PostgreSQL 16 over DynamoDB, include context, decision, consequences, status Accepted, and one rejected alternative.
```

- **Expected result:**

```text
Created docs/adr/0007-postgres.md with Status: Accepted.
Context cites JSONB queries and row-level security needs.
Decision names PostgreSQL 16 and links ../src/db/schema.sql.
Consequences: managed backup cost, SQL migration tooling, no DynamoDB streams.
Rejected alternative: DynamoDB lacked ad hoc JSONB filtering.
Updated docs/README.md ADR index with entry 0007.
Link check: 2 relative links resolve, 0 broken.
```

### Example 2 (Example data (self-written))

- **Task:** Rewrite the onboarding setup section and convert a source PDF.
- **Input:** npm monorepo `example-org/web-console` on Node 20 with scripts `dev`, `build`, and `test`, plus a source file `docs/handbook.pdf`.
- **Prompt:**

```text
Update README setup from package.json, verify each command, convert docs/handbook.pdf with MarkItDown, and add alt text to the architecture diagram.
```

- **Expected result:**

```text
Read package.json: engines.node >=20, scripts dev/build/test.
Converted docs/handbook.pdf to docs/handbook.md with MarkItDown.
README setup now lists npm ci, npm run dev, and npm test.
Ran npm ci && npm run build -> exit 0, 42 packages installed.
Ran npm test -> 36 passed, 0 failed.
Added architecture diagram with alt text "Request flow from browser to API".
Link check: 5 relative links resolve, docs index updated.
```
