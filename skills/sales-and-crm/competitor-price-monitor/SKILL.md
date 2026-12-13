---
name: competitor-price-monitor
description: Visit competitor pricing pages on a weekly routine, diff against last week's local Markdown snapshot, and report real plan, price, or packaging changes.
category: Sales & CRM
apps: [Browser, Local Files]
approval_required: false
---

# Competitor price monitor

## When to use

Run this on a Monday morning weekly routine so product, leadership, and sales spot competitor price hikes, tier renames, free-plan removals, or new add-on fees the week they happen instead of hearing about them from a prospect on a call.

Example prompt: "Check the pricing pages listed in `Space/intel/competitors.md`, compare against last week's snapshots in `Space/intel/pricing-snapshots/`, and write a diff report if anything actually changed."

## Inputs & tools

- Config file `Space/intel/competitors.md` listing each competitor's name, pricing page URL, default billing toggle (`Monthly` and `Annual`), and currency to record.
- Local snapshot folder `Space/intel/pricing-snapshots/<competitor-slug>.md` storing the last verified structured snapshot.
- Output changelog `Space/intel/pricing-changes-log.md`.

## Workflow

1. Read `Space/intel/competitors.md`. For each competitor, load the previous snapshot from `Space/intel/pricing-snapshots/<competitor-slug>.md` if it exists.
2. Open each public pricing page in the browser and capture BOTH monthly and annual prices (toggle the billing switch explicitly so you do not compare last week's annual figure against this week's monthly figure).
3. Strip changing page clutter before diffing:
   - Ignore rotating customer logos, cookie banners, promo countdown timers, and auto-localized currency fluctuations if the page switched from USD to EUR (record the exact currency shown and stick to one currency per competitor).
   - Extract structured data per plan: `PlanName`, `MonthlyPrice`, `AnnualPricePerMonth`, `SeatMinimum`, `IncludedLimits` (credits, seats, storage, connectors), `KeyFeatureGates` (SSO, audit logs, API), and `TrialTerms`.
4. Compare the newly captured snapshot against the previous snapshot line by line.
5. Classify every real change clearly:
   - `Price change`: exact old vs new price and % change.
   - `Packaging / limit change`: feature moved to a higher tier, free plan removed, or seat minimum raised.
   - `New or retired tier`: plan added, renamed, or dropped.
   - `Promo / temporary banner`: log separately from permanent list-price changes.
6. Update `Space/intel/pricing-snapshots/<competitor-slug>.md` only for pages that loaded cleanly and showed real pricing data (never overwrite a good snapshot with an error page or blocked challenge screen).
7. Append any real changes with date and source URL to `Space/intel/pricing-changes-log.md` and produce a brief weekly report (if nothing changed across all competitors, say `No pricing or packaging changes detected across N competitors` in 3 lines).

## Guardrails & approval gate

- Read-only on public web pages. Never submit fake demo/signup forms, bypass bot challenges/CAPTCHAs, or log into gated competitor portals.
- If a pricing page hits a CAPTCHA, geo-block, or returns an error, keep last week's snapshot intact and report `Could not verify <Competitor> - page blocked or unavailable` instead of guessing.
- Never post competitive alerts to public channels or email sales reps without approval; write to the local intel folder first.

## Output format

```markdown
# Competitor pricing check: 2026-12-14

Checked 5 competitors. **2 real changes detected**, 2 unchanged, 1 could not load.

## Changes detected
### 1. FlowStack (https://flowstack.example/pricing)
- **Pro plan (annual):** USD 49/seat/mo -> USD 59/seat/mo (+20.4%)
- **Free trial:** Changed from 14-day cardless trial to 7-day trial (credit card required).
- **Packaging:** Audit logs moved from Pro to Enterprise.

### 2. DeskBot (https://deskbot.example/pricing)
- **New tier added:** `Starter` at USD 29/mo (1 user, 500 runs/mo). Previously started at Team USD 99/mo.

## Unchanged (2)
- TaskGrid, OpsPilot (verified against 2026-12-07 snapshots)

## Could not verify (1)
- **AutoMate:** Pricing page showed a bot check; kept 2026-12-07 snapshot unchanged.
```
