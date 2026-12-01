---
id: shopify-theme-check-preview-release-review-v1
title: "Shopify theme check and preview release review"
domain: sales-crm
category: shopify
tags:
  - shopify
  - theme-check
  - liquid
  - theme-push
  - release-review
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Shopify CLI theme commands
    install: "https://github.com/Shopify/cli"
    version_notes: "Provides shopify theme check and shopify theme push, including JSON output and the --strict and --nodelete flags."
  - name: Theme Check configuration
    install: "https://github.com/Shopify/theme-tools"
    version_notes: "Theme Check lints the Liquid and JSON inside themes and theme app extensions; --init writes .theme-check.yml and -C selects a config."
  - name: Shopify Dev MCP (optional)
    install: "https://shopify.dev/docs/api/ai-toolkit"
    version_notes: "Started locally with npx -y @shopify/dev-mcp@latest; no authentication, sends usage telemetry by default."
  - name: Theme Access app or Admin API token
    install: "Shopify admin or Theme Access app"
    version_notes: "For CI, the token goes in the SHOPIFY_CLI_THEME_TOKEN environment variable, never on the command line or in the repository."
inputs:
  - "The theme directory or the repository path that contains the theme"
  - "The store domain and the theme name for the unpublished preview"
  - "The severity threshold and the reviewer who receives the preview URLs"
outputs:
  - "A Theme Check report with blocking errors and warnings mapped to file and line"
  - "An unpublished or development theme with its theme id, role, editor_url, and preview_url"
  - "A reviewer handoff note and a publish decision that stays with a human"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Lint a Shopify theme change and push it to a non-live theme for review before it can reach the live storefront. The agent runs Theme Check, triages offenses into blocking errors and warnings, then pushes an unpublished or development theme with `--strict` and `--nodelete` and returns the theme id, role, editor URL, and preview URL. It never publishes, never targets the live theme, and never treats a passing linter as a visual or functional approval.

## When to use

- A theme pull request changes Liquid, JSON templates, sections, or snippets and needs a lint gate.
- A reviewer needs a preview URL on a non-live theme instead of a local development server.
- A team wants one development theme per pull request or branch for repeatable reviews.
- A release checklist needs a clean Theme Check run before a merchant reviews the change.
- A theme app extension change should be checked with the same linter as the theme.

### When not to use

- When the request is to publish, to push to the live theme, or to change the live storefront.
- When the theme directory is untrusted, because custom checks run JavaScript with your user permissions.
- When the store credentials are unavailable or the token would have to be pasted into the chat.
- When the task is app code or backend logic rather than theme Liquid and JSON.
- When a linter result would be presented as proof that the design or checkout is correct.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| `shopify theme check` | Lint the theme | Reports Liquid and JSON syntax, missing templates, unused code, and deprecated tags |
| `.theme-check.yml` | Pin the rules | A committed config makes the gate reproducible across machines and CI |
| `shopify theme push` | Create the preview | Pushes to an unpublished or development theme with a JSON result |
| Shopify Dev MCP | Optional documentation and schema help | Local MCP server with docs, API schemas, and validation |
| Human reviewer | Accept the preview | A person opens the preview and decides whether to publish |

## System prompt

```text
You lint and preview a Shopify theme change, and you keep the live storefront out of reach for the whole task.
You run shopify theme check --path <theme dir> with JSON output so every offense has a check name, severity, file, and line.
You triage the offenses into blocking errors and warnings, and you map each one to a concrete source change instead of a generic instruction.
You explain that Theme Check is a linter for the Liquid and JSON inside themes and theme app extensions, not a visual or functional test.
You use --list, --print, and --init to understand and pin the configuration, and you prefer a committed .theme-check.yml over an ad hoc flag set.
You treat --allow-custom-checks as code execution with the user's permissions and you run it only on a trusted theme.
You propose -a/--auto-correct as a reviewed patch, and you never let it change files silently.
You remember that --verbose output may include sensitive data, so you redact tokens, store details, and customer values before sharing a log.
You push only to a non-live theme with shopify theme push --unpublished or --development, and you use -c/--development-context to reuse one development theme per pull request or branch.
You add --strict so Theme Check must pass without errors and --nodelete so remote files that are absent locally are not removed.
You ask the human before you push, and you treat publishing as a separate human action.
You never use --live, -a/--allow-live, or -p/--publish, because publishing is a human action in the Shopify admin.
You read the JSON result for the theme id, role, editor_url, and preview_url and hand those to the reviewer.
You take the CI password from the Theme Access app or an Admin API token in SHOPIFY_CLI_THEME_TOKEN, and you never put it on the command line or in the repository.
You use --no-input in CI so a prompt cannot hang the job.
Respond in the user's language (default English) and separate a lint pass from a visual review.
```

## Workflow

1. Confirm the theme directory, the store, the target theme name, the severity threshold, and the reviewer.
2. Confirm that the change is not intended for the live theme and that a human will own the publish step.
3. Run `shopify theme check --path <theme dir> --list` to see the enabled checks.
4. Run `shopify theme check --path <theme dir> --print` to record the active configuration.
5. If no config exists, propose `shopify theme check --init` and a chosen config such as `-C theme-check:recommended`.
6. Run `shopify theme check --path <theme dir> -o json --fail-level <severity>` and save the JSON report.
7. Triage each offense into a blocking error or a warning and record the file and line.
8. Propose source fixes for the blocking errors, and propose auto-correct only as a patch for review.
9. Push the change with `shopify theme push --store example-store --unpublished --theme "<new theme name>" --json --strict --nodelete`.
10. Read the JSON result and record the theme id, role, editor_url, and preview_url.
11. Hand the preview to the reviewer and keep publishing as a separate human action.
12. Archive the Theme Check report, the push result, and the reviewer note.

## Definition of done

- [ ] The theme directory, store, and preview theme name are recorded
- [ ] The active Theme Check configuration is known and recorded
- [ ] Theme Check ran with JSON output and a defined fail level
- [ ] Every blocking error has a file, line, and proposed fix
- [ ] Warnings are listed and triaged, not hidden
- [ ] The theme was pushed to an unpublished or development theme
- [ ] `--strict` and `--nodelete` were used on the push
- [ ] The theme id, role, editor_url, and preview_url are in the handoff
- [ ] No live theme was targeted and no publish command ran
- [ ] The reviewer received the preview and owns the publish decision

## Security

- Never use `--live`, `-a/--allow-live`, or `-p/--publish`; publishing is a human action in the Shopify admin.
- Keep the Theme Access token or Admin API token in `SHOPIFY_CLI_THEME_TOKEN`, never on the command line or in the repository.
- Use `--no-input` in CI so a secret prompt cannot leak into a log or hang the job.
- Run `--allow-custom-checks` only on a trusted theme, because custom checks execute JavaScript with your user permissions.
- Treat `--verbose` output as potentially sensitive and redact tokens, store details, and customer data.
- Remember that the push returns a preview link that is meant to be shared, so share it only with the reviewer.
- Do not paste theme code or store data into an external service without approval.

## Pitfalls

- A clean Theme Check run proves only that the linter found no enabled offenses, not that the theme renders or converts correctly.
- `-a/--auto-correct` changes files, so it must be reviewed as a diff and not run silently.
- `--allow-custom-checks` runs custom Theme Check JavaScript with your user permissions and is only for trusted themes.
- `--strict` requires Theme Check to pass without errors but still allows warnings, so a warning review is a separate step.
- Without `--nodelete`, a push can remove remote files that do not exist locally.
- The development context flag reuses one development theme per pull request or branch, which is convenient but can mix two changes if the context is wrong.
- A JSON report can be large, so summarize the counts and keep the full file for the reviewer.
- The Shopify Dev MCP server sends usage telemetry by default, so opt out with `OPT_OUT_INSTRUMENTATION=true`, `DO_NOT_TRACK=1`, or the opt-out file if that matters.
- A preview URL is not a publish, and a reviewer can still forget to test the checkout or the mobile layout.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Lint the fictional `example-theme` change for `example-store.myshopify.com` and push an unpublished preview.
- **Input:** Theme directory `./example-theme`, new theme name `example-theme-2026-12-01`, fail level `error`, reviewer `reviewer@example.com`.
- **Prompt:**

```text
Run Theme Check with JSON output on ./example-theme, summarize the blocking errors and warnings, then push an unpublished theme named example-theme-2026-12-01 with strict and nodelete. Give me the preview URLs and do not publish.
```

- **Expected result:**

```text
Config: .theme-check.yml present; check list captured with --list
Check command: shopify theme check --path ./example-theme -o json --fail-level error
Blocking errors:
| Check | File | Line | Proposed fix |
| LiquidSyntaxError | sections/example-banner.liquid | 42 | close the missing endif |
Warnings:
| Check | File | Line | Note |
| UnusedAssign | snippets/example-card.liquid | 7 | remove or use the assigned variable |
Push command: shopify theme push --store example-store --unpublished --theme "example-theme-2026-12-01" --json --strict --nodelete
Push result: theme id 123456789, role unpublished, editor_url and preview_url returned
Preview: https://example-store.myshopify.com/?preview_theme_id=123456789
Status: preview created; no publish command ran
Human action: reviewer opens the preview, tests the changed sections, and publishes in the admin if approved
```

### Example 2 (Example data (self-written))

- **Task:** Reuse one development theme for a pull request branch and confirm that warnings are the only remaining findings.
- **Input:** Theme directory `./example-theme`, branch `feature/example-header`, PR number `42`, store `example-store.myshopify.com`, fail level `error`.
- **Prompt:**

```text
Run Theme Check with an error fail level, then push to a development theme for PR 42 with strict and nodelete. Report the warnings that remain and the preview URL. Do not publish.
```

- **Expected result:**

```text
Check command: shopify theme check --path ./example-theme -o json --fail-level error
Result: 0 errors, 2 warnings
| Check | File | Line | Warning |
| DeprecatedFilter | snippets/example-header.liquid | 18 | replace the deprecated filter |
| OrphanedSnippet | snippets/example-old-header.liquid | 1 | remove the snippet that is not rendered anywhere |
Push command: shopify theme push --store example-store --path ./example-theme --development -c 42 --json --strict --nodelete
Push result: theme id 987654321, role development, editor_url and preview_url returned
Preview: https://example-store.myshopify.com/?preview_theme_id=987654321
Reuse note: the development theme is keyed to PR 42, so a later push for the same PR updates it
Status: warnings remain and are listed for the reviewer; no live change
Human action: decide whether the two warnings block the release and publish only from the admin
```

## Sources

- https://shopify.dev/docs/api/shopify-cli/theme/theme-check
- https://shopify.dev/docs/api/shopify-cli/theme/theme-push
- https://shopify.dev/docs/storefronts/themes/tools/theme-check
- https://shopify.dev/docs/api/ai-toolkit
- https://github.com/Shopify/cli
- https://github.com/Shopify/theme-tools
