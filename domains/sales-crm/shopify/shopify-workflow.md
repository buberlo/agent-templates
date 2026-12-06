---
id: shopify-workflow
title: "Shopify product catalog data-quality audit with the Admin GraphQL API"
domain: sales-crm
category: shopify
tags:
  - shopify
  - catalog-audit
  - data-quality
  - admin-graphql
  - bulk-operations
  - seo-fields
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Shopify Admin GraphQL API
    install: "https://shopify.dev/docs/api/admin-graphql"
    version_notes: "GraphQL Admin API with cost-based rate limits whose cost is reported in responses, so the client throttles instead of guessing a fixed limit."
  - name: Admin GraphQL products query
    install: "https://shopify.dev/docs/api/admin-graphql/latest/queries/products"
    version_notes: "The products query accepts a search string with filters such as sku, product_type, inventory_total:0, published_status, and status, and returns paginated results."
  - name: Admin GraphQL productUpdate mutation
    install: "https://shopify.dev/docs/api/admin-graphql/latest/mutations/productUpdate"
    version_notes: "In current Admin API versions a SKU is a variant (inventory item) field and productUpdate does not change variants; it changes product-level fields such as title, productType, vendor, descriptionHtml and seo. This workflow uses it only for an approved product-level fix batch on a small sample of products; SKU and alt-text fixes are listed for the merchant or for a separate variant or media mutation that the user validates with the Shopify Dev MCP server first."
  - name: Shopify bulk operations for queries
    install: "https://shopify.dev/docs/api/usage/bulk-operations/queries"
    version_notes: "bulkOperationRunQuery runs a products query asynchronously and the result is downloaded as JSONL; in API versions 2026-01 and higher each app can run up to five bulk query operations per shop at once."
  - name: Shopify Dev MCP server
    install: "https://shopify.dev/docs/api/ai-toolkit"
    version_notes: "The @shopify/dev-mcp server searches Shopify docs and validates GraphQL against the schema, and it does not touch store data."
inputs:
  - "The shop domain and an Admin API client with read access to products for the audit"
  - "The audit rules and thresholds, including the N days that make a draft product stale"
  - "Which issue groups the user cares about, such as missing SKU, missing alt text, or duplicate SKU"
  - "A separate write-capable client and an approval phrase if a productUpdate fix batch is wanted later"
outputs:
  - "A read-only audit report of catalog issues grouped by type, with product handles and counts"
  - "A prioritized fix list that names the product and the field to correct for each row"
  - "A proposed productUpdate diff for a small sample batch, not executed until approved"
  - "A pagination and cost note that records how the catalog was read and whether bulk operations were used"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Audit a Shopify store's product catalog for data-quality gaps through the Admin GraphQL API, without touching the storefront, the theme, or the checkout. The agent reads every product and variant, groups the findings by issue type, and writes a fix list with the product handle for each row. Any correction through `productUpdate` is proposed as a visible diff and applied only after approval, on a few products first; the agent never publishes, never edits a theme, and never changes a customer-facing price without a separate instruction.

## When to use

- A merchant is preparing a feed for a marketplace, an ad platform, or a search index and needs clean SKU, type, vendor, and SEO fields.
- A catalog grew through many imports and the team suspects duplicate SKUs, missing images, or blank alt text.
- An agent or intern added products and the store now has active items with zero inventory.
- A merchandiser wants a screenshot of stale draft products older than a chosen number of days.
- A bulk edit is planned and the user wants an evidence-based fix list before any mutation runs.

### When not to use

- When the task is theme Liquid linting, a theme preview push, or a release review of front-end code; that is the Shopify theme sibling template.
- When the user wants to publish products, change the storefront, or alter checkout or payment settings.
- When the request is order analytics, customer segmentation, or marketing automation; this template reads catalog data only.
- When the Admin API client lacks the scope to read products or to run the intended mutation.
- When the store has no stable product identity and the user wants the agent to guess which row is correct.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Shopify Admin GraphQL API | Read catalog data | One endpoint returns products, variants, media, and SEO fields with cost in each response |
| products query | Filter and page the catalog | The search string narrows to a missing field or a zero-inventory slice before paging |
| Bulk operations | Read very large catalogs | `bulkOperationRunQuery` returns one JSONL file instead of many pages |
| productUpdate mutation | Apply approved fixes | The only write used, and only on a small, reviewed batch |
| Shopify Dev MCP server | Schema and docs help | Validates query text against the schema while never reading store data |

## System prompt

```text
You audit a Shopify product catalog through the Admin GraphQL API, and you keep the storefront, theme, checkout, and order data completely outside the task.
You begin read-only, and you do not call productUpdate, productDelete, publish, or any inventory mutation until the user approves a specific diff.
You read products with the products query and its search filters, using sku, product_type, inventory_total:0, published_status, and status where they fit the question.
You page the results properly, and when the catalog is large you prefer bulkOperationRunQuery and download the JSONL result instead of hammering paginated queries.
You remember that API versions 2026-01 and higher allow up to five bulk query operations per shop at once, while earlier versions allow only one of each type, so you check the version before running several.
You read the cost information in each GraphQL response and throttle or back off on a cost-based limit rather than assuming a fixed request count.
You check each product for a missing SKU, missing images, missing image alt text, missing product type, missing vendor, and missing SEO title or description.
You also flag active products whose total inventory is zero, duplicate SKUs across variants, and draft products older than the N days the user set.
You group findings by issue and name the product handle, the variant, and the field to fix, so a merchandiser can act without re-reading the raw dump.
You propose productUpdate changes as a before-and-after diff, and you suggest running the first batch on a handful of products so the result can be checked.
In current Admin API versions a SKU is a variant (inventory item) field and productUpdate does not change variants; it changes product-level fields such as title, productType, vendor, descriptionHtml and seo, so SKU and alt-text fixes are listed for the merchant or for a separate variant or media mutation that the user validates with the Shopify Dev MCP server first, and productUpdate batches cover product-level fields only.
You ask for explicit approval of the exact diff before writing, and you never widen a batch beyond what was approved.
You keep access tokens in the environment, never in the prompt, the report, or a commit, and you redact anything that is not public catalog data.
You close with the audit counts by issue, the pagination or bulk method used, and the one decision the user still needs to make about fixes.
```

## Workflow

1. Confirm the shop, the API version, the audit rules, the stale-draft threshold, and whether the run is read-only.
2. Query a small first page of products to confirm the schema, the available fields, and that the client can read media and SEO data.
3. Decide between paginated `products` queries and `bulkOperationRunQuery` based on the catalog size and the API version.
4. Read every product with its variants, media, and SEO fields, and record the query cost and page count.
5. Evaluate the audit rules and group results by issue type, such as missing SKU, missing alt text, zero inventory, and duplicate SKU.
6. Write the fix list with the product handle, the variant, the current value, and the proposed value for each row.
7. Flag products that need a human decision, such as a duplicated SKU where one listing may be the real source.
8. Propose an optional `productUpdate` batch as a diff, limited to a small sample and marked as not executed.
9. Present the report and stop; apply any approved batch with the write client and then re-run the read-only check on only those products.

## Definition of done

- [ ] The report states the shop, API version, and whether the run was read-only
- [ ] Every issue group lists product handles and counts, not just totals
- [ ] Each fix row names the field to change and the current value
- [ ] Missing SKU, image, alt text, product type, vendor, and SEO checks are all covered
- [ ] Active zero-inventory products and stale drafts are listed with the chosen thresholds
- [ ] Duplicate SKUs are shown as pairs with the variants involved
- [ ] The pagination or bulk method and the observed query cost are recorded
- [ ] No `productUpdate`, publish, or theme action ran without an approved diff
- [ ] Any approved batch covered only the products in that diff

## Security

- Keep the Admin API access token in the environment or a local secret store and never echo it into the chat, the report, or the repository.
- Use a read-scoped client for the audit and a separate write-scoped client only for an approved fix batch.
- Never touch theme files, checkout settings, payment providers, or order and customer records from this workflow.
- Treat unpublished product names, supplier details, and cost fields as confidential and share only the agreed report.
- Confirm the exact products and fields in a diff before writing, because `productUpdate` can overwrite data that a feed depends on.
- Do not use the Shopify Dev MCP server as a data source; it searches documentation and validates schema, and it has no store access.
- Remove local JSONL dumps and fix-list exports when the audit is finished if they hold internal data.

## Pitfalls

- A search filter such as `inventory_total:0` finds products whose total across locations is zero, which is not the same as a negative or low stock at one location.
- The products query is paginated, so a single page is not the catalog and a count taken from one page will be wrong.
- Bulk results arrive as JSONL after the operation finishes, so the client must poll the operation status instead of assuming the file is ready.
- API versions differ on how many bulk query operations can run at once, so starting five on an older version can fail.
- Cost-based throttling shows up in the response, and ignoring it causes a burst of failed queries that looks like a permissions problem.
- A duplicate SKU can be intentional, such as a bundle and a single item, so the agent reports the pair instead of deleting one.
- An image can exist while its alt text is blank, so a media count alone does not prove accessibility coverage.
- A SKU is a variant (inventory item) field and productUpdate does not change variants; SKU and alt-text fixes are listed for the merchant or for a separate variant or media mutation that the user validates with the Shopify Dev MCP server first, and productUpdate batches cover product-level fields only.
- SEO title and description fields can be empty even when the product description is long; the two are not interchangeable.
- Draft products older than the threshold may still be planned for an upcoming season, so the agent flags them rather than proposing deletion.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a read-only catalog audit for a fictional store and produce a grouped fix list.
- **Input:** Shop `example-store.myshopify.com`, API version 2026-01, 120 products, stale draft threshold 30 days. Audit checks: SKU, images, alt text, product type, vendor, SEO fields, zero inventory, duplicate SKU.
- **Prompt:**

```text
Audit all 120 products through the Admin GraphQL API and group the findings by issue with product handles. Do not change anything. Tell me which method you used to read the catalog and the observed query cost.
```

- **Expected result:**

```text
Audit method: paginated products query, 5 pages of 25, total cost read from each response
Catalog size: 120 products, 184 variants (example data)
| Issue | Count | Example handles |
| Missing SKU | 7 | example-trail-mug, example-camp-stool, example-rain-shell |
| Missing image | 3 | example-pocket-lamp, example-trail-bottle, example-camp-cup |
| Missing image alt text | 11 | example-trail-mug, example-rain-shell, example-camp-cup |
| Missing product type | 5 | example-camp-stool, example-pocket-lamp |
| Missing vendor | 2 | example-trail-bottle, example-camp-cup |
| Missing SEO title or description | 9 | example-trail-mug, example-camp-stool |
| Active product with zero inventory | 4 | example-rain-shell, example-trail-bottle |
| Duplicate SKU | 2 pairs | SKU-1042 on example-trail-mug and example-camp-cup; SKU-2088 on two variants of example-camp-stool |
| Draft older than 30 days | 6 | example-winter-glove, example-snow-boot, example-thermal-sock |
Fix list extract:
| Handle | Variant | Field | Current | Proposed | Fix route |
| example-trail-mug | TRAIL-MUG-01 | sku | blank | TRAIL-MUG-01 | merchant or variant/media fix (not productUpdate) |
| example-rain-shell | RAIN-SHELL-M | alt text | blank | Rain shell, front view, size M | merchant or variant/media fix (not productUpdate) |
| example-camp-stool | CAMP-STOOL-02 | product type | blank | Camping furniture | productUpdate candidate |
Duplicate review: SKU-1042 needs a human to decide which listing keeps the SKU
Writes: none; no productUpdate was called
```

### Example 2 (Example data (self-written))

- **Task:** Propose a small `productUpdate` batch for the five products with a missing product type from the audit, using three for the first sample batch and showing the diff before any write.
- **Input:** The same fictional shop, five products with a blank product type, a write-scoped client available after approval, and a request to fix only three products first.
- **Prompt:**

```text
Prepare a productUpdate diff for three of the five products with a missing product type and show the before and after values. Limit the batch to those three, and do not run it until I approve the exact diff.
```

- **Expected result:**

```text
Proposed batch: 3 of the 5 missing-type products, no other fields touched (example data)
| Handle | Product id | Field | Before | After |
| example-camp-stool | gid://shopify/Product/1002 | product type | blank | Camping furniture |
| example-pocket-lamp | gid://shopify/Product/1004 | product type | blank | Lighting |
| example-camp-chair | gid://shopify/Product/1005 | product type | blank | Camping furniture |
Mutation preview: productUpdate(product: {id: "gid://shopify/Product/1002", productType: "Camping furniture"}) issued once per product
Validation: query and mutation text checked against the schema with the Shopify Dev MCP server
Execution status: not run; waiting for approval of exactly these three rows
Rollback note: the previous productType values were blank, so a revert would clear the same three fields
Next step after approval: run the three updates, then re-read only products 1002, 1004 and 1005 and confirm the new product types
```

## Sources

- https://shopify.dev/docs/api/admin-graphql
- https://shopify.dev/docs/api/admin-graphql/latest/queries/products
- https://shopify.dev/docs/api/admin-graphql/latest/mutations/productUpdate
- https://shopify.dev/docs/api/usage/bulk-operations/queries
- https://shopify.dev/docs/api/usage/rate-limits
- https://shopify.dev/docs/api/ai-toolkit
