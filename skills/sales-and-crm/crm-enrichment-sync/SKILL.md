---
name: crm-enrichment-sync
description: Fill missing website, domain, company size, headquarters, and short notes for newly added CRM contacts from public pages, with a diff table for approval before saving.
category: Sales & CRM
apps: [HubSpot, Pipedrive, Attio, Browser, Excel]
approval_required: true
---

# CRM enrichment sync

## When to use

Run this daily or weekly after trade shows, LinkedIn imports, or manual contact entry to clean up half-empty CRM records without paying for bloated enrichment tables or overwriting rep notes.

Example prompt: "Find all contacts added to HubSpot in the last 7 days with a missing company website, industry, or employee range, research public info, and show me the proposed updates before writing them."

## Inputs & tools

- CRM access (HubSpot, Pipedrive, or Attio) scoped to recently created or incomplete contacts and companies.
- Browser access to check official company websites and public registries/pages.
- Optional local staging CSV `Space/sales/crm-enrichment-YYYY-MM-DD.csv` so every proposed change is reviewable in one place.

## Workflow

1. Query the CRM for contacts or companies created in the target window (default: last 7 days) where one or more core fields are blank: `Website`, `Domain`, `Industry`, `EmployeeRange`, `Country/City`, or `Description`.
2. Deduplicate before enriching: check if a newly added contact belongs to a company domain that already exists under a slightly different spelling (for example, `Acme AB` vs `Acme Sweden AB`). Flag likely duplicates for manual merge instead of creating a second company record.
3. For each distinct company domain (skipping freemail domains like `gmail.com`, `yahoo.com`, `hotmail.com` unless a company URL is already recorded):
   - Open the live domain and verify it resolves (note dead domains, parked pages, or redirects to a parent brand).
   - Extract canonical website URL (`https://...`), headquarters city/country (from footer/contact/imprint page), concise 1-sentence description of what the company does, and industry category matching the CRM's allowed picklist values.
   - Check public LinkedIn or company About page for employee range mapped to the CRM's exact buckets (e.g. `1-10`, `11-50`, `51-200`).
4. Build a field-by-field diff table comparing `Current CRM value` vs `Proposed value` plus the exact source URL for each fact.
5. Never propose overwriting a field that already holds a valid value unless it is clearly broken (for example, a dead URL or typoed domain), and mark any proposed overwrite explicitly as `[OVERWRITE]`.
6. Save the diff to `Space/sales/crm-enrichment-YYYY-MM-DD.csv` and present the summary table for user approval before executing any CRM API write.

## Guardrails & approval gate

- Never write to HubSpot, Pipedrive, or Attio without explicit user approval on the diff table.
- Never auto-merge duplicate CRM records; list suspected duplicates separately so a human chooses the surviving record.
- Never invent values to reach 100% fill rate. Leave unverifiable fields blank and note why (`Site behind login`, `Domain parked`, `Freemail address`).
- Respect CRM picklists: never push free-text values into strict enum/dropdown fields.

## Output format

```markdown
# CRM enrichment diff: 2026-12-14 (HubSpot)

Checked 18 newly added contacts across 12 companies. Ready to enrich 9 companies; 2 skipped (freemail); 1 possible duplicate flagged.

| Company | Field | Current | Proposed | Source |
| --- | --- | --- | --- | --- |
| Kestrel Bio | Website | (blank) | https://kestrelbio.example | Live site |
| Kestrel Bio | Country | (blank) | Germany (Munich) | Imprint page |
| Kestrel Bio | Employees | (blank) | 11-50 | LinkedIn public |
| Bramble Co | Website | bramble.co | https://brambleworks.example [OVERWRITE] | 301 redirect |

## Possible duplicate (not modified)
- `Nordic Tools AB` (created Dec 12) shares domain `nordictools.example` with existing customer `Nordic Tools` (ID #4812). Review and merge manually.

**Approval needed:** Reply "sync" to apply the 9 fill-only updates (or "sync with overwrites" to include the redirect update).
```
