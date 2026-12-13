---
name: shareable-client-portal-page
description: Turn local project scope Markdown and Excel estimate rows into a clean, self-contained single-file HTML client proposal page with an interactive cost breakdown.
category: Builders & Local Space
apps: [Local Files, Markdown, Excel, CSV, HTML, Browser]
approval_required: true
---

# Shareable client portal page

## When to use

Use this skill when sending a client a scoped project proposal or fixed-fee quote and a static PDF feels cramped or hard to review on a phone. It outputs one clean, self-contained HTML file (inline CSS and JS, zero broken external CDN links) that opens offline in any browser and prints cleanly to PDF.

Example prompt:
```text
Build a single-file HTML proposal for Acme Logistics from ./proposals/acme/scope.md and ./proposals/acme/estimate.xlsx, saving it to ./proposals/acme/acme-proposal-2026-12.html.
```

## Inputs & tools

- Scope document (`scope.md`): client name, project summary, deliverables, timeline/milestones, assumptions, exclusions, payment schedule, and proposal validity date.
- Pricing table (`estimate.xlsx` or `estimate.csv`) with columns: `phase`, `item`, `description`, `optional` (`true`/`false`), `qty`, `unit`, `unit_price`, `currency`, `tax_rate`.
- Optional brand config (`./company/brand.md`): primary hex color, company name, contact email, and local logo file path (embedded as inline SVG or base64 PNG so the single HTML file never breaks).

## Workflow

1. Validate the numbers before generating any HTML:
   - Recalculate `qty * unit_price` for every row and compare against any formula total in `estimate.xlsx`. Stop and report any discrepancy instead of silently overriding the spreadsheet.
   - Separate required line items from optional add-ons (`optional == true`).
   - Confirm currency symbol and whether VAT/sales tax is included or added at subtotal.
2. Build one standalone `.html` file with clean semantic markup and inline CSS/JS:
   - Header block: client name, project title, prepared date, valid-until date, and single contact person.
   - Scope & deliverables section grouped by phase, plus a clear `Out of scope` box so boundaries are unmistakable.
   - Interactive breakdown table: required phases locked in, optional add-ons togglable via checkboxes that recalculate subtotal, tax, and grand total live in vanilla JS (no frameworks, no external scripts).
   - Timeline milestone strip and payment terms block (for example, 50% deposit on start, 50% on final handoff).
   - Print stylesheet (`@media print`) that hides interactive toggle chrome, preserves contrast, and avoids awkward page breaks mid-table.
3. Verify the rendered file in a headless or local browser at desktop (1280px) and mobile (390px) widths: confirm zero horizontal overflow, legible type, and accurate totals when toggling optional rows on and off.

## Guardrails & approval gate

- Never publish, deploy, upload to a public URL, or email the HTML file to the client without explicit human approval after they inspect the local preview.
- Strip all internal notes, cost-margin columns (such as `internal_cost`, `hourly_margin`, or `contractor_rate`), and comments from `estimate.xlsx` so internal pricing math never leaks into the HTML source or inline JSON.
- Do not embed third-party analytics trackers or remote webfont dependencies that break offline or violate client privacy.

## Output format

Save the standalone HTML file locally and present a verification summary + open command:

```markdown
Client proposal page built: ./proposals/acme/acme-proposal-2026-12.html (48 KB, self-contained)

Numbers verified against ./proposals/acme/estimate.xlsx:
- Required scope (3 phases, 9 items): EUR 18,400 excl. VAT
- Optional add-ons (2 items): EUR 3,600 excl. VAT (toggleable in browser)
- Excluded internal columns: `internal_hours`, `margin_pct` (stripped from HTML source)

Preview locally:
open ./proposals/acme/acme-proposal-2026-12.html

Approve to export PDF / upload to client link / attach to draft email?
```
