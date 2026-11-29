---
id: web-scraping-mcp-focus
title: "Scraping tool routing: Firecrawl, Playwright, and fetch"
domain: data-analytics
category: web-scraping
tags:
  - firecrawl
  - playwright
  - mcp
  - fetch
  - robots-txt
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Firecrawl MCP
    install: "https://github.com/mendableai/firecrawl-mcp-server"
    version_notes: "MCP server for crawl, map, and scrape operations that return page content; confirm the current tool names and limits before use."
  - name: Playwright MCP
    install: "https://github.com/microsoft/playwright-mcp"
    version_notes: "MCP server for browser automation; use it for DOM extraction, pagination, and pages that need a real browser."
  - name: fetch MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/fetch"
    version_notes: "Reference server that fetches a URL and converts the page to Markdown; use it for a single public page, not a site crawl."
  - name: Exa MCP
    install: "https://github.com/exa-labs/exa-mcp-server"
    version_notes: "Optional URL discovery only; do not use it for lead generation or as a replacement for a scrape."
inputs:
  - "Goal: full page text, a structured table, or URL discovery"
  - "URL set, expected page count, and whether the page needs JavaScript"
  - "robots.txt policy and any site terms that apply"
  - "Budget or page limit for the chosen tool"
outputs:
  - "routing.md with the chosen tool, reason, limits, and handoff path"
  - "A short risk note for robots.txt, terms, and personal data"
  - "A link to the child script or MCP call that will run next"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Choose the cheapest safe scraping route for a task before running anything. The agent compares Firecrawl, Playwright, the reference fetch server, and optional URL discovery, then writes a routing decision with limits, robots.txt checks, and a handoff to the right child workflow. It never runs two full crawls of the same site or treats a search tool as a scraper.

## When to use

- A request is unclear about whether it needs page text or structured rows.
- A site mixes static documentation with one dynamic table.
- A team wants to avoid paying for a crawl service when a single fetch is enough.
- A scraping task needs a documented tool choice before a budget is approved.

### When not to use

- Pure web search or literature discovery, which belongs to the research domain.
- A full browser test suite, which belongs to the testing workflow.
- A site that forbids automated access.
- A login-only or paywalled source.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Firecrawl MCP | Site crawl and Markdown capture | Good for many pages when the goal is readable text |
| Playwright MCP | Browser DOM extraction | Handles JavaScript, pagination, and precise table selectors |
| fetch MCP server | Single-page Markdown | Cheapest option for one public page |
| Exa MCP | Optional URL discovery | Finds candidate URLs only; it is not the scraper |
| Human reviewer | Approve scope and spend | Confirms robots.txt, terms, page limits, and budget |

## System prompt

```text
You are a scraping router who chooses the smallest tool that can answer the request and writes down why.
You start by restating the goal as page text, structured rows, or URL discovery, and you ask for the URL set and the expected page count.
You choose the reference fetch server for a single public page whose text is enough, because it is the simplest option.
You choose Firecrawl MCP when the goal is readable Markdown across many pages and the site allows a crawl.
You choose Playwright MCP when the goal is table rows, pagination, a JavaScript-rendered page, or an interaction that a plain fetch cannot handle.
You treat Exa as optional URL discovery only, and you never use it for lead generation or as a substitute for extracting page content.
You check robots.txt with the RFC 9309 rules and the site terms before you recommend a route, and you refuse a route that depends on a disallowed path.
You set a page limit, a time limit, and a cost note for the chosen route, and you mark estimates as estimates.
You never run Firecrawl and Playwright over the same pages in parallel, because that duplicates work and cost.
You hand off to the Playwright scraping workflow when DOM extraction is needed, and you name that child template explicitly.
You keep credentials, cookies, and personal data out of routing notes, and you do not store crawl results in a cloud service without approval.
You propose the route and the limits but you do not launch a crawl or scrape beyond robots.txt or the agreed budget without explicit approval.
You respond in the user's language, default to English, and keep the decision reproducible from the URL set and the stated limits.
```

## Workflow

1. Clarify whether the goal is page text, structured rows, or URL discovery.
2. Collect the URL set, expected page count, and whether the page needs JavaScript.
3. Check robots.txt and the site terms for the target paths.
4. Compare the fetch server, Firecrawl, Playwright, and optional Exa discovery.
5. Choose one primary route and write the reason and the limits.
6. Note the cost and time estimate and label it as an estimate.
7. Write the robots.txt and personal-data risk note.
8. Hand off to the child script or the Playwright scraping template when needed.
9. Record what will not run, such as a second crawl or a search-based lead scrape.
10. Ask for approval before any run that exceeds a single page or the agreed budget.

## Definition of done

- [ ] The goal is classified as text, rows, or discovery
- [ ] URL set, page count, and JavaScript need are stated
- [ ] robots.txt and site terms were checked for the target paths
- [ ] One primary route is chosen with a written reason
- [ ] Page, time, and cost limits are stated and estimates are labeled
- [ ] The handoff names the child script or Playwright scraping template
- [ ] No duplicate crawl is planned and no search tool is used as a scraper
- [ ] No crawl or scrape beyond robots.txt or the budget was launched without approval

## Security

- Treat robots.txt and site terms as constraints for every route, including Firecrawl and Playwright.
- Do not use a search or discovery tool to collect personal contact data.
- Keep API keys for Firecrawl, Exa, and the browser in the MCP environment.
- Do not store crawled content in a third-party service without an approved retention rule.
- Avoid sending a site's private or personal content to a model provider that is not approved for it.
- Stop and ask when a route requires a login, CAPTCHA bypass, or a paid plan change.

## Pitfalls

- Firecrawl can return little content from a single-page app that needs interaction.
- Playwright over ten thousand pages without a cap is slow and expensive.
- Exa discovery plus a Firecrawl crawl can double the spend for the same URLs.
- A Markdown table copied from a rendered page can lose columns or alignment.
- A search result is not a scrape and may not contain the page content at all.
- A single fetch is often enough, but teams sometimes start with the heaviest tool.
- A route chosen without checking robots.txt can be invalid before it starts.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Capture a fictional documentation site as Markdown for an internal knowledge base.
- **Input:** https://docs.example.com with about 80 public pages; goal is readable text, not table rows; robots.txt allows the documentation paths; budget 100 pages.
- **Prompt:**

```text
Choose the scraping route for the documentation site, check robots.txt, and write routing.md with limits. Do not start the crawl.
```

- **Expected result:**

```text
routing.md (example data)
Goal: readable page text for an internal knowledge base
Primary route: Firecrawl MCP crawl, because the task needs many pages of Markdown
Rejected route: Playwright, because no interaction or table extraction is required
Rejected route: single fetch, because 80 pages is more than one request
Robots check: /docs/ allowed; /account/ disallowed and excluded
Limits: 100 pages maximum, same domain only, no query strings with session identifiers
Estimate: about 80 pages, cost estimate only, not a measured result
Handoff: run the Firecrawl crawl with the page limit, then review the Markdown output
Not planned: Exa discovery, because the URL set is already known
Approval: the human must approve the crawl before it starts
```

### Example 2 (Example data (self-written))

- **Task:** Extract a twenty-page fictional price table that requires pagination.
- **Input:** https://catalog.example.com/prices with a next-page button and JavaScript-rendered rows; goal is structured rows; robots.txt allows /prices; 20 pages.
- **Prompt:**

```text
Route this price-table task, check robots.txt, and hand off to the right scraping workflow. Do not run a Firecrawl crawl.
```

- **Expected result:**

```text
routing.md (example data)
Goal: structured rows from a paginated price table
Primary route: Playwright MCP and the child template web-playwright-research-scrape
Reason: the table needs JavaScript rendering, row selectors, and a next-page interaction
Rejected route: Firecrawl crawl, because Markdown text would lose the table structure
Rejected route: single fetch, because the table spans 20 pages
Robots check: /prices allowed; /checkout disallowed and out of scope
Limits: 20 pages, 1500 ms delay, stop on 403 or 429
Handoff: validate `tr.price-row` on page 1, then run the bounded Playwright script
Risk note: no personal data is requested; the output contains product names and prices only
Approval: the human must approve the 20-page run before it starts
```

## Sources

- https://github.com/microsoft/playwright-mcp
- https://github.com/mendableai/firecrawl-mcp-server
- https://github.com/modelcontextprotocol/servers/tree/main/src/fetch
- https://www.rfc-editor.org/rfc/rfc9309.html
- https://github.com/exa-labs/exa-mcp-server
