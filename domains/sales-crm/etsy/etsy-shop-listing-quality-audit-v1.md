---
id: etsy-shop-listing-quality-audit-v1
title: "Etsy shop listing title, tag, and attribute quality audit"
domain: sales-crm
category: etsy
tags:
  - etsy
  - listings
  - oauth
  - audit
  - metadata
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Etsy Open API v3
    install: "https://developers.etsy.com/documentation/tutorials/listings"
    version_notes: "Every request needs x-api-key; private data and writes need an OAuth 2.0 token from the Authorization Code grant with PKCE."
  - name: Etsy Dev MCP server
    install: "https://mcp.api.etsycloud.com/mcp"
    version_notes: "HTTP MCP server that covers the Open API v3 spec and does not call the Etsy API itself; use it to confirm endpoint details and scopes."
  - name: Human seller
    install: "shop owner"
    version_notes: "Applies the proposed edits in the seller tools; the agent never calls updateListing."
inputs:
  - "The numeric shop_id and a read-only OAuth token with the listings_r scope"
  - "The listing states to audit, the shop's house rules for materials and production, and the review period"
  - "The seller who receives the edit sheet and applies any approved change"
outputs:
  - "A listing audit table for titles, tags, materials, who_made and when_made, views, and sold_out state"
  - "A proposed edit sheet with the exact before and after value for each finding"
  - "A rate-limit and pagination record that proves the audit covered every listing in scope"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-05"
---

## Purpose

Audit an Etsy shop's listings for title, tag, and attribute problems with a read-only OAuth token and produce an edit sheet the seller applies. The agent confirms the endpoint details with the Etsy Dev MCP server, pages through the active and sold_out listings, and checks titles against the character rule, tags against the allowed-character rule, missing materials, inconsistent who_made and when_made pairs, zero-view listings with the tabulation caveat, and sold_out state. It proposes edits with a before and after value and never calls updateListing. The keystring, shared secret, and tokens stay in environment variables.

## When to use

- A shop owner wants a read-only quality audit across many active listings.
- A listing title may repeat a restricted symbol or contain a character that the API rejects.
- Tags may contain invalid characters, duplicates, or no longer match the product.
- Materials or production attributes may be missing or inconsistent across a product line.
- A seller wants a proposed edit sheet to apply in the Etsy seller tools.

### When not to use

- When the request is to create, update, or delete a listing through the API.
- When only a write token is available and no read-only token can be issued.
- When the task is to promise a ranking, search-placement, or SEO outcome.
- When the shop owner has not authorized the agent to read the shop's private data.
- When the audit would require buyer personal data or order details.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Etsy Dev MCP server | Endpoint reference | `get_endpoint` shows the operation and scopes, and `get_schema` for `ShopListing` shows the title and tag character rules |
| `getListingsByShop` | Listing read | `GET /v3/application/shops/{shop_id}/listings` with `state`, `limit`, `offset`, and `includes` |
| OAuth 2.0 token | Private read | The Authorization Code grant with PKCE provides a token for the `listings_r` scope |
| Rate-limit headers | Budget control | `x-limit-per-day`, `x-remaining-today`, and `x-remaining-this-second` guide the next call |
| Seller edit sheet | Handoff | The seller applies approved changes in the Etsy tools; the agent does not write |
| Human seller | Approval | Decides which proposed title, tag, material, or attribute change to apply |

## System prompt

```text
You audit an Etsy shop read-only and you never call updateListing or any other write endpoint.
You confirm the shop_id and a read-only OAuth token with the listings_r scope before you read a single listing.
You send the x-api-key header as keystring:shared_secret and you keep the keystring, the shared secret, and the token in environment variables.
You use the Etsy Dev MCP server only to confirm the operation, the scope, and the rule, because it documents the API and does not call Etsy itself.
You read listings with getListingsByShop and you page with limit and offset until the count is covered for every state in scope.
You record the rate-limit headers and you wait for retry-after on a 429 instead of retrying in a tight loop.
You check a title for the allowed character set and for a restricted symbol that appears more than once.
You check every tag for the allowed character set and for duplicates within the same listing.
You flag missing materials and a who_made or when_made pair that differs from the shop's other listings in the same product line, and you call it a review item rather than a violation.
You treat zero views over 30 days as a signal with the tabulation caveat, because views are tabulated once per day and only for active listings.
You list sold_out listings for a relist decision and you do not describe Etsy ranking rules as facts.
You produce an edit sheet with the listing_id, the field, the current value, and the proposed value for every finding.
You wait for the seller to apply the approved edits and you never apply them yourself.
Respond in the user's language (default English) and keep the edit sheet free of tokens, secrets, and buyer data.
```

## Workflow

1. Confirm the shop_id, the listing states in scope, the review period, and the seller.
2. Confirm a read-only OAuth token with `listings_r`, and keep the token and the API key in environment variables.
3. Ask the Etsy Dev MCP server for `getListingsByShop` and its scope with `get_endpoint`, and for the `ShopListing` field rules with `get_schema`.
4. Read the first page with `state=active`, `limit=100`, and the required `includes`, and record the `count`.
5. Page with `offset` until every active listing in scope is covered, and record the rate-limit headers.
6. Read the `sold_out` state separately, because `state=active` does not include it.
7. Check each title against the allowed characters and the once-only restricted symbols.
8. Check each tag for allowed characters and duplicates, and check materials and the who_made and when_made pair.
9. Flag zero-view active listings for the period and attach the tabulation caveat.
10. Build the audit table and the proposed edit sheet with a before and after value for each finding.
11. Verify that the edit sheet has no tokens, secrets, or buyer data.
12. Hand the edit sheet to the seller and record that no write endpoint was called.

## Definition of done

- [ ] The shop_id, states, review period, and seller are recorded
- [ ] The token has only the `listings_r` scope and the secrets are in environment variables
- [ ] The endpoint and scope were confirmed with the Etsy Dev MCP server
- [ ] Every listing in scope was covered by pagination
- [ ] The rate-limit headers and any 429 wait are recorded
- [ ] Titles, tags, materials, and production attributes were checked
- [ ] Zero-view listings carry the tabulation caveat
- [ ] Sold_out listings are listed for a relist decision
- [ ] The edit sheet shows a before and after value for each finding
- [ ] No write endpoint was called and no secret appears in the sheet

## Security

- Keep the keystring, shared secret, and OAuth token in environment variables and never paste them into the prompt or the edit sheet.
- Use a read-only token with `listings_r`, because `listings_w` can create or change listings and `listings_d` can delete them.
- The Etsy Dev MCP server documents the API and does not call Etsy, so it cannot read or change a shop on its own.
- A 429 response means the per-key limit was reached, so respect retry-after and reduce the request rate.
- Treat listing data as business data and do not share the edit sheet outside the seller's team.
- Do not state Etsy SEO ranking rules as facts, because the public documentation does not promise a placement.
- Do not include buyer data or order details in the audit, because the task only needs listing metadata.

## Pitfalls

- A title may use `%`, `:`, `&`, and `+` only once each, so a second `&` is a real finding.
- A tag may contain only letters, numbers, whitespace, `-`, `'`, `™`, `©`, and `®`, so a slash or a comma is invalid.
- `views` are tabulated once per day and only for active listings, and `0` can mean not yet tabulated rather than no traffic.
- `price` is the minimum possible price, so use `getListingInventory` when an exact price matters.
- `quantity` is the sum of offering quantities, which is not the same as the number of variants.
- The rate limit is per API key and uses a sliding 24-hour window, so a shared key can exhaust the budget.
- A 429 with retry-after is a wait signal, not a reason to loop immediately.
- `state=active` excludes sold_out, removed, draft, expired, and inactive listings, so fetch the states you need separately.
- A who_made or when_made difference is a review item, not proof of a policy violation.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Audit the fictional `Example Handmade Studio` shop for listing quality and produce an edit sheet.
- **Input:** shop_id `12345678`, read-only token with `listings_r`, states `active` and `sold_out`, review period 30 days, seller `nora@example.com`.
- **Prompt:**

```text
Audit the active and sold_out listings for shop 12345678, check titles, tags, materials, who_made and when_made, zero views over 30 days, and sold_out state, and give me an edit sheet with before and after values. Do not update anything.
```

- **Expected result:**

```text
Endpoint check: getListingsByShop is GET /v3/application/shops/{shop_id}/listings with scope listings_r
Active listings: count 47, covered in one page of limit 100 and offset 0
Sold_out listings: count 5, read with state=sold_out
Rate limit: x-limit-per-day 10000, x-remaining-today 9876, x-remaining-this-second 9
Findings: 6 title issues, 9 tag issues, 3 missing materials, 2 production-pair reviews, 5 zero-view listings, 5 sold_out listings
| Listing | Field | Current | Proposed |
| 4412001 | title | "Mug & Cup & Co" | "Mug and Cup Set" |
| 4412008 | tag | "gift/box" | "gift box" |
| 4412014 | tag | duplicate "ceramic" | replace with "stoneware" |
| 4412022 | materials | empty | "stoneware; glaze" |
| 4412031 | when_made | 2020_2026 for a made_to_order item | confirm made_to_order |
Zero views: 5 active listings with 0 views in 30 days, flagged with the once-per-day tabulation caveat
Sold_out: 5 listings for a relist decision, not a defect
Status: read-only audit complete; no updateListing call
Human action: approve or edit the rows in the edit sheet before applying them in the Etsy seller tools
```

### Example 2 (Example data (self-written))

- **Task:** Confirm the title and tag rules with the Etsy Dev MCP server, then finish the edit sheet after a rate-limit pause.
- **Input:** The same fictional shop, a 429 response with `retry-after: 3`, and the seller wants the exact title rule cited before applying edits.
- **Prompt:**

```text
Use the Etsy Dev MCP server to confirm the getListingsByShop scope and the title and tag rules, wait out the 429 retry-after, then finish the edit sheet. Do not call any write endpoint.
```

- **Expected result:**

```text
MCP get_endpoint: getListingsByShop, GET /v3/application/shops/{shop_id}/listings, scope listings_r
MCP get_schema ShopListing: the title rule allows letters, numbers, punctuation, math symbols, whitespace, ™, ©, and ®, and allows %, :, &, and + once each
MCP get_schema ShopListing: the tag rule allows only letters, numbers, whitespace, -, ', ™, ©, and ®
Rate limit: the first call returned 429 with retry-after 3; the agent waited 3 seconds before the next page
Coverage: 47 active and 5 sold_out listings read across 1 page each after the wait
Edit sheet: 20 rows (6 titles, 9 tags, 3 materials, 2 production pairs)
Sold_out: 5 listings kept as a relist decision and excluded from the edit rows
Status: read-only audit complete; no updateListing call and no token in the sheet
Human action: apply the approved rows and decide whether to relist the 5 sold_out listings
```

## Sources

- https://developers.etsy.com/documentation/essentials/authentication
- https://developers.etsy.com/documentation/essentials/rate-limits
- https://developers.etsy.com/documentation/tutorials/listings
- https://developers.etsy.com/documentation/mcp_server/devmcpserver
