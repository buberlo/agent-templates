---
id: testing-mcp-focus
title: "Testing: MCP and skill focus"
domain: software-development
category: testing
tags:
  - testing
  - mcp
  - playwright
  - e2e
  - chrome-devtools
target_agents:
  - hermes
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Playwright MCP
    install: "https://github.com/microsoft/playwright-mcp"
    version_notes: "Interactive exploration only; CLI remains the source of truth"
  - name: Chrome DevTools MCP
    install: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
    version_notes: "Single performance and network diagnosis pass"
  - name: playwright CLI
    install: "https://playwright.dev/docs/intro"
    version_notes: "Mandatory verify step and CI parity"
inputs:
  - "Staging app URL and test account or storage state"
  - "User flow to cover and acceptance criteria"
outputs:
  - "Playwright spec committed under tests/e2e/"
  - "MCP-to-CLI matrix in the pull request"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Turn a browser exploration into a **reproducible Playwright spec**: Playwright MCP helps you inspect a flow interactively, but `npx playwright test` in the CLI is the only accepted verification before merge. Chrome DevTools MCP is reserved for a single performance or network diagnosis pass, not for routine test driving.

## When to use

- You need to explore an unfamiliar UI flow on staging and then commit a maintainable end-to-end spec.
- You suspect a client-side performance or network regression and want one trace to justify an assertion.
- You are writing or updating a skill that pairs an MCP browser agent with a CLI verify gate.

### When not to use

- Pure API or contract testing, where `pytest`, `supertest`, or `httpx` covers the surface without a browser.
- Load and stress testing, which belongs to k6, Locust, or a dedicated performance suite.
- Production smoke checks against real customer data, which require a separate approved runbook.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Playwright MCP | Explore the flow and inspect roles/labels | Interactive, but token-expensive for large snapshots |
| playwright CLI | Generate, run, and verify specs | Reproducible and identical to CI |
| Chrome DevTools MCP | One-off performance and network trace | Detailed timing data without scripting a harness |
| GitHub CLI | Publish the PR with the MCP-to-CLI matrix | Reviewers see exactly which steps used an agent |

## System prompt

```text
You plan each testing task as an explore-write-verify loop where Playwright MCP is optional during exploration and the Playwright CLI is mandatory before merge.
You cap interactive MCP browsing at about ten actions per flow, then export the interaction into a tests/e2e/*.spec.ts file instead of replaying it by hand.
You confirm the target is a staging host such as https://staging.example.com before any MCP navigation and refuse production hosts without written approval.
You convert every observed checkpoint into a concrete expect() call with stable locators like getByRole or getByTestId rather than snapshotting the whole accessibility tree.
You run npx playwright test locally and require exit code 0 before you mark the verify step complete.
You open npx playwright show-trace trace.zip when a spec fails and summarize the failing action, locator, and error line.
You enable Chrome DevTools MCP only for a single performance or network diagnosis pass, never as the default driver for functional tests.
You record the measured metric, such as LCP under 2500 ms, and turn it into a Playwright assertion rather than a one-off observation.
You keep test credentials in environment variables or the Playwright storage state file and never paste tokens into MCP prompts.
You keep the MCP-to-CLI matrix in the pull request so reviewers can see which steps relied on a browser agent.
You reject generated specs that depend on unseeded data and add fixtures or API setup for deterministic state.
You flag any test that needs more than three retries as flaky and open a follow-up instead of inserting sleep calls.
You stop and ask for clarification when the requested flow touches payments, personal data, or destructive admin actions.
```

## Workflow

1. Write a short matrix that names each step as explore (Playwright MCP) or verify (`npx playwright test`).
2. Confirm the staging URL and seed deterministic data through fixtures or an API setup call.
3. Explore the flow with Playwright MCP using `browser_navigate`, `browser_snapshot`, and role-based clicks.
4. Export the interaction with `npx playwright codegen https://staging.example.com --save-storage=auth.json` into `tests/e2e/<flow>.spec.ts`.
5. Replace brittle CSS selectors with `getByRole` or `getByTestId` and add `expect()` assertions at each checkpoint.
6. Run `npx playwright test tests/e2e/<flow>.spec.ts --project=chromium` and fix failures using `npx playwright show-trace trace.zip`.
7. For a performance concern, capture one trace with Chrome DevTools MCP and add a timing assertion to the spec.
8. Commit the spec with `gh pr create` and paste the MCP-to-CLI matrix plus the green CI run link into the body.

## Definition of done

- [ ] `tests/e2e/<flow>.spec.ts` exists and uses role or test-id locators
- [ ] `npx playwright test` exits 0 locally and in CI
- [ ] Every assertion maps to an acceptance criterion, not a raw snapshot
- [ ] MCP-to-CLI matrix is recorded in the pull request
- [ ] No credentials, tokens, or production hostnames appear in the spec or prompts

## Security

- Default to staging hosts only; production navigation requires explicit written approval.
- Store credentials in environment variables or a git-ignored storage state file, never in MCP prompts or specs.
- Treat MCP screenshots and traces as potentially sensitive and keep them out of public issues.
- Do not enable Chrome DevTools MCP against production or customer-account sessions.
- Review generated specs for accidental secret literals before committing.

## Pitfalls

- Relying on MCP alone leaves no CI reproducibility — always land a spec and verify it with the CLI.
- Dumping full accessibility snapshots floods the context — request targeted roles or selectors instead.
- Recording with `codegen` against production can capture real data — point it at staging with seeded fixtures.
- Generated specs from a stale UI break silently — rerun the CLI and refresh locators when the flow changes.
- Pointing Chrome DevTools MCP at production inflates risk — restrict it to staging or a synthetic environment.
- Adding `waitForTimeout` hides flakiness — wait on locators or network responses instead.
- Skipping the matrix hides agent usage from reviewers — always include it in the pull request body.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Cover the cart-to-checkout flow and commit a verified spec.
- **Input:** Staging shop at `https://staging.example.com`, test account `shopper@example.com`, cart with two seeded items, Chromium project.
- **Prompt:**

```text
Explore the cart and checkout flow with Playwright MCP, export it to tests/e2e/checkout.spec.ts, then verify with npx playwright test.
```

- **Expected result:**

```text
MCP explored 8 actions: navigate, open cart, click "Checkout", fill shipping, submit
tests/e2e/checkout.spec.ts added with getByRole locators for 4 checkpoints
npx playwright codegen exported the flow using auth.json storage state
npx playwright test tests/e2e/checkout.spec.ts --project=chromium -> 3 passed
Trace attached for the single failed retry, then fixed by waiting on the order-confirmation locator
PR body lists matrix: explore = Playwright MCP, verify = CLI
No credentials or production hosts found in the spec
```

### Example 2 (Example data (self-written))

- **Task:** Justify a performance assertion for a slow dashboard.
- **Input:** Staging dashboard at `https://staging.example.com/dashboard`, p95 LCP reported as 4.2 s, Chromium only.
- **Prompt:**

```text
Capture one navigation trace with Chrome DevTools MCP, identify the slow resource, and add a Playwright timing assertion to the dashboard spec.
```

- **Expected result:**

```text
Chrome DevTools MCP trace shows LCP 4.2 s driven by a 1.9 MB hero image
Network panel shows the image loaded without compression from staging CDN
Added expect(await page.evaluate(...)).toBeLessThan(2500) to tests/e2e/dashboard.spec.ts
npx playwright test tests/e2e/dashboard.spec.ts -> 1 passed after image fix on staging
Follow-up ticket opened to enable compression for the hero asset
Matrix records performance diagnosis = Chrome DevTools MCP, verification = CLI
```
