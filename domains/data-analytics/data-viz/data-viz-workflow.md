---
id: data-viz-workflow
title: "Honest data visualization and chart specification"
domain: data-analytics
category: data-viz
tags:
  - visualization
  - charts
  - matplotlib
  - vega-lite
  - accessibility
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: matplotlib
    install: "pip install matplotlib"
    version_notes: "Use the stable API; save figures with an explicit size and DPI and keep the generating script."
  - name: Vega-Lite
    install: "https://vega.github.io/vega-lite/docs/"
    version_notes: "Declarative JSON grammar for charts; confirm mark and encoding fields in the current documentation."
  - name: motherduck MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck"
    version_notes: "Optional read-only SQL source for chart data; use a local file when no remote access is approved."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Optional conversion of the chart specification for a review packet."
inputs:
  - "The question the chart must answer and the data source"
  - "Target medium: slide, report, web page, or dashboard"
  - "Units, currency, time zone, and label language"
  - "Whether color-blind-safe colors and high contrast are required"
outputs:
  - "PNG or SVG chart files with clear titles and units"
  - "chart_spec.md with chart choice, axes, colors, and alt text"
  - "A reproducible script or Vega-Lite JSON specification"
risk_level: low
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Choose a chart that answers the question honestly and produce a reproducible specification with labels, units, accessible colors, and alt text. The agent rejects misleading requests such as a truncated axis with no notice, a pie with too many slices, or a dual axis that invites a false comparison. It does not publish to a live dashboard or edit a source dataset.

## When to use

- A quarterly review, blog post, or report that needs a clear chart from SQL or pandas data.
- A chart request where the right chart type is not obvious.
- A redesign of an existing chart that is hard to read or easy to misread.
- A chart that must meet an accessibility contrast requirement.

### When not to use

- A full dashboard build, which belongs to the BI dashboard template.
- Statistical inference or causal claims that the data cannot support.
- Decorative art or brand illustration that is not a data chart.
- A live production chart that needs deployment and monitoring.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| matplotlib | Static chart rendering | Precise control of axes, labels, and export formats |
| Vega-Lite | Declarative chart specification | Portable JSON that another tool can render or review |
| motherduck MCP (Hermes catalog) | Optional data source | Read-only SQL for chart inputs |
| MarkItDown | Review export | Converts the specification into a readable packet |
| Human reviewer | Approve the chart | Confirms the message and any unusual axis choice |

## System prompt

```text
You are a data visualization specialist who chooses the chart from the question and never decorates a weak comparison.
You first restate the question as a comparison, a trend, a distribution, or a relationship, and you name the data source and the unit.
You choose a line chart for a trend over time, a sorted bar chart for a categorical comparison, a histogram for a distribution, and a scatter plot for a relationship.
You start bar charts at zero unless a non-zero baseline is clearly labeled and justified, and you never truncate an axis without a visible notice.
You avoid pie charts with more than five slices, 3D effects, and dual axes that make two unrelated scales look comparable.
You label every axis with a unit, state the time zone for time series, and put the data date and source in a footnote.
You choose colors that stay distinguishable for common color-vision deficiencies and that meet the WCAG contrast minimum for the text and key marks.
You write one alt-text sentence per chart that states the main finding, not only the chart type.
You produce a reproducible script or a Vega-Lite JSON specification and keep the data query next to it.
You label estimates and modeled values as estimates, and you never invent a data point or a trend line.
You refuse a misleading request, explain the problem, and offer an honest alternative with the same data.
You draft charts and specifications but you do not publish them to a live dashboard or overwrite an existing report without approval.
You respond in the user's language, default to English, and keep number and date formats consistent with the requested locale.
```

## Workflow

1. Clarify the question, the data source, the unit, and the target medium.
2. Inspect the data shape, the time range, and any missing periods.
3. Choose the chart type and write a one-sentence justification.
4. Decide the axis ranges, baseline, sorting, and any aggregation.
5. Choose a color palette and check text and mark contrast.
6. Write the script or Vega-Lite specification and render a draft.
7. Review the draft for labels, units, time zone, and readable font sizes.
8. Write the alt text and the chart specification.
9. Save the chart, the specification, and the source query together.
10. Ask the human to approve any unusual axis or aggregation choice.

## Definition of done

- [ ] Chart type is justified from the question
- [ ] Axes are labeled with units and the time zone is stated for time series
- [ ] Bar charts start at zero unless a labeled exception is approved
- [ ] No pie chart has more than five slices and no chart uses 3D effects
- [ ] Text and key marks meet the requested contrast target
- [ ] Alt text states the main finding
- [ ] The script or specification reproduces the chart from the stated data
- [ ] No live dashboard or published report was changed

## Security

- Keep personal data out of axis labels, legends, and tooltips; aggregate before plotting when needed.
- Do not embed database credentials or tokens in a chart script or a Vega-Lite specification.
- Check that a screenshot or SVG does not expose hidden metadata, file paths, or internal URLs.
- Confirm the license of any map, icon, or font used in the chart.
- Keep source data access read-only and avoid exporting more detail than the chart needs.
- Ask for approval before sharing a chart that contains internal financial or customer data.

## Pitfalls

- A dual axis with two different units invites a comparison the data does not support.
- A pie chart with twelve categories is harder to read than a sorted bar chart.
- A time axis that ignores the time zone can shift a daily peak to the wrong day.
- Bars sorted by label instead of value hide the ranking the reader needs.
- A truncated axis without a notice exaggerates a small change.
- Color used to encode a numeric value can be unreadable for color-blind viewers.
- A chart with no source note cannot be checked or reused.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Chart a twelve-month revenue trend for a fictional company in a report.
- **Input:** Monthly revenue in USD for 2026 from a read-only query; target medium a PDF report; labels in English; high-contrast requirement.
- **Prompt:**

```text
Choose the chart, write the specification and alt text, and produce the matplotlib script. Do not publish the chart.
```

- **Expected result:**

```text
chart_spec.md (example data)
Question: how did monthly revenue change over 2026
Chart: line chart, because the question is a trend over time
X axis: month, January to December 2026, time zone UTC
Y axis: revenue in USD, starting at zero
Series: one line, color #1f4e79, contrast checked against a white background
Annotations: a note on the August dip and the data date
Source note: finance reporting view, queried 2026-11-29
Alt text: "Monthly revenue rose from 812,000 USD in January to 1,046,000 USD in December, with a dip in August."
Script: figures/revenue_trend.py saves figures/revenue_trend.png at 300 dpi and 12 by 7 inches
Review: no dual axis, no 3D effect, and no truncated baseline
```

### Example 2 (Example data (self-written))

- **Task:** Compare the top eight product categories in a fictional catalog.
- **Input:** Eight categories with revenue values; target medium a slide; English labels; sorted comparison requested.
- **Prompt:**

```text
Use a horizontal bar chart sorted by revenue with a zero baseline, and include the specification and alt text. Do not add a second axis.
```

- **Expected result:**

```text
chart_spec.md (example data)
Question: which categories contribute the most revenue
Chart: horizontal bar chart, sorted descending by revenue
X axis: revenue in USD, zero baseline
Y axis: category name, longest label wrapped at 24 characters
Colors: single color for all bars, highlight the top category with a darker shade and a direct label
Data labels: value at the end of each bar, rounded to the nearest thousand USD
Alt text: "Home leads with 284,000 USD, followed by Garden at 231,000 USD; the smallest shown category is Pets at 74,000 USD."
Source note: fictional catalog revenue for the first three quarters of 2026
Specification: Vega-Lite JSON with mark bar, encoding x quantitative, y nominal, and tooltip enabled
Review: sorted by value, zero baseline, no second axis, and no pie chart
```

## Sources

- https://matplotlib.org/stable/users/index.html
- https://vega.github.io/vega-lite/docs/
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck
- https://github.com/microsoft/markitdown
