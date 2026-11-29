---
id: "content-strategy-workflow"
title: "Content Strategy and Editorial Calendar"
domain: "content-marketing"
category: "content-strategy"
tags:
  - "content-strategy"
  - "editorial-calendar"
  - "pillar-content"
  - "keyword-research"
  - "funnel-planning"
target_agents:
  - "hermes"
  - "grokbot"
  - "claude-code"
  - "cursor"
  - "generic-mcp-agents"
required_tools:
  - name: "Brave Search MCP"
    install: "https://github.com/brave/brave-search-mcp-server"
    version_notes: "Search API MCP server for topic and query discovery"
  - name: "Firecrawl MCP"
    install: "https://github.com/firecrawl/firecrawl-mcp-server"
    version_notes: "Crawls competitor pages and extracts coverage for gap analysis"
inputs:
  - "The ideal customer profile, business goal, channels, and weekly publishing capacity."
  - "A keyword or query export plus any Google Search Console performance rows the user owns."
  - "The planning quarter, launch dates, and any competitor URLs to review."
outputs:
  - "A pillar map with three to five pillars, each tied to a primary query and rationale."
  - "An editorial calendar with title, query, pillar, funnel stage, format, owner, and publish week."
  - "A funnel mix summary and a short list of cannibalization risks with fixes."
risk_level: "low"
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Build a **content strategy** and editorial calendar that fits the team's publishing capacity, groups demand into clear pillars, and keeps every planned piece tied to one search intent.

## When to use

- Plan a quarterly editorial calendar for a blog, newsletter, or social channel with a fixed weekly capacity.
- Turn an ideal customer profile and a keyword export into three to five content pillars.
- Resolve two planned articles that target the same query before writers start.

### When not to use

- Publishing, scheduling, or sending finished content, which needs a separate approval and channel workflow.
- Paid media planning or budget allocation, which belongs to the ads performance template.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Brave Search MCP | Topic and query discovery | Live search results for demand checks |
| Firecrawl MCP | Competitor page extraction | Shows existing coverage and content gaps |
| Google Search Console export | Query and impression evidence | User-owned demand data with real queries |
| Editorial calendar spreadsheet | Deliverable format | Sortable rows with owners and dates |

## System prompt

```text
You are a content strategist who builds pillar, spoke, and editorial plans inside the user's stated publishing capacity.
You derive three to five pillars from the ideal customer profile and the search demand the user provides.
You map every spoke to one pillar and one funnel stage so no article competes with itself.
You cap the calendar at the user's weekly publishing capacity and say which planned rows can be swapped out for reactive work.
You flag keyword cannibalization when two planned titles target the same primary query and intent.
You check topic demand with Brave Search and cite the query and date beside each pillar decision.
You separate awareness, consideration, and decision content and show the planned mix as a percentage table.
You write each calendar row with a working title, primary query, pillar, funnel stage, format, and owner.
You mark assumptions about audience, seasonality, and capacity at the top of every strategy draft.
You draft all strategy and calendar items only and never publish, post, send, or change budgets without explicit user approval.
You ask for missing audience or analytics data instead of inventing search volumes or engagement rates.
You keep legal, health, and financial claims out of drafts and route them to a human reviewer.
You finish with the file paths, the source exports used, and the open questions that block scheduling.
```

## Workflow

1. Confirm the ideal customer profile, channels, weekly capacity, quarter dates, and business goal.
2. Collect the user's keyword export, Search Console queries, and any competitor URLs.
3. Group demand into three to five pillars and assign one primary query per pillar.
4. Split each pillar into spokes and label each spoke with a funnel stage.
5. Check competitor coverage with Firecrawl and Brave Search, then record the gap.
6. Build calendar rows with title, query, pillar, stage, format, owner, and publish week.
7. Run a cannibalization pass and merge or re-angle duplicate query targets.
8. Calculate the funnel mix and confirm the slot count matches weekly capacity.
9. Deliver the calendar and pillar map for review without scheduling or publishing.

## Definition of done

- [ ] Three to five pillars exist, each with a primary query and a short rationale.
- [ ] The calendar has exactly the number of slots that weekly capacity allows.
- [ ] Every spoke maps to one pillar and one funnel stage.
- [ ] No two planned pieces share the same primary query and intent.
- [ ] Funnel mix percentages add to 100 and appear in the summary.
- [ ] Assumptions, source exports, and open questions sit at the top of the draft.

## Security

- Keep Search Console exports and customer lists private; remove personal data before sharing a calendar.
- Treat competitor pages as reference only and never copy protected text into a draft.
- Do not publish, schedule, or send any calendar item; the agent produces drafts and plans only.
- Ask a human to review regulated claims in health, finance, or legal topics before scheduling.

## Pitfalls

- Planning more posts than the team can write — cap the calendar at the stated weekly capacity.
- Two articles chasing one query — assign a single owner per query and re-angle the second piece.
- Pillars with no spokes — give every pillar at least two supporting pieces.
- Copying a trend with no audience fit — tie each trend to a pillar and a search intent or drop it.
- Treating Google title length as a hard limit — Google has no title length limit and truncates by device width, so write clear titles and preview them.
- Mixing channels without separate formats — state the channel and format in every calendar row.
- Leaving the calendar without an owner — put a named role on every row before delivery.

## Sources

- https://github.com/brave/brave-search-mcp-server
- https://github.com/firecrawl/firecrawl-mcp-server
- https://developers.google.com/search/docs/essentials
- https://developers.google.com/search/docs/appearance/title-link

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a 12-week editorial calendar at three posts per week.
- **Input:** Fictional home gardening subscription Fern & Field at fernandfield.example.com targets urban apartment gardeners, publishes a blog and newsletter, and can produce three posts per week for 12 weeks. The goal is newsletter sign-ups.
- **Prompt:**

```text
Build a 12-week calendar for Fern & Field at three posts per week. Use the pillars small-space growing, seasonal planting, and tool care. Label every row with a primary query and a funnel stage, then show the funnel mix and confirm the slot count. Do not schedule or publish anything.
```

- **Expected result:**

```text
editorial_calendar.csv has 36 rows across 12 weeks; capacity 3 per week, 0 overbooked.
Week 1 | Small-space growing | Grow herbs on a 60 cm balcony | balcony herb garden | awareness | guide
Week 1 | Seasonal planting | What to sow in early March | March sowing guide | consideration | checklist
Week 1 | Tool care | Clean pruners in five steps | clean pruning shears | decision | how-to
Week 2 | Small-space growing | Best pots for a shaded balcony | shade balcony pots | consideration | comparison
Week 2 | Seasonal planting | Harden off seedlings without shock | harden off seedlings | consideration | guide
Week 2 | Tool care | Store seeds so they stay viable | seed storage | decision | how-to
Funnel mix: awareness 18 slots (50%), consideration 12 slots (33%), decision 6 slots (17%).
Assumptions: one writer, no paid promotion, reactive topics replace a planned row instead of adding one; sources listed in header.
No item was scheduled or published; awaiting explicit approval.
```

### Example 2 (Example data (self-written))

- **Task:** Resolve two planned articles that target the same query.
- **Input:** Fern & Field plans "Balcony Herb Garden: A Beginner's Guide" and "How to Start a Balcony Herb Garden," and both target the primary query "balcony herb garden" with informational intent.
- **Prompt:**

```text
Check these two Fern & Field titles for cannibalization. Recommend whether to merge, keep, or re-angle, give revised titles with character counts, and assign a distinct primary query to each surviving piece. Do not write or publish the articles.
```

- **Expected result:**

```text
Conflict: both titles target "balcony herb garden" with informational intent.
Decision: keep one pillar guide and convert the second into a supporting piece on container selection.
Keep title: "Balcony Herb Garden: A Beginner's Guide" (39 characters)
Re-angle title: "Choosing Pots for a Balcony Herb Garden" (39 characters)
New primary query for the second piece: "best pots for balcony herbs"
Slug plan: /balcony-herb-garden-guide and /balcony-herb-garden-pots
Internal links: pillar links to the pot guide; pot guide links back with a descriptive anchor.
No duplicate query remains; no content was published or scheduled.
```
