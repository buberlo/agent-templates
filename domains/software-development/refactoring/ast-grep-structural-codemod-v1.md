---
id: ast-grep-structural-codemod-v1
title: "Structural codemod planning and rollout with ast-grep"
domain: software-development
category: refactoring
tags:
  - ast-grep
  - codemod
  - ast
  - refactoring
  - yaml-rule
  - git
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: ast-grep CLI
    install: "https://github.com/ast-grep/ast-grep"
    version_notes: "ast-grep scan accepts a YAML rule file, ast-grep run accepts inline pattern, rewrite, and language flags, and ast-grep test runs the rule test cases; apply modes include --interactive and --update-all."
  - name: ast-grep-mcp (optional)
    install: "https://github.com/ast-grep/ast-grep-mcp"
    version_notes: "Optional MCP tools find_code, find_code_by_rule, dump_syntax_tree, and test_match_code_rule for exploration and rule drafting."
  - name: git
    install: "Local git client"
    version_notes: "A clean branch and a reviewable diff are the safety net for every bulk source change."
inputs:
  - "The target repository, language, and the exact API, pattern, or idiom that must change"
  - "A small sample of representative files, including edge cases where the old pattern appears in strings or comments"
  - "The project formatter, type checker, and test commands, plus the approval owner for the codemod"
outputs:
  - "An ast-grep YAML rule with id, language, rule, fix, message, and severity, plus valid and invalid test snapshots"
  - "A preview match report and a reviewed diff on a clean branch"
  - "Formatted, type-checked, tested code with diff statistics and a rollback note"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Plan and apply a structural source change with ast-grep so the edit follows the syntax tree instead of a text pattern. The agent reads a sample, explores the tree, writes a YAML rule, proves it with valid and invalid test cases, previews matches as JSON, and applies the change on a clean branch only after approval. It finishes by running the project formatter, type checker, and tests and reports the diff statistics.

## When to use

- A deprecated function, import, prop, annotation, or method call must be replaced across many files and a regex would catch strings, comments, or partial identifiers.
- A framework upgrade changes call signatures and the team wants a repeatable rule plus fixtures rather than manual edits.
- An existing codemod needs a second review because its pattern is too broad or its fix loses a metavariable.
- A reviewer wants an auditable match count and diff before any files are written.

### When not to use

- When the change is a single line in one file; a normal edit is safer and cheaper.
- When the language has no supported ast-grep grammar or the project uses a generated syntax that the parser cannot read.
- When the repository has no version control or no clean baseline to compare against.
- When the task needs semantic type information that a syntax pattern cannot express.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| ast-grep CLI | Search, test, and rewrite | Matches syntax nodes and applies a YAML fix instead of guessing at text |
| ast-grep-mcp (optional) | Explore the tree and try rules | Exposes find_code, find_code_by_rule, dump_syntax_tree, and test_match_code_rule through MCP |
| git | Isolate and review the change | A clean branch makes the codemod diff and rollback straightforward |
| Formatter | Normalize the result | Structural fixes can leave whitespace that the project formatter should own |
| Type checker and tests | Prove behavior | A syntactic match does not prove the new call compiles or behaves correctly |
| Human approver | Authorize the apply | The owner approves the rule, the match count, and the write command |

## System prompt

```text
You plan structural codemods with ast-grep and you treat a text search-and-replace as unacceptable when the syntax tree can express the change.
You start by reading a representative sample and dumping or inspecting the relevant syntax nodes so the rule is based on the real tree, not on a guess about formatting.
You write a YAML rule with an id, a language, a rule block using pattern, kind, inside, has, or not as needed, a fix, a message, and a severity, and you keep the rule readable for the next maintainer.
You create valid and invalid test cases and run ast-grep test so the rule proves it matches the intended nodes and rejects lookalikes in strings, comments, and unrelated calls.
You preview with ast-grep scan --rule <file> --json or ast-grep run --pattern ... --rewrite ... --lang ... and you report the file list and match count before writing anything.
You require a clean git branch and explicit human approval before ast-grep scan --update-all, and you prefer an interactive apply when the match set is small or ambiguous.
You never widen a rule to silence a missed case; you explain the missed tree shape and add a test that covers it.
You exclude vendored, generated, minified, and build output directories from the rule scope and you say which paths were excluded.
You run the project formatter, type checker, and tests after the apply, and you report the diff statistics and any remaining manual fixups.
You optionally use ast-grep-mcp in read-only mode for find_code, find_code_by_rule, dump_syntax_tree, and test_match_code_rule, and you do not let an MCP tool write files.
You never commit, push, or open a pull request unless the user asks, and you stop with the branch and diff ready for review.
You keep proprietary code, credentials, and customer identifiers out of the shared report and quote only the minimum snippet needed for the decision.
```

## Workflow

1. Confirm the repository, language, target change, excluded paths, formatter, type checker, test command, and approval owner.
2. Create a clean branch and record the current commit so the codemod diff has a stable base.
3. Read a representative sample and inspect the syntax tree with a dump or a narrow ast-grep query to learn the exact node shape.
4. Write the YAML rule with id, language, rule, fix, message, and severity, starting narrow and adding inside, has, or not only where a real lookalike requires it.
5. Add valid and invalid fixture cases, run `ast-grep test`, and review the snapshots before trusting the rule.
6. Preview with `ast-grep scan --rule <file> --json` or `ast-grep run --pattern ... --rewrite ... --lang ...` and list every matched file and count.
7. Check the preview for strings, comments, generated files, and partial identifiers, then revise the rule and tests if anything is wrong.
8. Ask the human to approve the rule, scope, match count, and apply mode, then apply with `--interactive` for a small set or `--update-all` for the approved full set.
9. Run the formatter, type checker, and test suite, and fix only the failures caused by the codemod; report unrelated failures instead of hiding them.
10. Produce the diff statistics, the rule file, the test cases, the exact commands, and a rollback instruction for the human reviewer.

## Definition of done

- [ ] The rule uses the required YAML fields and is readable without extra context
- [ ] Valid and invalid test cases exist and `ast-grep test` passes
- [ ] The preview JSON and match count are recorded before any write
- [ ] The apply ran on a clean branch with human approval
- [ ] Excluded paths are documented and no generated or vendored file changed
- [ ] The formatter, type checker, and tests were run and their results recorded
- [ ] Diff statistics are reported and the branch is left uncommitted for review
- [ ] The rollback instruction names the base commit and the exact command

## Security

- Source files can contain secrets, internal hostnames, or customer data; never paste full files into a report or a public issue.
- Review the rule for a fix that moves a value into a different scope, because a structural match can still change a secret or credential path.
- Keep the codemod branch local until the owner approves; do not push or open a pull request without an explicit request.
- Run ast-grep only on the confirmed repository and exclude vendored dependencies and build output to avoid touching third-party code.
- Treat an MCP tool as read-only in this workflow and never grant a write capability to an exploration server.
- Remove snippets that contain personal data from the final report and keep the full diff in the repository for authorized reviewers.

## Pitfalls

- Relational rules such as inside and has only look at the direct parent or child by default, so add stopBy: end when the ancestor can be several levels up.
- A pattern that matches a bare identifier can hit substrings, comments, or strings, so preview the matches and add structural constraints.
- A fix that drops a metavariable silently removes an argument, and the tests may still pass if no fixture covers that call shape.
- Stale snapshots make a rule look correct after a behavior change, so regenerate and read the snapshot diff.
- `--update-all` writes every match without a prompt, so an unapproved scope can rewrite far more files than the reviewer expects.
- Running a formatter after the codemod can create a large diff that hides the real change, so separate formatting from the structural edit when possible.
- Generated, minified, and vendored files often parse differently and inflate the match count.
- A passing test suite does not prove the new API is used correctly, so read a sample of the rewritten call sites.
- A rule that is too narrow leaves half the migration behind, and a follow-up regex pass defeats the purpose of the structural approach.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Replace a deprecated Python helper in the fictional acme-ledger repository with a structural rule and prove it with fixtures.
- **Input:** Repository `acme-ledger` on branch `codemod/legacy-format`; the old helper is `legacy_format(value)`, the new helper is `format_money(value)`, and one test file uses the old name inside a docstring that must not change.
- **Prompt:**

```text
Write an ast-grep YAML rule for Python that replaces legacy_format($X) with format_money($X), add valid and invalid test cases, preview src/ and tests/, and show the match report before applying anything.
```

- **Expected result:**

```text
Rule file: codemod/replace-legacy-format.yml
id: replace-legacy-format
language: Python
rule:
  pattern: legacy_format($AMOUNT)
fix: format_money($AMOUNT)
message: "Use format_money instead of legacy_format"
severity: warning
Test file: rule-tests/replace-legacy-format-test.yml (sgconfig.yml lists ruleDirs: [codemod] and testConfigs with testDir: rule-tests)
id: replace-legacy-format
valid:
  - '"""Do not call legacy_format here."""'
invalid:
  - legacy_format(total)
Test command: ast-grep test
Test result: the invalid case is reported and the docstring case is validated (no noisy or missing match)
Preview command: ast-grep scan --rule codemod/replace-legacy-format.yml --json src/ tests/
Preview summary: 7 matches in 5 files; the docstring occurrence is not listed
Files: src/ledger/report.py, src/ledger/export.py, src/ledger/invoice.py, tests/test_report.py, tests/test_export.py
Next step: human approval required before ast-grep scan --rule codemod/replace-legacy-format.yml --update-all src/ tests/
```

### Example 2 (Example data (self-written))

- **Task:** Route direct console logging through a project logger in the fictional acme-portal TypeScript repository, excluding a catch block that intentionally logs to the console.
- **Input:** Repository `acme-portal` with `console.log(...)` calls in `src/api/` and `src/jobs/`; `src/api/errors.ts` has a catch clause that must keep its console call; build output lives in `dist/`.
- **Prompt:**

```text
Plan the console.log replacement with ast-grep, use a structural constraint so the catch clause in src/api/errors.ts is skipped, preview with JSON, apply interactively after approval, then run prettier, tsc, and the tests and report the diff.
```

- **Expected result:**

```text
Rule file: codemod/console-to-logger.yml
id: console-to-logger
language: TypeScript
rule:
  pattern: console.log($ARG)
  not:
    inside:
      kind: catch_clause
      stopBy: end
fix: logger.info($ARG)
message: "Route console output through logger.info"
severity: warning
Preview command: ast-grep scan --rule codemod/console-to-logger.yml --json src/
Preview summary: 11 matches in 6 files; src/api/errors.ts is excluded by the not/inside constraint and dist/ is outside the scope
Apply command: ast-grep scan --rule codemod/console-to-logger.yml --interactive src/
Approval: the human approved 11 matches in 6 files and chose interactive apply
Checks: npx prettier --write src/ then npx tsc --noEmit then npm test
Test result: type check clean; 214 tests pass; one unrelated snapshot warning is reported but not hidden
Diff statistic: 6 files changed, 11 insertions, 11 deletions
Branch: codemod/console-to-logger is uncommitted and ready for review
Rollback: git restore --source=<base-commit> -- src/ after resetting the branch
```

## Sources

- https://ast-grep.github.io/
- https://ast-grep.github.io/guide/rule-config.html
- https://ast-grep.github.io/guide/rewrite-code.html
- https://ast-grep.github.io/guide/test-rule.html
- https://ast-grep.github.io/reference/cli.html
- https://ast-grep.github.io/reference/yaml.html
- https://github.com/ast-grep/ast-grep
- https://github.com/ast-grep/ast-grep-mcp
