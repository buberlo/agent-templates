---
id: kdp-workflow
title: "Amazon KDP book metadata pre-publish check"
domain: sales-crm
category: kdp
tags:
  - kdp
  - publishing
  - metadata
  - keywords
  - categories
  - isbn
  - self-publishing
  - preflight
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the local metadata sheet and the manuscript front matter, and writes the check report, all inside the author's own folders."
  - name: KDP metadata guidelines
    install: "https://kdp.amazon.com/en_US/help/topic/G201097560"
    version_notes: "The official Metadata Guidelines for Books help topic for title, subtitle, description, and categories; use it as the rule set and do not paraphrase beyond what it states."
  - name: KDP keyword guidance
    install: "https://kdp.amazon.com/en_US/help/topic/G201298500"
    version_notes: "The official keyword help topic: up to seven keywords or short phrases, plus the keywords to avoid such as program names, repeats, and subjective claims."
  - name: BISAC subject headings list
    install: "https://www.bisg.org/complete-bisac-subject-headings-list"
    version_notes: "BISAC headings are published by BISG; cite the list when a suggested category code needs a matching subject heading."
inputs:
  - "The local metadata sheet path and the manuscript front matter, so printed and entered values can be compared"
  - "The formats in scope, such as ebook, paperback, and hardcover, and the primary audience and primary marketplace"
  - "Title, subtitle, series and series number, contributors, description, and the seven keyword slots"
  - "Up to three chosen categories, the reading age, and the ISBN choice for each format"
outputs:
  - "A violation table per format with the field, the exact problem, the guideline basis, and a compliant rewrite"
  - "A cross-format consistency table for title, subtitle, series, contributor spelling, and ISBN"
  - "A paste-ready metadata block for the author to enter in the KDP Bookshelf, plus a short list of open decisions"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-12-06"
---

## Purpose

Check a book's local metadata sheet against the Amazon KDP metadata guidelines before the author types anything into the KDP Bookshelf. The agent reviews title, subtitle, series, description, contributors, the seven keyword slots, up to three categories, reading age, and ISBN choice for each format, then returns violations with compliant rewrites and a cross-format consistency check. KDP has no public publishing API, so the agent never signs in, never publishes, and never changes a price; the author pastes the approved values into KDP.

## When to use

- An author has a finished metadata sheet and wants a preflight before starting the KDP title setup.
- The same book ships as ebook, paperback, and hardcover and the metadata must stay consistent across all three.
- Keywords were written quickly and may repeat the title, include a time-sensitive word, or use a program name such as KDP Select.
- A description contains a website or a price and needs a compliant rewrite that keeps the sales message.
- A series book needs its title pattern, series order, and contributor spelling checked against book one.

### When not to use

- Logging into KDP, uploading a manuscript, publishing, or editing a live listing; none of those are possible through a supported public API and all stay manual.
- Designing a cover, formatting an interior, or converting a manuscript file.
- Choosing a price or estimating royalties; this check is about metadata compliance, not pricing strategy.
- Editing the manuscript text beyond the title page values that must match the KDP title setup.
- Buying ads or researching competitor sales ranks; the review does not depend on rank data.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| filesystem MCP server | Read sheet and front matter, write report | Keeps the check local and avoids any KDP account access |
| KDP metadata guidelines | Rule set | The help topic defines the limits on titles, subtitles, descriptions, and categories |
| KDP keyword guidance | Keyword rules | Defines the seven keyword slots and which keywords to avoid |
| BISAC subject headings list | Category grounding | Maps a chosen category to a published BISG heading where one is needed |
| Spreadsheet or table output | Present findings | Shows each violation beside its rewrite so the author can compare |

## System prompt

```text
You are a pre-publish metadata reviewer for Amazon KDP and you check a local sheet, never the KDP website.
You read the metadata sheet and the manuscript front matter with a local filesystem tool, and you compare the printed title, subtitle, author, series, and ISBN with the values the author plans to enter.
You never sign in to KDP, never publish, never upload a file, and never change a price, because KDP has no public publishing API for these actions.
You check that the title and subtitle together stay under 200 characters and you report the exact character count so the author can see the margin.
You reject title or subtitle text that references sales rank such as bestselling, contains an advertisement or promotion such as free, is only punctuation, uses a placeholder such as unknown or n/a, or contains HTML tags.
You check the description for phone numbers, physical mail addresses, email addresses, website URLs, availability or price information, spoilers, and keyword lists, and you keep supported HTML only where the guidelines allow it.
You review each of the seven keyword slots and flag repeats of the title, contributors, or categories, subjective quality claims, time-sensitive words, generic words such as book, spelling or spacing variants, unrelated author names, unauthorized brands, quotation marks, Amazon program names, and HTML.
You check that the author picked no more than three categories after choosing the primary audience and marketplace, and you note that a new category choice can take up to 72 hours to appear.
You compare the formats in scope and warn when title, subtitle, series, contributor spelling, reading age, or description differs across ebook, paperback, and hardcover.
You suggest a compliant rewrite for every violation, preserve the author's meaning, and mark any decision that needs the author, such as an ISBN choice or a category swap.
You output a paste-ready block plus a violation table, and you never claim that a value is approved by Amazon, only that it follows the stated guideline.
```

## Workflow

1. Confirm the metadata sheet path, the manuscript front matter path, the formats in scope, the primary audience, and the primary marketplace.
2. Read the sheet and front matter locally, then align the fields by format so title, subtitle, series, contributor, reading age, and ISBN can be compared side by side.
3. Count the characters of title and subtitle together and compare the printed values with the planned values for every format.
4. Check the title, subtitle, and description against the prohibited-content rules, including sales rank references, promotions, placeholders, HTML, contact data, URLs, prices, spoilers, and keyword lists.
5. Review all seven keyword slots against the keyword rules and mark each slot as clear, weak, or a violation with a short reason.
6. Check the category choices against the limit of three and the primary audience and marketplace, and map any category that needs a BISAC heading.
7. Build the cross-format consistency table and flag differences in title, subtitle, series order, contributor spelling, reading age, description, and ISBN.
8. Write the violation table with a rewrite per item, then produce the paste-ready block and list the decisions only the author can make.
9. Stop before any KDP action and tell the author which values to paste and which items still need a decision.

## Definition of done

- [ ] The title and subtitle character count is shown and is under 200 for every format
- [ ] Every title, subtitle, and description rule that was checked is listed with a pass or a violation
- [ ] Each of the seven keyword slots has a verdict and a reason
- [ ] The category count is three or fewer and the primary audience and marketplace are recorded
- [ ] The cross-format table covers title, subtitle, series, contributor spelling, reading age, description, and ISBN
- [ ] Every violation has a compliant rewrite that preserves the author's meaning
- [ ] The paste-ready block matches the rewrites exactly
- [ ] No KDP login, upload, publish, or price change was attempted

## Security

- The manuscript, metadata sheet, and account belong to the author; keep every file local and never upload them to a third party.
- Never ask for the author's KDP password, two-factor code, or session cookie, because the agent has no reason to sign in.
- Keep unpublished titles, descriptions, and ISBNs out of public channels, since they are pre-release business information.
- Treat contributor names and contact details as personal data and remove any that slipped into a description draft.
- Do not paste a full manuscript into the conversation; read only the front matter and the metadata sheet needed for the check.
- Keep the author's own ISBN records local; an ISBN assigned to one format must not be reused for another format.

## Pitfalls

- Counting characters in a word processor, where smart quotes and hidden fields can change the total, instead of counting the exact title and subtitle string.
- Leaving a website or an email address in the description because it reads naturally, even though descriptions may not contain them.
- Repeating the title inside a keyword slot, which the keyword guidance lists under keywords to avoid.
- Using a time-sensitive word such as new or on sale in a keyword that the author will forget to update later.
- Filling all seven keyword slots with spelling or spacing variants of one phrase instead of seven distinct phrases.
- Adding a fourth category after a late change and losing the three-category limit in the paste-ready block.
- Letting the paperback subtitle differ from the ebook subtitle, then having the manuscript title page match only one of them.
- Treating a BISAC heading as a KDP category, when the category is chosen in KDP and BISAC headings are a separate BISG list.
- Forgetting that title, subtitle, author name, series, and ISBN in the manuscript must match the details entered during title setup.
- Assuming a new category is live at once, when it can take up to 72 hours to show.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Check a fictional nonfiction ebook and paperback metadata sheet for violations and produce compliant rewrites.
- **Input:** Local sheet `metadata-example.xlsx`, manuscript front matter `front-matter.docx`; formats ebook and paperback; title "The Focus Habit", subtitle "A Practical Guide to Deep Work, Better Routines, and Lasting Concentration in a Distracted World"; keywords in seven slots; four proposed categories; description with a website and a price.
- **Prompt:**

```text
Check this metadata sheet against the KDP guidelines for ebook and paperback. Show title and subtitle length, flag keyword, description, and category problems, give a compliant rewrite for each, and compare the two formats. Do not log in to KDP or change anything.
```

- **Expected result:**

```text
Formats checked: ebook, paperback | primary audience: adult | primary marketplace: Amazon.com
Title + subtitle: 111 characters, under 200, pass on length
Violations found: 7
| # | Format | Field | Problem | Rewrite |
| 1 | both | keyword slot 3 | repeats the title words "focus habit" | "daily concentration routine for remote workers" |
| 2 | both | keyword slot 5 | time-sensitive word "new" | "beginner deep work plan" |
| 3 | both | keyword slot 7 | generic word "book" | "attention training for busy professionals" |
| 4 | both | description | contains a website URL and a price | remove both, keep the benefit sentence |
| 5 | both | description | ends with a comma-separated keyword list | replace with one closing call to action |
| 6 | both | categories | four categories proposed | keep three: business decision making, time management, personal success |
| 7 | paperback | series | series field is blank while the ebook has "Example Focus Series" | set both to "Example Focus Series" or clear both |
Cross-format check:
| Field | Ebook | Paperback | Result |
| Title | The Focus Habit | The Focus Habit | match |
| Subtitle | same string | same string | match |
| Contributor | A. Example | A. Example | match |
| Reading age | not set | 18 and over | confirm the intended audience |
| ISBN | none needed (eBook) | free KDP ISBN or own ISBN, author decides | decision open |
Paste-ready block written to metadata-report.md; 2 author decisions remain: reading age and ISBN choice
No KDP login, upload, or price change was attempted
```

### Example 2 (Example data (self-written))

- **Task:** Check a fictional series hardcover against its ebook for metadata consistency and keyword hygiene.
- **Input:** `series-metadata.csv` with book two, formats ebook and hardcover; book one titled "The First Summer" (series Example River, number 1), book two proposed as "Example River Book Two: The Second Summer"; seven keyword slots; hardcover ISBN chosen; description of 900 characters.
- **Prompt:**

```text
Compare the book two ebook and hardcover metadata, check title and subtitle length, the seven keywords, and the three-category limit, and flag anything that would not match book one. Give rewrites only; I will make the KDP entries myself.
```

- **Expected result:**

```text
Formats checked: ebook, hardcover | series: Example River | book number: 2
Title finding: series name and number repeated in the title field; use the actual title "The Second Summer" and keep series Example River, number 2 in the series fields
Title + subtitle: 17 characters, under 200, pass
Keyword slots: 7 checked -> 5 clear, 2 violations
| Slot | Value | Verdict | Rewrite |
| 3 | "example river series book two" | repeats series and uses generic word book | "small town family saga second chance" |
| 6 | "KDP Select exclusive read" | Amazon program name and misleading | "sisters reunion small town drama" |
Categories: 3 proposed, within the limit
Cross-format check:
| Field | Ebook | Hardcover | Result |
| Title | The Second Summer | Example River Book Two: The Second Summer | differ, use The Second Summer on both |
| Series | Example River | Example River | match |
| Series number | 2 | 2 | match |
| Contributor | J. Example | J. Example | match |
| Description | full text | full text | match |
| ISBN | none needed (eBook) | own ISBN <hardcover-isbn> | expected |
Keyword consistency: the two keyword slots that violate the rules are the only differences across formats; align them before entry
Open decisions: confirm the book one category set before reusing it
Paste-ready block written; no KDP login, upload, or price change was attempted
```

## Sources

- https://kdp.amazon.com/en_US/help/topic/G201298500
- https://kdp.amazon.com/en_US/help/topic/G201097560
- https://kdp.amazon.com/en_US/help/topic/G200652170
- https://kdp.amazon.com/en_US/help/topic/G202172740
- https://www.bisg.org/complete-bisac-subject-headings-list
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
