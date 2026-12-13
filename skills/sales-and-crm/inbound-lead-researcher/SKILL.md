---
name: inbound-lead-researcher
description: Research new inbound leads from their website, LinkedIn, and public news into a 10-line briefing note, then stage structured fields for HubSpot, Pipedrive, or Attio approval.
category: Sales & CRM
apps: [Browser, HubSpot, Pipedrive, Attio, Gmail, Local Files]
approval_required: true
---

# Inbound lead researcher

## When to use

Run this whenever a demo request, trial signup, or contact form arrives so the rep responds within an hour with real context on the prospect instead of asking basic questions already answered on their homepage.

Example prompt: "Research the 4 new inbound leads from today's form notifications in Gmail, write briefings in `Space/leads/2026-12-14/`, and prepare field updates for Attio."

## Inputs & tools

- Inbound lead source: CRM "New Lead" view, form notification emails, or a CSV row (`Name`, `Email`, `Company`, `Message`).
- Browser/web access for checking the company website, public LinkedIn pages, job postings, and recent news.
- Optional `Space/sales/icp-fit.md` defining ideal customer criteria (regions, industries, team size, disqualifiers).
- CRM access (HubSpot, Pipedrive, or Attio) to check existing records and stage updates.

## Workflow

1. Pull each new inbound lead and check the CRM first by email AND by company domain. If the company already exists as an active customer, open deal, or previously disqualified account, flag that immediately before doing fresh research.
2. Handle personal email addresses (`@gmail.com`, `@icloud.com`, `@outlook.com`) carefully: rely on the company name or URL submitted in the form, and if none was given, note `Personal email - company unverified` instead of guessing from a common name.
3. Visit the prospect's website (homepage, pricing, about, careers, and security/integrations pages) and capture factual signals:
   - What they sell and who buys from them (1 sentence).
   - Location, estimated team size (from About/LinkedIn), and hiring signals (open roles hinting at pain points).
   - Visible tech stack or tools mentioned on their site/careers page (e.g. Xero, NetSuite, HubSpot, Salesforce, Shopify).
   - Any notable news from the last 12 months (funding, expansion, product launch, leadership hire) with direct source URLs.
4. Score ICP fit (`Strong`, `Medium`, `Weak`, or `Needs discovery`) strictly against `Space/sales/icp-fit.md` and explain the rating in one plain line.
5. Write a tight 10-line briefing note at `Space/leads/YYYY-MM-DD/<company-slug>.md` with 2 specific discovery questions tailored to what you found on their site.
6. Prepare a proposed CRM update payload (company domain, industry, headcount band, ICP fit, summary note) and pause for approval before creating or overwriting live CRM records.

## Guardrails & approval gate

- Always show the proposed CRM changes and wait for approval before writing to HubSpot, Pipedrive, or Attio. Never overwrite non-empty human-written notes in the CRM; append a dated `Lead brief (YYYY-MM-DD)` block instead.
- Never bypass login walls, scrape private personal profiles, or guess revenue/headcount numbers that are not backed by a public source. Mark missing facts as `Unknown`.
- Never send outreach or intro emails directly from this skill.

## Output format

```markdown
# Lead brief: Luma Logistics (luma-logistics.example)

- **Contact:** Martin Lind, Head of Operations (`martin@luma-logistics.example`)
- **CRM check:** New company (0 prior contacts or deals found)
- **What they do:** Regional cold-chain freight forwarder operating 3 warehouses in Sweden and Denmark.
- **Size & location:** ~65 employees (LinkedIn), HQ in Malmo, Sweden.
- **Stack signals:** Careers page mentions Fortnox, Outlook, and Excel-heavy customs clearance.
- **Recent news:** Opened Gothenburg depot in Oct 2026 ([Press note](https://luma-logistics.example/news/gbg)).
- **Inbound message:** "Looking to automate supplier invoice intake and customs PDF extraction."
- **ICP fit:** Strong (right size, EU ops-heavy, uses Fortnox + Outlook).
- **Discovery questions:** (1) Roughly how many PDF bills and customs docs hit ops weekly? (2) Are Fortnox imports handled in-house or by an external bookkeeper?

## Proposed Attio update (pending approval)
- Create Company `Luma Logistics` (`luma-logistics.example`, Industry: Logistics, Employees: 51-100, ICP Fit: Strong)
- Link Contact `Martin Lind` and attach the 10-line brief as a Note.

**Approval needed:** Reply "apply" to write these fields to Attio.
```
