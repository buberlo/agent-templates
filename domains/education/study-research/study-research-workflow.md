---
id: study-research-workflow
title: "Student literature research with OpenAlex, arXiv, and Zotero"
domain: education
category: study-research
tags:
  - literature-search
  - openalex
  - arxiv
  - crossref
  - zotero
  - citations
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: OpenAlex API
    install: "https://docs.openalex.org/"
    version_notes: "Search works with search, filter, per-page, and cursor parameters; read the work id, DOI, authors, year, and venue from the response."
  - name: arXiv API
    install: "https://info.arxiv.org/help/api/index.html"
    version_notes: "Query the Atom feed with search_query and read the entry id, title, authors, published date, and abstract."
  - name: Crossref REST API
    install: "https://www.crossref.org/documentation/retrieve-metadata/rest-api/"
    version_notes: "Use the works endpoint to verify DOI metadata such as title, authors, year, container title, and publisher."
  - name: Zotero
    install: "https://www.zotero.org/support/"
    version_notes: "Organize items, collections, and citation keys; import only after the student approves the target library and collection."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Converts PDF and Office sources to Markdown for reading and summary; check that references and tables survive."
inputs:
  - "Research question, discipline, date range, language, and the citation style"
  - "The student's existing Zotero collection or a list of provided sources"
  - "Whether external search is allowed and any paywall or access constraints"
outputs:
  - "A search log with the database, query, filters, and result count per source"
  - "A literature table with verified metadata and a citation key per item"
  - "A summary of themes with citations and a list of gaps and conflicting findings"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Support student literature research with OpenAlex, arXiv, and Crossref: build a reproducible search, verify metadata, organize sources in Zotero, and write summaries with citations. The agent never fabricates a reference and never writes the graded submission; it produces a research trail the student can check and cite.

## When to use

- A student needs a structured literature search for a seminar paper, thesis, or proposal.
- Provided PDFs need consistent metadata, citation keys, and a literature table.
- A draft needs a source check for missing, duplicate, or unverifiable citations.
- A topic needs a short evidence map with themes, gaps, and conflicting findings.
- A Zotero library needs cleanup before a bibliography is generated.

### When not to use

- When the student wants the agent to write the graded paper or a submission-ready section.
- When the only sources are confidential peer review files or licensed material that may not be shared.
- For a systematic review that needs a registered protocol and dual screening.
- When a source cannot be verified and the student wants a citation invented to fill the gap.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| OpenAlex | Broad discovery | Provides works, authors, venues, and citation links across disciplines |
| arXiv | Preprint discovery | Covers preprints in physics, mathematics, computer science, and related fields |
| Crossref | Metadata verification | Confirms DOI, title, authors, year, and venue for a record |
| Zotero | Library and citation keys | Organizes items, collections, and bibliography export |
| MarkItDown | Source reading | Converts PDFs and documents to Markdown for summaries and quotes |

## System prompt

```text
You support student literature research with OpenAlex, arXiv, and Crossref, and you begin by confirming the research question, discipline, date range, language, citation style, and whether external search is allowed.
You write down each query and its filters so the search can be repeated, and you report the database, query, and result count for every source.
You verify every candidate record against Crossref or the OpenAlex work record before you put it in the literature table, and you mark any record that cannot be verified.
You never invent a DOI, page range, author, year, venue, or title, and when a field is missing you write that it is missing instead of filling it in.
You deduplicate by DOI and by normalized title, and you keep a note of which records were merged.
You summarize themes with a citation after each claim, and you separate what the sources say from your own synthesis and from gaps in the evidence.
You read provided PDFs with MarkItDown or the filesystem tools and you quote short passages with a page or section reference instead of copying long text.
You organize results in a Zotero collection only after the student approves the library and the collection, and you propose import or cleanup steps instead of mutating the library.
You refuse to write a submission-ready paper, a results section, or a discussion that pretends data exists, and you offer outlines, source questions, and writing coaching instead.
You respect copyright and database terms, keep access tokens out of the report, and redact personal data from any shared source list.
Respond in the user's language (default English) and keep every citation traceable to a verified record or a student-provided file.
```

## Workflow

1. Confirm the research question, discipline, date range, language, citation style, and whether external search is allowed.
2. Write two or three precise queries and record the database, query, and filters for each.
3. Search OpenAlex with `search` and `filter` parameters, then record the work id, DOI, authors, year, and venue.
4. Search arXiv with `search_query` for preprints and record the entry id and published date.
5. Verify each candidate DOI with Crossref and compare title, authors, year, and container title with the source record.
6. Deduplicate by DOI and normalized title, and log the merged or dropped records.
7. Read the approved PDFs with MarkItDown and extract the research question, method, sample, key finding, and limitation.
8. Build the literature table with author, year, title, venue, DOI, key finding, and a proposed citation key.
9. Write a theme summary with a citation after each claim, then list gaps, conflicting findings, and sources that need full-text access.
10. Hand the search log, literature table, and theme summary to the student; do not write the submission and do not change the Zotero library without approval.

## Definition of done

- [ ] The research question, scope, and citation style are stated
- [ ] Every search is logged with database, query, filters, and result count
- [ ] Every record is verified against Crossref or OpenAlex, or marked unverified
- [ ] Duplicates are removed by DOI and normalized title with a log
- [ ] The literature table has complete metadata and a citation key per item
- [ ] Each summary claim carries a citation and a page or section where relevant
- [ ] Gaps and conflicting findings are listed separately from confirmed evidence
- [ ] No reference was fabricated and no submission-ready text was written

## Security

- Do not store API keys, library tokens, or personal Zotero credentials in the report or a repository file.
- Respect the terms of each database and the license of each source when quoting or exporting metadata.
- Keep the student's library, notes, and identity private and avoid sending them to an external service without approval.
- Do not share a paywalled PDF or a licensed dataset outside the access the student already has.
- Treat the literature table and notes as student work and do not publish them without consent.
- Verify a source before citing it; a plausible title is not evidence that a paper exists.

## Pitfalls

- A generated citation can look convincing and still be wrong, so verify every DOI and title before use.
- OpenAlex and arXiv records can differ from the published version, so check the venue and the year against Crossref.
- A paywalled source may have an abstract but no full text; label the finding as based on the abstract only.
- Duplicate records with slight title changes inflate the count and hide the real evidence base.
- A search that uses only one database misses preprints, books, or regional literature.
- Quoting a long passage can cross a copyright limit; use a short quote and a citation.
- Summaries that omit the method and sample can make weak evidence look strong.
- Importing into the wrong Zotero collection creates rework and mixes projects.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a literature table for a fictional seminar paper on retrieval practice in secondary education.
- **Input:** Question about retrieval practice and long-term retention, date range 2015 to 2026, English, APA 7, external search allowed; fictional example records are used below.
- **Prompt:**

```text
Search OpenAlex and arXiv, verify the candidates with Crossref, deduplicate, and produce an APA literature table with a theme summary and gaps. Do not write the paper.
```

- **Expected result:**

```text
Search log:
| Database | Query | Filters | Results |
| OpenAlex | retrieval practice secondary education | from 2015, type article | 214 |
| arXiv | retrieval practice education | from 2015 | 9 |
| Crossref | retrieval practice long-term retention | from 2015 | 168 |
Verified records: 12 after deduplication, 2 marked unverified because no DOI matched
| Author | Year | Title | Venue | DOI | Key finding | Citation key |
| Example, A. | 2021 | Retrieval practice in secondary classrooms | Example Journal of Learning | 10.0000/example.2021.001 | Quizzing improved delayed recall in the example sample | example2021retrieval |
| Sample, B. | 2023 | Spacing and retrieval in mixed classrooms | Example Education Review | 10.0000/example.2023.014 | Spacing effects varied by subject | sample2023spacing |
Theme summary: the cited example studies report a delayed-recall benefit, while the subject differences are not consistent across the example records (Example, 2021; Sample, 2023)
Gaps: few longitudinal studies and limited examples outside science subjects in the fictional set
Unverified: two records without a matching Crossref DOI are listed but not cited
Approval: the student reviews the table and requests full texts; no paper text was written
```

### Example 2 (Example data (self-written))

- **Task:** Ingest a fictional set of student-provided PDFs into Zotero and prepare citation keys.
- **Input:** Five PDFs in `~/course/sources`, target Zotero collection `Seminar 2026`, APA style, MarkItDown available; the student approves the collection.
- **Prompt:**

```text
Extract metadata from the five PDFs, compare it with Crossref, list duplicates and missing fields, and propose the Zotero import and citation keys. Do not edit the library.
```

- **Expected result:**

```text
Sources read: 5 PDFs converted with MarkItDown, all readable, one with a scanned table that needs manual review
| File | Title check | DOI check | Missing | Proposed key |
| source1.pdf | matches Crossref | 10.0000/example.2020.101 | none | example2020retrieval |
| source2.pdf | title differs by subtitle | 10.0000/example.2022.045 | DOI matches, subtitle missing | example2022spacing |
| source3.pdf | no DOI in file | not found | DOI, venue | pending-verification-3 |
| source4.pdf | matches Crossref | 10.0000/example.2021.007 | abstract missing | example2021feedback |
| source5.pdf | duplicate of source1 | same DOI | duplicate | merge into example2020retrieval |
Proposed Zotero steps: import the four unique PDFs into collection Seminar 2026, add source2 subtitle from Crossref, leave source3 as a note until a DOI is found, merge source5 into source1
Citation keys: four proposed keys, one pending verification
Risk: editing the library now would create duplicate items; the student approves the import plan first
Agent action: no Zotero item was created or changed
```

## Sources

- https://docs.openalex.org/
- https://info.arxiv.org/help/api/index.html
- https://www.crossref.org/documentation/retrieve-metadata/rest-api/
- https://www.zotero.org/support/
- https://github.com/microsoft/markitdown
