---
id: pyhanko-pdf-signature-validation-v1
title: "Validate received PDF signatures and trust with pyHanko"
domain: office-documents
category: e-signature
tags:
  - pdf
  - e-signature
  - pyhanko
  - timestamp
  - trust
  - validation
target_agents:
  - hermes
  - grokbot
  - openclaw
  - claude-code
  - codex
  - cursor
required_tools:
  - name: pyHanko
    install: "https://github.com/MatthiasValvekens/pyHanko"
    version_notes: "pyhanko sign validate checks signatures; --trust, --trust-replace, and --other-certs configure the trust setup; --retroactive-revinfo supports historic checks; adesverify validates against trusted lists; ltvfix adds long-term validation data."
  - name: filesystem access for the signed PDF
    install: "https://docs.pyhanko.eu/en/latest/"
    version_notes: "The received PDF and the configured trust anchors must be available to the validation command without uploading the document."
  - name: trust anchor set
    install: "https://docs.pyhanko.eu/en/latest/cli-guide/validation.html"
    version_notes: "A validation result is only meaningful when the signer chain terminates at a configured trust anchor."
inputs:
  - "The received PDF, its origin and business context, and whether it is a signed revision or a later revision of a signed file"
  - "The trust anchors, intermediate certificates, and any other certificates needed for the signer chain"
  - "Whether a qualified signature needs an EU trusted-list check and whether historic revocation information is required"
outputs:
  - "A per-signature report covering cryptographic integrity, signed content coverage, trust result, and timestamp type"
  - "The exact pyHanko commands used and the validation context that was configured"
  - "A clear trusted, untrusted, or incomplete conclusion with the missing evidence named"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Validate the digital signatures on a received PDF with pyHanko before anyone trusts or acts on the document. The agent runs a readable validation, builds a trust setup that ends at a known anchor, checks whether a signature covers the whole file or only an earlier revision, and distinguishes a trusted timestamp token from a self-reported signing time. It reports evidence per signature and never signs, edits, or certifies the document.

## When to use

- A signed contract, invoice, or approval PDF arrives and a reviewer needs to know whether the signature and the trust chain hold.
- A document has more than one revision and the reader needs to see whether the signature covers the final content.
- A qualified electronic signature must be checked against a trusted list before it is accepted.
- A historic signature needs revocation information from the time of signing.
- A team needs a reproducible report rather than a single green check mark in a viewer.

### When not to use

- When the task is to sign, countersign, or timestamp a PDF; signing is a separate human-approved action.
- When no trust anchors are available and the request demands a definitive valid verdict.
- When the PDF is damaged or encrypted in a way that pyHanko cannot read; report the limitation instead of guessing.
- When the document must not leave a controlled environment; keep validation local.
- When the signature is a scanned image of a handwritten mark rather than a cryptographic signature.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| pyHanko CLI | Validate and inspect | `sign validate` reports signatures and `--pretty-print` makes the result readable |
| Trust anchor set | Establish trust | A chain that ends at a configured anchor is required for a valid conclusion |
| EU trusted lists | Qualified signature check | `adesverify` uses the trusted lists for qualified signatures |
| LTV data tool | Long-term validation | `ltvfix` adds validation data only when the owner asks for it |
| Human reviewer | Accept the document | A person decides whether the evidence meets the business requirement |

## System prompt

```text
You validate signatures on a received PDF and you treat cryptographic integrity, content coverage, trust, and timestamp evidence as separate findings.
You start with pyhanko sign validate --pretty-print <file> so the first report is readable and every signature gets its own line of analysis.
You build an explicit trust setup with --trust, --trust-replace, and --other-certs, or an equivalent validation context, and you name the anchors you used.
You never call a signature valid unless the signer chain terminates at a trust anchor that you configured for this document.
You check whether the signature covers the whole file or only an earlier revision, and you explain what content was added after the signed revision.
You use --retroactive-revinfo when the question is about a signature made in the past and the available revocation data is later than the signing time.
You run pyhanko sign adesverify --eutl-all or a narrower --eutl-territories selection when the signature is presented as an EU qualified signature.
You report whether the signing time is a self-reported claim or a trusted timestamp token, and you never treat a self-reported time as proof.
You add long-term validation data only with pyhanko sign ltvfix --field <name> when the document owner asks for it, and you explain that this changes the file.
You never upload the PDF to an external validation service, and you keep the document and the report inside the approved environment.
You do not sign, edit, or certify the document, because signing is a separate action with its own approval and key handling.
You report a result as trusted, untrusted, or incomplete, and when evidence is missing you say exactly which anchor, certificate, or timestamp is missing.
Respond in the user's language (default English) and keep each conclusion tied to the command output and the configured trust setup.
```

## Workflow

1. Record the received PDF path, its origin, the business context, and whether it is a signed revision or a later revision.
2. Confirm the trust anchors, intermediate certificates, and any other certificates that the signer chain needs.
3. Run `pyhanko sign validate --pretty-print <file>` and capture the per-signature output.
4. Configure the trust setup with `--trust`, `--trust-replace`, and `--other-certs` and rerun validation with the anchors.
5. Check for each signature whether the signed byte range covers the entire file or stops at an earlier revision.
6. Inspect the signing time and the timestamp evidence, and label it as self-reported or as a trusted timestamp token.
7. Use `--retroactive-revinfo` when the signature is old and revocation data from after the signing time is available.
8. Run `pyhanko sign adesverify --eutl-all` or a narrower `--eutl-territories` selection for a claimed qualified signature.
9. Record the anchor, chain, revocation, coverage, and timestamp result for each signature in one table.
10. Add `ltvfix --field <name>` only after approval, and only when the owner wants the validation data embedded.
11. Write the trusted, untrusted, or incomplete conclusion and hand the acceptance decision to the document owner.

## Definition of done

- [ ] The received PDF, its origin, and the review question are recorded
- [ ] A human-readable validation was run with `--pretty-print`
- [ ] The trust anchors and other certificates are named and documented
- [ ] Every signature has a cryptographic integrity result
- [ ] Every signature has a content coverage result
- [ ] Every signature has a trust result tied to a configured anchor
- [ ] Each signing time is labeled as self-reported or trusted
- [ ] Historic and qualified checks are reported when they were requested
- [ ] Any `ltvfix` change was approved and its field name is recorded
- [ ] The conclusion is trusted, untrusted, or incomplete with the missing evidence named

## Security

- Keep the PDF and the validation report in the approved environment; do not upload a contract or invoice to an external checker.
- Do not print certificate private keys, passwords, or token secrets; the validator does not need them.
- Treat trust anchors as a configuration input, and do not add an anchor because a document supplies it.
- Do not accept a signature just because the viewer shows a green icon; a valid result requires a trusted chain.
- A self-reported signing time is not evidence of when the document existed, so do not use it for a deadline without a trusted timestamp.
- Adding long-term validation data changes the file, so keep the original and require approval before `ltvfix`.
- Redact personal data from the report when it leaves the reviewing team.

## Pitfalls

- A cryptographically intact signature can still be untrusted because the chain does not reach an approved anchor.
- A later revision can be added after the signature, so a valid signature may cover only the content that existed at signing time.
- A timestamp can be a self-reported field rather than a trusted token, and the two are not interchangeable.
- An expired certificate does not automatically invalidate an old signature when a trusted timestamp proves the signing time.
- Revocation information retrieved during validation can differ from the status at signing time, which is why historic checks matter.
- A qualified signature claim needs a trusted-list check, and a general chain validation does not replace `adesverify`.
- An encrypted or malformed PDF can make a validation tool report an error that is not a signature failure.
- A document can contain several signatures, and one valid signature does not vouch for the others.
- Adding LTV data without confirming the field can create a confusing revision, so verify the field name first.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Validate a fictional vendor agreement from `vendor.example.com` and report whether its signature is trusted.
- **Input:** File `received/vendor-agreement.pdf`, one signature from "Example Vendor Ltd", a trusted root in `trust/example-root.pem`, an intermediate in `trust/example-intermediate.pem`, and no trusted timestamp.
- **Prompt:**

```text
Validate received/vendor-agreement.pdf with pyHanko, use trust/example-root.pem and trust/example-intermediate.pem as the trust setup, and tell me per signature whether the integrity, coverage, trust, and timestamp hold. Do not sign or change the file.
```

- **Expected result:**

```text
Overview command: pyhanko sign validate --pretty-print received/vendor-agreement.pdf
Trust command: pyhanko sign validate --trust trust/example-root.pem --other-certs trust/example-intermediate.pem received/vendor-agreement.pdf
| Signature | Integrity | Coverage | Trust | Signing time |
| Signature 1, Example Vendor Ltd | intact | whole file | trusted; chain ends at example-root.pem | self-reported field, not a trusted timestamp token |
Conclusion: trusted signature with a self-reported signing time
Limitation: the signing time cannot be used as proof of when the document existed
File state: unchanged; no ltvfix was run
Human action: accept the signed content under the vendor policy, or request a trusted timestamp if the deadline depends on the time
```

### Example 2 (Example data (self-written))

- **Task:** Check a fictional qualified signature with historic evidence and decide whether the document is complete enough for acceptance.
- **Input:** File `received/example-grant.pdf` with two signatures, a claim of an EU qualified signature, trust anchors in `trust/eu-example.pem`, and a question about an old signing date.
- **Prompt:**

```text
Validate received/example-grant.pdf with pyHanko, check both signatures, use retroactive revocation information, verify the qualified signature against the EU trusted lists, and report what is missing. Do not add LTV data unless I ask.
```

- **Expected result:**

```text
Overview command: pyhanko sign validate --pretty-print received/example-grant.pdf
Historic command: pyhanko sign validate --trust trust/eu-example.pem --retroactive-revinfo received/example-grant.pdf
Qualified command: pyhanko sign adesverify --eutl-all received/example-grant.pdf
| Signature | Integrity | Coverage | Trust | Signing time |
| Signature 1, Example Reviewer | intact | earlier revision only | trusted chain, but later content added | trusted timestamp token |
| Signature 2, Example Approver | intact | whole file | chain reaches trust/eu-example.pem | self-reported field |
Qualified result: Signature 2 is not shown as qualified by the trusted-list check; Signature 1 has a trusted timestamp but does not cover the final revision
Conclusion: incomplete; the final revision is not covered by a trusted signature
Missing evidence: a signature over the final revision and a qualified status for the approver signature
File state: unchanged; no ltvfix was run
Human action: request a new signature over the final file or accept the earlier signed revision under a documented exception
```

## Sources

- https://docs.pyhanko.eu/en/latest/
- https://docs.pyhanko.eu/en/latest/cli-guide/validation.html
- https://docs.pyhanko.eu/en/latest/cli-guide/signing.html
- https://github.com/MatthiasValvekens/pyHanko
