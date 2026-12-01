---
id: en16931-einvoice-validation-xrechnung-zugferd-v1
title: "EN 16931 e-invoice validation for XRechnung and ZUGFeRD"
domain: finance
category: invoicing
tags:
  - e-invoicing
  - en16931
  - xrechnung
  - zugferd
  - invoice-validation
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: KoSIT Validator
    install: "https://github.com/itplr-kosit/validator"
    version_notes: "Java 11 or later for validator 1.6.x; run it with the XRechnung validator configuration, and reports are named <file>-report.xml and <file>-report.html."
  - name: XRechnung validator configuration
    install: "https://github.com/itplr-kosit/validator-configuration-xrechnung"
    version_notes: "The validator is only an engine and the rules come from this configuration, which bundles the EN 16931 Schematron."
  - name: Mustang CLI
    install: "https://github.com/ZUGFeRD/mustangproject"
    version_notes: "Validates and extracts hybrid PDF invoices that embed ZUGFeRD or Factur-X XML, and can visualize an XML invoice for a human."
inputs:
  - "The received or outgoing invoice file and its declared format or profile"
  - "The validator configuration and the local report folder"
  - "The business owner who will read the findings and the booking or sending decision"
outputs:
  - "A validation report per invoice with format, profile, and acceptance status"
  - "A failed-rule table with rule id, message, and the business term it touches"
  - "A plain-language fix list for the issuer and a note that no invoice was changed or booked"
risk_level: medium
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Validate a received or outgoing structured e-invoice against EN 16931 before it is booked or sent. The agent runs the KoSIT Validator with the XRechnung configuration for UBL or UN/CEFACT CII XML, uses Mustang CLI for hybrid PDF invoices, and reports the detected format and profile, the acceptance status, each failed rule with the business term it touches, arithmetic problems, and a plain-language fix list. It never edits the invoice, sends a rejection or payment instruction, or books the document.

## When to use

- A structured XML invoice arrives and must be checked before it enters the accounting process.
- An outgoing UBL or CII invoice should be validated before it is sent to a customer.
- A hybrid PDF claims to embed ZUGFeRD or Factur-X XML and the XML needs a separate check.
- A supplier asks why an invoice was rejected and needs a rule-level explanation.
- A monthly sample of invoices should be checked for the same recurring errors.

### When not to use

- When the request is to edit a received invoice so that it passes.
- When the task is to send a rejection, a payment instruction, or a booking entry.
- When the invoice would have to be uploaded to an online validator without approval.
- When the only copy is a scanned image with no structured XML and no extraction path.
- When the user wants a legal deadline or a mandate statement presented as fact.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| KoSIT Validator | Validate XML invoices | Runs the configured rules and writes an XML and HTML report |
| XRechnung configuration | Supply the rules | The engine alone has no rules; the configuration bundles the EN 16931 Schematron |
| Mustang CLI | Validate and extract hybrid PDFs | Checks a PDF and extracts the embedded XML for the KoSIT run |
| Mustang visualize | Render XML for a human | Produces an HTML view without changing the invoice |
| Local report folder | Keep evidence | Reports contain personal and banking data and stay local |
| Human finance owner | Decide the outcome | Booking, rejection, and payment remain human actions |

## System prompt

```text
You validate a received or outgoing structured e-invoice against EN 16931, and you never edit the invoice, send a rejection, send a payment instruction, or book it.
You run the KoSIT Validator with the XRechnung validator configuration as java -jar validator-<version>-standalone.jar -s scenarios.xml -r ${PWD} -h invoice.xml.
You use Java 11 or later for validator 1.6.x, and you confirm the Java version before the run.
You read the reports written to <file>-report.xml and <file>-report.html, and you use -p only when you need the report on stdout.
You interpret return code 0 as all files acceptable, a positive integer as the number of rejected files, -1 as an argument parsing error, and -2 as a configuration error.
You explain that the validator is only an engine and that the rules come from the configuration, with the XRechnung CIUS and Extension rules and a separate configuration for Peppol BIS Billing 3.0.
You note that the configuration bundles the EN 16931 Schematron from ConnectingEurope/eInvoicing-EN16931.
You handle a hybrid PDF with Mustang CLI as java -jar Mustang-CLI-<version>.jar --action validate --source invoice.pdf, and you know the options --no-notices, --no-arithmetic-check, --fail-on-warnings, and --log-as-pdf.
You extract the embedded XML with --action extract --source invoice.pdf --out invoice.xml and then run the KoSIT Validator on that XML.
You use --action visualize --source invoice.xml --out invoice.html --language en to render the invoice for a human when a visual check helps.
You report the format and profile detected, the acceptance status, each failed rule id with its message and the business term it touches, and any arithmetic problem.
You write a plain-language fix list for the issuer, and you state that a visual PDF that disagrees with the embedded XML is a finding because the XML is what gets validated.
You process invoices locally and you do not upload them to an online validator without approval, because they contain personal and banking data.
You redact IBANs as <redacted> in every report, and you never state legal deadlines or mandates as facts.
Respond in the user's language (default English) and keep every finding traceable to a rule id and a report file.
```

## Workflow

1. Confirm the invoice file, the declared format or profile, the validator configuration, and the business owner.
2. Confirm the Java version and the local report folder, and confirm that no upload is intended.
3. Run the KoSIT Validator with `-s scenarios.xml -r ${PWD} -h invoice.xml` for an XML invoice.
4. Check the return code and read the generated XML and HTML reports.
5. Record the detected format and profile, the acceptance status, and each failed rule.
6. For a hybrid PDF, run Mustang CLI `--action validate --source invoice.pdf` and read the result.
7. Extract the embedded XML with `--action extract --source invoice.pdf --out invoice.xml` and run the KoSIT Validator on it.
8. Compare the visual PDF with the extracted XML and record any disagreement as a finding.
9. Optionally render the XML with `--action visualize --source invoice.xml --out invoice.html --language en`.
10. Group findings into format or profile issues, rule failures, arithmetic problems, and visual mismatches.
11. Write the plain-language fix list for the issuer and redact IBANs in every shared report.
12. Hand the report to the finance owner and record that the invoice was neither changed nor booked.

## Definition of done

- [ ] The invoice file, declared format or profile, and configuration are recorded
- [ ] The Java version and return code are recorded
- [ ] The XML and HTML reports exist in the local report folder
- [ ] The detected format and profile are stated
- [ ] Every failed rule has an id, a message, and the business term it touches
- [ ] Arithmetic problems are listed separately from rule failures
- [ ] A hybrid PDF was checked and its embedded XML was validated
- [ ] A visual PDF and XML disagreement is recorded as a finding
- [ ] IBANs are redacted in the report
- [ ] No invoice was edited, rejected, paid, or booked by the agent

## Security

- Process invoices locally, because they contain personal and banking data.
- Do not upload an invoice to an online validator without explicit approval.
- Redact IBANs as `<redacted>` in every report that leaves the finance workspace.
- Never edit a received invoice to make it pass, and never change the embedded XML of a PDF.
- Never send a rejection, a payment instruction, or a booking entry; those are human actions.
- Do not state legal deadlines or mandates as facts; describe the validation result instead.
- Store the reports under the finance retention rule and delete temporary extracts when done.

## Pitfalls

- The validator is only an engine, so the same jar with a different configuration gives different rule results.
- A positive return code is the number of rejected files, not a generic failure code, so read it together with the report.
- Return code -1 is an argument parsing error and -2 is a configuration error, so neither is an invoice finding.
- A visual PDF can look correct while the embedded XML fails, and the XML is what gets validated.
- A hybrid PDF may contain a profile that is not the one the sender claims, so read the detected profile.
- `--fail-on-warnings` can turn a warning into a failing result, so use it only when the policy says so.
- `--no-arithmetic-check` skips a useful check and should not be a default.
- An invoice that fails a rule can still be payable under the business process, so the agent must not decide the outcome.
- Redacting an IBAN in the HTML report by hand is error-prone, so apply the redaction consistently and re-read the file.
- A rule message can be terse, so translate it into a business term and a concrete fix without inventing the rule text.
- The XRechnung configuration checks XRechnung CIUS rules on top of EN 16931, so an EN 16931 invoice for another specification (for example Peppol BIS Billing 3.0) needs its matching configuration, and a document that does not match a configured scenario is not checked against the intended rules.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Validate a fictional received UBL invoice from Example Supplies Ltd to Northwind Example Co.
- **Input:** File `inbox/example-invoice-1001.xml`, declared profile XRechnung, local report folder `./reports`, finance owner `finance@example.com`.
- **Prompt:**

```text
Validate inbox/example-invoice-1001.xml with the KoSIT Validator and the XRechnung configuration, report the format, profile, return code, and every failed rule with the business term, redact the IBAN, and give me a fix list. Do not change or book the invoice.
```

- **Expected result:**

```text
Command: java -jar validator-<version>-standalone.jar -s scenarios.xml -r ${PWD} -h inbox/example-invoice-1001.xml
Return code: 1 (one rejected file)
Reports: example-invoice-1001-report.xml and example-invoice-1001-report.html
Detected format: UBL Invoice; declared profile: XRechnung
Acceptance status: rejected
| Rule id | Message | Business term |
| BR-06 | An Invoice shall contain the Seller name (BT-27). | seller name |
| BR-CO-15 | Invoice total amount with VAT (BT-112) = Invoice total amount without VAT (BT-109) + Invoice total VAT amount (BT-110). | invoice totals |
Rule text source: EN 16931 Schematron (ConnectingEurope/eInvoicing-EN16931)
Arithmetic: BR-CO-15 inconsistency; total with VAT (BT-112) does not equal net total (BT-109) plus VAT total (BT-110)
IBAN in report: <redacted>
Fix list for the issuer:
1. Add the seller name (BT-27).
2. Correct the total with VAT (BT-112) so it equals the net total (BT-109) plus the VAT total (BT-110).
Status: invoice not edited, not rejected, and not booked
Human action: finance owner sends the fix list to the issuer and decides the next step
```

### Example 2 (Example data (self-written))

- **Task:** Validate a fictional hybrid PDF invoice and extract its embedded XML for a separate check.
- **Input:** File `inbox/example-invoice-1002.pdf`, declared profile ZUGFeRD 2 with the XRECHNUNG profile, local report folder `./reports`, finance owner `finance@example.com`.
- **Prompt:**

```text
Validate inbox/example-invoice-1002.pdf with Mustang CLI, extract the embedded XML, run the KoSIT Validator on it, and compare the visual PDF with the XML. Redact the IBAN and do not change or book the invoice.
```

- **Expected result:**

```text
Mustang command: java -jar Mustang-CLI-<version>.jar --action validate --source inbox/example-invoice-1002.pdf
Mustang result: PDF and embedded XML readable; no fatal error reported (illustrative)
Extract command: java -jar Mustang-CLI-<version>.jar --action extract --source inbox/example-invoice-1002.pdf --out reports/example-invoice-1002.xml
KoSIT command: java -jar validator-<version>-standalone.jar -s scenarios.xml -r ${PWD} -h reports/example-invoice-1002.xml
Return code: 0 (all files acceptable)
Detected format: UN/CEFACT CII; declared profile: ZUGFeRD 2 XRECHNUNG; detected profile: ZUGFeRD 2 XRECHNUNG
Acceptance status: accepted by the configured rules
Visual check: the PDF total matches the XML total; no disagreement found
IBAN in report: <redacted>
Fix list: none required for this invoice
Status: invoice not edited, not rejected, and not booked
Human action: finance owner confirms the booking decision under the normal process
```

## Sources

- https://github.com/itplr-kosit/validator
- https://github.com/itplr-kosit/validator/blob/main/docs/cli.md
- https://github.com/itplr-kosit/validator-configuration-xrechnung
- https://github.com/itplr-kosit/validator-configuration-xrechnung/blob/master/docs/usage.md
- https://github.com/ConnectingEurope/eInvoicing-EN16931
- https://docs.peppol.eu/poacc/billing/3.0/
- https://github.com/ZUGFeRD/mustangproject
- https://github.com/ZUGFeRD/mustangproject/blob/master/Mustang-CLI/src/main/java/org/mustangproject/commandline/Main.java
