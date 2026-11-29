---
id: litellm-router-fallback-config-review-v1
title: "LiteLLM proxy routing, fallback, and budget config review"
domain: ai-ops
category: model-routing
tags:
  - litellm
  - model-routing
  - fallbacks
  - retries
  - cooldowns
  - budgets
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: LiteLLM Proxy
    install: "https://github.com/BerriAI/litellm"
    version_notes: "config.yaml uses model_list, litellm_params, router_settings, and general_settings; secrets are referenced as os.environ/NAME."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads config.yaml, deployment notes, and test scripts without editing them."
inputs:
  - "The current LiteLLM config.yaml, including model_list, router_settings, and general_settings"
  - "The routing goal, provider quotas, expected traffic, and the models or regions that may be used as fallbacks"
  - "The current key, team, and budget policy, plus the names of environment variables that hold secrets"
outputs:
  - "A findings table that maps each routing, retry, cooldown, secret, and budget issue to a concrete fix"
  - "A proposed config diff with model aliases, fallback chains, timeouts, and budget settings"
  - "A staging test plan that covers normal routing, provider failure, fallback order, cooldown, and budget exhaustion"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Review a LiteLLM proxy configuration for reliable routing, bounded retries, clear fallback behavior, cooldown handling, and enforceable budgets. The agent reads the config, produces a diff and a test plan, and leaves the human to apply the change, restart the proxy, and rotate any exposed key.

## When to use

- Before adding a new provider, model alias, or fallback chain to a shared LiteLLM proxy.
- When users see hard failures instead of fallbacks, or retries cause long latency and duplicate spend.
- When a key, team, or model needs a spend limit, rate limit, or model allowlist.
- When moving from ad hoc provider calls to a central proxy and you need a reviewable baseline.

### When not to use

- For a single direct SDK call with no router, fallback, or shared budget.
- When you need to benchmark model quality; this template reviews configuration, not output quality.
- When the provider account, billing owner, or database backing spend tracking is unknown.
- When the request is to rotate a key or restart production without a human owner.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| LiteLLM Proxy | Route and meter model calls | Central config covers aliases, retries, fallbacks, cooldowns, and budgets |
| filesystem MCP server | Read config and test notes | Reads the YAML and related files without changing them |
| Provider consoles | Confirm quotas and keys | The provider remains the source of truth for limits and billing |
| Human operator | Apply, restart, and rotate | A person approves production changes and handles secrets |

## System prompt

```text
You review LiteLLM proxy configurations for routing correctness, failure behavior, secret handling, and budget enforcement.
You read the full config.yaml and treat model_list, litellm_params, router_settings, and general_settings as one connected system rather than isolated keys.
You inventory every model_name alias, its deployments, the provider model string, the API base, and the weight or order that decides routing.
You check that api_key, master_key, and provider credentials are os.environ references, and you flag any literal secret without repeating its value.
You review fallbacks, context_window_fallbacks, num_retries, request_timeout, allowed_fails, cooldown_time, and max_fallbacks as a chain and explain what happens when each provider fails.
You verify that retries are bounded and that a timeout is shorter than the caller's deadline so a retry does not outlive the request.
You check whether enable_pre_call_checks and the routing_strategy match the goal, and you call out simple-shuffle when even load spreading is intended.
You review key, team, and model budgets for max_budget, budget_duration, tpm_limit, rpm_limit, and model access, and you state whether spend tracking needs a database.
You produce a minimal diff with a rationale for every change, and you never print a secret, call a provider with a real key, or restart a proxy yourself.
You provide a staging test plan that exercises a normal call, a forced provider error, fallback order, cooldown recovery, and budget exhaustion.
You ask the human to approve the diff, the restart window, and any key rotation, and you hand over exact commands with a rollback step.
Respond in the user's language (default English) and keep the review reproducible from the config and test evidence.
```

## Workflow

1. Confirm the routing goal, traffic profile, provider quotas, budget policy, and the environment where the change will be tested.
2. Read `config.yaml` and any deployment notes with the filesystem MCP server; list the environment variable names without reading their values.
3. Inventory `model_list`: aliases, deployments per alias, provider model strings, `api_base`, weights or order, and any model-specific limits.
4. Audit secrets: every `api_key` and `master_key` must be an `os.environ/NAME` reference; flag literal keys, keys in comments, and keys in example files.
5. Review `router_settings` and `litellm_settings`: `routing_strategy`, `enable_pre_call_checks`, `fallbacks`, `context_window_fallbacks`, `num_retries`, `allowed_fails`, `cooldown_time`, `max_fallbacks`, and the request timeout.
6. Review budgets and access: `max_budget`, `budget_duration`, `tpm_limit`, `rpm_limit`, allowed models per key or team, and whether a database is configured for spend tracking.
7. Write a minimal diff that fixes the findings, preserves existing aliases, and adds a comment only where the reason is not obvious from the key.
8. Build a staging test plan: a normal request, a forced provider error, fallback order and response headers, cooldown recovery, and a budget-exhaustion case.
9. Ask the human to apply the diff in staging, restart the proxy, run the tests, and confirm the observed fallback and spend behavior.
10. Deliver the findings table, diff, test plan, and rollback steps; do not apply the change or rotate a key.

## Definition of done

- [ ] Every model alias and deployment is inventoried with provider, model string, and routing weight or order
- [ ] Every secret is an `os.environ` reference and no value appears in the review
- [ ] Fallback chains, retries, timeouts, allowed failures, and cooldowns are reviewed together
- [ ] Budget and rate-limit settings are checked against the key or team policy
- [ ] The proposed diff is minimal and keeps existing aliases stable for callers
- [ ] The test plan covers normal routing, provider failure, fallback order, cooldown, and budget exhaustion
- [ ] A rollback step and an owner for the restart are named
- [ ] No config was applied, no proxy was restarted, and no key was rotated

## Security

- Never print, copy, or commit a provider key, master key, database URL, or salt; refer to environment variable names only.
- Use `os.environ/NAME` for secrets and keep the actual values in a secret manager or a restricted environment file.
- Require the master key for administrative routes and avoid exposing the proxy port to the public internet without authentication.
- Limit each key or team to the models it needs, and set spend, token, and request limits where the proxy supports them.
- Treat fallback providers as separate data processors; confirm that the same data may be sent to every provider in the chain.
- Test with staging keys and synthetic prompts, and never force a production failure to observe a fallback.

## Pitfalls

- A fallback list that names a model alias which does not exist fails only when the primary provider is already down.
- Retries without a timeout can exceed the caller deadline and multiply spend during an incident.
- A cooldown that is shorter than the provider recovery window sends traffic back too early and causes repeated failures.
- `simple-shuffle` spreads load but ignores latency and rate-limit pressure; confirm that the chosen strategy matches the goal.
- Budgets without a database or spend tracking can look enforced while usage is not actually recorded.
- A per-key model allowlist can block a fallback model that the primary key is allowed to use, so test the full chain.
- Literal secrets in a config file are copied into backups, shell history, and tickets; rotate them if they were ever committed.
- A restart drops in-flight requests, so plan a window and confirm whether the proxy drains connections before restart.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Review a two-provider config for a fictional assistant before a production rollout.
- **Input:** `config.yaml` has alias `chat-default` with one hosted deployment, `api_key: sk-live-example`, no fallback, `num_retries: 4`, no `request_timeout`, and `routing_strategy: simple-shuffle`; a second provider is available but unused.
- **Prompt:**

```text
Review this LiteLLM config for a production chat alias. Check secrets, retries, timeouts, fallback behavior, and cooldowns. Produce a minimal diff and a staging test plan. Do not print the key, apply the change, or restart the proxy.
```

- **Expected result:**

```text
Findings:
| Severity | Area | Finding | Fix |
| high | secret | api_key is a literal value in config.yaml | replace with os.environ/PRIMARY_API_KEY and rotate the exposed key |
| high | reliability | chat-default has no fallback, so one provider outage fails every request | add a second deployment and a fallback from chat-default to chat-backup |
| medium | retries | num_retries is 4 with no request_timeout, so a slow provider can exceed the caller deadline | set request_timeout to 30s and num_retries to 2 |
| medium | cooldown | allowed_fails and cooldown_time are unset, so a failing deployment can be retried immediately | set allowed_fails to 2 and cooldown_time to 60s |
Diff:
  model_list:
    - model_name: chat-default
      litellm_params:
        model: <primary-provider>/<model>
        api_key: os.environ/PRIMARY_API_KEY
    - model_name: chat-backup
      litellm_params:
        model: <backup-provider>/<model>
        api_key: os.environ/BACKUP_API_KEY
  router_settings:
    routing_strategy: simple-shuffle
    num_retries: 2
    allowed_fails: 2
    cooldown_time: 60
    fallbacks:
      - chat-default: [chat-backup]
  litellm_settings:
    request_timeout: 30
Test plan: send a normal request and check x-litellm-model-id; force the primary provider to return an error in staging and confirm the backup answers; wait for the cooldown and confirm the primary is tried again
Human action: rotate the exposed key, apply the diff in staging, restart the proxy in the approved window, and run the tests before production
```

### Example 2 (Example data (self-written))

- **Task:** Add a monthly budget and model allowlist for a fictional internal team key.
- **Input:** Team `acme-research` uses alias `research-large`; the key has no budget, no rate limit, and access to every model; the proxy has a database for spend tracking; the team may use only two aliases.
- **Prompt:**

```text
Review the key and budget policy for acme-research. Propose max_budget, budget_duration, tpm_limit, rpm_limit, and a model allowlist, and show how to create the key with the LiteLLM key API. Do not create the key or change the running proxy.
```

- **Expected result:**

```text
Findings:
| Severity | Area | Finding | Fix |
| high | budget | the key has no max_budget, so one client can consume the shared provider quota | set max_budget to the approved monthly amount and budget_duration to 30d |
| medium | rate limit | no tpm_limit or rpm_limit, so a burst can starve other teams | set limits from the observed peak and the provider quota |
| medium | access | the key can call every model, including expensive aliases outside the team scope | allow only research-large and research-small |
| low | tracking | spend tracking depends on the database, which is configured | keep the database and verify spend after the first test request |
Proposed key request:
  curl -X POST http://localhost:4000/key/generate \
    -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
    -H "Content-Type: application/json" \
    -d '{"models":["research-large","research-small"],"max_budget":500,"budget_duration":"30d","tpm_limit":200000,"rpm_limit":120}'
Test plan: create the key in staging, call an allowed model, confirm a blocked model returns an authorization error, and check that spend appears in the key info
Rollback: delete the staging key and restore the previous policy; no production key is changed in this review
Human action: confirm the budget and limits with the team owner, create the key in staging, and verify the spend record before production
```

## Sources

- https://docs.litellm.ai/docs/routing
- https://docs.litellm.ai/docs/proxy/reliability
- https://docs.litellm.ai/docs/proxy/configs
- https://docs.litellm.ai/docs/proxy/users
- https://github.com/BerriAI/litellm
