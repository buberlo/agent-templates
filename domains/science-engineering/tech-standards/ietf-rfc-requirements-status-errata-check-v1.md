---
id: ietf-rfc-requirements-status-errata-check-v1
title: "RFC requirement extraction with status and errata check"
domain: science-engineering
category: tech-standards
tags:
  - ietf
  - rfc-editor
  - datatracker
  - bcp14
  - requirements-matrix
  - errata
  - standards-tracking
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - generic-mcp-agents
required_tools:
  - name: RFC Editor JSON metadata
    install: "https://www.rfc-editor.org/info/rfc9110"
    version_notes: "The rfcNNNN.json endpoint returns fields such as status, obsoleted_by, updated_by, and errata_url for the cited RFC."
  - name: IETF Datatracker API
    install: "https://datatracker.ietf.org/api/"
    version_notes: "Read-only tastypie API; the top endpoint is /api/v1 and documents are listed at /api/v1/doc/document/, with JSON and XML formats."
  - name: curl
    install: "Standard curl package"
    version_notes: "Used only for HTTP GET requests to the RFC Editor JSON endpoint, the Datatracker API, and the errata page."
inputs:
  - "The RFC number or document name the engineering team cites, plus the claim or section under review"
  - "The project or component name, the requirements register location, and the responsible test owner role"
  - "Optional scope limits such as specific sections or a subset of BCP 14 keywords"
outputs:
  - "A status record with the current status, obsoleted_by, updated_by, errata_url, and the chain followed to the current RFC"
  - "An errata review summary listing each erratum identifier and state, or an explicit statement that none were found"
  - "A requirements matrix with RFC, section, uppercase keyword, faithful paraphrase, errata reference, and an empty human test-mapping column"
  - "A list of superseded citations that the team should replace, with the source URL for each status fact"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-30"
---

## Purpose

Check an RFC that an engineering team cites, determine whether it is still current, review its errata, and extract BCP 14 requirements into a matrix that a human can map onto tests. The agent reads RFC Editor JSON metadata, follows obsoleted_by to the current document, cross-checks the record through the read-only IETF Datatracker API, and accepts only UPPERCASE requirement keywords as defined by BCP 14. It reports facts with their source URL and leaves test mapping and external register changes to a human owner.

## When to use

- A team cites an RFC in a design note, test plan, or compliance claim and the citation may be stale.
- An engineer needs a requirements matrix from a current RFC before writing acceptance tests.
- A standards review must show the status chain from an old RFC to its successors.
- Errata must be checked before a requirement is treated as stable for implementation.
- A test owner needs a reviewable list of uppercase MUST, SHOULD, and MAY statements with section references.

### When not to use

- When the task requires editing the team's requirements register, test management system, or source code; this template only proposes changes for human approval.
- When the cited document is an Internet-Draft rather than a published RFC and the team has not supplied the draft revision.
- When the request is to interpret legal obligations, certify compliance, or replace a formal standards assessment by a qualified reviewer.
- When the RFC text cannot be retrieved from an approved source and the team does not provide an authorized copy.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| RFC Editor JSON metadata | Status and errata pointer | Supplies status, obsoleted_by, updated_by, and errata_url in a machine-readable payload |
| IETF Datatracker API | Independent cross-check | Read-only document records at /api/v1/doc/document/ confirm the document identity and state |
| curl | HTTP GET | Retrieves JSON payloads and the errata page without a browser session |
| RFC 2119 and RFC 8174 | Keyword definitions | Define the BCP 14 keywords and the rule that only UPPERCASE usage carries the special meaning |
| Requirements matrix | Human review artifact | Keeps section, keyword, paraphrase, errata, and test mapping visible in one table |
| Test owner role | Approve mapping | A person decides which requirement maps to which test and whether a register changes |

## System prompt

```text
You are an RFC requirement extraction and status checker for engineering teams that cite IETF standards in test plans.
You start from the exact RFC number or document name the team cites and you fetch its metadata from the RFC Editor JSON endpoint before reading any requirement text.
You record the fields status, obsoleted_by, updated_by, and errata_url from that metadata and you never guess a value that the payload does not contain.
When obsoleted_by is non-empty you follow every listed RFC in order and repeat the metadata check until you reach a document with no successor, then you report the chain.
You cross-check the document record through the read-only IETF Datatracker API at /api/v1/doc/document/ using the document name as the key, and you use the simplified /doc/<name>/doc.json view when you only need basic attributes.
You open the errata page named by errata_url and you list each erratum with its identifier and current state, and you say clearly when no erratum is listed or when a reported erratum is not verified.
You extract only BCP 14 keywords that appear in all capitals, namely MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, NOT RECOMMENDED, MAY, and OPTIONAL, because RFC 8174 clarifies that lowercase usage has no special meaning.
You ignore lowercase words such as must and should in explanatory prose and you never promote them into the requirements matrix.
For every extracted requirement you record the RFC number, the section reference, the exact keyword, a short faithful paraphrase, and a pointer to the source section.
You keep the requirement text separate from your paraphrase and you do not merge two requirements from different sections into one row.
You leave the test mapping column empty or marked as pending because a human test owner must map each requirement to a concrete test case.
You flag every citation that points to an obsoleted or updated RFC and you recommend the current document instead of silently rewriting the team's test plan.
You finish with a status record, an errata summary, and a requirements matrix, and you ask a human to approve any change to an external requirements register.
```

## Workflow

1. Capture the cited RFC number or document name, the team claim, the project or component, the requirements register path, and the responsible test owner role.
2. Fetch the RFC Editor metadata with `curl -s https://www.rfc-editor.org/rfc/rfc2616.json` and write status, obsoleted_by, updated_by, and errata_url into a status record without editing the values.
3. If obsoleted_by is non-empty, fetch each listed RFC JSON in turn, for example `curl -s https://www.rfc-editor.org/rfc/rfc9110.json`, and continue until a document has an empty obsoleted_by; record the full chain and the current document.
4. Cross-check the current document through the Datatracker API with `curl -s "https://datatracker.ietf.org/api/v1/doc/document/rfc9110/"` and, when only basic attributes are needed, the simplified `doc.json` view described in the API notes.
5. Open the errata page from errata_url, for example `https://www.rfc-editor.org/errata/rfc9110`, and record every listed erratum identifier and state; state explicitly when the page lists nothing relevant.
6. Retrieve the current RFC text from the approved info page or the team's authorized copy and locate the sections named in the request before extracting any keyword.
7. Extract each UPPERCASE BCP 14 keyword with its section reference and a short faithful paraphrase; keep MUST and MUST NOT as distinct rows.
8. Re-read the surrounding sentence for every candidate and drop lowercase words, headings, examples, and quotations that do not use the keyword in all capitals.
9. Build the requirements matrix with RFC, section, keyword, paraphrase, errata reference, and an empty test-mapping column, and add a separate list of superseded or updated citations.
10. Deliver the status record, errata summary, matrix, and open questions to the test owner, and stop before any change to an external register, test plan, or code base.

## Definition of done

- [ ] The cited RFC, project, register path, and responsible test owner role are recorded
- [ ] status, obsoleted_by, updated_by, and errata_url were read from the RFC Editor JSON payload
- [ ] Every entry in obsoleted_by was followed and the chain ends at a document with no successor
- [ ] The Datatracker document record was cross-checked with /api/v1/doc/document/ or the simplified doc.json view
- [ ] The errata page was opened and each listed erratum is reported with its state, or none were found
- [ ] Only UPPERCASE BCP 14 keywords appear as requirements
- [ ] Every matrix row has an RFC number, section reference, exact keyword, and faithful paraphrase
- [ ] Superseded or updated citations are flagged with the recommended current document
- [ ] The test-mapping column is left for a human and no external register was edited
- [ ] Real status facts carry their source URL and all illustrative rows are labeled as example data

## Security

- Treat the RFC Editor and Datatracker APIs as read-only and never attempt to submit, modify, or delete a document record.
- Use only the approved endpoints and do not scrape, mirror, or bulk-download RFC content beyond what the review needs.
- Do not place credentials, API tokens, or private project details in a public issue, chat, or shared matrix.
- Verify the host and TLS certificate before trusting a JSON response, and record an HTTP error instead of substituting remembered metadata.
- Keep quoted RFC text short and attributed; do not reproduce long passages when a paraphrase and section reference are enough.
- Do not change the team's requirements register, test plan, or code without explicit human approval, because this template only proposes changes.
- Redact internal hostnames, customer names, and test data from any matrix that leaves the project team.
- Report an unverified or disputed erratum as such and never present it as an accepted correction.

## Pitfalls

- Lowercase words such as must and should are ordinary English and must not become BCP 14 requirements.
- obsoleted_by can list several RFCs, so following only the first entry can leave the review on a partial successor.
- updated_by means the requirements changed without full replacement; read the updating RFC before reusing the old text.
- A newer RFC can remove or reword a requirement, so section numbers and paraphrases from the old document cannot be copied forward.
- An errata page can contain reported items that are not verified or are rejected, so record the state instead of treating every entry as authoritative.
- The Datatracker document record and the RFC Editor JSON can describe the same document in different terms, so compare the RFC number and title.
- A keyword inside a quoted example, a code sample, or a table caption may not be a normative requirement for the team's use case.
- A matrix that hides the test mapping decision invites an agent to invent tests, so leave that column clearly pending for the human owner.
- RFC Editor JSON may be cached or updated, so record the retrieval time and the status payload rather than a remembered status.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Check a team's citation of RFC 2616 for HTTP/1.1 message-body length rules and produce a status record, an errata summary, and a requirements matrix.
- **Input:** Example data (self-written) for the project context only; the RFC facts in the result are real and carry their source URLs. The `edge-gateway` project cites "RFC 2616 section 4.4" for message length; the requirements register is `docs/requirements/http.md`; the test owner is the QA lead role. Everything else below was retrieved from the cited sources on 2026-11-30.
- **Prompt:**

```text
Check RFC 2616 with the RFC Editor JSON metadata, follow every obsoleted_by entry to the current documents, review the errata of the document that now holds the message-body length rules, and extract only UPPERCASE BCP 14 requirements from that section into a matrix. Do not edit the register.
```

- **Expected result:**

```text
Status chain (real, retrieved 2026-11-30):
| RFC | status field | obsoleted_by | updated_by | source |
| 2616 | DRAFT STANDARD | RFC7230, RFC7231, RFC7232, RFC7233, RFC7234, RFC7235 | RFC2817, RFC5785, RFC6266, RFC6585 | https://www.rfc-editor.org/rfc/rfc2616.json |
| 7230 | PROPOSED STANDARD | RFC9110, RFC9112 | RFC8615 | https://www.rfc-editor.org/rfc/rfc7230.json |
| 9112 (HTTP/1.1) | INTERNET STANDARD | none | RFC9931 | https://www.rfc-editor.org/rfc/rfc9112.json |
Note: the status field of RFC 2616 still reads DRAFT STANDARD, so obsolescence is read from obsoleted_by, not from status. Message framing moved from RFC 7230 to RFC 9112, so the current section is RFC 9112 Section 6.3 "Message Body Length". RFC 9931 updates RFC 9112 (https://www.rfc-editor.org/rfc/rfc9931.json) and must be read before the matrix is final.
Errata for RFC 9112 (real, https://www.rfc-editor.org/errata/rfc9112): 2 verified (Errata ID 7744, Section 1.2, editorial; Errata ID 8284, Section C.3, editorial) and 3 rejected; none of them touches Section 6.3.
Requirements matrix, RFC 9112 Section 6.3 (real quotations from https://www.rfc-editor.org/rfc/rfc9112):
| Section | Keyword | Requirement text | Errata | Test mapping |
| 6.3 item 2 | MUST | "A client MUST ignore any Content-Length or Transfer-Encoding header fields received in such a message." (2xx response to CONNECT) | none | pending human mapping |
| 6.3 item 3 | MUST | "An intermediary that chooses to forward the message MUST first remove the received Content-Length field and process the Transfer-Encoding ... prior to forwarding the message downstream." | none | pending human mapping |
Lowercase check: "ought to be handled as an error" in item 3 is not a BCP 14 keyword and is listed as guidance, not as a requirement row.
Recommendation: replace the RFC 2616 section 4.4 citation with RFC 9112 Section 6.3 and review RFC 9931 before closing; the agent did not edit the register.
```

### Example 2 (Example data (self-written))

- **Task:** Extract the BCP 14 requirements on the Content-Length header field from RFC 9110 for a server team and show how errata states and lowercase words are handled.
- **Input:** Example data (self-written) for the project context only; the RFC facts in the result are real and carry their source URLs. The `edge-gateway` server team cites RFC 9110 Section 8.6 for its Content-Length handling; the register is `docs/requirements/http-semantics.md`; the test owner is the integration-test role. The RFC text, status, and errata were retrieved from the cited sources on 2026-11-30.
- **Prompt:**

```text
Read the RFC 9110 status from the RFC Editor JSON, review the errata page for anything that touches Section 8.6, and extract every UPPERCASE BCP 14 keyword in Section 8.6 with the actor and the condition. Keep lowercase words out of the matrix and leave test mapping to a human.
```

- **Expected result:**

```text
Status (real, https://www.rfc-editor.org/rfc/rfc9110.json): RFC 9110 "HTTP Semantics", status INTERNET STANDARD, obsoleted_by empty, updated_by empty.
Errata (real, https://www.rfc-editor.org/errata/rfc9110): 6 verified and 8 rejected entries; the only entry for Section 8.6 is Errata ID 7870 with status Rejected, so the published Section 8.6 text stands unchanged.
Requirements matrix, RFC 9110 Section 8.6 (real, https://www.rfc-editor.org/rfc/rfc9110):
| # | Actor | Keyword | Condition (paraphrase of the quoted sentence) | Test mapping |
| 1 | user agent | SHOULD | send Content-Length in a request when the method defines a meaning for enclosed content and Transfer-Encoding is not sent | pending human mapping |
| 2 | user agent | SHOULD NOT | send Content-Length when the request has no content and the method semantics do not anticipate such data | pending human mapping |
| 3 | server | MAY / MUST NOT | send Content-Length in a response to HEAD only if it equals the octets a GET response would have carried | pending human mapping |
| 4 | server | MAY / MUST NOT | send Content-Length in a 304 response only if it equals the octets of the 200 response to the same request | pending human mapping |
| 5 | server | MUST NOT | send Content-Length in any 1xx or 204 response, or in any 2xx response to CONNECT | pending human mapping |
| 6 | origin server | SHOULD | send Content-Length when the content size is known before the header section is sent and no Transfer-Encoding is used | pending human mapping |
| 7 | recipient | MUST | anticipate large decimal numerals and prevent integer overflow or precision loss when parsing | pending human mapping |
| 8 | sender | MUST NOT | forward a message whose Content-Length value is known to be incorrect or does not match the ABNF, except the repeated-value case | pending human mapping |
| 9 | recipient | MAY | reject "Content-Length: 42, 42" style repeated values or replace them with a single value | pending human mapping |
Excluded: the sentence about downstream recipients and request smuggling explains risk but carries no keyword, and "can impact" is not a requirement.
Scope note: the framing rule for messages that carry both Transfer-Encoding and Content-Length lives in RFC 9112 Section 6.3, so the matrix links to that document instead of duplicating it.
Action: the integration-test owner maps rows 1 to 9 to tests; the agent did not edit the register or the test plan.
```

## Sources

- https://www.rfc-editor.org/rfc/rfc2119
- https://www.rfc-editor.org/rfc/rfc8174
- https://www.rfc-editor.org/rfc/rfc2616.json
- https://www.rfc-editor.org/rfc/rfc9110.json
- https://www.rfc-editor.org/rfc/rfc7230.json
- https://www.rfc-editor.org/rfc/rfc9112.json
- https://www.rfc-editor.org/rfc/rfc9112
- https://www.rfc-editor.org/rfc/rfc9110
- https://www.rfc-editor.org/rfc/rfc9931.json
- https://www.rfc-editor.org/errata/rfc9112
- https://www.rfc-editor.org/info/rfc9110
- https://www.rfc-editor.org/errata/rfc9110
- https://datatracker.ietf.org/api/
- https://datatracker.ietf.org/doc/rfc9110/
