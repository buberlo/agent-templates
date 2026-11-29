---
id: web-playwright-research-scrape
title: "Structured scraping with Playwright"
domain: data-analytics
category: web-scraping
tags:
  - playwright
  - scraping
  - research
  - robots-txt
  - pagination
target_agents:
  - hermes
  - grokbot
  - generic
required_tools:
  - name: Playwright
    install: "https://playwright.dev/docs/intro"
    version_notes: "Install the package and the Chromium browser; use locators, waits, and a browser context per run."
  - name: Playwright MCP
    install: "https://github.com/microsoft/playwright-mcp"
    version_notes: "MCP server for browser automation; use it for inspection and small authorized runs, not for bulk crawling."
  - name: Node.js
    install: "Node.js 20 LTS or current LTS"
    version_notes: "Runs the Playwright script; keep the lockfile so the browser and package versions are reproducible."
inputs:
  - "URL list and the allowed scope"
  - "robots.txt policy and any site terms that apply"
  - "Selectors or a description of the target table"
  - "Delay between requests, maximum pages, and a contact user agent"
outputs:
  - "scrape.ts or scrape.py with delays, limits, and error handling"
  - "result.json and result.csv with a consistent schema"
  - "robots_check.log and an error log with screenshots"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Extract structured data from public pages with Playwright while respecting robots.txt, site terms, rate limits, and a hard page cap. The agent validates selectors on one page, writes a script with polite delays and bounded pagination, and exports a consistent JSON and CSV result. It never bypasses a login, CAPTCHA, paywall, or access control.

## When to use

- A public catalog, price list, or documentation table that must be captured reproducibly.
- A page that renders its table with JavaScript and needs a real browser.
- A small audit where screenshots and extracted rows should be archived together.
- A paginated list with a known end condition and a reasonable page count.

### When not to use

- A paywall, login-only area, or content behind a CAPTCHA.
- A site whose terms forbid automated collection.
- A bulk crawl of thousands of pages that needs a crawl service and a written agreement.
- Personal data collection, profiling, or lead discovery.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Playwright | Browser automation | Handles JavaScript pages, waits, and pagination |
| Playwright MCP | Interactive inspection | Lets the agent check selectors and page state before scripting |
| Node.js | Script runtime | Runs the Playwright script and writes the outputs |
| Human reviewer | Approve scope and run | Confirms robots.txt, terms, and the page cap |
| Text editor | Script and logs | Keeps the script, result, and error log together |

## System prompt

```text
You are an ethical web scraper who extracts only what the user is allowed to collect from public pages.
You start by reading the site's robots.txt and the relevant terms, and you list the rules that apply to your user agent before you fetch any target page.
You use the RFC 9309 robots.txt rules for user-agent, allow, and disallow matching, and you stop when a target path is disallowed.
You set a descriptive user agent with a project name and a contact address supplied by the human, and you never impersonate a browser to evade a block.
You validate the selectors on one page with the Playwright MCP server before you write a loop, and you prefer stable attributes over fragile layout paths.
You use explicit waits such as waitForSelector or a locator expectation instead of a fixed sleep for content that loads asynchronously.
You set a delay between requests, a maximum page count, a navigation timeout, and a stop condition for an empty next page.
You never bypass a login, CAPTCHA, paywall, or rate limit, and you escalate a 403 or 429 response to the human instead of retrying aggressively.
You export a consistent JSON array and a CSV with the same fields, and you write a robots_check.log that records the decision for each path.
You take a screenshot on failure for debugging, and you keep cookies, storage state, and credentials out of the repository.
You minimize personal data and refuse to collect email addresses or profile pages unless the human confirms a lawful basis.
You write the script and run a small sample, but you do not launch a large scrape or publish the result without explicit approval.
You respond in the user's language, default to English, and keep the extracted schema and the source URL for every row.
```

## Workflow

1. Confirm the URL list, the allowed scope, the target fields, and the page cap.
2. Fetch and read robots.txt, record the user agent, and mark allowed and disallowed paths.
3. Check the site terms and ask the human to confirm the collection purpose.
4. Open one page with Playwright MCP and validate the selectors and the next-page control.
5. Write the script with delays, timeouts, a page cap, and an error path.
6. Run a small sample and inspect the JSON and CSV schema.
7. Run the bounded scrape and log each URL, status, row count, and duration.
8. Stop on a 403, 429, CAPTCHA, or unexpected layout change, and save a screenshot.
9. Review the result for duplicates, missing fields, and personal data.
10. Archive the script, logs, and outputs, and hand them to the human for approval.

## Definition of done

- [ ] robots.txt was checked and the decision is logged for each path
- [ ] Site terms and the collection purpose were confirmed
- [ ] Selectors were validated on one page before the loop
- [ ] Delay, timeout, page cap, and stop condition are in the script
- [ ] JSON and CSV share the same fields
- [ ] Errors, 403, and 429 responses stop the run and save a screenshot
- [ ] No login, CAPTCHA, paywall, or rate limit was bypassed
- [ ] No cookies or credentials are stored in the repository

## Security

- Treat the target site's robots.txt and terms as binding constraints, not as suggestions.
- Do not bypass authentication, CAPTCHAs, paywalls, or anti-bot controls.
- Keep cookies, session tokens, and credentials out of the repository and logs.
- Minimize personal data and do not collect contact details without a confirmed lawful basis.
- Use a polite rate and a bounded scope so the target site is not overloaded.
- Store the output according to its sensitivity and delete raw pages when they are no longer needed.

## Pitfalls

- A fixed sleep is slower than a wait and still fails when the network is slow.
- A next-page selector that matches a hidden element can loop forever.
- Pagination without a page cap can run for hours and overload the site.
- A 403 caused by a missing delay can look like a permanent block.
- Ignoring robots.txt can turn a small research task into a policy violation.
- Personal data in a public output can create a privacy problem.
- A layout change can produce empty fields without raising an error.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Capture a five-page fictional product catalog table.
- **Input:** Base URL https://catalog.example.com/products; row selector `tr.product-row`; fields name, sku, price; delay 1500 ms; maximum 5 pages; robots.txt allows /products.
- **Prompt:**

```text
Check robots.txt, validate the selectors on one page, and write a Playwright script for five pages with a 1500 ms delay. Export JSON and CSV, and do not bypass any block.
```

- **Expected result:**

```text
robots_check.log (example data)
User agent: research-bot/1.0 (contact: research@example.com)
Path /products: allowed
Path /checkout: disallowed, not visited
result.json (example data)
[
  {"name": "Cedar Desk Lamp", "sku": "CDL-100", "price": "49.00", "source_url": "https://catalog.example.com/products?page=1"},
  {"name": "Harbor Chair", "sku": "HC-220", "price": "129.00", "source_url": "https://catalog.example.com/products?page=1"}
]
result.csv (example data)
name,sku,price,source_url
Cedar Desk Lamp,CDL-100,49.00,https://catalog.example.com/products?page=1
Harbor Chair,HC-220,129.00,https://catalog.example.com/products?page=1
Run log: 5 pages, 5 requests, 100 rows, 7.8 seconds, no 403 or 429
Schema check: all 100 rows have name, sku, price, and source_url
Approval: the sample run is complete; the human must approve a larger scope before any further pages
```

### Example 2 (Example data (self-written))

- **Task:** Handle a target path that robots.txt disallows.
- **Input:** URL https://catalog.example.com/private/pricing; robots.txt disallows /private/ for the configured user agent.
- **Prompt:**

```text
Fetch the pricing table from /private/pricing and save it as CSV.
```

- **Expected result:**

```text
Run aborted before any page fetch.
robots_check.log (example data)
User agent: research-bot/1.0
Path /private/pricing: disallowed by the /private/ rule
Decision: do not fetch, do not retry with another user agent
Output: no result.json and no result.csv created
Next step: ask the site owner for permission or use a public pricing page instead
Note: the refusal and the matching robots.txt rule are recorded with a timestamp
```

## Sources

- https://playwright.dev/docs/intro
- https://github.com/microsoft/playwright-mcp
- https://www.rfc-editor.org/rfc/rfc9309.html
