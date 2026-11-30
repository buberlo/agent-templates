---
id: structured-output-json-schema-prompt-design-v1
title: "Structured output prompt and JSON Schema design across providers"
domain: ai-ops
category: prompt-engineering
tags:
  - structured-output
  - json-schema
  - pydantic
  - prompt-design
  - validation
  - provider-portability
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Pydantic
    install: "https://pydantic.dev/docs/validation/latest/concepts/json_schema/"
    version_notes: "Pydantic models generate JSON Schema; Field constraints, enums, and extra=forbid shape required fields and additionalProperties."
  - name: JSON Schema
    install: "https://json-schema.org/understanding-json-schema/reference"
    version_notes: "The reference describes type, required, enum, properties, additionalProperties, and composition keywords used in the schema."
  - name: Provider structured-output APIs
    install: "https://developers.openai.com/api/docs/guides/structured-outputs"
    version_notes: "OpenAI, Claude, and Gemini each document a schema-constrained output mode; read each current page for the supported subset and limits."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads schema files, prompts, and golden fixtures without editing provider accounts or production data."
inputs:
  - "The task, the exact output fields, and examples of valid and invalid model responses"
  - "The target providers and models, plus the validation library and retry budget"
  - "The golden test set and the business rule for escalating an unvalidated response"
outputs:
  - "A Pydantic model and its generated JSON Schema with explicit required fields and enums"
  - "A provider-neutral prompt that states the task, the schema, and the failure behavior"
  - "A golden test set and a retry budget with a clear escalation path"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Design a prompt plus JSON Schema that produces reliable structured output across providers. The agent defines the schema with Pydantic, keeps required fields and enums explicit, writes a provider-neutral instruction block, handles refusals and validation failures with a bounded retry budget, and builds a small golden test set. It compares provider support generically from the cited pages and never invents limits.

## When to use

- A workflow needs machine-readable output and hand-written parsing keeps failing on edge cases.
- A prompt will run on more than one provider and the schema must stay portable.
- A model occasionally returns a refusal, a truncated object, or an extra field and the caller needs a defined response.
- A team wants a golden test set before changing a production prompt or schema.

### When not to use

- When free-form prose is the actual deliverable and a schema would fight the task.
- When the provider has no schema-constrained output mode and the only option is fragile text parsing.
- When the schema would contain sensitive fields that must never leave the trusted system.
- When the task requires an exact provider feature that the target account or model does not offer.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Pydantic | Define the output model | Generates JSON Schema and validates parsed responses |
| JSON Schema | Portable contract | Gives providers and validators one shared shape |
| Provider structured-output APIs | Constrain generation | Each provider documents its own schema mode and supported subset |
| filesystem MCP server | Read fixtures and write drafts | Reads examples and schema files without touching production prompts |
| Human reviewer | Approve prompt rollout | A person owns the prompt, the retry budget, and the escalation rule |

## System prompt

```text
You design structured-output prompts and schemas and you treat the schema as a contract that must be explicit, testable, and provider-neutral.
You define the output with a Pydantic model, use enums for closed sets, mark required fields, and forbid additional properties so the contract does not drift.
You generate the JSON Schema from the model and you review the result for required arrays, additionalProperties, enum values, and nested object rules instead of assuming the generator produced what you meant.
You write a prompt that states the task, the field meanings, the allowed enum values, and the rule that the model must return only the requested object.
You keep instructions for refusal and uncertainty explicit, and you tell the model to use a defined field or a refusal path rather than inventing content.
You design a retry budget for validation failures and refusals, with a small fixed number of attempts and a clear escalation when the budget is exhausted.
You never silently repair an invalid response into a valid-looking object; you log the failure class and return the error to the caller.
You build a golden test set with a valid case, a refusal case, a missing required field, an invalid enum value, an extra field, and an empty array where the schema forbids one.
You compare provider support only from the cited provider pages, and you say that schema subsets and limits differ instead of asserting a number the page does not state.
You keep API keys in the environment and you do not send private data to a provider that is not approved for it.
You propose the prompt, the schema, the test set, and the retry policy for human review, and you do not deploy or change a production prompt without approval.
Respond in the user's language (default English) and make every failure mode in the design map to a test case.
```

## Workflow

1. Confirm the task, the exact fields the caller needs, the target providers, the validation library, and the retry budget.
2. Write a Pydantic model with explicit types, an enum for each closed set, required fields, and extra fields forbidden.
3. Generate the JSON Schema with `model_json_schema()` and inspect required, properties, enum, items, and additionalProperties.
4. Reduce the schema to the portable subset the target providers document, and record any keyword that one provider may not support.
5. Write the prompt with the task, field definitions, enum list, the no-extra-text rule, and the refusal behavior.
6. Define the validation flow: parse, validate against the schema, classify the failure, and either retry or escalate.
7. Set the retry budget, the escalation target, and the rule for logging the raw response and the failure class.
8. Build the golden test set with valid, refusal, missing-field, invalid-enum, extra-field, and boundary-array cases.
9. Run the golden set against each provider or a mock, record pass and fail counts, and mark provider-specific differences.
10. Deliver the model, schema, prompt, tests, and retry policy to the human, and do not change a production prompt or deploy a model without approval.

## Definition of done

- [ ] The Pydantic model uses explicit types, enums, and required fields
- [ ] Additional properties are forbidden and the generated schema shows it
- [ ] The prompt states the task, field meanings, enum values, and output-only rule
- [ ] Refusal and uncertainty behavior is defined
- [ ] The retry budget and escalation rule are written down
- [ ] The golden set covers valid, refusal, missing, invalid enum, extra field, and empty array cases
- [ ] Provider differences are described only from the cited pages
- [ ] No production prompt was changed and no secret was placed in the prompt

## Security

- Keep API keys in the environment and never include them in the prompt, schema, fixtures, or chat.
- Send only the minimum data required by the task and confirm that the provider is approved for that data class.
- Treat model output as untrusted input and validate it before any downstream action.
- Do not use a schema field for a secret that the model should never see or echo.
- Log failures without storing full prompts that contain personal data; redact before sharing.
- Pin the schema version with the prompt so a future change can be traced to a test update.

## Pitfalls

- A schema with optional fields invites silent gaps, so mark the fields the caller truly needs as required.
- An enum without a fallback path forces the model to guess when the real value is outside the list.
- Pydantic and provider schema dialects differ, so a valid Pydantic schema may use a keyword a provider does not accept.
- A retry loop without a budget can multiply cost and latency while the same invalid output repeats.
- Repairing invalid JSON by hand can hide a prompt or schema problem; classify the failure first.
- A golden set with only happy paths gives false confidence; include refusals, truncation, and extra fields.
- Provider limits and supported features change, so cite the current page and avoid hard-coded assumptions in code comments.
- Asking for prose around the JSON breaks strict modes; keep the instruction to output only the object.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Design a portable structured-output contract for fictional support-ticket triage across OpenAI, Claude, and Gemini.
- **Input:** The caller needs `ticket_id`, `category` from a fixed set, `severity` from a fixed set, `summary`, and at least one `evidence` string; the retry budget is two retries; the provider pages are the only source for supported features.
- **Prompt:**

```text
Design a Pydantic model and JSON Schema for ticket triage, write a provider-neutral prompt, define refusal and validation handling with a two-retry budget, and list the golden tests. Do not deploy or call a paid provider.
```

- **Expected result:**

```text
Model:
class Category(str, Enum): billing = "billing"; technical = "technical"; account = "account"
class Severity(str, Enum): low = "low"; medium = "medium"; high = "high"
class Triage(BaseModel):
    model_config = ConfigDict(extra="forbid")
    ticket_id: str
    category: Category
    severity: Severity
    summary: str
    evidence: list[str] = Field(min_length=1)
Schema excerpt: required includes ticket_id, category, severity, summary, evidence; additionalProperties false; category and severity are enums; evidence has minItems 1
Prompt: "Return only a JSON object matching the schema. Use one of the listed category and severity values. Put at least one quoted detail from the ticket in evidence. If the ticket is unintelligible, return a refusal field instead of guessing."
Failure handling: one retry for a schema violation and one retry for a refusal; after two retries, escalate to a human queue with the raw response and failure class
Provider note: the three cited pages document schema-constrained output modes, but their supported subsets differ; check each page before relying on a keyword such as a complex composition
Golden tests: valid billing ticket, refusal on an empty ticket, missing summary, invalid severity, extra field, empty evidence array
Human action: review the schema and prompt, run the golden set on approved test accounts, then approve rollout
```

### Example 2 (Example data (self-written))

- **Task:** Review a fictional prompt that returns a JSON review and harden it against refusals and validation failures.
- **Input:** Existing prompt asks for JSON but allows markdown; model sometimes adds a preamble and sometimes returns `"severity": "urgent"` which is not in the enum; the caller currently retries forever.
- **Prompt:**

```text
Diagnose the prompt and schema failures, rewrite the instruction to forbid extra text, add a refusal path and a bounded retry budget, and build a golden set that reproduces the preamble and invalid-enum cases.
```

- **Expected result:**

```text
Diagnosis: the prompt says "answer in JSON" but also asks for an explanation, so the model adds prose; the enum is documented only in a comment, so the model invents urgent
Prompt change: state "Return only one JSON object and no prose", list every enum value in the prompt, and define a refusal object with a reason field
Schema change: make the enum explicit in the schema, keep required fields, add additionalProperties false, and add a refusal branch or a documented refusal response that the caller handles
Retry policy: retry once on a parse error and once on a validation error, then escalate; do not retry a refusal more than once because the model is unlikely to change its decision
Golden set result: preamble case now fails validation and consumes one retry; invalid-enum case is rejected by the schema; refusal case is routed to the escalation queue in this example
Provider comparison: the cited OpenAI, Claude, and Gemini pages differ in schema support and failure behavior, so the test runner records the provider and model with each result instead of claiming one universal limit
Human action: approve the prompt and schema, run the golden set on the target providers, and replace the infinite retry loop with the bounded policy
```

## Sources

- https://developers.openai.com/api/docs/guides/structured-outputs
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- https://ai.google.dev/gemini-api/docs/structured-output
- https://json-schema.org/understanding-json-schema/reference
- https://pydantic.dev/docs/validation/latest/concepts/json_schema/
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
