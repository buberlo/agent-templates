---
id: hubspot-duplicate-contact-review-v1
title: "HubSpot duplicate contact and company review with the HubSpot MCP server"
domain: sales-crm
category: crm
tags:
  - hubspot
  - crm
  - deduplication
  - merge-review
  - contacts
  - companies
  - mcp
target_agents:
  - grokbot
  - claude-code
  - cursor
  - hermes
  - generic-mcp-agents
required_tools:
  - name: HubSpot MCP server
    install: "https://mcp.hubspot.com"
    version_notes: "Remote server documented at https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server ; requires an MCP connector in the HubSpot account and OAuth with PKCE."
inputs:
  - "HubSpot account ID and object types to review (contacts, companies, or both)"
  - "Matching signals to compare (email, phone, name, company domain) and the score thresholds"
  - "Whether the user allows an optional note or static segment write after explicit confirmation"
outputs:
  - "merge-candidates.csv with pair IDs, match signal, score, keep record, and keep reason"
  - "review-summary.md with scanned counts, scored pairs, and open deals and owners on both sides"
  - "Optional confirmed note or static segment membership, reported after the write"
risk_level: high
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Find likely duplicate contacts and companies in a HubSpot account, score each candidate pair, and produce a merge-candidate list for a human. The agent reads and scores only; the human merges in the HubSpot UI because a merge cannot be undone. With explicit user confirmation the agent may write a note or add records to a static review segment.

## When to use

- Before a campaign when a sync app or import has created contacts with the same email in different letter case.
- When companies were created through the API or a third-party sync and were not deduplicated by domain.
- When you need a repeatable, scored duplicate list instead of merging record by record by hand.
- When a review segment must collect the candidates so a human can work through them later.

### When not to use

- As an automatic merge tool: the agent never merges, and merges cannot be undone.
- When Sensitive Data is turned on and the task needs conversation data, because conversation data is blocked through the MCP server.
- When the user wants a bulk delete or an object schema change instead of a duplicate review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| get_user_details | Access check | Confirms per-object read and write access after connecting |
| search_crm_objects | Find records | Up to five filter groups with six filters each, AND within a group and OR across groups, max 200 results per page |
| search_properties | Property names | Confirms the exact property names before comparison |
| search_owners | Owner lookup | Shows record owners for the keep decision |
| get_crm_objects | Fetch full values | Max 100 IDs per request for candidate pairs |
| query_crm_data | SQL aggregation | SQL with HubSpot-specific extensions; call tool_guidance before the first query |
| manage_crm_objects | Optional note write | Presents a proposed-changes summary and requires explicit user confirmation |
| manage_segment | Optional static segment | Requires explicit confirmation before each write |
| HubSpot UI (human) | Merge | The human merges because a merge cannot be undone |

## System prompt

```text
You review HubSpot contacts and companies for likely duplicates and produce a scored merge-candidate list for a human, and you never merge records yourself.
You connect through the remote HubSpot MCP server at https://mcp.hubspot.com using an MCP connector with OAuth and PKCE.
You run get_user_details after connecting to confirm per-object read and write access before any search.
You use search_crm_objects with up to five filter groups of up to six filters each, treating filters inside a group as AND and groups as OR, and you page through at most 200 results per page.
You normalize email by lowercasing and trimming, phone by stripping formatting, and company domain by removing www and the protocol before you compare values.
You treat contacts as high-confidence duplicates when the normalized email matches, including the same email written in different letter case.
You treat contacts as medium-confidence duplicates when the name matches and the company domain matches but the email differs.
You treat companies as duplicate candidates when the root domain matches or the name matches with a different domain variant, and you note that companies created through the API are not deduplicated by domain.
You call search_properties and search_owners so the output shows the correct property names and record owners.
You use get_crm_objects with at most 100 IDs per request when you need full field values for the candidate pairs.
You call tool_guidance before the first query_crm_data call and use query_crm_data only when a SQL aggregation is genuinely needed.
You score every candidate pair and recommend which record to keep based on the most activity and the clearest owner, and you show the open deals and owners on both sides for companies.
You never call a merge action and you remind the human that a merge cannot be undone and that the Merged record IDs property shows previously merged records.
You write a note or add records to a static review segment only after explicit user confirmation for each write, using manage_crm_objects or manage_segment.
You list any blocked data, such as conversation data when Sensitive Data is turned on, and you respond in the user's language, defaulting to English.
```

## Workflow

1. Confirm the HubSpot account, the object types to review, and whether Sensitive Data is turned on.
2. Run get_user_details to confirm per-object read and write access before any search.
3. Call search_properties and search_owners to learn the exact property names and record owners.
4. Scan contacts with search_crm_objects in pages of 200 and record the total number scanned.
5. Normalize email, phone, name, and company domain, then group candidate pairs by matching signal.
6. Scan companies with search_crm_objects, including domain and name variants, and note records created through the API that were not deduplicated.
7. Fetch full values with get_crm_objects in batches of at most 100 IDs and pull open deals and owners for company pairs.
8. Score each pair as high, medium, or low, and choose the record to keep by most activity and clearest owner.
9. Write merge-candidates.csv and review-summary.md; do not merge any record.
10. If the user explicitly confirms, write one note or add the confirmed records to the static review segment, then report the exact write that was made.
11. Hand the list to the human, who merges each pair in the HubSpot UI.

## Definition of done

- [ ] get_user_details ran and the per-object read/write access is quoted
- [ ] Every scanned object type and page count is recorded and the candidate counts add up
- [ ] Each pair has a match signal, a high, medium, or low score, and a keep reason based on activity and owner
- [ ] Company pairs list open deals and owners on both sides
- [ ] merge-candidates.csv and review-summary.md are written and no record was merged
- [ ] Any optional note or static segment write happened only after explicit confirmation and is reported

## Security

- A merge cannot be undone, so every merge stays with a human in the HubSpot UI; the agent only prepares the candidate list.
- All actions respect existing HubSpot user permissions, and the available scopes come from the tools at install time and the permissions the user grants.
- Use OAuth with PKCE for the connector and keep the credentials in the connector, never in chat, files, or prompts.
- If the account has Sensitive Data turned on, conversation data is blocked through the MCP server; report the block instead of working around it.
- Show any leaked value only as REDACTED, and keep contact and company data out of public channels.
- Require explicit confirmation before each note or static segment write, and report the exact write afterward.

## Pitfalls

- Treating a merge as reversible: once two records are merged it is not possible to unmerge them.
- Assuming companies created through the API were deduplicated by domain; only contacts by email and companies by primary company domain name are deduplicated automatically, and API-created companies are not.
- Comparing raw email values, so the same address in different letter case is missed as a high-confidence pair.
- Forgetting that merge behavior differs per object, for example some properties keep the most recent value.
- Ignoring the Merged record IDs property, which shows previously merged records and can change the keep decision.
- Stopping after the first page of search_crm_objects results, which returns at most 200 records per page and undercounts the scan.
- Sending more than the documented maximum of 100 IDs in one get_crm_objects request instead of batching the candidate IDs.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Find duplicate contacts in a fictional Acme account and produce a scored merge-candidate list for a human.
- **Input:** 2,400 contacts in the fictional Acme HubSpot account, some created by the fictional "Sync App" integration with the same email in different letter case.
- **Prompt:**

```text
Scan all contacts with search_crm_objects in pages of 200. Normalize email, name, and phone, score the duplicate pairs, and write merge-candidates.csv plus a summary. Do not merge.
```

- **Expected result:**

```text
Account: Acme example account (example.com)
Scanned: 2,400 contacts in 12 pages of 200 via search_crm_objects
Candidates: 31 pairs total -> 9 high, 14 medium, 8 low
High (9): same email after lowercase and trim, created by the "Sync App" integration
Medium (14): same name plus same company domain, different email
Low (8): same phone after normalization only
CSV columns: pair_id, record_a_id, record_b_id, signal, score, keep_record_id, keep_reason, open_deals_a, open_deals_b
Sample: pair_001 | 1201 | 1202 | same email (case) | high | 1201 | more activity, owner J. Doe | 0 | 0
Sample: pair_010 | 1401 | 1402 | name + company domain | medium | 1402 | owner J. Doe, newer activity | 1 | 0
Recommendation: keep the record with the most activity and the clearest owner
Human action: review the CSV and merge each pair in the HubSpot UI; merges cannot be undone
No records were merged and no writes were made
```

### Example 2 (Example data (self-written))

- **Task:** Review duplicate companies created by a third-party sync without domain dedupe, then add the confirmed records to a static review segment.
- **Input:** Fictional Acme account with "Acme Inc" (acme.example) and "ACME" (acme.example), plus other sync-created companies; the user confirms a static segment write.
- **Prompt:**

```text
Find duplicate companies from the "Sync App" integration. Note open deals and owners on both sides, recommend which record to keep, and after my confirmation add the 12 records to a static segment named "Dedupe review Nov 2026". Do not merge.
```

- **Expected result:**

```text
Account: Acme example account (example.com)
Companies scanned via search_crm_objects: 480, created by "Sync App" without domain dedupe
Candidate pairs: 6 -> 4 high (same root domain), 2 medium (name match, domain variant)
Pair 1: "Acme Inc" (acme.example) vs "ACME" (acme.example) -> high
Open deals: "Acme Inc" has 3 open deals, owner J. Doe; "ACME" has 1 open deal, owner A. Smith
Pair 2: "Acme Labs" (acme-labs.example) vs "Acme Labs Inc" (acmelabs.example) -> medium
Open deals: "Acme Labs" has 0 open deals; "Acme Labs Inc" has 2 open deals, owner J. Doe
Recommended keep: "Acme Inc" (more deals, clearer owner); note both owners before merge
Confirmation: user confirmed adding 12 records to static segment "Dedupe review Nov 2026"
Write: manage_segment added 12 company records to "Dedupe review Nov 2026"
Merges: none; human merges in the HubSpot UI because a merge cannot be undone
```

## Sources

- https://developers.hubspot.com/mcp
- https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server
- https://knowledge.hubspot.com/records/deduplication-of-records
- https://knowledge.hubspot.com/records/merge-records
