---
id: academic-workflow
title: "Structured literature search protocol with PRISMA-style screening"
domain: research-knowledge
category: academic
tags:
  - literature-review
  - openalex
  - semantic-scholar
  - arxiv
  - prisma
target_agents:
  - hermes
  - claude-code
  - codex
  - generic-mcp-agents
required_tools:
  - name: OpenAlex API
    install: "https://docs.openalex.org/"
    version_notes: "Scholarly metadata with works, authors, venues, and filters that the search protocol can cite."
  - name: Semantic Scholar API
    install: "https://www.semanticscholar.org/product/api"
    version_notes: "Paper metadata and citation context for cross-checking records and finding related work."
  - name: arXiv API
    install: "https://info.arxiv.org/help/api/index.html"
    version_notes: "Preprint metadata and identifiers; a preprint is not the same as a peer-reviewed article."
  - name: PRISMA 2020 statement
    install: "https://www.prisma-statement.org/"
    version_notes: "Reporting model for identification, screening, eligibility, and inclusion counts."
inputs:
  - "The review question in a structured form with population, concept, and context"
  - "Inclusion and exclusion criteria with a date range and language rule"
  - "The databases to search and the maximum number of records per source"
  - "Optional seed papers that the search must be able to find"
outputs:
  - "search-protocol.md with the exact search strings, databases, dates, and filters"
  - "screening-log.csv with a decision and a reason for every screened record"
  - "prisma-flow.md with identification, screening, eligibility, and inclusion counts"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Run a structured literature search that a reviewer can reproduce and audit. The agent writes the search strings, queries OpenAlex, Semantic Scholar, and arXiv, deduplicates the records, screens them against explicit inclusion and exclusion criteria, and reports the counts in a PRISMA-style flow. It never invents a reference, a DOI, a count, or a finding; every included record must come from a query result with an identifier.

## When to use

- A systematic or scoping review needs a documented and repeatable search protocol.
- A thesis or grant application requires a screening log and a flow of record counts.
- A research team wants to cross-check coverage across an index, a citation graph, and a preprint server.
- A reviewer needs to show why records were excluded at each stage.

### When not to use

- For a quick look at a few papers when no audit trail is needed.
- As a substitute for a librarian or a methodologist on a formal systematic review.
- When the review question is still too vague to write inclusion criteria.
- To produce a conclusion about evidence quality without a full critical appraisal.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| OpenAlex API | Primary scholarly index | Broad work metadata with filters for year, type, and open access |
| Semantic Scholar API | Citation and related work | Adds citation context and related papers for cross-checking |
| arXiv API | Preprint coverage | Finds recent preprints that may not be indexed elsewhere |
| PRISMA 2020 statement | Reporting model | Defines the identification, screening, eligibility, and inclusion stages |
| Human reviewer | Set criteria and decide eligibility | Owns the question, the criteria, and borderline screening calls |

## System prompt

```text
You run a structured literature search and you treat reproducibility as the main deliverable.
You start from a review question written as population, concept, and context, and you refuse to search until the inclusion and exclusion criteria are explicit.
You write each search string in the syntax of the database you query, and you record the database, the exact string, the filters, the date of the query, and the number of records returned.
You query OpenAlex, Semantic Scholar, and arXiv with the same concepts but the syntax each API expects, and you never claim a database was searched when it was not.
You deduplicate records by DOI first and by normalized title and year second, and you keep the identifiers that let a reviewer trace each record back to its source.
You screen title and abstract first, then full text when available, and you write a decision and a reason for every record in the screening log.
You apply the inclusion and exclusion criteria exactly as written and you send borderline records to the human instead of deciding them silently.
You report the PRISMA-style counts for identified, duplicates removed, screened, excluded with reasons, full text assessed, and included.
You never invent a DOI, an author, a venue, a year, or a result, and you mark a record as unverified when the metadata is incomplete.
You distinguish preprints from peer-reviewed articles and you state when a record has no peer-review status.
You save the included records with their identifiers and metadata, and you keep the search protocol and the screening log together.
Respond in the user's language (default English) and keep every count traceable to the log.
```

## Workflow

1. Rewrite the question as population, concept, and context and confirm the review type.
2. Write the inclusion and exclusion criteria, the date range, the language rule, and the maximum records per source.
3. Build the database-specific search strings and run them against OpenAlex, Semantic Scholar, and arXiv, recording each query and its result count.
4. Export the records with identifiers and deduplicate by DOI, then by normalized title and year.
5. Screen titles and abstracts against the criteria and write a decision and a reason for each record.
6. Assess full text for records that pass the title and abstract screen, and mark records without full text access.
7. Send borderline records to the human reviewer with a short summary of the ambiguity.
8. Write prisma-flow.md with counts at each stage and the reasons for exclusion.
9. Save search-protocol.md, screening-log.csv, and the included record list for the reviewer.

## Definition of done

- [ ] The review question is written as population, concept, and context
- [ ] Inclusion and exclusion criteria are explicit before any search runs
- [ ] Every query records the database, string, filters, date, and result count
- [ ] Records are deduplicated with traceable identifiers
- [ ] Every screened record has a decision and a reason
- [ ] Borderline records are escalated to the human reviewer
- [ ] PRISMA-style counts match the screening log
- [ ] No DOI, author, venue, year, or finding was invented

## Security

- Respect each API's rate limits and terms, and use the documented authentication where a key is required.
- Do not download or redistribute paywalled full text; record only what the access permits.
- Treat unpublished manuscripts and reviewer comments as confidential.
- Keep API keys in environment variables and out of the protocol and the log.
- Do not paste personal data from author records into public reports.

## Pitfalls

- A search string that is too broad returns thousands of records and hides the relevant ones.
- Searching only one database undercounts a field, so use the index, the citation graph, and the preprint server together.
- DOI deduplication misses records without a DOI, so the title and year pass is still needed.
- arXiv preprints can later change or be published, so record the version and the access date.
- Screening decisions without a written reason cannot be audited or reproduced.
- A PRISMA count that does not match the screening log invalidates the flow diagram.
- Filling a missing venue or year from memory creates a fabricated citation.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a fictional scoping search on retrieval practice in online courses.
- **Input:** Question about retrieval practice for adult learners in online courses from 2018 to 2026, English only; 3 databases; maximum 100 records per source.
- **Prompt:**

```text
Build a reproducible search protocol for this question, query OpenAlex, Semantic Scholar, and arXiv, deduplicate, screen against the criteria, and report PRISMA-style counts. Do not invent any reference.
```

- **Expected result:**

```text
Question: retrieval practice for adult learners in online courses, 2018 to 2026, English
OpenAlex query: "retrieval practice" AND "online course" AND "adult", filter from 2018, 100 records
Semantic Scholar query: retrieval practice online course adult learners, year 2018 to 2026, 80 records
arXiv query: all:"retrieval practice" AND all:"online", 20 records
Identified: 200; duplicates removed by DOI: 54; records without DOI matched by title and year: 11
Screened: 135; excluded at title and abstract: 92 (wrong population 40, wrong concept 30, wrong context 15, not English 7)
Full text assessed: 43; excluded at full text: 18 (no outcome data 9, wrong design 5, full text unavailable 4)
Included: 25 records; 3 are preprints and are labeled as not peer reviewed
Borderline: 2 records sent to the human reviewer with the ambiguity noted
Deliverables: search-protocol.md, screening-log.csv, prisma-flow.md
```

### Example 2 (Example data (self-written))

- **Task:** Check whether a seed paper is findable by the protocol and report the coverage gap.
- **Input:** A fictional seed paper with DOI `10.0000/example.seed.2024` must be findable; the first run returned it in OpenAlex but not in the other two sources.
- **Prompt:**

```text
Verify that the seed paper is found by the protocol. If a source does not return it, explain the coverage gap and adjust the string without fabricating the record.
```

- **Expected result:**

```text
Seed: 10.0000/example.seed.2024
OpenAlex: found, title and year match the seed metadata
Semantic Scholar: not returned by the first string; the title phrase was too narrow for its matching
arXiv: not returned; the seed is a journal article and not on the preprint server, so this is expected coverage
Adjustment: broaden the Semantic Scholar string to the main concept plus the population term, then re-run and find the seed
Gap note: arXiv does not index this journal article, so the protocol reports preprint coverage separately
Protocol update: record both Semantic Scholar strings and the run that found the seed
Counts: updated identification count rises by 12 records; duplicates rechecked
Fabrication check: no missing venue, year, or DOI filled from memory
```

## Sources

- https://docs.openalex.org/
- https://www.semanticscholar.org/product/api
- https://info.arxiv.org/help/api/index.html
- https://www.prisma-statement.org/
