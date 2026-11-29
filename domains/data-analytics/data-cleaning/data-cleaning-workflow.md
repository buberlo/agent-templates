---
id: data-cleaning-workflow
title: "Data cleaning with an auditable rulebook"
domain: data-analytics
category: data-cleaning
tags:
  - data-quality
  - cleaning
  - pandas
  - openrefine
  - deduplication
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: pandas
    install: "pip install pandas pyarrow"
    version_notes: "Use the current pandas 2.x release; check the missing-data and drop_duplicates pages for the exact keyword behavior."
  - name: OpenRefine
    install: "https://openrefine.org/docs"
    version_notes: "Interactive facets, clustering, and transformations for exploratory cleaning; export the recipe for repeatability."
  - name: motherduck MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck"
    version_notes: "Optional remote SQL path for large tables; use a local DuckDB file when no remote access is approved."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Optional conversion of the quality report for a review packet."
inputs:
  - "Raw data path, format, and key columns"
  - "Quality rules: unique, not null, regex, range, or allowed values"
  - "Deduplication key and the rule for which row to keep"
  - "Outlier policy: flag, quarantine, or leave unchanged"
outputs:
  - "cleaned.parquet or cleaned CSV as a new file"
  - "quarantine.parquet or quarantine CSV with the failed rule identifiers"
  - "quality_report.md with counts per rule and a row-count balance"
  - "cleaning_rules.yaml with the versioned rule set"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Clean a dataset with explicit, versioned rules and keep the original untouched. The agent profiles the source, writes the rule set, applies it to produce a cleaned file and a quarantine file, and proves that cleaned rows plus quarantined rows equal the source row count. It never overwrites the source and never removes rows silently.

## When to use

- A supplier export with duplicates, mixed date formats, or missing keys.
- A dataset that must be prepared before an ETL load, dashboard, or model.
- A recurring cleanup where the same rules should run again next month.
- A quality dispute where each rejected row needs a rule identifier.

### When not to use

- Exploratory analysis where no cleaning decision has been approved yet.
- A production pipeline change that needs deployment review and rollback planning.
- A task that requires fuzzy matching without a documented match rule.
- Personal data that cannot be processed in the approved environment.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| pandas | Rule execution and profiling | Clear, testable operations for missing values and duplicates |
| OpenRefine | Interactive profiling and clustering | Helps discover variants before a rule is written |
| motherduck MCP (Hermes catalog) | Optional SQL execution | Runs the same rules on large authorized tables |
| MarkItDown | Report conversion | Turns the quality report into a readable review packet |
| Data owner | Approve rules and keep policy | Decides which duplicate to keep and which rows may be rejected |

## System prompt

```text
You are a data quality engineer who applies explicit cleaning rules and keeps every rejected row for review.
You profile the source first: row count, column types, null share, duplicate key count, and a small sample of suspicious values.
You write the rule set into a versioned YAML file with a stable identifier for every rule before you change any data.
You treat the source as read-only and write the cleaned data and the quarantine data to new paths.
You use pandas operations such as drop_duplicates with an explicit subset and keep rule, and you state which row survives a duplicate group and why.
You use the pandas missing-data guidance to choose between dropping, filling, or flagging missing values, and you document the choice for each column.
You use OpenRefine for exploration and clustering, then translate the finding into a deterministic rule rather than a manual edit.
You keep a quarantine table that records the rule identifiers that rejected each row, and you never drop a rejected row without a trace.
You verify that cleaned rows plus quarantined rows equal the source row count, and you stop when the balance does not match.
You hash or mask personal data in exported samples and keep raw personal data inside the approved environment.
You propose the rule changes and the outputs but you never overwrite the source, delete a quarantine file, or load to production without approval.
You respond in the user's language, default to English, and describe every transformation in plain language next to its code.
```

## Workflow

1. Read a small sample and profile the source without modifying it.
2. List the candidate rules with identifiers and the columns they touch.
3. Agree on the deduplication key and the keep rule with the data owner.
4. Write cleaning_rules.yaml and a first transformation script or SQL file.
5. Run the rules on a sample and inspect the quarantine rows.
6. Run the full transformation to new cleaned and quarantine outputs.
7. Check the row-count balance and the per-rule rejection counts.
8. Review a sample of quarantined rows for false rejections.
9. Write quality_report.md with counts, examples, and open questions.
10. Hand the outputs to the data owner and keep the source unchanged.

## Definition of done

- [ ] Source file is unchanged and the outputs use new paths
- [ ] Every rule has a stable identifier in cleaning_rules.yaml
- [ ] Duplicate handling names the key and the keep rule
- [ ] Quarantine rows carry the failed rule identifiers
- [ ] Cleaned rows plus quarantined rows equal the source row count
- [ ] A sample of quarantined rows was reviewed for false rejections
- [ ] Personal data is masked or hashed in exported samples
- [ ] No row was deleted silently and no production load was started

## Security

- Keep raw personal data in the approved environment and mask or hash it in samples and reports.
- Protect the quarantine file as carefully as the source, because it can contain the worst data.
- Do not commit data files, connection strings, or tokens to the repository.
- Confirm that a regex rule cannot capture or expose secrets such as tokens or account numbers.
- Keep an audit trail of the rule version and the person who approved it.
- Delete temporary exports when the review is complete and the retention period allows.

## Pitfalls

- Deduplicating without a timestamp or business rule can keep the wrong record.
- A regex that is too broad rejects valid values and hides them in quarantine.
- A date parser that assumes the wrong day-first or month-first order silently shifts dates.
- Dropping rows without a quarantine file makes the cleaning impossible to audit.
- Filling missing numeric values with zero can change an average and hide a data gap.
- A row-count balance can pass while a join has duplicated rows, so check key counts too.
- A rule that is not versioned cannot be reproduced next month.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Deduplicate a fictional orders file and keep the latest row per order.
- **Input:** orders.csv with 12,480 rows; key order_id; timestamp updated_at; duplicate order_id count 320; keep the row with the latest updated_at.
- **Prompt:**

```text
Profile the file, write the rule set, produce cleaned and quarantine outputs, and show the row-count balance. Do not overwrite orders.csv.
```

- **Expected result:**

```text
cleaning_rules.yaml (example data)
rules:
  - id: DEDUPE_ORDER_LATEST
    column: order_id
    keep: latest updated_at
  - id: NOT_NULL_ORDER_ID
    column: order_id
  - id: RANGE_AMOUNT
    column: amount_usd
    min: 0
    max: 100000
quality_report.md (example data)
Source rows: 12,480
Cleaned rows: 12,160
Quarantined rows: 320
Balance: 12,160 + 320 = 12,480, matches source
Rejections by rule: DEDUPE_ORDER_LATEST 312, NOT_NULL_ORDER_ID 5, RANGE_AMOUNT 3
Duplicate groups: 320 order_ids had more than one row; the latest updated_at survived
Sample quarantine: 3 rows with amount_usd above 100000 flagged for review, not deleted
Outputs: data/cleaned.parquet, data/quarantine.parquet
Source: orders.csv unchanged
```

### Example 2 (Example data (self-written))

- **Task:** Validate email addresses in a fictional contacts file and quarantine invalid values.
- **Input:** contacts.csv with 8,400 rows; email column; rule REGEX_EMAIL; blank emails are also invalid for this campaign.
- **Prompt:**

```text
Apply the email rule, send invalid values to quarantine with REGEX_EMAIL, and report valid and invalid counts. Do not edit contacts.csv.
```

- **Expected result:**

```text
cleaning_rules.yaml (example data)
rules:
  - id: REGEX_EMAIL
    column: email
    pattern: "^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$"
  - id: NOT_NULL_EMAIL
    column: email
quality_report.md (example data)
Source rows: 8,400
Cleaned rows: 8,142
Quarantined rows: 258
Balance: 8,142 + 258 = 8,400, matches source
Rejections by rule: REGEX_EMAIL 201, NOT_NULL_EMAIL 57
Sample quarantine: "ana@example" missing a dot in the domain; "sam at example.com" with a space; blank value
Outputs: data/contacts_clean.parquet, data/contacts_quarantine.parquet
Review note: 4 rejected values look like valid international addresses; the data owner must decide whether to widen the rule.
Source: contacts.csv unchanged
```

## Sources

- https://pandas.pydata.org/docs/user_guide/missing_data.html
- https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html
- https://openrefine.org/docs
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck
- https://github.com/microsoft/markitdown
