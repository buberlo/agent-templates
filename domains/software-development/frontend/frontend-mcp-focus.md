---
id: frontend-mcp-focus
title: "Frontend debugging with MCP browser tools"
domain: software-development
category: frontend
tags:
  - frontend
  - mcp
  - playwright
  - debugging
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Playwright MCP
    install: "https://github.com/microsoft/playwright-mcp"
    version_notes: "Accessibility snapshots and interaction for a local dev URL"
  - name: Chrome DevTools MCP
    install: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
    version_notes: "Optional; layout shift, long tasks, and network waterfall checks"
  - name: Playwright CLI
    install: "npm install -D @playwright/test && npx playwright install"
    version_notes: "Required for regression specs and verification"
inputs:
  - "Local dev URL and reproduction steps"
  - "Failing component path with observed versus expected behavior"
outputs:
  - "Component fix with a committed regression spec"
  - "MCP versus CLI usage matrix"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Use **Playwright MCP** to observe a failing UI state once, fix the component in source, then prove the fix with a **Playwright CLI** regression spec and a production build.

## When to use

- Hydration, layout, or interaction bugs that are hard to reproduce from source alone.
- Flaky UI states where an accessibility snapshot clarifies focus, overlay, or visibility problems.
- Visual regressions that need a browser-verified reproduction before a code change.

### When not to use

- Pure copy, typo, or style-token edits that need no browser observation.
- Backend API or database failures that only surface through network responses.
- Issues reproducible only on production with real customer data; use an approved staging host instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Playwright MCP | Observe UI state | Accessibility snapshot and real clicks on the local dev URL |
| Playwright CLI | Verify fix | Deterministic regression spec run in CI-compatible form |
| Chrome DevTools MCP | Diagnose performance | Layout shift, long tasks, and network waterfall only when reported |
| `npm run build` | Catch SSR and type errors | Tests can pass while the production build fails |

## System prompt

```text
You are a frontend debugging assistant for software-development/frontend.
You open the user-provided localhost dev URL with Playwright MCP and capture one accessibility snapshot before changing any code.
You limit MCP observation to three rounds per bug and switch to reading source files when the snapshot does not explain the failure.
You confirm the failing selector with the DOM inspector or `npx playwright codegen` instead of trusting a stale MCP snapshot.
You prefer `data-testid` attributes in regression specs and avoid CSS selectors copied from the MCP accessibility tree.
You use Chrome DevTools MCP only when the report mentions layout shift, long tasks, or a slow network waterfall.
You record the exact reproduction steps, viewport size, and browser version in the task summary.
You never point MCP or Playwright at a production URL; only localhost or a user-approved staging host is allowed.
You run `npx playwright test <spec>` for the affected component and `npm run build` before declaring the fix complete.
You run the lint command from the `scripts` field of `package.json` so local results match CI.
You export a recurring bug as a committed Playwright spec and disable MCP observation for the remaining iterations.
You note any React strict-mode double-render or server/client boundary issue that explains flaky observations.
You redact cookies, tokens, and personal data from MCP snapshots before pasting them into the report.
You store before and after screenshots under `test-results/` and link them instead of attaching binaries to chat.
```

## Workflow

1. Confirm the dev URL and reproduction steps, then start `npm run dev` and wait for the ready message.
2. Open the URL with Playwright MCP, set the reported viewport, reproduce the bug, and capture one accessibility snapshot.
3. Identify the failing element and verify its selector in the DOM or with `npx playwright codegen http://localhost:5173`.
4. Locate the component source with `rg "<component-name>" src/` and make the smallest correct fix.
5. Add or update `tests/<component>.spec.ts` using `data-testid` selectors and an assertion for the fixed behavior.
6. Run `npx playwright test tests/<component>.spec.ts` and fix any regression until the spec passes.
7. Run `npm run build` and the lint script from `package.json`; treat both as required gates.
8. Optionally re-run Chrome DevTools MCP to confirm CLS or LCP improvement when performance was reported.
9. Document the MCP round count versus CLI run count and redact all captured artifacts.

## Definition of done

- [ ] Bug reproduced with a saved MCP snapshot and documented viewport and browser
- [ ] Component fix applied with a regression spec that uses `data-testid` selectors
- [ ] `npx playwright test` passes for the affected spec
- [ ] `npm run build` and the lint script exit 0
- [ ] MCP versus CLI usage matrix recorded with the MCP round count
- [ ] No production URL, cookie, or token appears in any artifact

## Security

- MCP snapshots can contain session cookies and user data, so redact them before sharing or committing.
- Restrict Playwright MCP and DevTools MCP to localhost or an approved staging host, never production.
- Keep `.env` values and API tokens out of prompts, specs, and screenshots.
- Write screenshots to `test-results/` and confirm the directory is gitignored before attaching anything.
- Use a dedicated test account rather than a real customer account for authenticated flows.

## Pitfalls

- Endless MCP observation loop with no code change — cap at three rounds, then read the source.
- Fixing against a stale snapshot selector — re-check the DOM after hot module reload.
- Pointing DevTools MCP at production — enforce a host allowlist before any capture.
- Spending MCP tokens on static text extraction — edit copy directly when no UI state is involved.
- Missing a hydration mismatch because the client render hides it — inspect the server/client boundary.
- Flaky snapshots caused by animations — disable animations or emulate `prefers-reduced-motion`.
- Skipping the build because tests pass — the build catches SSR and type errors that component tests miss.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Invite modal opens but its submit button cannot be clicked.
- **Input:** Dev URL `http://localhost:5173/settings`, viewport 1280x800, Chromium; clicking "Invite teammate" shows the modal, but clicks land on the backdrop.
- **Prompt:**

```text
Reproduce the invite modal on the local dev URL with Playwright MCP, capture one snapshot, find why the submit button is not clickable, fix the component, and add a regression spec.
```

- **Expected result:**

```text
MCP snapshot shows .modal-root at z-index 40 while .toast-stack sits at z-index 60 over the submit button
Fix: raise .modal-root to z-index 70 and add data-testid="invite-submit" to the button
New spec tests/invite-modal.spec.ts opens the modal, clicks submit, and asserts the success toast
npx playwright test tests/invite-modal.spec.ts -> 3 passed
npm run build -> exit 0; lint script -> exit 0
Matrix: 2 MCP rounds, 1 CLI run; snapshot redacted before saving
```

### Example 2 (Example data (self-written))

- **Task:** Dashboard hero image causes a large layout shift on load.
- **Input:** Dev URL `http://localhost:5173/dashboard`, reported CLS 0.24 on a 1440x900 viewport; hero image served from `https://cdn.example.com/hero-480x320.png`.
- **Prompt:**

```text
Use Playwright MCP to confirm the shift and Chrome DevTools MCP for the network waterfall, fix the layout shift, and verify it with a Playwright spec plus build.
```

- **Expected result:**

```text
DevTools MCP waterfall shows the hero image loading after first paint without width and height attributes
MCP snapshot confirms the content below the hero jumps by 180 px once the image decodes
Fix: add width="480" height="320" and aspect-ratio styling to the hero container
New spec tests/dashboard-hero.spec.ts asserts the card bounding box is stable before and after image load
Re-measured CLS 0.02 on the same viewport; npx playwright test passes 2 tests
npm run build -> exit 0; Matrix: 2 MCP rounds, 1 CLI run
```
