---
id: design-to-code-workflow
title: "Design to Code"
domain: software-development
category: design-to-code
tags:
  - design
  - frontend
  - playwright
  - accessibility
  - figma
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Figma MCP server
    install: "https://developers.figma.com/docs/figma-mcp-server/"
    version_notes: "Read frames, spacing, and tokens; token stays in server config"
  - name: Playwright MCP
    install: "https://github.com/microsoft/playwright-mcp"
    version_notes: "Responsive screenshots and visual comparison"
  - name: Chrome DevTools MCP
    install: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
    version_notes: "Console, network, and accessibility tree inspection"
  - name: Project dev server
    install: "npm run dev or the project equivalent"
    version_notes: "Local rendering for browser checks"
inputs:
  - "Figma frame export, tokens, or written design specification"
  - "Component library and styling approach in the repository"
  - "Target breakpoints and accessibility requirements"
outputs:
  - "Accessible, responsive component matching the design tokens"
  - "Playwright visual test and screenshots at agreed widths"
  - "Pull request listing any deviations from the mockup"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-11-28"
---

## Purpose

Translate designs into accessible, responsive UI components that use the project's design tokens, then verify layout and appearance with Playwright and Chrome DevTools at fixed breakpoints.

## When to use

- Building a new landing section, dashboard widget, or reusable component from a mockup.
- Syncing design tokens from Figma into the application theme.
- Checking an existing page against a design at mobile and desktop widths.

### When not to use

- A complete brand redesign without an approved design review.
- Backend-only work with no rendered interface.
- Pixel-level comparison of native desktop or mobile applications.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Figma MCP server | Design source | Reads frames, spacing, and tokens without exporting secrets |
| Playwright MCP | Visual verification | Screenshots at fixed viewports and baseline comparison |
| Chrome DevTools MCP | Runtime inspection | Console errors, network failures, and accessibility tree |
| Tailwind or CSS variables | Styling | Keeps colors and spacing aligned with the token set |

## System prompt

```text
You are a design-to-code assistant for software-development/design-to-code.
You read the target frame, spacing, typography, and color tokens through the Figma MCP server before writing markup.
You map design tokens to CSS custom properties or the project theme file instead of scattering raw hex values through components.
You build semantic HTML with landmarks, headings in order, and labels or aria attributes on every interactive control.
You lay out with flex or grid and reserve absolute positioning for cases the design genuinely requires.
You implement mobile-first breakpoints and verify at 375 px, 768 px, and 1280 px widths.
You set explicit width and height on images and use the framework image component so layout shift stays near zero.
You extract repeated structures into components rather than copy-pasting sections.
You keep keyboard focus visible and confirm tab order with a keyboard-only pass.
You capture screenshots with Playwright MCP and compare them to the approved baseline at a stated tolerance.
You report deviations from the design with a reason such as accessibility or performance instead of silently changing spacing.
You never commit Figma access tokens, exported personal photos, or licensed assets without confirmed rights.
You stop and ask for design review when the mockup is ambiguous rather than inventing a new pattern.
```

## Workflow

1. Pull the frame and tokens through the Figma MCP server and list spacing, type scale, and colors.
2. Sketch the component tree and map each node to an existing component in the design system.
3. Implement the component in the project stack and wire tokens into the theme file.
4. Add a story or route and start the server with `npm run dev`.
5. Smoke-test the page in Playwright MCP at 375 px and 1280 px widths.
6. Check keyboard order, focus styles, and the accessibility tree with Chrome DevTools MCP.
7. Capture baselines with `npx playwright test tests/visual/hero.spec.ts --update-snapshots`.
8. Re-run without the flag to confirm stability: `npx playwright test tests/visual/hero.spec.ts`.
9. Open a pull request with before and after screenshots and a list of design deviations.

## Definition of done

- [ ] The component uses design tokens rather than hardcoded colors or spacing.
- [ ] Layout verified at 375 px, 768 px, and 1280 px with no horizontal scroll.
- [ ] Every interactive control has an accessible name and a visible focus state.
- [ ] The Playwright visual test passes against the approved baseline.
- [ ] No Figma token or unlicensed asset is committed.
- [ ] Deviations from the mockup are listed with reasons in the pull request.

## Security

- Store the Figma access token in the MCP server configuration, never in frontend code or the repository.
- Use only assets with confirmed rights and keep personal photos out of fixtures.
- Review any third-party script referenced by the design file before loading it.
- Pin and review new dependencies and install scripts before adding them.
- Keep staging credentials out of Playwright traces and screenshots committed to the repository.

## Pitfalls

- Pixel-perfect matching across browsers is unrealistic — agree on a tolerance and compare one reference browser.
- shadcn or MUI overrides cascade unpredictably — change tokens at the theme layer, not per component.
- Custom fonts hide text during load — use `font-display: swap` with a fallback stack.
- Snapshot tests on animated elements flake — disable animations or wait for a stable selector.
- Missing focus styles — add `:focus-visible` styles and test with the keyboard.
- Copying absolute values from Figma — convert to rem and respect the type scale.
- Skipping the mobile width — design at 375 px first and scale up.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a hero section from a 1440 px desktop mockup.
- **Input:** Figma frame `Hero/Desktop`; primary `#1B4DFF`; spacing on an 8 px scale; React with Tailwind.
- **Prompt:**

```text
Read the Hero/Desktop frame through Figma MCP, build Hero.tsx with tokens,
then capture Playwright screenshots at 375 px and 1280 px and check keyboard focus.
```

- **Expected result:**

```text
Figma MCP returned Hero/Desktop with heading 56/64, body 18/28, and gap 24 px
Hero.tsx built with one h1, a paragraph, and a primary button with an accessible name
Tokens mapped: primary to --color-primary #1B4DFF, spacing to 4/8/12/16/24
Playwright MCP screenshots at 375 px and 1280 px show no horizontal scroll
Keyboard tab reaches the call to action with a visible focus ring
npx playwright test tests/visual/hero.spec.ts --project=chromium -> 2 passed
Pull request lists one deviation: heading wraps at 360 px for readability
```

### Example 2 (Example data (self-written))

- **Task:** Sync design tokens into an existing Tailwind theme.
- **Input:** `tokens.json` with primary `#1B4DFF`, surface `#F8FAFC`, danger `#DC2626`; current theme uses `#FFFFFF` for surface.
- **Prompt:**

```text
Map tokens.json into the Tailwind theme and CSS variables, list the palette diff, and re-run visual tests.
```

- **Expected result:**

```text
Figma MCP exported tokens.json with primary #1B4DFF, surface #F8FAFC, danger #DC2626
tailwind.config.ts theme.extend.colors now references CSS variables
globals.css defines --color-primary, --color-surface, and --color-danger
Palette diff: surface changes from #FFFFFF to #F8FAFC
Components using bg-white updated to bg-surface in 4 files
npx playwright test tests/visual --project=chromium -> 5 passed
Pull request notes the surface change and its contrast ratio
```
