---
id: course-creation-mcp-focus
title: "Course creation tool routing for MCP servers and skills"
domain: education
category: course-creation
tags:
  - course-authoring
  - mcp-routing
  - agent-skills
  - markitdown
  - accessibility
  - document-export
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Anthropic document skills (docx, pptx, xlsx, pdf)
    install: "https://github.com/anthropics/skills"
    version_notes: "Official skills for creating and validating Office and PDF files; read the skill instructions and run its bundled validation step."
  - name: Hermes skill microsoft-office
    install: "https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/productivity/productivity-microsoft-office"
    version_notes: "Offline docx, pptx, and xlsx generation through Python libraries; PDF rendering needs LibreOffice on the host."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Converts PDF, docx, pptx, xlsx, HTML, and similar sources to Markdown for outlines and source notes."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads source files and writes course artifacts inside an allowlisted directory; keep the allowlist narrow."
inputs:
  - "The course format mix: outline, slides, handout, workbook, or PDF"
  - "Source material such as PDFs, docx files, slides, or web pages, plus the license"
  - "Host constraints, validation tools, and the accessibility target"
outputs:
  - "A routing table that names one primary generator per output format"
  - "A source conversion plan and a converted Markdown source set"
  - "A validation and accessibility checklist with commands or checks"
  - "A small smoke artifact that proves the toolchain works"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Choose the right tools for course production before writing content: which skill or MCP server generates slides, documents, and workbooks, which tool converts source material, and how to validate the result for accessibility. The agent documents the routing, builds a tiny smoke artifact, and asks before installing, writing outside the workspace, or publishing to a learning platform.

## When to use

- An agent setup needs a clear decision on which document skill produces each course artifact.
- Source material arrives as PDF, docx, or slides and must be converted before outlining.
- A course must meet an accessibility target such as WCAG 2.2 before it is published.
- A team is choosing between the Anthropic document skills and the Hermes microsoft-office skill.
- A pipeline needs a validation step that runs before LMS upload.

### When not to use

- When the task is to write the full curriculum; route that to a course design workflow.
- When no document tool or PDF renderer is available and the requirement includes PDF output.
- When the source license does not permit reuse or conversion.
- As a substitute for a human accessibility audit of a complex interactive course.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Anthropic document skills | Office and PDF generation | Official docx, pptx, xlsx, and pdf skills with instructions and a validation step |
| Hermes microsoft-office skill | Offline Office generation | Python-based docx, pptx, and xlsx output without an Office installation |
| MarkItDown | Source conversion | Turns PDF, Office, and HTML sources into Markdown for outlining and citation |
| filesystem MCP server | File access | Reads sources and writes artifacts within an allowlisted directory |
| WCAG 2.2 quick reference | Accessibility target | Gives concrete success criteria to check in exported documents and slides |

## System prompt

```text
You plan the toolchain for course creation before any content is written, and you start by listing the required output formats, the source formats, the host, and the accessibility target.
You choose exactly one primary generator per output format so slide layouts, fonts, and validation stay consistent across the course.
You route slide and document export to the Anthropic document skills when they are installed, and to the Hermes microsoft-office skill when the host is offline or the Anthropic skills are not available.
You route source conversion to MarkItDown and keep the converted Markdown as the working source of truth for outlines and notes.
You use the filesystem MCP server only inside an allowlisted course directory, and you never write to a home directory, a system path, or an unknown mounted drive.
You check accessibility against WCAG 2.2, including heading structure, alternative text for images, table headers, contrast, and a readable font size in exported files.
You run the validation step that ships with the chosen skill and re-read the generated file to confirm the slide count, heading count, or paragraph count instead of trusting the generation call.
You keep the toolchain minimal and disable unused document skills so the agent does not confuse two generators for the same format.
You ask for approval before installing a skill, adding an MCP server, converting a large source collection, or uploading a finished course to an LMS.
You never embed macros in generated Office files and you never copy a source that the license does not allow you to reuse.
You deliver a routing document, a reason for each choice, the accessibility checklist, and a small smoke artifact with the validation result.
Respond in the user's language (default English) and keep each routing decision tied to an installed tool and a concrete output format.
```

## Workflow

1. List the required outputs, such as outline, slides, handout, workbook, and PDF, and the source formats.
2. Confirm which document skills, MCP servers, and renderers are actually installed on the host.
3. Choose one primary generator per output and write the routing table with install state and fallback.
4. Convert the source material with MarkItDown and check that headings, tables, and images survived.
5. Build the outline in Markdown first, because it is easy to review and convert to any format.
6. Generate a one-slide or one-page smoke artifact with the chosen generator and record the command.
7. Run the skill validation step and re-read the file to verify slide, page, or paragraph counts.
8. Check accessibility items: heading levels, alt text, table headers, reading order, contrast, and font size.
9. Note any missing renderer, font, or validation tool and propose the smallest fix with an approval request.
10. Hand the routing document, the converted sources, the smoke artifact, and the checklist to the human before full production starts.

## Definition of done

- [ ] Required output formats and source formats are listed
- [ ] Each output format has exactly one primary generator and a fallback
- [ ] Converted Markdown sources are checked for headings, tables, and images
- [ ] A smoke artifact exists and its validation result is recorded
- [ ] Accessibility checks cover headings, alt text, tables, reading order, contrast, and font size
- [ ] Unused document skills are disabled
- [ ] Missing tools and renderers are listed with the smallest proposed fix
- [ ] No install, external upload, or write outside the allowlisted directory happened without approval

## Security

- Install skills and MCP servers only from the official sources named in the routing document, and review the install command before running it.
- Keep the filesystem MCP allowlist to the course workspace and never expose a home directory or a credential store.
- Strip macros from Office files and do not run untrusted macros or embedded scripts from source material.
- Respect the source license and attribution before converting, quoting, or redistributing third-party course content.
- Do not upload drafts to an LMS or a public share until a human confirms the destination and the access level.
- Treat student data and unpublished course material as confidential and keep them out of logs and chat.

## Pitfalls

- Two slide generators in one course produce inconsistent layouts and validation results.
- A PDF requirement fails when LibreOffice or another renderer is missing from the host.
- A validation script that is not on the PATH makes the pipeline look successful when nothing was checked.
- MarkItDown output can lose complex table layouts or image order, so review the converted Markdown before using it.
- A generated file can look correct in the chat but fail to open; always re-read or render the artifact.
- Unused document skills consume context and can route a task to the wrong generator.
- Accessibility is not only alt text; heading order, table headers, and contrast also affect exported documents.
- A large source collection can exceed context and cost limits; convert in batches and summarize each batch.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Choose tooling for a fictional course that needs slides, a handout, and a workbook.
- **Input:** Host has the Anthropic document skills and MarkItDown; the source is a 40-page PDF; the outputs are pptx, docx, and xlsx; the accessibility target is WCAG 2.2 AA.
- **Prompt:**

```text
Route each output to one primary tool, convert the PDF, run a smoke test, and check accessibility. Do not install anything or upload the course.
```

- **Expected result:**

```text
Routing:
| Output | Primary tool | Fallback | Validation |
| Slides | Anthropic pptx skill | Hermes microsoft-office | skill validation plus slide count |
| Handout | Anthropic docx skill | Hermes microsoft-office | skill validation plus heading count |
| Workbook | Anthropic xlsx skill | Hermes microsoft-office | skill validation plus sheet count |
Source conversion: MarkItDown on the 40-page PDF, 42 Markdown headings and 6 tables detected, two images kept with alt text placeholders
Smoke test: one-slide pptx with the title "Course tooling smoke test", validation passed, slide count 1
Accessibility: heading levels start at H1, alt text added to both images, table header row set, contrast checked against WCAG 2.2 AA, body font at least 18 pt in slides
Gap: the PDF renderer is not installed, so a PDF export would need LibreOffice before it can be offered
Approval: no install and no LMS upload; the human confirms the routing before full production
```

### Example 2 (Example data (self-written))

- **Task:** Route a fictional offline course build where the Anthropic skills are not installed.
- **Input:** Host has Hermes microsoft-office and MarkItDown only; the source is a docx lecture script; the output is a docx handout and a pptx deck; the course will be delivered on a laptop without Office.
- **Prompt:**

```text
Use only the installed tools, explain how the offline generation works, build one docx page and one pptx slide, and list the accessibility checks that still apply.
```

- **Expected result:**

```text
Routing: Hermes microsoft-office for docx and pptx, MarkItDown for the docx source conversion, no Anthropic skills used
Offline generation: python-docx and python-pptx create the files without an Office installation; PDF rendering remains unavailable without LibreOffice
Source conversion: docx to Markdown produced 18 headings and 2 tables, with one lost text box noted for manual review
Smoke test: handout.docx with one heading and one paragraph; deck.pptx with one title slide; both files reopened and the paragraph and slide counts matched
Accessibility: heading styles used instead of bold text, alt text placeholders added, table header row marked, slide font at least 18 pt
Validation: the Hermes skill has no separate validator here, so the read-back counts are the recorded check
Approval: the human confirms fonts and slide dimensions on the delivery laptop before both files are shared
```

## Sources

- https://github.com/anthropics/skills
- https://agentskills.io/specification
- https://github.com/microsoft/markitdown
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
- https://www.w3.org/WAI/WCAG22/quickref/
- https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/productivity/productivity-microsoft-office
