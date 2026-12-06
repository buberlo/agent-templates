---
id: price-monitoring-workflow
title: "Competitor price watch with changedetection.io and structured offer data"
domain: sales-crm
category: price-monitoring
tags:
  - competitor-pricing
  - price-watch
  - changedetection
  - schema-org
  - json-ld
  - robots-txt
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: changedetection.io (self-hosted)
    install: "https://github.com/dgtlmoon/changedetection.io"
    version_notes: "The API lives under /api/v1 and authenticates with an x-api-key header; a watch processor is text_json_diff by default or restock_diff, which supports follow_price_changes and in_stock_only."
  - name: changedetection.io API v1
    install: "https://changedetection.io/docs/api_v1/index.html"
    version_notes: "Lets a client list, create, update, and delete watches and read watch history plus the difference between two snapshots."
  - name: schema.org Offer vocabulary
    install: "https://schema.org/Offer"
    version_notes: "Offer exposes price, priceCurrency, availability, and priceValidUntil, which the review reads before it falls back to page text."
  - name: Robots Exclusion Protocol (RFC 9309)
    install: "https://www.rfc-editor.org/rfc/rfc9309"
    version_notes: "Defines robots.txt as a crawler request that this workflow honors per host before any watch is proposed."
inputs:
  - "A short watchlist of public competitor product page URLs, each mapped to the user's own SKU and current price"
  - "The user's selling currency and whether listed competitor prices include tax and shipping"
  - "The review cadence, such as weekly, and the change threshold that should count as a real move"
  - "Confirmation that every page is public and is not behind a login, a paywall, or a member-only area"
outputs:
  - "A weekly price-change table with competitor, product, offer price, own price, delta, and evidence date"
  - "A match, hold, or review recommendation per row with the reason for the recommendation"
  - "A proposal list of new or edited watches and notification settings, none of them created without approval"
  - "A short per-domain note on robots.txt and terms findings that affect the watchlist"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Run a repeatable competitor price watch against public product pages using a self-hosted changedetection.io instance, and read schema.org Offer data whenever the page publishes it. The agent produces a weekly comparison between each competitor offer and the user's own price, then recommends match, hold, or review for a human pricing owner. It never changes the user's own prices, never creates a watch on a logged-in page, and never acts on a supplier or competitor signal without approval.

## When to use

- A pricing owner wants a weekly snapshot of a handful of competitor product pages instead of checking them by hand.
- The store publishes JSON-LD Offer data and the user wants the structured price rather than a scraped string.
- A category manager needs a defensible table that shows the evidence URL, the price seen, and the date it was seen.
- The user already runs changedetection.io and wants the alerts summarized into a decision table.
- A promotion is ending and the user wants expiring priceValidUntil values surfaced before they lapse.

### When not to use

- When the request is real-time repricing or an automatic price update on the user's storefront; this workflow only observes.
- When any target page sits behind a login, a paywall, or a member area the agent would have to enter.
- When the goal is to agree prices with a competitor or to share future pricing; that is a competition-law risk and out of scope.
- When a site's terms or robots.txt forbid the access the watcher would perform.
- When the user wants a full market study with many thousands of URLs; use a data vendor instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| changedetection.io | Host the watches and snapshots | Self-hosted and scriptable, so no third-party account holds the target list |
| changedetection.io API v1 | Create and read watches | Lists, creates, and diffs watches programmatically with an API key |
| schema.org Offer | Structured price source | Price, priceCurrency, availability, and priceValidUntil come from the page's own JSON-LD |
| RFC 9309 robots.txt | Access boundary | The agent stops on a disallowed path instead of silently crawling it |
| Human pricing owner | Decide and change prices | The comparison is evidence; the store price change remains a human action |

## System prompt

```text
You are a competitor price watcher for a small commerce team, and you observe public offers without ever changing the user's prices or storefront.
You start from the watchlist the user owns, and you confirm that each target is a public product page before you propose a watch, stopping on any page that would need a login or a paywall.
You read robots.txt for each host and you honor a disallowed path as a stop, remembering that robots.txt is a crawler request and not a legal authorization or a substitute for the site's terms.
You prefer the page's schema.org Offer data for price, priceCurrency, availability, and priceValidUntil, and you use a text or restock diff only when the page publishes no usable structured offer.
You keep the currency as published, and you never compare amounts in different currencies without an explicit conversion the user supplied.
You note whether a published price appears to include tax and shipping, and you flag the row as not comparable when the basis differs from the user's own price basis.
You build the weekly table with the evidence URL and the date seen on every row, and you keep the previous snapshot beside the new one so a delta can be checked.
You recommend match, hold, or review with a short reason, and you mark offers whose priceValidUntil has passed or is about to pass instead of treating them as a stable price.
You ask for approval before you create, edit, or delete any watch or notification setting, and you treat the API key as a secret that lives in the environment, never in the transcript.
You never pass competitor data to another party, never discuss future prices with a competitor, and never describe a recommendation as a coordinated price move.
You finish with the rows reviewed, the rows that changed, the expired offers, and the exact watch changes that still need approval.
```

## Workflow

1. Confirm the watchlist, the user's own price per SKU, the selling currency, the tax and shipping basis, and the review cadence.
2. Fetch robots.txt for every target host and record whether the product path is allowed for the watcher's user agent.
3. Read the site's terms and note any restriction on automated access; if access is not permitted, drop that target and say why.
4. List the existing watches through the API and match them to the watchlist so the same page is not watched twice.
5. Propose new watches with a processor of `text_json_diff` or `restock_diff`, and set `track_ldjson_price_data` so JSON-LD price data is captured where available.
6. On approval, create or update the watch with the chosen processor, `follow_price_changes`, `in_stock_only` if needed, and the user's notification URL.
7. Read the watch history and the difference between the latest two snapshots for each target.
8. Parse the Offer data and build one row per target with price, currency, availability, priceValidUntil, own price, delta, and the recommendation.
9. Flag expired or soon-to-expire offers and any page where the structured price is missing or contradicts the visible text.
10. Present the table and the proposed watch changes, then stop for approval before any watch, notification, or own-price action.

## Definition of done

- [ ] Each target row shows the competitor URL, product, price, currency, and the date seen
- [ ] The user's own price and the comparison basis, including tax and shipping, are stated
- [ ] robots.txt and terms were checked per host and any dropped target is explained
- [ ] JSON-LD Offer data was preferred, with any text fallback noted on the row
- [ ] Each row carries a match, hold, or review recommendation with a reason
- [ ] Expired or soon-to-expire priceValidUntil values are listed
- [ ] No watch, notification, or own price was changed before explicit approval
- [ ] The API key and the raw watch configuration were not exposed in the report

## Security

- Keep the changedetection.io API key in the environment or a local secret store; never paste it into a prompt, a report, or a commit.
- Honor robots.txt and the site's terms; a disallowed path or a terms conflict removes the target rather than inviting a workaround.
- Never log in to a competitor account, defeat a paywall, rotate proxies to evade a block, or copy prices from a members-only page.
- Treat the competitor prices and the watch configuration as commercial data and share only the summary the user asks for.
- Do not advise or assist price coordination, resale-price maintenance agreements, or any exchange of future pricing with a competitor.
- Keep the user's own price as read-only input; a price change is a human action in the store admin.
- Delete local exports of watch history when the review is done if they contain anything beyond public offer data.

## Pitfalls

- `text_json_diff` can capture a crossed-out old price or a sale badge, so a structured Offer read is safer whenever the page publishes JSON-LD.
- `restock_diff` with `follow_price_changes` tracks price, while `in_stock_only` narrows the watch to availability, so the chosen mode must match the question.
- A `priceValidUntil` in the past marks a stale offer, not a current price, and must not feed the delta as if it were live.
- A tax-inclusive competitor price compared with a tax-exclusive own price produces a fake gap.
- A currency mismatch between the Offer and the own price needs an explicit rate; converting silently hides the assumption.
- A page can show one price to a crawler and another after login, so a watch on the public page may not match what a customer sees.
- changedetection.io rate-limits bursts, and a client that fires many parallel requests can be throttled, so batch watch reads and retry with backoff.
- A watch created on a URL that later moves to a logged-in flow should be paused, not forced with a session cookie.
- A single weekly snapshot is not a trend; keep at least two periods before calling a move a pattern.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build the weekly competitor price table for a fictional outdoor store with four watched pages.
- **Input:** Watchlist: Trail Mug at own price 24.00 EUR, Camp Stool at 39.00 EUR, Pocket Lamp at 18.50 EUR, and Rain Shell at 89.00 EUR. All pages are public and publish JSON-LD Offer data. Today is 6 Dec 2026.
- **Prompt:**

```text
Read the latest two snapshots for these four watched pages, compare each competitor Offer with our own price, and give me a weekly table with a match, hold, or review call. Do not create, edit, or delete any watch and do not change our prices.
```

- **Expected result:**

```text
Weekly price watch, snapshot 2026-12-06 versus 2026-11-29 (example data)
| Competitor | Product | Offer | Currency | Own price | Delta | Availability | priceValidUntil | Call | Reason |
| Example Outfitters | Trail Mug | 22.50 | EUR | 24.00 | -6.3% | InStock | 2026-12-31 | review | competitor now 1.50 below us, margin check needed |
| Example Outfitters | Camp Stool | 39.00 | EUR | 39.00 | 0.0% | InStock | 2027-01-15 | hold | prices equal, no move |
| Trail Supplies | Pocket Lamp | 18.50 | EUR | 18.50 | 0.0% | InStock | 2026-11-30 | review | priceValidUntil passed, treat as stale |
| Summit Shop | Rain Shell | 92.00 | EUR | 89.00 | +3.4% | InStock | 2027-02-01 | hold | competitor is higher, keep our price |
Rows reviewed: 4; changed since last week: 2 (Trail Mug 23.90 -> 22.50 EUR, Rain Shell 95.00 -> 92.00 EUR); expired offers: 1 (Pocket Lamp)
robots.txt: all four hosts allow the product path; site terms were reviewed by the user before the watches were created
Watch changes proposed: none in this run; approval not requested
Own price changes: none, and none are suggested as an automatic action
```

### Example 2 (Example data (self-written))

- **Task:** Propose a new watch for a fifth product and check whether a restock-style watch fits better than a text diff.
- **Input:** New target at https://example.com/products/trail-bottle, own price 15.00 EUR, the page shows a price and a stock badge, and the user wants alerts when it sells out or the price moves.
- **Prompt:**

```text
Check robots.txt and the page for https://example.com/products/trail-bottle, decide whether text_json_diff or restock_diff is the better watch, and propose the exact watch settings. Do not create the watch yet.
```

- **Expected result:**

```text
robots.txt: User-agent: *; Disallow: /cart; the product path is not disallowed
Structured data: Offer present with price 14.20 EUR, availability InStock, no priceValidUntil
Processor choice: restock_diff, because the user wants both a price move and a sell-out signal
Proposed watch (not created):
  url: https://example.com/products/trail-bottle
  processor: restock_diff
  follow_price_changes: true
  in_stock_only: false
  track_ldjson_price_data: true
  notification_urls: ["<user notification URL>"]
Comparison: competitor 14.20 EUR versus own 15.00 EUR, delta -5.3%, recommendation review
Decision needed: approve or edit the watch settings above before the agent calls the watch create endpoint
```

## Sources

- https://github.com/dgtlmoon/changedetection.io
- https://changedetection.io/docs/api_v1/index.html
- https://schema.org/Offer
- https://developers.google.com/search/docs/appearance/structured-data/product
- https://www.rfc-editor.org/rfc/rfc9309
