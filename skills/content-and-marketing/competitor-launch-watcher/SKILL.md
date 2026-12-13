---
name: competitor-launch-watcher
description: Check competitor changelogs, pricing pages, and release blogs on a weekly routine and write a factual diff note of what actually changed.
category: Content & Marketing
apps: [Browser, Local Files, Markdown]
approval_required: false
---

# Competitor launch watcher

## When to use

Run this weekly (Monday morning works well) when you track 3 to 12 direct competitors and want facts instead of rumors. Instead of re-reading entire marketing sites every week, you get a short diff of new features, pricing shifts, and discontinued tiers since the last snapshot.

Example prompt:
```text
Run our weekly competitor check using ./marketing/competitors.md, compare against last week's folder ./marketing/intel/2026-12-06/, and save this week's diff to ./marketing/intel/2026-12-13.md.
```

## Inputs & tools

- A local roster file (`./marketing/competitors.md`) with exact URLs per competitor: changelog URL, pricing page URL, and release blog or RSS feed.
- Last week's snapshot folder (`./marketing/intel/<prev-date>/snapshots/`) for line-by-line comparison.
- Built-in browser (or Chrome/Edge companion) to load JS-rendered pricing tables and changelogs.

## Workflow

1. Read `./marketing/competitors.md` and visit each listed URL in order. Save a cleaned plain-text snapshot of each page under `./marketing/intel/<today>/snapshots/<competitor>-<page>.txt` so next week has a clean baseline.
2. Compare each snapshot against the prior week's file:
   - On changelogs and blogs: pull only entries dated after the last run. Ignore minor UI polish or routine bug-fix lists unless they unblock a known workflow.
   - On pricing pages: check seat prices, free-trial length, usage caps, annual discounts, and feature gating across tiers. Note whether prices are shown monthly or billed annually (many sites toggle annual pricing on by default).
   - Watch for silent removals: a feature dropped from a tier or a free plan moved behind "Contact sales".
3. Verify dates and exact URLs for every item. If a blog post has no publication date, check the RSS feed, sitemap, or page metadata before assuming it is new.
4. If a site blocks automated access, throws a CAPTCHA, or returns a 403/503 error, log `BLOCKED` or `UNREACHABLE` with the exact URL and move on to the next competitor. Never bypass anti-bot checks.
5. Write `./marketing/intel/<today>.md` grouped into three buckets: `Pricing & Packaging Changes`, `New Features Shipped`, and `No Material Change` (so you know the site was checked and nothing moved).

## Guardrails & approval gate

- Read-only web checks and local Markdown writes only. Never sign up for competitor accounts, submit fake demo forms, or bypass login walls.
- Stick strictly to verifiable facts with direct links. Label any strategic takeaway separately as `Note:` and keep it to one sentence.
- Never copy competitor marketing copy verbatim into your own public messaging docs; summarize what the feature does in plain words.

## Output format

```markdown
# Competitor diff: 2026-12-13
Checked: 6 competitors (18 URLs, 1 blocked)

## Pricing & packaging changes
- AcmeFlow (https://acmeflow.com/pricing): Pro tier raised from $39/seat to $49/seat (annual billing toggle). Free tier capped at 50 runs/month (previously 200).

## New features shipped
- Northstar (https://northstar.app/changelog#dec-10): Shipped two-way Xero invoice sync on Business plan and above (published 2026-12-10).
- PilotDesk (https://pilotdesk.io/blog/outlook-addon): Added Outlook desktop sidebar for ticket replies (published 2026-12-08).

## No material change
- MetricLoop, Dockyard, ClearSheet

## Skipped / needs manual look
- MetricLoop pricing page returned Cloudflare challenge (https://metricloop.com/pricing).
```
