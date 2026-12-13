---
name: proposal-and-quote-builder
description: Combine client discovery notes with a local rate-card spreadsheet to generate an arithmetic-verified Markdown, PDF, or HTML client proposal ready for review.
category: Sales & CRM
apps: [Excel, Local Files, Browser]
approval_required: false
---

# Proposal and quote builder

## When to use

Use this right after a discovery or scoping call to turn rough notes and your official pricing spreadsheet into a clean, error-free client proposal in minutes without copy-pasting old customer names from last month's file.

Example prompt: "Build a Q1 proposal for Oakwood Logistics using `Space/meetings/2026-12-12/oakwood-notes.md` and `Space/sales/rate-card-2026.xlsx`, and save both Markdown and PDF in `Space/proposals/2026-12-oakwood/`."

## Inputs & tools

- Client discovery/scope notes (`Space/meetings/...` or email thread).
- Official rate-card spreadsheet (`Space/sales/rate-card-2026.xlsx`) containing SKU/service codes, unit prices, billing cadence, currency, VAT rate, and discount rules.
- Standard terms file (`Space/sales/standard-terms.md`) with payment terms, validity period (default 30 days), assumptions, and out-of-scope clauses.
- Output folder `Space/proposals/YYYY-MM-<client-slug>/` for `proposal.md` and rendered PDF/HTML.

## Workflow

1. Read the discovery notes, `rate-card-2026.xlsx`, and `standard-terms.md` completely. Check the effective date on the rate card and warn the user if the rate card is expired or missing a requested SKU.
2. Extract from the discovery notes:
   - Client legal name, main contact name, stated problem/goal, target start date, deliverables discussed, and any explicit budget or procurement constraints.
3. Map every requested deliverable to exact rows in `rate-card-2026.xlsx`. Where the client asked for options (for example, Pilot vs Full Rollout), price each option clearly in separate tables so they can choose without asking for a re-quote.
4. Calculate every line item, subtotal, discount (if any, checking whether it exceeds the standard rep discount threshold), VAT/sales tax, and grand total programmatically so zero mental-math errors slip in.
5. Draft `proposal.md` with clear, jargon-free sections:
   - Client summary (2-3 sentences proving you listened to their specific goals).
   - Scope & deliverables (concrete outputs, milestones, and what is explicitly excluded).
   - Timeline & assumptions (what you need from the client on week 1).
   - Pricing table (exact line items, currency, ex-VAT subtotal, VAT, grand total, quote valid-until date).
   - Payment & commercial terms from `standard-terms.md`.
   - Clear next step (how to accept and kick off).
6. Run a final self-audit before rendering PDF/HTML:
   - Confirm zero leftover names, logos, or pricing from any other client.
   - Verify every `[TBD]` placeholder is highlighted in a checklist for the user (never leave silent blanks).
   - Check PDF page breaks so pricing tables do not split awkwardly across two pages.
7. Save `proposal.md` and `YYYY-MM-DD_<ClientSlug>_Proposal.pdf` in `Space/proposals/YYYY-MM-<client-slug>/`.

## Guardrails & approval gate

- Never email the proposal to the client, upload it to DocuSign/PandaDoc, or lock CRM deal value automatically.
- Never apply unapproved discounts or alter legal liability/IP clauses from `standard-terms.md`. Flag any non-standard client request (such as Net 60 or custom SLA) under `Needs sign-off`.

## Output format

```markdown
# Proposal built: Oakwood Logistics (Q1 Automation Rollout)

Saved to:
- `Space/proposals/2026-12-oakwood/proposal.md`
- `Space/proposals/2026-12-oakwood/2026-12-14_OakwoodLogistics_Proposal.pdf`

## Commercial check
- Rate card: `rate-card-2026.xlsx` (valid through 2026-12-31)
- Option A (Pilot, 3 workflows, 6 weeks): EUR 11,400.00 ex. VAT (EUR 14,250.00 inc. 25% VAT)
- Option B (Full rollout, 8 workflows, 12 weeks): EUR 26,800.00 ex. VAT (EUR 33,500.00 inc. 25% VAT)
- Arithmetic verification: PASS
- Stale client-name check: PASS

## Needs sign-off before sending
1. Client asked for Net 45 payment terms (standard is Net 30) - currently marked `[confirm Net 30 vs Net 45]` on page 4.
2. Confirm exact kickoff week (Jan 12 vs Jan 19).
```
