---
name: vendor-quote-comparator
description: Extract line items, hidden fees, payment terms, and normalized total cost from 2 to 5 PDF vendor quotes into a side-by-side Excel comparison workbook.
category: Finance & Bookkeeping
apps: [Excel, Local Files]
approval_required: false
---

# Vendor quote comparator

## When to use

Use this whenever you collect competing bids (logistics, software, agencies, office fit-out, hardware, manufacturing) and want an apples-to-apples total cost table that catches exclusions, different currencies, and sneaky recurring fees.

Example prompt: "Compare the 3 freight quotes in `Ops/quotes/q1-shipping/` and build a side-by-side comparison in `Ops/quotes/q1-shipping/comparison.xlsx` normalized to EUR excluding VAT."

## Inputs & tools

- Local folder containing 2 to 5 vendor quote PDFs (or Excel/Word proposals).
- Target comparison currency and VAT basis (default: company home currency, excluding VAT, with VAT shown on a separate row).
- Output Excel workbook `<folder>/comparison.xlsx` plus a short decision summary in `<folder>/comparison-summary.md`.

## Workflow

1. Read every quote PDF in full, including fine print, footnotes, and attached terms pages (exclusions and surcharges almost always hide on page 2 or in footnotes).
2. Extract header metadata for each vendor: vendor name, quote number, quote date, validity expiry date, currency, whether prices include or exclude VAT, payment terms (for example, 50% upfront / Net 30), and delivery or lead time.
3. Map each vendor's line items onto a unified comparison taxonomy (for example, `Base unit/service fee`, `Setup or onboarding`, `Shipping / freight`, `Fuel or handling surcharges`, `Support / SLA`, `Optional add-ons`).
4. Normalize numbers so every column is directly comparable:
   - Convert foreign currencies using one stated FX rate and date (note the exact rate used in a dedicated cell so the user can update it).
   - Standardize quantities and contract lengths (for example, convert one vendor's monthly price and another's annual price into both `Year 1 total` and `Ongoing annual cost`).
   - Flag items included by Vendor A that Vendor B explicitly marked `Excluded` or `Billed at cost` (do not silently treat an exclusion as $0; mark it `Excluded - ask vendor` so totals do not mislead).
5. Build `comparison.xlsx` with two tabs:
   - `Side-by-Side Summary`: vendor headers, normalized cost rows using real Excel `SUM` formulas, `Year 1 Total`, `3-Year Total` (if recurring), payment terms, lead time, and validity date.
   - `Raw Line Items`: every exact line item quoted from each PDF with page number references for auditability.
6. Write a short `comparison-summary.md` highlighting the lowest Year-1 option, the lowest ongoing option, non-price trade-offs (lead time, cancellation notice, SLA), and 2 to 4 concrete clarification questions to ask the top two vendors before signing.

## Guardrails & approval gate

- Never email vendors, accept a quote, or share one vendor's pricing with another vendor.
- Never replace an omitted/excluded line item with `0` in a sum without flagging `Incomplete scope` directly beneath that vendor's total.
- If a PDF quote has already passed its `Valid until` date, highlight `EXPIRED QUOTE` at the top of that vendor's column.

## Output format

```markdown
# Vendor quote comparison: Q1 warehouse fulfillment (EUR, ex. VAT)

Compared 3 quotes (FX used: 1 USD = 0.92 EUR as of 2026-12-12). Full workbook: `Ops/quotes/q1-fulfillment/comparison.xlsx`.

| Metric | Nordic3PL | EuroPack | SwiftShip |
| --- | --- | --- | --- |
| Quote valid until | 2026-12-31 | 2026-12-20 (6 days left) | 2026-12-10 (EXPIRED) |
| Setup fee | EUR 1,500 | EUR 0 | EUR 900 |
| Est. Year 1 total (1,000 orders/mo) | EUR 41,200 | EUR 38,900* | EUR 43,600 |
| Packaging materials | Included | Excluded (billed at cost) | Included |
| Contract lock-in | 12 months | 24 months | 3 months |
| Payment terms | Net 30 | Net 15 | Prepay monthly |

*EuroPack total excludes cartons and tape; at ~EUR 0.45/order that adds roughly EUR 5,400/yr, making Nordic3PL cheaper overall.

## Questions before picking a vendor
1. Ask EuroPack for their exact per-order packaging price list.
2. Ask SwiftShip to re-issue an active quote with 30-day validity.
```
