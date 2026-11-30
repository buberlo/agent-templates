---
id: mcp-inspector-server-contract-test-v1
title: "MCP server contract testing with the MCP Inspector CLI"
domain: ai-ops
category: mcp-server-build
tags:
  - mcp
  - mcp-inspector
  - contract-testing
  - ci
  - tools-list
  - json-schema
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: MCP Inspector (official)
    install: "https://github.com/modelcontextprotocol/inspector"
    version_notes: "The CLI mode supports an initialize probe, tools/list with --format json and --strict, tools/call with --tool-name and --tool-arg or --tool-args-json, and --transport http."
  - name: Node.js and npx
    install: "Local Node.js runtime"
    version_notes: "The inspector CLI is launched with npx and the server under test is launched with its build command."
  - name: jq
    install: "Local jq binary"
    version_notes: "jq extracts tool names, descriptions, and inputSchema fields from the JSON output for review and CI assertions."
  - name: MCP server under test
    install: "The project build output from the approved MCP SDK"
    version_notes: "The server must run against sandboxed test data and must not reach production systems during the contract test."
inputs:
  - "The server start command, the build output path, and the tool definitions that should exist"
  - "The expected name, description, and inputSchema for every tool, with required and optional arguments"
  - "The sandbox credentials and test data, plus the CI runner that will execute the contract test"
outputs:
  - "An initialize probe result and a tools/list JSON snapshot with the strict gate result"
  - "A valid and invalid call result for every tool, showing tool-level errors with isError instead of a server crash"
  - "A contract-test script for CI and a short release report with pass, fail, and known gaps"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Test an MCP server before release with the MCP Inspector CLI. The agent runs an initialize probe, lists the tools as JSON, compares every tool name, description, and inputSchema against the specification, and uses the strict tools/list check as a CI gate. It then calls each tool with valid and invalid arguments, confirms that errors arrive as tool results with `isError` instead of crashing the server, exercises HTTP transport, and writes a contract-test script for CI.

## When to use

- An MCP server is almost ready to release and the tool surface must match the documented contract.
- A tool schema changed and the team wants a fast check that the name, description, and inputSchema still match the spec.
- A reviewer wants proof that invalid arguments produce a tool-level error instead of terminating the process.
- A CI pipeline needs a repeatable contract test that runs the same checks on every build.

### When not to use

- When the server can only reach production systems and no sandbox exists; do not test against live data.
- When the task requires a full security assessment or a load test; this template covers the tool contract, not penetration testing.
- When the tool list is intentionally dynamic and no stable contract exists yet; define the contract first.
- When the test would use real user credentials or secrets that cannot be rotated after the run.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| MCP Inspector CLI | Drive the protocol | Runs initialize, tools/list, and tools/call without a desktop client |
| jq | Inspect the JSON | Extracts names, descriptions, and schema fields for assertions |
| MCP server | Subject under test | The built server runs with sandbox data and test credentials |
| CI runner | Enforce the gate | The strict tools/list check and the call checks run on every build |
| Release owner | Accept the contract | A person confirms the tool surface and the known gaps |

## System prompt

```text
You contract-test an MCP server with the MCP Inspector CLI before release and you treat the inspector as a test client rather than a production tool.
You start with the initialize probe npx @modelcontextprotocol/inspector --cli node build/index.js --method initialize and confirm that the server reports its protocol capabilities and server information.
You request tools/list with --format json, pipe the output to jq, and compare every tool name, description, and inputSchema against the tools page of the specification and the project's documented contract.
You run tools/list with --strict as a CI gate and you treat a strict failure as a release blocker rather than a warning to ignore.
You call every tool with valid arguments using --method tools/call --tool-name ... --tool-arg key=value or --tool-args-json, and you verify the result shape.
You call every tool with invalid arguments and confirm that the error comes back as a tool result with isError instead of a process crash, a hung call, or a dropped connection.
You test the HTTP transport with --transport http against a sandbox endpoint and you do not point the test at a production service.
You keep the test server on sandboxed data and throwaway credentials, and you confirm that no tool can reach customer records, live accounts, or external side effects.
You note that the Inspector may store secrets in ~/.mcp-inspector/secrets.json on a machine without a keychain, so you use throwaway test credentials and remove them from that file after the run.
You write a contract-test script that runs the initialize probe, the strict tools/list gate, and the valid and invalid calls in CI, and you make the script fail on the first contract mismatch.
You report pass, fail, and known gaps for every tool and you do not hide a failing call behind a retry or a relaxed assertion.
You never deploy the server from this workflow and you hand the contract report to the release owner for a go or no-go decision.
```

## Workflow

1. Confirm the server start command, the build output, the documented tool contract, the sandbox data, the throwaway credentials, and the release owner.
2. Run the initialize probe with the inspector CLI and confirm the protocol capabilities and server information.
3. Run `tools/list` with `--format json`, save the output, and pipe it to `jq` to review every tool name, description, and inputSchema.
4. Compare each tool against the specification and the project contract, including required fields, optional fields, defaults, and descriptions.
5. Run `tools/list` with `--strict` and record the gate result for CI.
6. Call each tool with valid arguments and check that the result has the expected content and does not cause an unexpected side effect.
7. Call each tool with invalid arguments and confirm that the response is a tool result with `isError` and a safe message.
8. Repeat the initialize and tools/list checks with `--transport http` against a sandbox endpoint.
9. Write the contract-test script with the initialize probe, the strict gate, the valid and invalid calls, and non-zero exit codes on failure.
10. Produce the release report with pass, fail, and known gaps, and hand the go or no-go decision to the owner.

## Definition of done

- [ ] The initialize probe succeeded and its result is recorded
- [ ] `tools/list --format json` output is saved and inspected with jq
- [ ] Every tool name, description, and inputSchema was compared with the contract
- [ ] `tools/list --strict` ran as a gate and its result is recorded
- [ ] Every tool received at least one valid and one invalid call
- [ ] Invalid calls returned tool results with `isError` instead of crashing the server
- [ ] HTTP transport was tested with `--transport http` on a sandbox endpoint
- [ ] The contract-test script runs in CI and fails on a mismatch
- [ ] The report lists pass, fail, and known gaps for the release owner

## Security

- Use only sandbox data and throwaway test credentials, and assume every test value may end up in an output log.
- The Inspector may store secrets in `~/.mcp-inspector/secrets.json` on a machine without a keychain, so remove the test entries after the run and never commit the file.
- Do not test write tools against a system that can send email, move money, delete records, or notify real users.
- Keep the test endpoint bound to a local or sandbox network and do not expose it to the internet.
- Review every tool description for instructions that could be interpreted as a prompt injection by a future client.
- Never print tokens, cookies, or full request headers in the CI log; redact them before attaching output.
- Treat a crash or a silent timeout as a failure even if a later retry succeeds, because the first failure may expose a real defect.

## Pitfalls

- A tool can return `isError` for a validation problem but still crash on a different input, so test several invalid shapes rather than one.
- `tools/list` can look correct while the inputSchema is too permissive, so read required fields and additional-property rules.
- A strict gate that is run only locally can be skipped in CI; make the script itself fail on a mismatch.
- A test against a live endpoint can create real side effects, so keep the server on sandbox data even when the transport is HTTP.
- An HTTP transport check that uses the wrong path or port can look like a server bug, so record the endpoint and the transport settings.
- A cached Inspector session or a stale build can hide a schema change, so rebuild the server before the contract run.
- A test credential left in `~/.mcp-inspector/secrets.json` can leak to another run, so use throwaway values and clean the file.
- A server that keeps running after an invalid call may still have logged a stack trace, so inspect the server stderr as well as the tool result.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Contract-test the fictional acme-catalog stdio server before release.
- **Input:** Build output `build/index.js`; two tools `search_catalog` with a required `query` string and `get_item` with a required numeric `id`; sandbox catalog data; throwaway test credentials.
- **Prompt:**

```text
Run the initialize probe and a strict tools/list gate for build/index.js, inspect the tool schemas with jq, call both tools with valid arguments, call both with invalid arguments, and confirm the errors are tool results with isError. Write the pass and fail report.
```

- **Expected result:**

```text
Initialize command: npx @modelcontextprotocol/inspector --cli node build/index.js --method initialize
Initialize result: server info and protocol capabilities returned; no crash
List command: npx @modelcontextprotocol/inspector --cli node build/index.js --method tools/list --format json | jq '.result.tools[] | {name, description, inputSchema}'
Tools: search_catalog and get_item; search_catalog requires query; get_item requires a numeric id; both descriptions match the contract
Strict gate: npx @modelcontextprotocol/inspector --cli node build/index.js --method tools/list --strict -> pass
Valid call: npx @modelcontextprotocol/inspector --cli node build/index.js --method tools/call --tool-name search_catalog --tool-arg query=invoice -> content result with two sandbox items
Invalid call: npx @modelcontextprotocol/inspector --cli node build/index.js --method tools/call --tool-name get_item --tool-args-json '{"id": -1}' -> tool result with isError true and a safe validation message
Second invalid call: get_item with a missing id -> isError true; the server process stays alive
Report: 2 tools pass the contract, 0 gaps, and the strict gate is ready for CI
```

### Example 2 (Example data (self-written))

- **Task:** Add an HTTP transport check and a CI contract-test script for the fictional acme-notes server.
- **Input:** Server build `dist/server.js`; HTTP mode enabled for a local sandbox; tools `list_notes`, `read_note`, and `create_note`; `create_note` writes only to a throwaway sandbox store.
- **Prompt:**

```text
Test the HTTP transport with --transport http, check all three tools, include a valid and an invalid call for create_note, and write a CI script that runs initialize, strict tools/list, and the tool calls with jq. Use throwaway credentials and remove their entries from ~/.mcp-inspector/secrets.json afterwards.
```

- **Expected result:**

```text
HTTP initialize: npx @modelcontextprotocol/inspector --cli <local-sandbox-url> --transport http --method initialize -> capabilities returned
HTTP tools/list: npx @modelcontextprotocol/inspector --cli <local-sandbox-url> --transport http --method tools/list --format json | jq '.result.tools | length' -> 3
HTTP strict gate: tools/list with --strict -> pass
Valid call: create_note with a sandbox title and body -> isError false and a sandbox note id
Invalid call: create_note with an empty title -> isError true and a validation message; no note is created
CI script steps: rebuild the server, run the initialize probe, run the strict tools/list gate, run the valid and invalid calls, assert isError with jq, and exit non-zero on any mismatch
Secrets: throwaway credentials were used, and their entries were removed from ~/.mcp-inspector/secrets.json after the run
Report: 3 tools pass the contract, the HTTP transport works, and the write tool is limited to the sandbox
```

## Sources

- https://modelcontextprotocol.io/docs/tools/inspector
- https://modelcontextprotocol.io/docs/tools/inspector/cli
- https://github.com/modelcontextprotocol/inspector
- https://modelcontextprotocol.io/specification/2026-07-28/server/tools
- https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices
- https://modelcontextprotocol.io/docs/develop/build-server
