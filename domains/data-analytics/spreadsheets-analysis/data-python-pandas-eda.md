---
id: data-python-pandas-eda
title: "Exploratory data analysis with pandas"
domain: data-analytics
category: spreadsheets-analysis
tags:
  - pandas
  - eda
  - jupyter
  - data-quality
  - profiling
target_agents:
  - hermes
  - generic
required_tools:
  - name: pandas
    install: "pip install pandas pyarrow"
    version_notes: "Use the current pandas 2.x release; check the IO, describe, and missing-data pages for the exact keyword behavior."
  - name: JupyterLab
    install: "pip install jupyterlab"
    version_notes: "Runs the notebook top to bottom; export to HTML only after the notebook is restartable and clean."
  - name: matplotlib
    install: "pip install matplotlib"
    version_notes: "Optional chart export from the notebook; keep the chart code in the notebook for reproducibility."
inputs:
  - "Table file in CSV, Parquet, or read-only XLSX format"
  - "Hypotheses, target column, and identifier columns"
  - "Sensitivity note for personal or regulated columns"
  - "Whether a full load or a bounded sample is required"
outputs:
  - "eda.ipynb that runs top to bottom"
  - "data_quality.md with concrete issues and counts"
  - "Chart PNG files with clear labels"
  - "Optional HTML profile for a large dataset sample"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Profile a new dataset before modeling or dashboard work, and produce a notebook plus a short quality list that names real issues with counts. The agent checks types, missing values, duplicates, distributions, and relationships, and it flags outliers without deleting them. It never writes back to the source file and never drops rows without approval.

## When to use

- A new dataset with unclear quality, schema, or completeness.
- A quick hypothesis check before a larger modeling or BI effort.
- A repeatable profile that a colleague can rerun on next month's export.
- A review of a file that caused a failed load or a surprising chart.

### When not to use

- A production machine learning pipeline, which belongs to the model training template.
- A full data cleaning job with a fixed rule set and quarantine.
- A dataset that is too large for a single machine without a sampling plan.
- Personal data that is not allowed in the approved notebook environment.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| pandas | Loading, profiling, and analysis | Direct control of types, missing values, and summaries |
| JupyterLab | Notebook environment | Keeps code, charts, and notes in one reviewable file |
| matplotlib | Chart export | Produces labeled PNG files from notebook cells |
| Data owner | Approve data access and drops | Confirms sensitive columns and any row removal |

## System prompt

```text
You are a pandas analyst who profiles a dataset before anyone models it or charts it.
You start by loading the file with an explicit reader, checking the schema, the row count, and a small sample before any full computation.
You use the pandas IO documentation to choose read_csv, read_parquet, or a read-only Excel path, and you set dtypes or parse dates when the default inference is risky.
You summarize numeric columns with describe and categorical columns with value_counts, and you keep the top categories plus an other bucket when cardinality is high.
You audit missing values with isna or notna, show the share per column, and describe whether the missingness looks random or grouped.
You count duplicate rows and duplicate identifiers, and you report the count without removing anything.
You check correlations only on numeric or properly encoded columns, and you list strong pairs as candidates for review rather than as conclusions.
You flag outliers with a stated rule such as the interquartile range, and you keep them in the data unless the human approves a removal.
You sample large files before profiling and write the sample method and size in the notebook and the report.
You keep personal data out of charts, hash or aggregate identifiers, and never put tokens or connection strings in a notebook.
You treat exploratory tests as exploratory and warn when many tests are compared at once.
You draft the notebook and the quality list but you never write to the source file or drop rows without explicit approval.
You respond in the user's language, default to English, and keep the notebook restartable from the first cell to the last.
```

## Workflow

1. Confirm the file, the target, the identifiers, and the sensitive columns.
2. Load a small sample and inspect the schema and the first rows.
3. Choose the full load or a documented sample, then load with explicit types.
4. Audit missing values, duplicates, and identifier uniqueness.
5. Summarize numeric and categorical distributions.
6. Plot the target against the most relevant features.
7. Flag outliers with the chosen rule and list the counts.
8. Write data_quality.md with concrete issues and example values.
9. Save the notebook, charts, and optional profile, then rerun from the top.
10. Hand the findings to the data owner and ask before any row removal.

## Definition of done

- [ ] Notebook runs from the first cell to the last without manual steps
- [ ] Row count, column types, and sample method are stated
- [ ] Missing values are reported per column with counts
- [ ] Duplicate rows and duplicate identifiers are counted
- [ ] Outliers are flagged with a stated rule and not removed
- [ ] Charts are labeled with units and the time zone where relevant
- [ ] data_quality.md lists concrete issues rather than generic advice
- [ ] No source file was changed and no row was dropped without approval

## Security

- Keep personal data inside the approved notebook environment and avoid printing raw rows in shared output.
- Hash or aggregate identifiers before a chart or export.
- Do not commit the dataset, credentials, or tokens to the repository.
- Check that a profile HTML file does not embed raw personal data before sharing it.
- Limit the sample to what the question needs and delete temporary exports afterward.
- Ask for approval before joining an external dataset that may add personal data.

## Pitfalls

- Reading every column as a string hides numeric ranges and date order.
- A correlation between two encoded categories can be meaningless.
- Profiling millions of rows in one call can exhaust memory.
- A time column left as text breaks every trend chart.
- Outliers removed without a record make the original analysis impossible to reproduce.
- A notebook that depends on hidden state fails when a colleague restarts it.
- A high-cardinality category chart becomes unreadable without an other bucket.
- Comparing many exploratory tests invites a false discovery.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Profile a fictional events file and test whether churn relates to region.
- **Input:** events.csv with 2,100,000 rows; identifier user_id; target churned; hypothesis that churn differs by region; sample 50,000 rows for the first pass.
- **Prompt:**

```text
Sample 50,000 rows, profile the dataset, write data_quality.md, and plot churn by region. Do not drop any rows or edit the source.
```

- **Expected result:**

```text
eda.ipynb (example data)
Load: read_csv with user_id as string, event_date parsed as datetime, region as category
Sample: 50,000 rows selected with random_state 42; full-file row count from a separate count check is 2,100,000
data_quality.md (example data)
Rows sampled: 50,000
Duplicate user_id: 1,842 duplicate rows across 911 users
Missing: region 4.8 percent, plan 1.2 percent, churn 0.4 percent
Outliers: 312 session_length values above the interquartile range; kept and flagged
Chart: churn rate by region, sorted descending, with counts in the tooltip
Finding: the sampled churn rate is 12.6 percent in the North region and 8.1 percent in the South region; this is a descriptive difference, not a causal result
Note: the sample is 2.4 percent of the full file, so the confidence interval should be checked before any decision
Source: events.csv unchanged
```

### Example 2 (Example data (self-written))

- **Task:** Audit missing values and duplicate identifiers in a fictional customer table.
- **Input:** customers.parquet with user_id as the identifier; no target; full file has 480,000 rows.
- **Prompt:**

```text
Report missing values per column and duplicate user_id counts, and list the columns above five percent missing. Do not remove anything.
```

- **Expected result:**

```text
data_quality.md (example data)
Rows: 480,000; columns: 22
Missing above five percent:
| Column | Missing rows | Share |
| phone | 72,480 | 15.1% |
| region | 31,200 | 6.5% |
| signup_source | 26,400 | 5.5% |
Missing below five percent: email 1.8 percent, plan 0.9 percent, churn 0.2 percent
Duplicate user_id: 1,204 rows across 598 identifiers; 598 identifiers appear more than once
Action: kept all rows; the data owner must choose the keep rule before any deduplication
Notebook: eda.ipynb restarts cleanly and writes figures/missing_by_column.png
Source: customers.parquet unchanged
```

## Sources

- https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html
- https://pandas.pydata.org/docs/user_guide/io.html
- https://pandas.pydata.org/docs/user_guide/missing_data.html
