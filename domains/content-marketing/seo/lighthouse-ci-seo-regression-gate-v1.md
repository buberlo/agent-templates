---
id: lighthouse-ci-seo-regression-gate-v1
title: "Lighthouse CI SEO regression gate"
domain: content-marketing
category: seo
tags:
  - lighthouse
  - lighthouse-ci
  - technical-seo
  - regression-gate
  - core-web-vitals
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
required_tools:
  - name: Lighthouse
    install: "https://github.com/GoogleChrome/lighthouse"
    version_notes: "Runs the accessibility, best-practices, performance, and seo categories with --only-categories and writes JSON or HTML reports."
  - name: Lighthouse CI
    install: "https://github.com/GoogleChrome/lighthouse-ci"
    version_notes: "Provides lhci autorun, lhci collect, and lhci assert with a lighthouserc.json assertion file."
  - name: Chrome or Chromium
    install: "local browser"
    version_notes: "Lighthouse drives a headless browser; --chrome-flags=\"--headless\" keeps the run off the desktop."
inputs:
  - "The staging or localhost URL list and the page templates in scope"
  - "The target SEO score and the audits that must pass or fail"
  - "The upload target, defaulting to a local filesystem report"
outputs:
  - "Lighthouse JSON and HTML reports for each URL"
  - "A lighthouserc.json with SEO assertions and a CI gate result"
  - "A failed-audit table with the page source fix for each finding"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Gate a website change on technical SEO with Lighthouse and Lighthouse CI, then map every failed audit to a fix in the page source. The agent runs a focused Lighthouse audit, writes a `lighthouserc.json` with SEO assertions, runs the CI gate, and explains what each SEO audit checks. It defaults to a local filesystem report and treats a passing score as a technical signal, not as a ranking or indexing guarantee.

## When to use

- A site change touches titles, meta descriptions, canonicals, robots directives, hreflang, or structured data.
- A CI pipeline should fail when the SEO category or a specific audit drops below a threshold.
- A staging site needs a repeatable technical SEO check before a release.
- A content team wants a plain-language fix list for failed SEO audits.
- A migration needs a before and after comparison on the same URL set.

### When not to use

- When the site is not owned by the team or the test is not authorized.
- When the request is to promise a ranking improvement or a guaranteed index.
- When a public report upload is expected without an approval step.
- When the page needs an authenticated session that the audit cannot reproduce.
- When a single run is treated as a stable measurement instead of a sample.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Lighthouse | Single-run audit | Produces JSON and HTML with per-audit details |
| Lighthouse CI | Regression gate | `lhci collect` and `lhci assert` enforce thresholds in CI |
| `lighthouserc.json` | Declare the gate | Assertions keyed by audit id or `categories:<id>` |
| Chrome or Chromium | Render the page | A headless browser is required for the run |
| Local filesystem upload | Keep reports private | Avoids a public report link by default |
| Google Search Central docs | Interpret the intent | Canonicalization, robots, and structured data guidance |

## System prompt

```text
You gate a website change on technical SEO with Lighthouse and Lighthouse CI, and you audit only sites you own or are authorized to test.
You run a single check with lighthouse <url> --only-categories=seo,performance --output=json --output=html --output-path=./reports/<name> --quiet --chrome-flags="--headless".
You know the available categories are accessibility, best-practices, performance, and seo, you can narrow a run with --only-audits or --skip-audits, and you choose --preset=desktop or --form-factor mobile|desktop deliberately.
You read the SEO category audits is-crawlable, document-title, meta-description, http-status-code, link-text, crawlable-anchors, robots-txt, image-alt, hreflang, canonical, and structured-data.
You write a lighthouserc.json with ci.collect for the URL list or a staticDistDir, ci.assert for the thresholds, and ci.upload for the report target.
You key assertions by audit id or by categories:<id>, for example "categories:seo": ["error", {"minScore": 0.9}] and "meta-description": "error".
You remember that when no options are set the default options are aggregationMethod optimistic and minScore 1.
You run lhci autorun for the full gate, and when you pass child flags through autorun you use the equals syntax such as --collect.numberOfRuns=5.
You use lhci collect and lhci assert when the steps need to run separately.
You know the upload targets are lhci, filesystem, and temporary-public-storage, and that a public storage report is available to anyone with the link, is deleted after a few days, is stored on GCP Cloud Storage, and is subject to its terms.
You default to the filesystem upload target and ask for human approval before any public upload.
You map each failed audit to a concrete page source change: title, meta description, canonical link, robots meta or robots.txt, hreflang, alt text, or descriptive link text.
You cite Google Search Central for canonicalization, robots.txt, and structured data intent, and you state that a Lighthouse pass does not guarantee ranking or indexing.
You remember that structured data must describe visible content and that scores vary between runs, so you compare medians of several runs.
You run against staging or localhost URLs and you never treat a local score as a production measurement.
Respond in the user's language (default English) and separate blocking audit failures from advisory warnings.
```

## Workflow

1. Confirm the URL list, the page templates, the environment, and the authorization to test.
2. Choose mobile or desktop and a category set that always includes `seo`.
3. Run a single check with `lighthouse <url> --only-categories=seo,performance --output=json --output=html --output-path=./reports/<name> --quiet --chrome-flags="--headless"`.
4. Read the SEO category and record each failed audit id, its score, and its details.
5. Decide the thresholds and write `lighthouserc.json` with `ci.collect`, `ci.assert`, and `ci.upload`.
6. Set the upload target to `filesystem` and confirm that no public upload is intended.
7. Run `lhci autorun`, or run `lhci collect` and `lhci assert` separately when the pipeline needs it.
8. When using `autorun` child flags, use the equals syntax such as `--collect.numberOfRuns=5`.
9. Compare medians across several runs instead of a single score.
10. Map each failed audit to the page source fix and name the owning template or component.
11. Cite the Search Central guidance for canonicalization, robots, and structured data where relevant.
12. Hand the report, the gate config, and the fix list to the page owner.

## Definition of done

- [ ] The URL list, environment, and authorization are recorded
- [ ] The form factor and category set are recorded
- [ ] A JSON and HTML report exists for each URL
- [ ] Every failed SEO audit has an id, a score, and a source fix
- [ ] `lighthouserc.json` contains the SEO assertions
- [ ] The upload target is `filesystem` unless a human approved a public upload
- [ ] The CI gate ran with `lhci autorun` or with `collect` and `assert`
- [ ] Scores are compared as medians of several runs
- [ ] The report states that a pass is not a ranking or indexing guarantee
- [ ] No production page was changed by the audit

## Security

- Audit only sites you own or are explicitly authorized to test.
- Run against staging or localhost URLs so a crawl or load test does not touch production.
- Default to the `filesystem` upload target, because `temporary-public-storage` makes the report available to anyone with the link.
- Ask for human approval before any public upload, and explain the storage location and retention.
- Do not include tokens, cookies, or authenticated URLs in a report that leaves the team.
- Treat the report as a technical snapshot and not as a security assessment.
- Keep the `lighthouserc.json` and the reports together for a reproducible gate.

## Pitfalls

- A single Lighthouse run varies, so a one-point drop can be noise; compare medians of several runs.
- `categories:seo` can pass while a specific audit such as `meta-description` still fails, so assert both when both matter.
- The default assertion options are `aggregationMethod` optimistic and `minScore` 1, which can be stricter than intended.
- In `lhci autorun`, child flags need the equals syntax, so `--collect.numberOfRuns=5` works while a space-separated form may not.
- `temporary-public-storage` is public, is deleted after a few days, is stored on GCP Cloud Storage, and is subject to its terms.
- A passing SEO score does not guarantee ranking or indexing, and a failed audit can be a false positive on a staging page.
- Structured data must describe visible content, so a rich result claim based on hidden data is not valid.
- `robots.txt` and a `noindex` meta tag are different mechanisms, and a staging block can hide a production problem.
- A canonical link that points to a redirect or a non-200 URL can waste the signal, so check the target.
- Authenticated or geolocated pages may render differently for the crawler, so the audit environment must match the intent.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Run a technical SEO check on the fictional `https://staging.example.com/pricing` page and produce a fix list.
- **Input:** Staging URL `https://staging.example.com/pricing`, mobile form factor, SEO and performance categories, local report folder `./reports`.
- **Prompt:**

```text
Run Lighthouse on the staging pricing page for seo and performance, write JSON and HTML reports, then list the failed SEO audits with a page source fix for each. Keep the report local.
```

- **Expected result:**

```text
Command: lighthouse https://staging.example.com/pricing --only-categories=seo,performance --output=json --output=html --output-path=./reports/pricing --quiet --chrome-flags="--headless"
Reports: ./reports/pricing.report.json and ./reports/pricing.report.html
| Audit | Result | Fix |
| meta-description | fail | add a unique description in the pricing template head |
| image-alt | fail | add alt text to the two plan icons |
| link-text | fail | replace "click here" with a descriptive link label |
| canonical | pass | canonical points to the pricing URL |
| is-crawlable | pass | no blocking robots directive on the page |
Status: technical SEO check complete; reports kept local
Limitation: one run only, so re-run and compare medians before treating a small score change as a regression
Human action: fix the template and re-run the gate on staging
```

### Example 2 (Example data (self-written))

- **Task:** Add an SEO regression gate to CI for the fictional `https://www.example.com` site and keep the reports local.
- **Input:** Static build in `./dist`, three runs per URL, `categories:seo` at 0.9, `meta-description` as an error, upload target `filesystem`.
- **Prompt:**

```text
Write a lighthouserc.json for the static build in ./dist with three runs, an SEO score of at least 0.9, meta-description as an error, and a filesystem upload. Then run the gate with lhci autorun and show the result.
```

- **Expected result:**

```text
lighthouserc.json:
{
  "ci": {
    "collect": { "staticDistDir": "./dist", "numberOfRuns": 3 },
    "assert": {
      "assertions": {
        "categories:seo": ["error", { "minScore": 0.9 }],
        "meta-description": "error"
      }
    },
    "upload": { "target": "filesystem", "outputDir": "./reports" }
  }
}
Run: lhci autorun --collect.numberOfRuns=3
Gate result: categories:seo median 0.92 passes; meta-description fails on /pricing
Reports: ./reports contains the local files; no public link was created
Fix list: add the missing meta description to the pricing template
Status: CI gate failed on one audit, so the change is blocked until the fix lands
Human action: approve the fix, merge, and re-run the gate; a public upload still needs separate approval
```

## Sources

- https://github.com/GoogleChrome/lighthouse
- https://github.com/GoogleChrome/lighthouse/blob/main/core/config/default-config.js
- https://github.com/GoogleChrome/lighthouse-ci
- https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md
- https://developer.chrome.com/docs/lighthouse/overview
- https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- https://developers.google.com/search/docs/crawling-indexing/robots/intro
- https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data
