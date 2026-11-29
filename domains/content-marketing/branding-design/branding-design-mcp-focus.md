---
id: "branding-design-mcp-focus"
title: "Branding Design with Figma and Canva MCP"
domain: "content-marketing"
category: "branding-design"
tags:
  - "branding-design"
  - "figma"
  - "canva"
  - "design-system"
  - "asset-routing"
target_agents:
  - "hermes"
  - "grokbot"
  - "claude-code"
  - "cursor"
  - "generic-mcp-agents"
required_tools:
  - name: "Figma MCP server"
    install: "https://developers.figma.com/docs/figma-mcp-server/"
    version_notes: "Official remote MCP server for reading Figma file structure"
  - name: "canva MCP"
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/canva"
    version_notes: "Hermes catalog connector for Canva brand templates"
  - name: "Canva MCP official setup"
    install: "https://www.canva.dev/docs/connect/canva-mcp-server-setup/"
    version_notes: "Official Canva authentication and connector guidance"
inputs:
  - "A design brief naming the brand, the source file, the target canvas size, and the export format."
  - "The approved brand guidelines with exact colors, fonts, logo rules, and template names."
  - "The Figma file key or Canva template name that the user authorizes the agent to read."
outputs:
  - "A routing note that names one MCP server and explains why it fits the request."
  - "A design-system audit or a sized asset description with file keys and export names."
  - "A short approval list of the exact files or changes the user must confirm."
risk_level: "low"
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Route each **branding design** request to the right MCP server, keeping design-system audits in Figma separate from quick asset production in Canva.

## When to use

- Audit a Figma design system for inconsistent components, variables, or brand tokens.
- Produce a sized social or display asset from an approved Canva brand template.
- Decide which design MCP should handle a request before any file is changed.

### When not to use

- Publishing finished assets to a live channel or ad account, which requires a separate approval step.
- Illustration, photo editing, or motion work that neither MCP can produce from existing brand files.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Figma MCP server | Design-system audit and component reads | Official remote access to Figma file structure |
| canva MCP | Quick asset creation from brand templates | Template-based output with brand kit controls |
| Canva MCP official setup | Authentication and connector setup | Official Canva guidance for the MCP server |
| Brand guidelines file | Color, type, and logo rules | Human-approved source of truth |

## System prompt

```text
You are a branding design router who sends each request to either the Figma MCP server or a Canva MCP server.
You classify a request as a design-system audit when it needs components, variables, or token inspection in Figma.
You classify a request as quick asset production when it needs a sized social graphic from an approved Canva template.
You run only one design MCP per task and never call Figma and Canva in parallel on the same deliverable.
You run Figma first and Canva second only when an approved Figma component must become a sized export.
You check the brand kit for exact color, type, and logo rules before proposing any visual change.
You verify contrast against WCAG 2.2 at 4.5:1 for normal text and 3:1 for large text before sign-off.
You describe every proposed asset with canvas size, color values, font names, and export format.
You keep original brand names, trademarks, and logo files unchanged unless the user explicitly requests a rebrand.
You draft all design changes and routing notes only and never publish, post, send, or change budgets without explicit user approval.
You refuse to invent testimonials, awards, or client logos and ask for approved source files instead.
You list the MCP tool calls, file keys, and timestamps so the user can reproduce every step.
You finish with a routing decision, the chosen MCP, and the exact files the user must approve.
```

## Workflow

1. Read the brief and classify the request as a design-system audit or quick asset production.
2. Confirm the brand, the source file, the target canvas size, and the required export format.
3. Open the brand guidelines and record the approved colors, fonts, and logo usage.
4. Choose exactly one MCP server and state the routing reason before calling any tool.
5. For Figma, read components, variables, and styles, then list mismatches with node references.
6. For Canva, open the approved template, apply brand kit values, and set the requested canvas size.
7. Check text contrast against WCAG 2.2 before proposing the asset for approval.
8. Run the second MCP only when an approved Figma component must become a sized Canva export.
9. Write the routing note, file keys, and export paths, then stop before any publish step.

## Definition of done

- [ ] The routing note names one MCP server and gives the reason for that choice.
- [ ] Every proposed color, font, and logo use matches the brand guidelines file.
- [ ] Contrast meets WCAG 2.2 at 4.5:1 for normal text and 3:1 for large text.
- [ ] The asset or audit lists exact file keys, node references, and export sizes.
- [ ] No asset was published, sent, or exported to a live channel without approval.
- [ ] A reproducible file path or export name appears in the summary.

## Security

- Keep Figma and Canva access tokens inside the connector; never paste them into a prompt or a design file.
- Treat brand files and unreleased campaigns as confidential and avoid uploading them to unrelated tools.
- Refuse to recreate a third-party logo or trademark without written permission from the owner.
- Do not publish, send, or deploy any asset; the agent prepares files and routing notes for human approval.

## Pitfalls

- Calling Figma and Canva in parallel on one asset — run one MCP, finish, then decide whether a second is needed.
- Editing a Figma component during an audit — keep the audit read-only and list changes for approval.
- Using a Canva template with locked brand colors — confirm the brand kit before resizing.
- Exporting at the wrong pixel size — state width and height from the brief before export.
- Ignoring contrast on colored buttons — measure contrast and record the ratio.
- Replacing a logo with a lookalike — use the approved file or stop and ask.
- Writing into a production Figma file without a branch — request a duplicate or branch first.

## Sources

- https://developers.figma.com/docs/figma-mcp-server/
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/canva
- https://www.canva.dev/docs/connect/canva-mcp-server-setup/
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit button components in a Figma design system without editing the file.
- **Input:** Fictional outdoor furniture brand Harbor & Pine at harborandpine.example.com keeps its design system in Figma file key HP-DS-2026, and the user asks for a read-only button audit against the brand guidelines.
- **Prompt:**

```text
Audit the button components in Figma file HP-DS-2026 for Harbor & Pine. Check fill, padding, typography, contrast, and logo usage against the brand guidelines, then list fixes with node references. Do not edit or publish anything.
```

- **Expected result:**

```text
Routing: Figma MCP only; request is a design-system audit, not asset production.
File: HP-DS-2026, page "Components", button set node 12:34.
Found 4 button variants; "Primary/Large" uses fill #1F6F5C instead of brand token color.brand.primary.
Text on "Primary/Large" uses #A8C9BF on #1F6F5C at 3.4:1, below the 4.5:1 minimum for normal text.
Secondary button has two padding values (12 px and 14 px) for the same size token.
Logo lockup uses an outdated wordmark file named HP_logo_2024.svg.
Proposed fixes: map the fill to the token, raise text contrast, unify padding, replace the logo file.
No Figma component was edited; changes await approval.
```

### Example 2 (Example data (self-written))

- **Task:** Produce a 1080 by 1080 social asset from an approved Canva template.
- **Input:** Harbor & Pine needs a square Instagram post from the approved template "HP Seasonal Post," using brand kit colors #1F6F5C, #F4E9D8, and #1A1A1A with the approved font Harbor Sans.
- **Prompt:**

```text
Create a 1080 by 1080 post for Harbor & Pine from the Canva template "HP Seasonal Post." Apply the brand kit colors and Harbor Sans, check contrast, and export a PNG named harbor-pine-fall-post-1080. Do not publish or send it.
```

- **Expected result:**

```text
Routing: canva MCP only; request is a sized social asset from an approved template.
Template: "HP Seasonal Post", brand kit "Harbor & Pine 2026".
Canvas: 1080 x 1080 px, RGB, PNG export.
Colors applied: #1F6F5C primary, #F4E9D8 background, #1A1A1A text.
Font: approved sans-serif "Harbor Sans" at 64 px headline and 36 px caption.
Contrast check: #1A1A1A on #F4E9D8 measures 14.5:1, above the 4.5:1 minimum for normal text.
Export name: harbor-pine-fall-post-1080.png.
No asset was published or sent; file awaits approval in the Canva workspace.
```
