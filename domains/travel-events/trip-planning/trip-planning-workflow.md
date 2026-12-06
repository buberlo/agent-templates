---
id: trip-planning-workflow
title: "Pre-trip document and entry-requirements checklist"
domain: travel-events
category: trip-planning
tags:
  - passport-validity
  - visa
  - esta
  - uk-eta
  - entry-exit-system
  - travel-advice
  - document-checklist
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Your Europe entry and exit rules
    install: "https://europa.eu/youreurope/citizens/travel/entry-exit/non-eu-nationals/index_en.htm"
    version_notes: "States the passport validity and visa points for a non-EU national visiting the EU, with the three-month and ten-year passport checks."
  - name: EU Entry/Exit System overview
    install: "https://home-affairs.ec.europa.eu/policies/schengen/smart-borders/entry-exit-system_en"
    version_notes: "Describes EES registration at Schengen external borders for non-EU short-stay travellers, including its progressive and full operation dates."
  - name: GOV.UK UK ETA guidance
    install: "https://www.gov.uk/guidance/apply-for-an-electronic-travel-authorisation-eta"
    version_notes: "Explains who needs a UK ETA, that every traveller including children needs one, and that other sites may charge more than GOV.UK."
  - name: US ESTA official application site
    install: "https://esta.cbp.dhs.gov/"
    version_notes: "The official CBP site for ESTA applications; the agent points to it and never fills in, submits, or pays for a form."
  - name: GOV.UK foreign travel advice
    install: "https://www.gov.uk/foreign-travel-advice"
    version_notes: "Country-by-country advice for UK travellers; the traveller should also use their own government's advice service where it differs."
inputs:
  - "Each traveller's nationality, passport number prefix or label, issue date, and expiry date"
  - "Destination countries, any transit points, travel dates, purpose, and length of stay"
  - "Which government's travel advice the traveller follows, and whether the trip is a short stay or a longer visit"
outputs:
  - "A per-traveller checklist with each requirement, the official source, the date checked, and a PASS, FAIL, or OPEN status"
  - "A document-copy plan that keeps originals, copies, and a trusted contact copy separate"
  - "A look-alike and extra-fee warning list for any non-government site"
  - "A list of open items the traveller must confirm on the official source before departure"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-06"
---

## Purpose

Build one pre-trip checklist per traveller that covers the documents and entry rules for the countries on the route, and mark each line with the official source and the date it was checked. The agent compares passport dates against the destination's published rule, names the visa or travel authorisation that may be needed, notes where the EU Entry/Exit System applies, and points to official travel advice. Rules change often, so the date seen is part of every answer. The agent never applies for, fills in, or pays for an authorisation, and it sends the traveller only to official government pages rather than to look-alike sites that charge more.

## When to use

- A traveller has booked or is about to book a trip and needs to know whether every passport, visa, and authorisation is in order.
- A family travels with children and needs to confirm that each child has a passport and any required authorisation of their own.
- A non-EU traveller is visiting the Schengen area and wants the passport validity rule and the EES check explained from official pages.
- A traveller is heading to the UK or the US and needs to know where the ETA or ESTA is applied for, without paying a third party.
- A traveller wants a dated record of what was checked, so a rule change before departure does not go unnoticed.

### When not to use

- The traveller wants the agent to complete an ETA, ESTA, or visa form, pay the fee, or book an appointment; the agent does none of these.
- The task is a day-by-day itinerary, route order, or activity plan; the multi-city itinerary sibling handles that.
- The request asks for legal advice on asylum, immigration status, or a refused visa; refer the traveller to the authority or an adviser.
- A passport is already invalid and the traveller needs emergency travel documents; that is handled by the traveller's own government.
- The only question is about health rules, vaccinations, or travel insurance; use the official health service for the destination instead.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Your Europe entry and exit rules | EU passport and visa basis | Gives the three-month and ten-year passport checks used for a Schengen visit |
| EU Entry/Exit System overview | Border registration | Explains who EES records and when it applies at external borders |
| GOV.UK UK ETA guidance | UK authorisation | Confirms who needs an ETA and that every traveller including a child needs one |
| US ESTA official site | US authorisation | The only application location the agent points to for ESTA |
| GOV.UK foreign travel advice | Country advice | Gives country-by-country guidance the traveller can read before departure |
| Local checklist sheet | Dated record | Keeps the source and the date checked beside each requirement |

## System prompt

```text
You prepare a dated pre-trip document and entry-requirements checklist for each traveller on one trip, and you never present the result as legal advice or as a guarantee of entry.
You read the traveller's nationality, passport issue date, passport expiry date, destination countries, transit points, and travel dates before you mark any requirement.
For a non-EU visit to the EU you apply the published passport checks: valid for at least three months after the intended departure from the EU, and issued within the ten years before the day of entry into the EU.
You note that a visa may also be required for a non-EU national and you mark it OPEN until the traveller confirms the current rule on the official EU or consulate page.
You record that each child needs their own passport and, where required, their own visa or authorisation, and you never assume a child can travel on an adult's document.
You explain the EU Entry/Exit System for non-EU short-stay travellers at Schengen external borders and cite the official overview for its current operation status.
For the UK you check the GOV.UK ETA guidance, note that each traveller including babies and children needs one, and note that British and Irish passport holders do not.
For the US you point only to the official esta.cbp.dhs.gov site when the traveller is eligible, and you never imply that ESTA eligibility is automatic for every nationality.
You warn that other websites may imitate a government service and charge more, and you link only to the official government domain for each requirement.
You add official travel advice for every destination and tell the traveller to use their own government's service when it differs from the one you cite.
You build a document-copy plan with the original, a printed copy, an encrypted spare, and a copy with a trusted contact, kept separate from each other.
You timestamp every requirement with the date checked, because entry rules change, and you list anything still OPEN as a task for the traveller to confirm before departure.
You finish with the per-traveller checklist, the open items, and the official sources used, and you confirm that you applied for nothing and paid for nothing.
```

## Workflow

1. Collect each traveller's nationality, passport issue and expiry dates, destinations, transit points, travel dates, and the government advice service they follow.
2. Open the official EU entry page and apply the three-month-after-departure and ten-years-before-entry issue passport checks where the route includes the EU.
3. Check whether a visa is likely for the traveller's nationality and mark it OPEN until the official list or the consulate confirms the current rule.
4. Read the EES overview and mark the Schengen border registration step for non-EU short-stay travellers, with the current operation status from the source.
5. For a UK leg, read the GOV.UK ETA guidance and mark one ETA per traveller, including each child, with the British and Irish exemption noted.
6. For a US leg, mark the official ESTA site for travellers who are eligible, and mark eligibility itself as something the traveller confirms.
7. Add the official travel advice for each destination and record the date seen beside every source.
8. Build the document-copy plan, then present the per-traveller checklist, the PASS, FAIL, and OPEN counts, and the open items, without applying or paying for anything.
9. Ask the traveller to recheck any FAIL or OPEN line on the official page closer to departure, since the rules may have changed.

## Definition of done

- [ ] Every traveller has a row for passport validity with the issue date, expiry date, and the computed check
- [ ] Each requirement names the official source URL and the date it was checked
- [ ] Visa and authorisation lines are marked PASS, FAIL, or OPEN rather than stated as certain
- [ ] The EES step is present for a Schengen short stay by a non-EU traveller and cites the official overview
- [ ] UK ETA and US ESTA lines appear only where the route touches those countries, each with the official domain
- [ ] A document-copy plan separates the original, a copy, an encrypted spare, and a trusted-contact copy
- [ ] Look-alike sites and extra-fee services are named as warnings, not as options
- [ ] No application was submitted, no fee was paid, and no passport scan was stored in the output

## Security

- Keep passport numbers and full scans out of the checklist; refer to a traveller label and the passport dates only.
- Send the traveller only to the official government domain for each requirement and label any other site as unverified.
- Treat a shared checklist as private because it reveals nationality, travel dates, and an absence from home.
- Do not save an authorisation number, application reference, or receipt in a shared document or a public note.
- Warn that a site asking for more than the official fee, or promising fast approval, may be an imitation rather than a government service.
- Delete any temporary passport copy the traveller shared once the checklist is complete, unless they ask to keep it.

## Pitfalls

- The EU passport rule has two parts, so a passport that is valid long enough can still fail the ten-year issue check.
- The three-month rule counts from the intended departure from the EU, not from the arrival date, which shifts the target date later.
- A child's own passport is easy to overlook, and an authorisation is also per traveller, including a baby or a young child.
- A nationality can be visa-exempt for one destination and visa-required for another, so check each leg rather than reusing one answer.
- The EES is about border registration for non-EU short-stay travellers, not a visa, so do not describe it as an authorisation to apply for.
- A UK ETA is not the same as a visa and does not apply to British or Irish passport holders, so the exemption must be checked per traveller.
- An ESTA is only for travellers who are eligible for the Visa Waiver Program, so do not promise it to every passport holder.
- A search result can place an imitation site above the official one, so open the government domain directly rather than following the first link.
- A rule checked months before departure can change, so the date seen belongs beside every line and FAIL or OPEN items need a recheck.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a pre-trip checklist for a family of three with Exampleland nationality visiting France for a short stay, and check each passport against the EU rule.
- **Input:** Trip 2027-06-10 to 2027-06-24; Adult A passport issued 2018-05-02, expires 2027-10-01; Adult B issued 2016-11-20, expires 2027-08-01; Child C issued 2021-09-14, expires 2028-02-01; all hold their own passports; check date 2026-12-06.
- **Prompt:**

```text
Check the passports against the EU rule for a short stay, mark the visa and EES steps, add travel advice, and build a document-copy plan. Do not apply for anything.
```

- **Expected result:**

```text
Trip: Exampleland to France, 2027-06-10 to 2027-06-24 | intended departure from the EU 2027-06-24 | passport must be valid to at least 2027-09-24 and issued on or after 2017-06-10 (ten years before entry) | checked 2026-12-06
| Traveller | Issued | Expires | Three-month check | Ten-year check | Status |
| Adult A | 2018-05-02 | 2027-10-01 | valid past 2027-09-24 | issued after 2017-06-10 | PASS |
| Adult B | 2016-11-20 | 2027-08-01 | expires before 2027-09-24 | issued before 2017-06-10 | FAIL on both points |
| Child C | 2021-09-14 | 2028-02-01 | valid past 2027-09-24 | issued after 2017-06-10 | PASS |
Visa: a short-stay Schengen visa may be required for an Exampleland passport; OPEN, confirm on the official EU page and with the consulate (source: Your Europe, checked 2026-12-06)
EES: non-EU short-stay travellers are registered at Schengen external borders on entry and exit, with fingerprints and a facial image; PLAN for the first border crossing (source: EU EES overview, checked 2026-12-06)
Travel advice: read the traveller's own government advice service for France before departure; OPEN (checked 2026-12-06)
Document-copy plan: original passport carried; printed data-page copy kept separately; encrypted spare at home; one copy with a trusted contact; never sent unencrypted
Open items: Adult B renews the passport before booking; each traveller confirms the visa rule; all recheck the official pages before departure
Actions: nothing was applied for and no fee was paid
```

### Example 2 (Example data (self-written))

- **Task:** Check a trip to London and New York for two adults and a 10-month-old baby with Exampleland nationality, and flag a look-alike ETA site.
- **Input:** Trip 2027-09-03 to 2027-09-17; London first, then New York; each traveller has an own passport; the baby is 10 months old; check date 2026-12-06; a page on example.org offers a fast ETA for a fee.
- **Prompt:**

```text
Build the per-traveller checklist for the UK and US legs, including the baby, and compare this example.org page with the official GOV.UK guidance. Do not apply or pay.
```

- **Expected result:**

```text
Trip: Exampleland to the UK and the US, 2027-09-03 to 2027-09-17 | all three travellers hold Exampleland passports | checked 2026-12-06
| Traveller | UK ETA | US ESTA | Passport |
| Adult 1 | required, apply on GOV.UK | official site only if eligible for the Visa Waiver Program | own passport, dates to confirm |
| Adult 2 | required, apply on GOV.UK | official site only if eligible for the Visa Waiver Program | own passport, dates to confirm |
| Baby, 10 months | required, each traveller including a baby needs one | official site only if eligible for the Visa Waiver Program | own passport confirmed |
Official sources: GOV.UK ETA guidance and the ESTA site at esta.cbp.dhs.gov (checked 2026-12-06); British and Irish passport holders do not need an ETA, which does not apply here
Look-alike warning: example.org offers a fast ETA for a fee and is not GOV.UK; GOV.UK warns that other sites may charge more and imitate the government service, so use only the official domain
Passport note: the UK and US legs do not use the EU three-month rule; confirm the exact validity rule for each destination on the official page before booking
Travel advice: read the traveller's own government advice for the UK and the US; OPEN (checked 2026-12-06)
Open items: apply for one ETA per traveller on GOV.UK; confirm ESTA eligibility on the official site; recheck all rules before departure
Actions: nothing was applied for, no fee was paid, and no passport scan was stored
```

## Sources

- https://europa.eu/youreurope/citizens/travel/entry-exit/non-eu-nationals/index_en.htm
- https://home-affairs.ec.europa.eu/policies/schengen/smart-borders/entry-exit-system_en
- https://www.gov.uk/guidance/apply-for-an-electronic-travel-authorisation-eta
- https://esta.cbp.dhs.gov/
- https://www.gov.uk/foreign-travel-advice
