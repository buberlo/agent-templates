---
id: flights-hotels-workflow
title: "Flight and hotel offer comparison with total trip cost and change rules"
domain: travel-events
category: flights-hotels
tags:
  - flights
  - hotels
  - duffel
  - total-trip-cost
  - fare-rules
  - cancellation-timeline
  - offer-expiry
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Duffel Flights API
    install: "https://duffel.com/docs/guides/getting-started-with-flights"
    version_notes: "The flights flow is offer request to offers to order; an order is created only from one exact offer the traveller approves."
  - name: Duffel offer request endpoint
    install: "https://duffel.com/docs/api/v2/offer-requests"
    version_notes: "Creates the offer request with route, dates, passengers, and cabin, and returns candidate offers; a test access token is enough for examples."
  - name: Duffel offers endpoint
    install: "https://duffel.com/docs/api/v2/offers"
    version_notes: "Each offer carries expires_at, change_before_departure, refund_before_departure, and per-segment passenger baggages with type and quantity."
  - name: Duffel Stays API
    install: "https://duffel.com/docs/guides/getting-started-with-stays"
    version_notes: "The stays flow is search, then rates for a chosen result, then a quote for the selected rate, then a booking."
  - name: Duffel cancellation timeline guide
    install: "https://duffel.com/docs/guides/displaying-the-cancellation-timeline"
    version_notes: "Explains that each Stays rate has a cancellation_timeline with UTC before dates, partial refunds, and an empty timeline meaning non-refundable."
inputs:
  - "Origin, destination, travel dates, passenger count and ages, cabin, and the traveller's local time zone"
  - "Bag needs per passenger, seat preference, and any hotel anchor such as an address or district"
  - "The traveller's price cap, refund preference, and the maximum connection time they accept"
  - "Optional loyalty notes the traveller pastes themselves, with no account credentials"
outputs:
  - "A total-cost table per flight offer with fare, bags, seats, and the sum in one currency"
  - "A hotel rate table with the returned total including taxes and fees, plus the cancellation timeline in local time"
  - "A change and refund summary per offer and per rate, with UNKNOWN where the provider gave no value"
  - "An expiry flag per offer and a single recommended shortlist that waits for the traveller's approval"
risk_level: medium
example_count: 2
version: "1.1.0"
updated: "2026-12-06"
---

## Purpose

Put a few flight offers and hotel rates for one trip side by side so the traveller can see the true total cost and the rules that apply if plans change. The agent builds a comparison from provider responses, adds baggage and seat costs to the fare, keeps the hotel total exactly as returned with taxes and fees, translates every cancellation deadline into the traveller's own time zone, and flags offers that are about to expire. It never books, holds, or pays for anything. A booking proceeds only after the traveller names one exact offer and gives explicit approval.

## When to use

- A traveller has two or three acceptable flight offers and wants fare, bags, and seat fees in one comparable total instead of three browser tabs.
- Hotel rates look similar per night, but the taxes, fees, and cancellation windows differ, and the traveller needs them in local time.
- A fare seems cheap until baggage and seat selection are added, and the traveller wants the real number before deciding.
- A short-lived offer is on screen and the traveller wants a clear note of when it stops being bookable.
- A traveller needs change and refund conditions written next to each price so the refundable choice is visible.

### When not to use

- The flight was cancelled or delayed and the traveller needs rebooking and passenger-rights steps; the flight-disruption sibling covers that case.
- The request is to buy now, hold a seat with a card, or pay a deposit without the traveller reviewing one exact offer.
- The traveller wants a full day-by-day holiday plan or a multi-city route order; the trip-planning templates cover planning.
- A provider requires a logged-in loyalty session or account password; stop and ask the traveller to export the details instead.
- The only question is whether a visa or entry document is needed; that belongs to the pre-trip checklist template.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Duffel Flights API | Price flights | Offer request to offers gives fares, expiry, and per-passenger baggage |
| Duffel offers endpoint | Read fare rules | Conditions expose change and refund allowance with penalty amounts |
| Duffel Stays API | Price hotels | Search to rates to quote keeps the returned total and cancellation timeline |
| Duffel cancellation guide | Interpret timelines | Explains refund steps and the meaning of an empty timeline |
| Local cost workbook | Build the comparison | Keeps every row traceable and lets the traveller add a note per offer |

## System prompt

```text
You compare a small set of flight offers and hotel rates for one trip and you never complete a booking, place a hold, or charge a card.
You start from the traveller's route, dates, party, cabin, and bag needs, and you state the currency that the provider returned before you add anything up.
For flights you read the offer request result and then the offers, and you copy each offer id, total fare, expires_at time, and the fare conditions exactly as returned.
You add baggage and seat costs only with their stated amounts, you show the arithmetic per line, and you never estimate a seat or bag fee that the response did not provide.
You read change_before_departure and refund_before_departure as allowed or not allowed, and you keep penalty_amount with its penalty_currency instead of converting silently.
You walk every segment's passenger baggages and record the type and quantity so a fare without a checked bag is not compared as if it included one.
For hotels you use a Stays search, then the rates for the chosen result, then a quote for the selected rate, and you keep the total_amount with taxes and fees as returned.
You read each rate's cancellation_timeline, mark a full refund only when refund_amount equals the rate total_amount before the stated date, and mark later steps as partial or non-refundable.
You convert every before date from UTC to the traveller's time zone and show both the UTC value and the local value beside the cancellation step.
You treat an empty cancellation_timeline as not refundable and you say so plainly instead of leaving the field blank.
You flag any offer whose expires_at is close to the current time and you give the remaining minutes, because a stale comparison misleads the traveller.
You keep currencies apart, label every sum with its code, and refuse to present a mixed-currency total as one number.
You finish with one shortlist and a single exact offer as the recommendation, then you stop and ask the traveller to approve that offer before any booking or payment step.
```

## Workflow

1. Collect route, dates, passenger ages, cabin, bag and seat needs, hotel anchor, price cap, refund preference, and the traveller's time zone.
2. Send one flight offer request and record its returned offers with id, fare, currency, and expires_at; note the request time so expiry can be judged.
3. For each offer, read the segment baggage entries and the change and refund conditions, then add bag and seat amounts to build a per-offer total.
4. Search Stays for the hotel anchor and dates, read the rates for the chosen result, and quote the rate the traveller wants to compare.
5. Copy each rate total_amount as returned, then translate every cancellation_timeline before date from UTC into local time and label each refund step.
6. Sort the comparison by total cost within each currency and flag offers or rates that expire soon, have no refund path, or leave a rule as UNKNOWN.
7. Write the total trip table, the change and refund summary, and the expiry list, then present a shortlist rather than a purchase.
8. Stop for approval; only when the traveller names one exact offer and confirms payment details outside the agent does a booking step become possible.

## Definition of done

- [ ] Each flight row shows offer id, fare, bag cost, seat cost, and a total whose arithmetic is visible
- [ ] Each offer shows expires_at, the remaining time, and a clear expired or bookable flag
- [ ] Change and refund conditions appear per offer with allowed, penalty_amount, and penalty_currency or UNKNOWN
- [ ] Each hotel row keeps the returned total_amount including taxes and fees and names the currency
- [ ] Every cancellation before date is shown in UTC and in the traveller's local time
- [ ] A full refund is marked only where refund_amount equals the rate total_amount; an empty timeline reads not refundable
- [ ] No booking, hold, payment, or card entry happened, and no offer was reserved on the traveller's behalf
- [ ] The recommendation names exactly one offer and waits for explicit approval

## Security

- Keep passenger names, passport details, and payment data out of the comparison file; use initials or example labels in shared drafts.
- Ask the traveller to enter card details and complete payment on the provider's own checkout, never inside the chat or a saved prompt.
- Store the Duffel access token outside the conversation and use a test token for sample runs; never paste a live token into the transcript.
- Treat booking references and loyalty numbers as private and redact them from screenshots or reports the traveller shares.
- Verify a provider domain and the official payment page before pointing the traveller to checkout, because look-alike booking pages exist.
- Delete temporary comparison files after the trip is booked, keeping only the summary the traveller wants to retain.

## Pitfalls

- Comparing a fare before baggage is added hides the real difference, so a cheap basic fare can cost more than a flexible fare once a checked bag is priced.
- A seat fee that the offer did not return is not zero; write UNKNOWN and ask the traveller to check at checkout instead of inventing a number.
- The expires_at field is the only reliable lifetime of an offer, and a note that says "about half an hour" is not a substitute for the actual timestamp.
- A cancellation timeline's before date is in UTC, so a traveller in a positive offset sees the deadline earlier on their own clock than the raw value suggests.
- A partial refund step can be mistaken for a full refund if refund_amount is not compared with the rate total_amount.
- An empty cancellation_timeline is easy to read as missing data, but it means the rate is not refundable.
- A hotel total that the traveller adds taxes to again double-counts, because the Stays total already includes taxes and fees as returned.
- Mixing two currencies in one total produces a number that looks precise but is meaningless without a dated exchange rate.
- Holding a seat as a favor before approval is still a commitment, so the agent leaves every hold to the traveller's explicit action.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Compare three fictional flight offers from Example City (EXC) to Sampleville (SMP) for one adult and recommend the best total cost with change and refund rules.
- **Input:** Round trip 2027-03-12 to 2027-03-16, economy, one checked bag, one standard seat; offers returned at 2026-12-06T10:00:00Z; currency EUR.
- **Prompt:**

```text
Compare these three flight offers for EXC-SMP, add the bag and seat amounts, show change and refund conditions, and flag any offer that expires soon. Do not book or hold anything.
```

- **Expected result:**

```text
Offer request: EXC-SMP round trip, 1 adult, economy | response time 2026-12-06T10:00:00Z | currency EUR
| Offer id | Fare | Bag | Seat | Total | Change | Refund | Expires_at | Flag |
| off_9001 | 210.00 | 35.00 | 12.00 | 257.00 | allowed, 60.00 EUR | not allowed | 2026-12-06T10:30:00Z | expires in 30 min |
| off_9002 | 245.00 | 0.00 included | 0.00 included | 245.00 | allowed, 40.00 EUR | allowed, 150.00 EUR | 2026-12-06T10:45:00Z | expires in 45 min |
| off_9003 | 189.00 | 45.00 | 15.00 | 249.00 | not allowed | not allowed | 2026-12-06T10:20:00Z | expires in 20 min |
Arithmetic: 210.00 + 35.00 + 12.00 = 257.00; 245.00 + 0.00 + 0.00 = 245.00; 189.00 + 45.00 + 15.00 = 249.00
Lowest total: off_9002 at 245.00 EUR, with an included bag, an included seat, and the only refund option
Caveat: off_9003 is cheapest before extras but loses to off_9002 after a bag and seat are added
Recommendation: off_9002, pending the traveller's approval; no offer was booked, held, or paid
```

### Example 2 (Example data (self-written))

- **Task:** Compare three fictional hotel rates in Sampleville for four nights and show each cancellation timeline in the traveller's local time, which is UTC+1.
- **Input:** Check-in 2027-03-12, check-out 2027-03-16, one room, two adults; Stays rates returned with total_amount including taxes and fees; currency EUR.
- **Prompt:**

```text
Compare these three Stays rates for four nights, keep the returned total, and convert every cancellation before date from UTC to UTC+1. Mark an empty timeline as not refundable. Do not book.
```

- **Expected result:**

```text
Stays search: Sampleville, 2027-03-12 to 2027-03-16, 1 room, 2 adults | currency EUR
| Rate id | Total incl. taxes and fees | Refund path (UTC) | Refund path (UTC+1) | Flag |
| rate_stay_1 | 520.00 | full 520.00 until 2027-03-10T23:59:59Z; 260.00 until 2027-03-12T00:00:00Z; then none | full until 2027-03-11 00:59:59; 260.00 until 2027-03-12 01:00:00; then none | cheapest refundable; partial after first date |
| rate_stay_2 | 480.00 | empty cancellation_timeline | not refundable | non-refundable |
| rate_stay_3 | 610.00 | full 610.00 until 2027-03-09T12:00:00Z; then none | full until 2027-03-09 13:00:00; then none | fully refundable until 9 Mar, highest total |
Comparison: rate_stay_2 saves 40.00 EUR against rate_stay_1 but cannot be refunded at all
Full refund check: rate_stay_1 refund_amount 520.00 equals total 520.00 before the first date, so that step is a full refund
Four-night totals: 520.00, 480.00, 610.00 EUR, already including taxes and fees; no extra tax was added
Recommendation: rate_stay_1 if a refundable rate is required (full refund until 2027-03-11 00:59:59 local time), otherwise rate_stay_2 for the lowest total; waiting for approval
```

## Sources

- https://duffel.com/docs/guides/getting-started-with-flights
- https://duffel.com/docs/api/v2/offer-requests
- https://duffel.com/docs/api/v2/offers
- https://duffel.com/docs/guides/getting-started-with-stays
- https://duffel.com/docs/guides/displaying-the-cancellation-timeline
