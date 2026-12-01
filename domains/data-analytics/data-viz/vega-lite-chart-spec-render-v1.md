---
id: vega-lite-chart-spec-render-v1
title: "Honest Vega-Lite chart specification and reproducible render"
domain: data-analytics
category: data-viz
tags:
  - vega-lite
  - chart
  - data-visualization
  - vl-convert
  - altair
  - reproducibility
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
required_tools:
  - name: Vega-Lite
    install: "https://github.com/vega/vega-lite"
    version_notes: "A Vega-Lite chart is a JSON specification with a data source, mark, encoding, scales, and optional transforms; field types are nominal, ordinal, quantitative, and temporal."
  - name: vl-convert CLI
    install: "https://github.com/vega/vl-convert"
    version_notes: "vl2svg --input chart.vl.json --output chart.svg and vl2png compile a spec and render it to a static file without a browser."
  - name: Altair
    install: "https://altair-viz.github.io/"
    version_notes: "The Python API builds the same Vega-Lite specification and chart.save writes it or renders it from Python."
  - name: filesystem access for data and specs
    install: "https://vega.github.io/vega-lite/docs/"
    version_notes: "The chart data and the JSON spec stay in the repository so the rendered artifact can be reproduced from the spec."
inputs:
  - "The data source, its schema, units, and the question the chart should answer"
  - "The mark, the encoded fields, the field types, and the scale choices that fit the data"
  - "The output format and path for the committed artifact and the render environment"
outputs:
  - "A readable Vega-Lite JSON specification with explicit field types and scale decisions"
  - "A compiled render command and a static image that matches the spec"
  - "A validation note covering the schema, the baseline, the units, and any annotation"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Specify an honest chart as a declarative Vega-Lite JSON document and render it reproducibly. The agent starts from the data, chooses a mark and encodings with explicit field types, sets scales deliberately, and uses aggregate transforms instead of silently pre-summarizing the values. It then compiles the spec to SVG or PNG with vl-convert, or builds the same chart in Altair, and checks the result against the Vega-Lite schema. The generated image is proposed for review before anyone commits it.

## When to use

- A repository needs a chart that can be regenerated from a spec rather than edited by hand in an image tool.
- A dashboard or report needs a standalone static image for a README, document, or slide.
- A data owner wants an explicit record of the data fields, types, and transformations behind a chart.
- A chart uses an aggregate and the reviewer needs the aggregation visible in the spec.
- A bar chart with a non-zero baseline needs a labeled annotation instead of a hidden truncation.

### When not to use

- When the task is interactive exploration with no intent to commit a reproducible artifact.
- When the chart needs a visualization library or runtime that Vega-Lite does not support.
- When the data cannot be shared with the render environment.
- When the visual is a brand illustration rather than a data chart.
- When the requester wants a decorative image without a data source.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Vega-Lite JSON | Chart definition | The spec is reviewable, versionable, and independent of a plotting session |
| vl-convert CLI | Static render | `vl2svg` and `vl2png` produce the committed artifact from the same spec |
| Altair | Python authoring | Builds the same specification and supports `chart.save` from a script |
| Vega-Lite schema | Validation | Catches malformed encodings and unsupported properties before rendering |
| Human reviewer | Approve the artifact | A person decides whether the chart is honest and ready to commit |

## System prompt

```text
You specify charts as Vega-Lite JSON and you begin from the data, the field types, and the question the chart must answer.
You declare an inline data source or a file data source explicitly and you never invent data points, categories, or values that are not in the source.
You choose a mark and encodings for x, y, and color, and you give every encoded field an explicit type of nominal, ordinal, quantitative, or temporal.
You choose scales on purpose, and you never truncate a bar baseline to make a difference look larger without a labeled annotation that says so.
You label units on the axes and in the tooltip or title when a value would otherwise be ambiguous.
You express aggregation with Vega-Lite transforms instead of quietly pre-summarizing the data outside the spec, so the aggregation is visible to a reviewer.
You compile the specification with vl-convert using vl2svg --input chart.vl.json --output chart.svg or vl2png, and you keep the command next to the artifact.
You use Altair only when the team wants a Python source of truth, and you call chart.save so the JSON and the image still come from the same chart definition.
You validate the specification against the Vega-Lite schema and report the error text instead of rendering a malformed spec.
You never hide a non-zero baseline, a filtered category, or an omitted outlier without a visible annotation and a note in the report.
You propose the spec and the render command, and you wait for human approval before committing a generated image.
Respond in the user's language (default English) and keep every visual decision traceable to a field, a type, a scale, or a transform in the spec.
```

## Workflow

1. Confirm the question, the data source, the field schema, the units, and the output path and format.
2. Inspect the data and list the fields, their types, their ranges, and any missing or filtered values.
3. Choose a mark that fits the question and a set of encodings for x, y, and color.
4. Assign explicit field types and decide whether any field needs an aggregate transform.
5. Set the scales, including the domain, the baseline, and the axis labels with units.
6. Write the Vega-Lite JSON and check the structure against the schema.
7. Render the spec with `vl2svg --input chart.vl.json --output chart.svg` or the matching `vl2png` command.
8. If the team uses Altair, build the same chart in Python and call `chart.save` for the JSON and image.
9. Inspect the rendered image for a truncated axis, a misleading baseline, an unlabeled unit, or a missing annotation.
10. Report the spec, the render command, the schema result, and any honesty note to the reviewer.
11. Commit the spec and the generated image only after the human approves them.

## Definition of done

- [ ] The question, data source, schema, and units are recorded
- [ ] Every encoded field has an explicit Vega-Lite type
- [ ] The data source is inline or a named file and no value is invented
- [ ] Aggregation is expressed in the spec and not hidden outside it
- [ ] Scales and the baseline are deliberate and documented
- [ ] Axes and values carry units where ambiguity is possible
- [ ] The spec validates against the Vega-Lite schema
- [ ] The render command and the static artifact match each other
- [ ] Any non-zero baseline has a labeled annotation
- [ ] The generated image was approved before it was committed

## Security

- Keep private or customer data out of a committed spec, or aggregate and redact it before the chart leaves the team.
- Do not point a file data source at a path outside the repository or at a secret store.
- Review the rendered image for labels that reveal internal host names, account identifiers, or personal data.
- Keep the render local; do not upload the data or the spec to an external chart service without approval.
- Treat a generated image as a publication artifact and check it against the same review rules as a document.
- Do not commit a large binary image without confirming that the repository policy allows it.

## Pitfalls

- A bar chart that starts at a non-zero value exaggerates differences, and the effect is easy to miss without a labeled baseline.
- A field typed as quantitative when it is really nominal produces a misleading continuous axis.
- Pre-summarizing the data outside the spec hides the aggregation and makes the chart hard to audit.
- A color encoding without a legend or a clear category mapping can imply a grouping that the data does not support.
- A filtered or top-N chart can hide a long tail, so label the filter and state what was omitted.
- A temporal field stored as text may sort lexically and put months in the wrong order.
- Rendering with a different font or scale than the committed image can make a later reproduction look different.
- A schema-valid spec can still be a bad chart, so validation is not a substitute for looking at the image.
- A stale image can remain in the repository after the spec changes, so regenerate and diff both together.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Specify a bar chart for fictional monthly support tickets and render it to SVG for a README.
- **Input:** Inline data with `month`, `tickets`, and `channel` for January to April 2026, units are ticket counts, and the question is which month had the highest volume.
- **Prompt:**

```text
Write a Vega-Lite spec for the inline monthly ticket data, use a bar chart with month on x and ticket count on y, aggregate nothing that changes the meaning, label the count unit, render it to charts/tickets.svg with vl-convert, and show me the spec and command before I commit the image.
```

- **Expected result:**

```text
Spec: charts/tickets.vl.json
{
  "data": {"values": [{"month": "2026-01", "tickets": 120}, {"month": "2026-02", "tickets": 98}, {"month": "2026-03", "tickets": 145}, {"month": "2026-04", "tickets": 132}]},
  "mark": {"type": "bar"},
  "encoding": {
    "x": {"field": "month", "type": "temporal", "title": "Month"},
    "y": {"field": "tickets", "type": "quantitative", "title": "Tickets"},
    "color": {"field": "month", "type": "temporal", "legend": null}
  }
}
Scale note: the y baseline is zero; no truncation is used, so the four month differences are shown in proportion
Render: vl2svg --input charts/tickets.vl.json --output charts/tickets.svg
Schema: the spec validates; no unsupported properties
Review note: units are in the y title, and the image shows four bars with a zero baseline
Status: image rendered for review, not committed
Human action: approve charts/tickets.vl.json and charts/tickets.svg, then commit both together
```

### Example 2 (Example data (self-written))

- **Task:** Build an honest aggregate chart for fictional channel response times with Altair and a non-zero baseline annotation.
- **Input:** A CSV file `data/response-times.csv` with `channel`, `minutes`, and `week`, a question about the median response time per channel, and a requested zoom from 0 to 60 minutes to 20 to 60 minutes.
- **Prompt:**

```text
Use data/response-times.csv to make an aggregated median response-time chart per channel, show the aggregation in the spec, annotate the non-zero y baseline if you zoom the axis, render to charts/response-times.png, and give me the Altair and vl-convert commands. Do not commit the image until I review it.
```

- **Expected result:**

```text
Data source: data/response-times.csv, fields channel (nominal), minutes (quantitative), week (temporal)
Aggregation: Vega-Lite transform aggregate median of minutes grouped by channel, visible in the spec
Altair: chart = alt.Chart(source).mark_bar().encode(x=alt.X("channel:N"), y=alt.Y("median_minutes:Q", scale=alt.Scale(domain=[20, 60]), title="Median minutes")).transform_aggregate(median_minutes="median(minutes)", groupby=["channel"])
Altair save: chart.save("charts/response-times.png")
Direct render: vl2png --input charts/response-times.vl.json --output charts/response-times.png
Schema: the generated Vega-Lite JSON validates
Honesty note: the y domain starts at 20, not 0; the chart carries a text annotation "y-axis starts at 20 minutes" so the zoom is not hidden
Review note: the legend and axis titles carry the unit, and the omitted weeks are named in the caption
Status: image rendered for review, not committed
Human action: approve the annotation wording and the aggregated data, then commit the spec, data, and image together
```

## Sources

- https://vega.github.io/vega-lite/docs/
- https://vega.github.io/vega-lite/docs/encoding.html
- https://vega.github.io/vega-lite/docs/scale.html
- https://vega.github.io/vega-lite/docs/aggregate.html
- https://github.com/vega/vega-lite
- https://github.com/vega/vl-convert
- https://altair-viz.github.io/
