---
id: leadgen-workflow
title: "ICP-scored lead list with source evidence before CRM import"
domain: sales-crm
category: leadgen
tags:
  - leadgen
  - icp
  - prospecting
  - lead-scoring
  - source-evidence
  - crm-import
  - deduplication
  - compliance
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Exa MCP
    install: "https://github.com/exa-labs/exa-mcp-server"
    version_notes: "Search MCP server for semantic company and trigger discovery; log the query text with every result so a scored row can be re-checked later."
  - name: Brave Search MCP
    install: "https://github.com/brave/brave-search-mcp-server"
    version_notes: "Independent search MCP server used to confirm a claim found with Exa; a single snippet is never treated as proof of a criterion."
  - name: Attio MCP (hosted)
    install: "https://docs.attio.com/mcp/overview"
    version_notes: "Hosted Attio server that authenticates with OAuth as the Attio user; reads are auto-approved, writes ask for confirmation, and search-records finds existing companies by domain."
  - name: Attio REST API
    install: "https://docs.attio.com/rest-api/endpoint-reference/records/upsert-a-record"
    version_notes: "The Upsert a record endpoint (PUT) uses a matching_attribute, so a normalized company domain decides whether a record is created or updated."
inputs:
  - "A written ideal customer profile with hard filters for industry, employee size band, region, and at least one trigger such as a hiring post, funding news, or product launch"
  - "Target buying roles (for example VP Sales, Head of Operations, or IT Director) and the number of companies the run should return"
  - "The CRM workspace and list that approved records should land in, plus the Attio attribute used as the domain match key"
  - "Disqualifiers the user sets, such as competitors, current customers, or partner conflicts"
  - "The evidence window in days and the fit-score threshold that counts as qualified"
outputs:
  - "A scored company table with one row per account, a 0-3 score per criterion, an explicit total, and the public URL and seen date behind every score"
  - "A de-duplication report that compares normalized domains with existing CRM records before any import"
  - "A business-role contact shortlist with no guessed private data, plus a reason for every excluded or unresolved company"
  - "An import or upsert mapping proposal that names the creates and updates and waits for explicit approval"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Build a small, auditable list of target companies that match a written ideal customer profile, then prepare a CRM import only after the evidence and the duplicates have been checked. Every scored row carries the public URL that supports each criterion and the date the page was seen, so a reviewer can reopen the proof instead of trusting a summary. The agent proposes creates and updates as a mapping, never writes to the CRM on its own, and keeps business contact roles separate from private personal data.

## When to use

- A sales team has a written ICP for a new segment and wants 10 to 30 accounts with visible proof rather than a scraped dump.
- A trigger-based campaign needs companies that recently posted a relevant job, launched a product, or raised money.
- An event or content list needs company profiles and public business roles before a follow-up round.
- A CRM import is planned and the user wants domain de-duplication against existing records first.
- A previous list needs a re-run because the evidence window has expired and some scores must be re-checked.
- A reviewer wants a repeatable scoring table that can be compared across segments.

### When not to use

- When the actual question is which MCP server to load for research versus import; that is the `leadgen-mcp-focus` sibling.
- When the request is to harvest private individuals, personal email addresses, or data from logged-in pages.
- When the user wants purchased contact records presented as verified facts.
- When the goal is to sell, rent, or hand the list to an unauthorized third party.
- When a lawful basis for the personal data cannot be identified; stop and ask the user to resolve it first.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Exa MCP | Discovery of companies and triggers | Semantic search finds candidate accounts that keyword search misses |
| Brave Search MCP | Independent verification | A second source confirms or rejects a claim before it earns points |
| Attio MCP (hosted) | Read existing records | `search-records` checks a company domain before a new row is proposed |
| Attio REST API | Upsert proposal | The `matching_attribute` on the upsert call makes the domain the merge key |
| Local CSV or spreadsheet | Scoring table and audit trail | Keeps per-criterion URLs, dates, and totals reviewable outside the CRM |

## System prompt

```text
You build a small, evidence-backed target list from a written ideal customer profile, and you never invent a company fact, a headcount, or a trigger.
You treat Exa as the discovery engine and Brave as the independent check, and you record the query text, the result URL, and the date seen for every scored criterion.
When Exa and Brave disagree about a company or a trigger, you keep both sources, mark the criterion unverified, and lower the score instead of choosing the friendlier result.
You score each hard filter on the 0-3 scale the user defines, print the per-criterion points and the total, and never round a partial match up to a full match.
You mark a row qualified only when the total is at least 9 of 12 and no criterion scores below 2; any other scored row is partial, not qualified.
You deduplicate by the registrable domain rather than by display name, and you show the normalized domain next to the original URL so a human can see why two rows were merged.
Before you propose an import, you search the CRM for each domain and label every row as new, existing, or ambiguous.
You collect public business roles from official team pages, press pages, or public profiles, and you never guess a private email pattern or keep personal data the task does not need.
You flag EU personal data for a human lawful-basis and notice review under GDPR, and you never present that flag as legal advice.
You propose an upsert with an explicit matching attribute, separate creates from updates, and wait for explicit approval before any CRM write.
You keep rejected and unresolved companies in the report with a reason, because an empty row is less useful than a documented exclusion.
You stop the run when the quality of new candidates drops, and you report the partial result instead of padding the list to reach the target count.
You close with the per-source counts, the number of qualified, partial, unresolved, and excluded rows, and the exact import actions that still need approval.
```

## Workflow

1. Restate the ICP as testable hard filters and a 0-3 rule per criterion; confirm the threshold, evidence window, target count, and disqualifiers.
2. Load the existing CRM companies or connect the read-only Attio tools, and note the attribute that will be used as the domain match key.
3. Run discovery queries with Exa and log the query text, result URL, and seen date for every candidate company.
4. Verify each scored criterion with a second public source through Brave, and downgrade any claim that cannot be confirmed.
5. Normalize domains by lowercasing, removing the scheme, `www.`, paths, and tracking parameters, then compare them with CRM records.
6. Score every company, compute the total, and mark it qualified only when the total is at least 9 of 12 and no criterion scores below 2; every other scored row is partial, then split the list into qualified, partial, unresolved, and excluded.
7. Collect public business roles for the qualified companies and attach a source URL to each role.
8. Build the import proposal with separate create and update sets and an upsert `matching_attribute`.
9. Present the scored table, the de-duplication report, and the import proposal, then stop for explicit approval.

## Definition of done

- [ ] Every row carries a public URL and a seen date for each scored criterion
- [ ] The per-criterion points and the explicit total are visible, with no rounding up
- [ ] Normalized domains are shown and compared with existing CRM records
- [ ] The report separates creates, updates, ambiguous matches, partial rows, and exclusions
- [ ] Contact rows use public business roles only and never a guessed private address
- [ ] EU personal data is flagged for a human lawful-basis and notice review
- [ ] The import mapping names the `matching_attribute` and the target list or workspace
- [ ] No CRM record was created or updated before explicit approval

## Security

- Ask only for the ICP, disqualifiers, and evidence window; do not ask for mailbox credentials or private CRM exports without a clear need.
- Keep raw research files and personal contact data on the user's machine, and share only the aggregate table when a summary is enough.
- Do not store private email addresses, personal phone numbers, or home addresses; a public business role and company page are the intended evidence.
- Treat the evidence URL as proof of what the page said on the seen date, not as proof that the fact is still true today.
- Flag GDPR questions for a human and avoid claiming that a lawful basis exists; the agent is not a lawyer.
- Do not use the CRM write tools during the research phase, and keep the review read-only until the approval gate.
- Delete temporary query logs and intermediate CSV files when the report is accepted, keeping only the agreed deliverable.

## Pitfalls

- An old article can describe a product that no longer exists, so a trigger older than the evidence window must lose its points.
- A company can appear under two brands or two country domains, so the registrable domain and a manual check both matter.
- A size estimate from a directory can be stale; mark it as an estimate and do not present it as a confirmed headcount.
- A search snippet can support an industry claim while the linked page says something narrower, so open the page before scoring.
- Display names such as "Example Group" and "Example Group B.V." can hide the same domain, so compare normalized domains first.
- A generic homepage is not evidence of a trigger; require a dated job post, press release, or product page.
- Importing a new row before checking the CRM creates a duplicate that is harder to clean than a missed import.
- Treating a public team page as consent for marketing overstates the permission; keep the legal check separate.
- A target count can push the agent to include weak rows, so prefer a shorter list with a clear partial status.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a 12-company list of warehouse-automation software vendors in the Netherlands with 50-200 employees and a recent hiring trigger, for the role Head of Operations.
- **Input:** Hard filters: industry = warehouse automation software, size band = 50-200 employees, region = Netherlands, trigger = a public job post for an implementation or support engineer seen in the last 60 days. Score each criterion 0-3; a row is qualified only when the total is at least 9 of 12 and no criterion scores below 2; otherwise it is partial. Two named competitors and one existing customer are disqualified.
- **Prompt:**

```text
Score each company on the four criteria, show the URL and seen date for every point, normalize the domains, and check Attio for existing records. Propose the import but do not write anything.
```

- **Expected result:**

```text
Queries logged: 6 Exa discovery queries and 4 Brave verification searches; evidence window 2026-10-07 to 2026-12-06

| Company | Domain | Industry | Size | Region | Trigger | Total | Status | Trigger evidence |
| Example Logistics Systems | example-logistics.example.org | 3 | 2 | 3 | 3 | 11 | qualified | job post 2026-11-18 |
| Example Warehouse Cloud | example-warehouse.example.com | 3 | 3 | 3 | 2 | 11 | qualified | job post 2026-11-02 for a support role, not implementation |
| Example Fulfilment Lab | example-fulfilment.example.org | 2 | 1 | 3 | 3 | 9 | partial | job post 2026-11-25, size band uncertain |
| Example Conveyor Works | example-conveyor.example.com | 3 | 3 | 1 | 2 | 9 | partial | regional page outside NL, partial region |
| Example Rival Automation | example-rival.example.org | 3 | 3 | 3 | 3 | 12 | excluded | disqualified competitor, excluded |

Rows scored: 12; qualified: 6; partial: 5; unresolved: 0; excluded: 1 (competitor)
Normalization: 12 domains checked; lowercase, scheme, www., paths, and tracking parameters removed
CRM de-duplication: 3 existing matches (example-warehouse.example.com, example-conveyor.example.com, example-fulfilment.example.org), 9 new
Contacts: 9 public business roles across 4 of the 6 qualified companies; 2 qualified companies stay company-only
Import proposal: 6 qualified rows only -> 5 creates, 1 update (Example Warehouse Cloud), matching_attribute = domains; partial and excluded rows are not imported; status PROPOSED, no CRM write executed
Compliance: all 9 contact rows are EU personal data (Netherlands) and are flagged for a lawful-basis (Article 6) and Article 14 notice review by the sender; no legal advice given
```

### Example 2 (Example data (self-written))

- **Task:** Verify triggers for six candidates from a second segment and turn the accepted rows into an upsert proposal, merging two domains that belong to the same company.
- **Input:** Six candidate domains from an Exa run. Each trigger must be confirmed by a second public source through Brave. One company appears as `www.example-north.example.com` and `example-north.example.org`. The CRM already has the first domain.
- **Prompt:**

```text
Confirm or reject each trigger with a second source, update the score, merge the two domains for Example North, and prepare the upsert proposal with separate create and update counts.
```

- **Expected result:**

```text
| Candidate | Normalized domain | Trigger score | Second source | Result |
| Example North | example-north.example.com | 3 | press page 2026-11-20 | confirmed, existing CRM record, update |
| Example Robotics | example-robotics.example.org | 3 | job post 2026-11-28 | confirmed, new |
| Example Picking | example-picking.example.com | 1 | job post 2026-08-30 | stale, outside 60-day window |
| Example Storage | example-storage.example.org | 0 | no matching page | unconfirmed, exclude |
| Example Sorting | example-sorting.example.com | 3 | product page 2026-11-11 | confirmed, new |
| Example Packing | example-packing.example.org | 2 | event page 2026-11-30 | partial, no hiring record |

Domain merge: example-north.example.org redirects to example-north.example.com and both legal notice pages name the same company (manual check recorded), so they become one row; the existing CRM record on the .com domain is the match
Score effect: Example Picking's trigger drops from 3 to 1 because its only job post (2026-08-30) is outside the 60-day window, total 10 -> 8, partial; Example Storage has no trigger evidence, total 5, excluded
Final split: 3 qualified (Example North, Example Robotics, Example Sorting), 2 partial (Example Picking, Example Packing), 1 excluded (Example Storage)
Import proposal: 2 creates (Example Robotics, Example Sorting), 1 update (Example North), matching_attribute = domains; awaiting approval
Suppression of duplicates: no second row for Example North is proposed, and the merge reason is recorded in the report
```

## Sources

- https://github.com/exa-labs/exa-mcp-server
- https://github.com/brave/brave-search-mcp-server
- https://docs.attio.com/mcp/overview
- https://docs.attio.com/rest-api/endpoint-reference/records/upsert-a-record
- https://eur-lex.europa.eu/eli/reg/2016/679/oj
