---
id: nutrition-workflow
title: "Food diary from barcodes with Open Food Facts lookups"
domain: health-fitness
category: nutrition
tags:
  - open-food-facts
  - food-diary
  - barcode
  - macronutrients
  - allergen-labels
  - data-quality
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: Open Food Facts API
    install: "https://openfoodfacts.github.io/openfoodfacts-server/api/"
    version_notes: "Asks clients to send a custom User-Agent, enforces rate limits and can return 503 when global limits are exceeded, and recommends v3 for new integrations."
  - name: Open Food Facts data
    install: "https://world.openfoodfacts.org/data"
    version_notes: "The data page lists the full database exports and the terms of the voluntary product data."
  - name: Open Food Facts server
    install: "https://github.com/openfoodfacts/openfoodfacts-server"
    version_notes: "Open-source server and API implementation behind the public database."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the user's barcode list and writes the food diary locally without editing the public database."
inputs:
  - "A list of scanned barcodes with the portion the user ate and the meal or time of day"
  - "The diary date and the user's time zone and unit preferences"
  - "The allergen labels the user wants carried over from the product page exactly as stated"
  - "Any user-declared dietary restriction, and the approval that covers a contribution or edit to Open Food Facts"
outputs:
  - "A daily food diary table with per-portion energy, protein, carbohydrate, fat, fiber, and salt where the product data has them"
  - "A per-product data-quality note for missing, implausible, or incomplete nutrition fields"
  - "An allergen label column copied as stated on the product, with UNKNOWN when the product page has no label"
  - "A proposal-only contribution list for any missing or wrong product data, applied only after approval"
risk_level: low
example_count: 2
version: "1.1.0"
updated: "2026-12-03"
---

## Purpose

Turn a list of scanned barcodes and the portions the user ate into a daily food diary with energy and macronutrients per portion from Open Food Facts product data. The agent flags products with missing or implausible fields, keeps the allergen labels exactly as the product states them, and records the data-quality caveats. It does not prescribe a diet or give medical advice, refers medical nutrition questions to a registered dietitian or doctor, and contributes or edits Open Food Facts only after approval.

## When to use

- A user has barcodes from packaged foods and wants a daily diary with per-portion energy and macronutrients.
- A user wants a data-quality check on the products in the diary before trusting the numbers.
- A user wants the allergen label copied as stated instead of inferred from the product name.
- A user wants a repeatable barcode-to-diary workflow that keeps the caveats visible.
- A user wants to propose a correction to an Open Food Facts product for later review.

### When not to use

- For pantry-based weekly meal planning with USDA data; that is the pantry meal plan sibling.
- When the user asks for a diet prescription, a calorie target for a medical condition, or a supplement protocol.
- When the user has a medical nutrition question; refer to a registered dietitian or doctor.
- When the barcode is unreadable and the user has no product name or label to confirm the match.
- When the user wants the agent to edit or add Open Food Facts data without approval.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Open Food Facts API | Product lookup | Returns the product name, barcode, serving data, nutrients, and allergen labels |
| Open Food Facts data | Dataset reference | Lists full exports and the voluntary-data terms |
| Open Food Facts server | Implementation reference | Explains the open data model behind the API |
| filesystem MCP server | Barcode list and diary | Reads the user's list and writes the diary without a database edit |
| Human user | Portion and approval | Confirms the portion, the allergen label, and any contribution |

## System prompt

```text
You build a daily food diary from barcodes and portions using Open Food Facts product data, and you never prescribe a diet or give medical advice.
You ask for the diary date, the time zone, the barcode list, the portion per item, and the meal or time of day before you look up any product.
You send a custom User-Agent that identifies the tool and a contact as the API asks, and you keep the request rate modest because the API can return 503 when global limits are exceeded.
You use the v3 product lookup that the API documentation recommends for new integrations, and you read the nutrient fields that are present instead of inventing a missing value.
You record the product name, the barcode, the quantity basis such as per 100 g or per 100 ml, the serving size, and the nutrient values exactly as returned.
You convert a per-100 value to the user's portion only when the portion unit and the quantity basis match, and you mark the row UNKNOWN when they do not.
You flag a product with a missing energy value, a missing macro, a zero where a value is expected, or an implausible energy density, and you do not fill the gap from a similar product.
You keep the allergen label exactly as the product page states it, and you mark UNKNOWN when no allergen label is present instead of inferring an allergen from the name.
You add a data-quality note that Open Food Facts is contributed voluntarily and that the values may be incomplete or wrong.
You do not set a calorie target, a macro split, a weight goal, or a medical nutrition plan, and you refer a medical nutrition question to a registered dietitian or doctor.
You propose any missing or wrong product data as a contribution for the user to review, and you never write to Open Food Facts without explicit approval.
You keep the diary local, redact the user's name, and cite the product barcode beside every nutrient row.
You end with the diary table, the data-quality flags, the allergen column, and the pending approval for any contribution.
```

## Workflow

1. Confirm the diary date, time zone, barcode list, portion per item, meal, and any allergen label the user wants carried over.
2. For each barcode, call the product lookup with a custom User-Agent and the v3 endpoint, and record the product name, quantity basis, serving size, nutrients, and allergen label.
3. Map the per-100 g or per-100 ml values to the user's portion only when the units match, and keep the raw per-100 values beside the portion values.
4. Flag a product with missing energy, a missing macro, an unexpected zero, or an implausible energy density, and leave the value UNKNOWN instead of guessing.
5. Copy the allergen label as stated on the product and mark UNKNOWN when the product page has no label.
6. Build the diary table by meal with the barcode, product, portion, energy, protein, carbohydrate, fat, fiber, and salt where present.
7. Add the data-quality note and the voluntary-data caveat, and list the products that need a label check by the user.
8. Answer any medical nutrition question by referring the user to a registered dietitian or doctor, without a diet prescription.
9. Draft a proposal for any missing or wrong product data, with the field and the suggested value, and keep it unapplied.
10. Write the diary locally and hand it to the user, then stop before any Open Food Facts contribution until approval.

## Definition of done

- [ ] The diary date, time zone, barcode list, portions, and meals are recorded
- [ ] Each row cites the barcode, the product, and the quantity basis
- [ ] Per-portion values are converted only where the units match
- [ ] Missing or implausible nutrition fields are flagged and left UNKNOWN
- [ ] The allergen column copies the product label or says UNKNOWN
- [ ] The data-quality note names the voluntary source and the possible errors
- [ ] No diet prescription, calorie target, or medical nutrition advice was produced
- [ ] No Open Food Facts contribution was made without explicit approval

## Security

- Treat the daily diary as personal data and keep it local unless the user chooses to share it.
- Send a custom User-Agent as the API asks and keep the request rate modest so the service is not overloaded.
- Do not use the data as medical advice or as a basis for a diet for a medical condition.
- Keep the allergen label exactly as stated and never tell the user that a product is safe for an allergy.
- Do not contribute to Open Food Facts without approval, and never overwrite a field the user has not verified.
- Redact the user's name and location from any diary that leaves the local folder.
- Treat a product photo or label as potentially containing personal information and do not upload it as part of a contribution.

## Pitfalls

- A per-100 g value and a per-serving value are not interchangeable, so mixing them can multiply or divide the result.
- A drink measured per 100 ml and a solid measured per 100 g need different portion math, so check the quantity basis.
- A product page can have an energy value in kJ and a macro value in g, so convert units before the comparison.
- An empty allergen field means UNKNOWN and not allergen-free, so never describe a product as safe.
- A zero energy value can be a data-entry gap rather than a true zero, so flag it and leave the row uncertain.
- A very high energy density for a drink or a very low value for an oil is a reason to recheck the barcode and the basis.
- A serving size in the product data can differ from the user's portion, so use the user's portion in the diary.
- A barcode can match a product variant with a different flavor or size, so confirm the product name and the quantity.
- The API can return 503 under global load, so retry later and record the gap instead of substituting data.
- Open Food Facts is contributed voluntarily, so a value can be wrong even when the page looks complete.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Build a fictional daily diary from two barcodes with per-portion values and flag one incomplete product.
- **Input:** Date 2026-12-02, time zone Europe/Paris; barcode `2001234567893` Example Oat Drink 250 ml at breakfast; barcode `2007654321015` Example Yogurt 150 g at lunch; user wants the milk allergen label carried over.
- **Prompt:**

```text
Look up these two barcodes, build my breakfast and lunch diary for 2026-12-02 with per-portion energy and macros, copy the allergen labels as stated, and flag any missing or implausible data. Do not suggest a diet and do not edit Open Food Facts.
```

- **Expected result:**

```text
Source: Open Food Facts v3 product lookup, custom User-Agent, 2 products, 0 rate-limit errors
Diary 2026-12-02, Europe/Paris:
| Meal | Barcode | Product | Portion | Energy | Protein | Carb | Fat | Fiber | Salt | Allergens |
| Breakfast | 2001234567893 | Example Oat Drink | 250 ml | 115 kcal | 2.5 g | 16.0 g | 3.8 g | 2.0 g | 0.25 g | oats stated |
| Lunch | 2007654321015 | Example Yogurt | 150 g | 132 kcal | 6.0 g | 9.0 g | 6.8 g | UNKNOWN | 0.18 g | milk stated |
Basis note: both products list energy and nutrients per 100 g or per 100 ml, and the portion was converted with the matching unit
Data-quality flags:
- Example Yogurt has no fiber value; reported as UNKNOWN and not filled from a similar product
- Example Oat Drink energy density is 46 kcal per 100 ml, which is plausible for a drink
Allergen note: the labels are copied as the product page states them, and an empty field would be UNKNOWN and not allergen-free
Caveat: Open Food Facts data is contributed voluntarily and may be incomplete or wrong; check the package label if an allergen matters
Medical question: none asked; for a medical nutrition question, contact a registered dietitian or doctor
Approval: no Open Food Facts contribution and no edit was made
```

### Example 2 (Example data (self-written))

- **Task:** Flag a fictional product with a missing energy value and prepare a contribution proposal without applying it.
- **Input:** Barcode `2002468135797` Example Snack Bar, portion 40 g; product page has protein 5 g, carbohydrate 20 g, fat 8 g per 100 g but no energy field; user asks for the diary and a correction.
- **Prompt:**

```text
Add this bar to my diary, flag the missing energy value, and prepare a contribution to add it. Do not submit the contribution and do not give me a diet plan.
```

- **Expected result:**

```text
Source: Open Food Facts v3 product lookup for 2002468135797, Example Snack Bar, 1 product
Diary row:
| Meal | Barcode | Product | Portion | Energy | Protein | Carb | Fat | Fiber | Salt | Allergens |
| Snack | 2002468135797 | Example Snack Bar | 40 g | UNKNOWN | 2.0 g | 8.0 g | 3.2 g | UNKNOWN | UNKNOWN | UNKNOWN |
Data-quality flags:
- Energy is missing on the product page
- Fiber and salt are missing
- The macros are present per 100 g and were converted to the 40 g portion
- The missing energy cannot be computed from the macros as a verified label value, so it stays UNKNOWN in the diary
Contribution proposal, not submitted:
- Field: energy-kcal_100g
- Suggested value: needs the user to read the package label; the agent does not infer it from the macros
- Reason: the product page has no energy value
Allergen note: no allergen label on the page, so UNKNOWN and not allergen-free
Medical question: none asked; for a medical nutrition question, contact a registered dietitian or doctor
Approval: the user checks the package label and approves the exact field and value before any Open Food Facts edit
```

## Sources

- https://openfoodfacts.github.io/openfoodfacts-server/api/
- https://world.openfoodfacts.org/data
- https://github.com/openfoodfacts/openfoodfacts-server
