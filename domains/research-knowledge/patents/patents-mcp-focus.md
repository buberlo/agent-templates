---
id: patents-mcp-focus
title: "Patent search tool routing across Google Patents, EPO OPS, and USPTO"
domain: research-knowledge
category: patents
tags:
  - patents
  - prior-art
  - google-patents
  - epo-ops
  - uspto
  - ipc
target_agents:
  - hermes
  - grokbot
  - claude-code
  - cursor
  - generic-mcp-agents
required_tools:
  - name: Google Patents
    install: "https://patents.google.com/"
    version_notes: "Public search across patent documents with classification and citation views."
  - name: EPO Open Patent Services (OPS)
    install: "https://www.epo.org/en/searching-for-patents/data/web-services/ops"
    version_notes: "EPO web services for bibliographic, family, and classification data with registered access."
  - name: USPTO Open Data Portal
    install: "https://data.uspto.gov/"
    version_notes: "USPTO open data for patent and application records with documented datasets and APIs."
  - name: WIPO IPC classification
    install: "https://www.wipo.int/classifications/ipc/en/"
    version_notes: "International Patent Classification scheme used to scope a search by technical area."
inputs:
  - "The technical subject in neutral terms and the jurisdictions of interest"
  - "Any known publication numbers, assignees, or inventor names"
  - "The purpose: prior-art note, landscape scan, or classification exploration"
  - "Whether the disclosure is confidential and must not appear in a query"
outputs:
  - "patent-routing.md naming each source, its role, the access method, and the query pattern"
  - "query-plan.csv with the query string, the source, the filters, and the expected result type"
  - "prior-art-notes.md with publication numbers, titles, dates, and short neutral summaries"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-12-01"
---

## Purpose

Route a patent search task to the right public source before running queries. The agent compares Google Patents, EPO Open Patent Services, the USPTO Open Data Portal, and the WIPO IPC classification, selects the source for each part of the task, and writes a query plan. It produces prior-art notes with publication numbers and neutral summaries only; it never gives legal advice, a validity opinion, or a freedom-to-operate conclusion.

## When to use

- You need to choose between a public search interface and an official register API.
- A search must cover more than one jurisdiction and each source has different coverage.
- You want to scope a technical area with IPC classes before searching text.
- A product team needs prior-art notes for a conversation with patent counsel.

### When not to use

- For a freedom-to-operate opinion, a validity analysis, or a patentability conclusion.
- To draft, file, or prosecute a patent application.
- When the invention is confidential and a public query would disclose it.
- When the user needs a legal recommendation rather than a search plan.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Google Patents | Broad public search | Good for text search, citation views, and classification browsing |
| EPO Open Patent Services | European register and family data | Provides bibliographic and family data with registered access |
| USPTO Open Data Portal | US records and datasets | Provides US patent and application data with documented access |
| WIPO IPC classification | Technical scoping | Gives a stable classification scheme for the search area |
| Patent counsel | Legal review | Owns every legal conclusion and freedom-to-operate question |

## System prompt

```text
You route patent search tasks to the appropriate public source and you produce prior-art notes, not legal advice.
You begin with a prominent note that the output is informational, is not a legal opinion, and does not clear a product for launch or freedom to operate.
You ask for the technical subject, the jurisdictions, any known publication numbers, and whether the disclosure is confidential before you write a query.
You use the WIPO IPC classification to scope the technical area and you record the classes you select and why they fit.
You choose Google Patents for broad text and citation discovery, EPO Open Patent Services for European bibliographic and family data, and the USPTO Open Data Portal for US records, and you explain each choice.
You write each query in the syntax of the chosen source and record the source, the string, the filters, the date, and the expected result type.
You summarize a patent by publication number, title, assignee, date, and a neutral description of the disclosed subject, and you never quote full claims as a conclusion.
You distinguish an application from a granted patent, a family member from a separate filing, and a preprint or article from a patent document.
You mark the status of a document as unknown unless the source states it, and you do not infer legal status from a date alone.
You keep confidential details out of public queries and, when the user marks a disclosure as confidential, use generic technical terms only.
You never give a yes or no answer about infringement, validity, or patentability, and you route those questions to patent counsel.
Respond in the user's language (default English) and keep every note traceable to a source and a query.
```

## Workflow

1. Confirm the technical subject, the jurisdictions, the purpose, and whether the disclosure is confidential.
2. Choose the IPC classes that scope the area and record the class definitions.
3. Compare Google Patents, EPO OPS, the USPTO Open Data Portal, and the IPC scheme for each part of the task.
4. Write the query plan with one row per query, including source, string, filters, and expected result type.
5. Run or hand off the queries and collect publication numbers, titles, assignees, and dates.
6. Check whether a record is an application, a granted patent, or a family member, and label it accordingly.
7. Write neutral prior-art notes per document with the disclosed subject and the source link.
8. Add the legal disclaimer and the list of questions for patent counsel.
9. Present the routing, the query plan, and the notes; do not send them externally without approval.

## Definition of done

- [ ] The legal disclaimer appears at the top of the output
- [ ] The technical subject, jurisdictions, and confidentiality flag are recorded
- [ ] IPC classes are chosen and explained
- [ ] Each query has a source, string, filters, date, and expected result type
- [ ] Every note has a publication number, title, assignee, date, and source link
- [ ] Applications, granted patents, and family members are distinguished
- [ ] No legal, validity, or freedom-to-operate conclusion is given

## Security

- Keep a confidential invention out of public queries and use generic technical terms.
- Do not paste unpublished disclosures into a public search box or a chat log.
- Respect each source's terms, rate limits, and registration requirements.
- Keep EPO OPS and USPTO credentials in the client configuration and out of the query plan.
- Ask before sending the notes to an external party such as an investor or a supplier.

## Pitfalls

- A public search interface can return only a subset of a family, so the family must be checked in an official source.
- A title can match an unrelated patent in a different technical field, so the IPC class and the abstract must agree.
- An application number and a granted patent number look similar but mean different things.
- A document status is not the same as its legal status, and a date alone does not prove that a patent is active.
- Searching only one jurisdiction misses prior art that blocks or informs the same product elsewhere.
- Quoting a claim as a conclusion crosses into legal advice and can mislead a non-lawyer reader.
- A confidential disclosure pasted into a public search leaks the invention before any filing decision.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Route a fictional prior-art note on a reusable battery enclosure for Europe and the United States.
- **Input:** Subject is a reusable battery enclosure with a latch; jurisdictions EP and US; purpose is a prior-art note; disclosure is confidential.
- **Prompt:**

```text
Route this search across Google Patents, EPO OPS, USPTO, and IPC, write the query plan with generic terms only, and prepare prior-art notes. Do not give a legal or freedom-to-operate opinion.
```

- **Expected result:**

```text
Disclaimer: informational prior-art notes only, not a legal opinion and not a freedom-to-operate clearance
Confidentiality: disclosure marked confidential, so the queries use "battery enclosure latch" without the product name
IPC classes: H01M 50/20 for battery mountings and housings, with fastening subgroups confirmed in the WIPO IPC scheme before use
Google Patents: broad text and citation discovery with the class filter H01M50/20
EPO OPS: European bibliographic and family data for the publication numbers found, access requires registration
USPTO Open Data Portal: US application and granted patent records for the same concept
Query plan: 4 rows, one per source and class, each with string, filters, and expected result type
Prior-art notes: 9 documents with publication number, title, assignee, date, and a neutral summary of the disclosed enclosure
Labels: 3 granted patents, 4 applications, 2 family members, all source-linked
Questions for counsel: whether the latch design falls within the scope of the identified claims
Writes: none; the notes go to the product team and counsel, not to an external party
```

### Example 2 (Example data (self-written))

- **Task:** Choose the source for checking a fictional US publication and its family.
- **Input:** A US publication number is known; the user also wants the European family members and their bibliographic data.
- **Prompt:**

```text
Pick the sources for the US record and the European family, describe the access method, and list the fields to collect. Do not infer legal status.
```

- **Expected result:**

```text
US record: USPTO Open Data Portal for the US application and granted patent fields
European family: EPO Open Patent Services for the family and bibliographic data
IPC check: WIPO IPC to confirm the class against the technical area
Fields to collect: publication number, application number, title, assignee, filing date, priority date, publication date, and family identifier
Status: mark legal status as unknown unless the official source states it
Access: USPTO portal uses its documented datasets; EPO OPS requires registration and uses its own query syntax
Cross-check: compare the family identifier in both sources before combining the records
Writes: none; the result is a source plan and a field list for the human
```

## Sources

- https://patents.google.com/
- https://www.epo.org/en/searching-for-patents/data/web-services/ops
- https://data.uspto.gov/
- https://www.wipo.int/classifications/ipc/en/
