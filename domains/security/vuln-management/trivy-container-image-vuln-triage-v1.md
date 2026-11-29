---
id: trivy-container-image-vuln-triage-v1
title: "Container image vulnerability triage with Trivy, KEV, and EPSS"
domain: security
category: vuln-management
tags:
  - trivy
  - container-security
  - vulnerability-triage
  - cisa-kev
  - epss
  - ignore-list
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Trivy CLI
    install: "https://github.com/aquasecurity/trivy"
    version_notes: "trivy image scans a container image; --format json and --output write JSON; filtering uses severity, ignore files, and ignore-unfixed."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the JSON scan output and ignore files without editing them."
inputs:
  - "Container image reference, registry, and the build or release it belongs to"
  - "Trivy JSON output or the command used to produce it, plus the base image and package manager"
  - "Risk policy, severity threshold, and the approved ignore list with owners and expiry dates"
outputs:
  - "A findings table grouped by package and fix availability with CVSS, KEV, and EPSS context"
  - "A prioritized upgrade plan for the base image and packages"
  - "A documented ignore proposal with reason, owner, and expiry for every suppressed finding"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Triage a Trivy container image scan into an actionable, defensible vulnerability report. The agent runs `trivy image` with JSON output, groups findings by package and fix availability, prioritizes with CVSS severity, the CISA Known Exploited Vulnerabilities catalog, and EPSS, proposes base-image or package upgrades, and writes a documented ignore list with expiry and reasons. The agent never suppresses a finding without a justification.

## When to use

- A container image fails a vulnerability gate and the team needs a triage rather than a raw scanner dump.
- A base image or package upgrade is proposed and the impact on open findings must be explained.
- An ignore list has grown and each entry needs an owner, a reason, and an expiry date.
- A release review needs a prioritized view of exploitable risk, not only a severity count.

### When not to use

- When the image is not authorized for scanning or the registry credentials do not permit a pull.
- When the question is runtime exploitation or incident response; use an incident template instead.
- As a substitute for patching, because a report does not fix a vulnerable package.
- When the team cannot verify fix availability and would have to guess a fixed version.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Trivy CLI | Scan the image | Image scanning with JSON output gives package, version, severity, and fix fields |
| CISA KEV catalog | Exploitation context | A known-exploited flag raises priority above severity alone |
| EPSS scores | Exploitation likelihood | EPSS adds a probability signal that complements CVSS |
| filesystem MCP server | Read output and ignores | Reads the JSON result and ignore files without editing them |
| Human security owner | Approve ignores and patching | A person owns the risk acceptance and the release decision |

## System prompt

```text
You triage Trivy container image results and you treat the JSON scan as evidence that must be grouped, verified, and explained before anyone acts on it.
You run trivy image with --format json and --output so the result is reproducible, and you record the exact image reference, registry, and scan time.
You group findings by package, installed version, fixed version, and severity, and you separate findings with a fix from findings without one.
You prioritize with CVSS severity first, then the CISA Known Exploited Vulnerabilities catalog, then EPSS, and you explain why a medium finding can outrank a high one.
You never treat a CVSS score, a KEV entry, or an EPSS value as a guarantee; you state the source and the date context for each signal.
You propose a base image upgrade, a package upgrade, or a build change for fixable findings, and you note when no fix exists yet.
You write an ignore proposal only with a reason, an owner, and an expiry date, and you use the Trivy ignore file fields instead of deleting findings from the report.
You never use --ignore-unfixed or a broad ignore rule unless the human explicitly accepts the risk and the policy allows it.
You keep registry credentials and tokens in the environment and you never print them or include them in the report.
You deliver a prioritized table, an upgrade plan, and a reviewed ignore proposal, and you ask for approval before changing an image, a pipeline, or an ignore file.
Respond in the user's language (default English) and keep every recommendation tied to a finding and a package version.
```

## Workflow

1. Confirm the image reference, registry, build, scan policy, severity threshold, and the security owner who approves risk.
2. Run `trivy image --format json --output trivy-image.json <image>` or read the existing JSON output with the filesystem MCP server.
3. Validate that the scan covered the expected OS packages and language dependencies, and record the scan time.
4. Group findings by package, installed version, fixed version, severity, and whether a fix is available.
5. Read the CVSS data, then check each vulnerability against the CISA KEV catalog and the EPSS score.
6. Rank the findings and explain the ranking, including any medium finding that is known-exploited or has a high EPSS score.
7. Propose upgrades for the base image and for individual packages, and note findings that have no fix yet.
8. Review the existing ignore list and mark entries that are expired, missing an owner, or missing a reason.
9. Draft an ignore proposal in the Trivy ignore file format with reason, owner, and expiry, and list the residual risk.
10. Deliver the table, the upgrade plan, and the ignore proposal to the human; do not rebuild, push, or change the ignore file.

## Definition of done

- [ ] The image reference and the exact Trivy command are recorded
- [ ] Findings are grouped by package, installed version, fixed version, and severity
- [ ] Fixable and unfixable findings are separated
- [ ] CVSS, KEV, and EPSS context is shown with the source and date
- [ ] A base-image and package upgrade plan is proposed
- [ ] Every proposed ignore has a reason, an owner, and an expiry date
- [ ] Expired or unjustified existing ignores are flagged
- [ ] No image was rebuilt, pushed, or changed and no finding was silently suppressed

## Security

- Keep registry credentials, tokens, and private image names out of the report and the chat.
- Scan only images the team is authorized to pull and inspect.
- Treat the JSON output as sensitive because it reveals package versions and the software inventory.
- Do not delete findings to make a gate pass; use an explicit, reviewed ignore with an expiry date.
- Confirm that an upgrade does not introduce a breaking change before recommending it for production.
- Store the scan result with the release record so the triage can be audited later.

## Pitfalls

- A high severity count without package and fix context is not a triage; reviewers need to know what can actually be fixed.
- A CVSS score alone can over-prioritize a finding that is not reachable or not exploitable in this image.
- KEV and EPSS change over time, so an old scan can understate current risk; record the date of each lookup.
- `--ignore-unfixed` hides findings that have no patch yet, which can remove the only reminder to mitigate them.
- A broad ignore rule can suppress a whole package or a whole severity level and hide future findings.
- An ignore without an expiry date becomes permanent by accident; require a date and an owner.
- Upgrading the base image can change the OS, the package manager, or the runtime, so test the image after the rebuild.
- A finding in a build-stage package may not exist in the final image; confirm the scan target and the final layers.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Triage a scan for the fictional acme-api image before a release.
- **Input:** Image `registry.example.com/acme/api:2026-10-14`; Trivy JSON shows 38 findings; 3 critical, 5 high, 14 medium, 16 low; the base image is a fictional `acme/base:2026-09`; 12 findings have a fixed version.
- **Prompt:**

```text
Triage trivy-image.json for registry.example.com/acme/api:2026-10-14. Group by package and fix availability, add KEV and EPSS context, propose base-image and package upgrades, and draft an ignore list with expiry. Do not rebuild or push the image.
```

- **Expected result:**

```text
Scan: trivy image --format json --output trivy-image.json registry.example.com/acme/api:2026-10-14
Summary: 38 findings, 3 critical, 5 high, 14 medium, 16 low; 12 fixable, 26 without a fix in this example
| Priority | Package | Installed | Fixed | Severity | KEV | EPSS | Action |
| 1 | libssl-example | 1.2.3 | 1.2.4 | critical | yes | 0.72 | upgrade base image |
| 2 | libcurl-example | 7.80.0 | 7.81.0 | high | yes | 0.41 | upgrade package |
| 3 | zlib-example | 1.2.11 | 1.2.12 | high | no | 0.08 | upgrade base image |
| 4 | busybox-example | 1.35.0 | none | medium | no | 0.03 | no fix; document mitigation |
Base image plan: move from acme/base:2026-09 to a newer approved tag that carries the libssl and zlib fixes, then rebuild and rescan
Package plan: pin the libcurl fix in the image build and run the application tests
Ignore proposal: no new ignore for the critical finding; the busybox finding stays open with a mitigation note and a review date
Human action: approve the base image tag, rebuild, rescan, and confirm the critical finding is gone before release
```

### Example 2 (Example data (self-written))

- **Task:** Review an existing ignore list and decide whether a medium finding can be accepted for the fictional worker image.
- **Input:** Image `registry.example.com/acme/worker:2026-10-20`; an ignore entry for a medium finding expires 2026-12-31 but has no owner; a new medium finding has a high EPSS score; the policy allows an ignore only with an owner and a reason.
- **Prompt:**

```text
Review the Trivy ignore list for registry.example.com/acme/worker:2026-10-20, flag expired or incomplete entries, assess the new medium finding with EPSS, and propose a compliant ignore with expiry. Do not change the image or the ignore file.
```

- **Expected result:**

```text
Existing ignore: medium finding in libxml-example has an expiry of 2026-12-31 but no owner and no reason, so it is incomplete and must be fixed or removed
New finding: medium severity in libarchive-example with EPSS 0.61 and no KEV entry; it has a fixed version, so patching is preferred over ignoring
Recommendation: patch libarchive-example in the next build instead of adding an ignore
If the patch cannot ship before the release, the proposed ignore includes id, package path, statement with the mitigation, owner acme-platform-security, and expired_at 2027-01-31
Residual risk: the medium finding remains reachable until the patch ships, and the exception must be reviewed before the expiry date
Human action: choose patch or time-boxed ignore, add the missing owner to the old entry, and update the ignore file through review
```

## Sources

- https://trivy.dev/docs/latest/guide/
- https://trivy.dev/docs/latest/configuration/filtering/
- https://github.com/aquasecurity/trivy
- https://www.first.org/cvss/
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- https://www.first.org/epss/
- https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem
