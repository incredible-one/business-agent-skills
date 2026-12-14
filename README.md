<p align="center">
  <img src="assets/banner.png" alt="Business Agent Skills by Incredible" width="100%" />
</p>

<p align="center">
  <a href="https://www.incredible.one"><strong>Incredible</strong></a> &nbsp;·&nbsp;
  <a href="#skill-catalog-50-skills"><strong>Browse 50 Skills</strong></a> &nbsp;·&nbsp;
  <a href="#how-to-use"><strong>Quick Start</strong></a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md"><strong>Contribute</strong></a> &nbsp;·&nbsp;
  <a href="LICENSE"><strong>MIT License</strong></a>
</p>

# Business Agent Skills

50 open-source Markdown skills (`SKILL.md`) for running real day-to-day company work with AI agents: inbox triage, supplier invoices, overdue reminders, CRM research, proposals, CV shortlisting, legacy web portals, board packs, and local Markdown workspaces.

Maintained by [Incredible](https://www.incredible.one) (Norditech AB) under the MIT License. Every skill uses standard `SKILL.md` frontmatter and plain English instructions, so you can drop any folder straight into your **Incredible Space** on Mac or Windows, or run it in **Claude Code**, **OpenAI Codex**, **Cursor**, **OpenCode**, or any Agent Skills runner.

## Why these skills are written this way

Most public agent prompts are two-sentence demos that break the moment they hit a real inbox or spreadsheet. Every skill in this repository is built around how small and mid-size companies actually operate:

- **Explicit human-in-the-loop approval gates:** Skills that send emails, submit portal forms, chase invoices, post to a CRM, or move files pause on a verification table before taking external action. Read-only and draft-only skills write locally and never send.
- **Real operational edge cases built in:** Credit notes, EU reverse-charge VAT, changed vendor IBAN warnings, duplicate PDF invoices, DST timezone traps, GDPR/PII stripping on CVs, hidden prompt-injection guards, decimal-comma locale bugs, and idempotency columns so retries never double-submit.
- **Plain Markdown, zero lock-in:** Every workflow reads and writes ordinary files (`.md`, `.xlsx`, `.csv`, `.pdf`) you can open in Finder, Explorer, Excel, or Obsidian.

```mermaid
flowchart TD
    A["1. Trigger (on demand or weekly routine)"] --> B["2. Read local Space, mail, calendar & files"]
    B --> C["3. Validate edge cases, deduplicate & write local drafts/sheets"]
    C --> D{{"External send, submit, payment or write?"}}
    D -- "Yes (approval gate)" --> E["Pause & show verification table to human"]
    E -- "Approved" --> F["Execute action & log confirmation ID"]
    D -- "No (read / draft only)" --> G["Deliver summary in chat"]
```

## How to use

### 1. In Incredible (Mac & Windows)
1. Clone or download this repository into your Incredible Space folder (or copy only the skill folders you want into `Space/skills/`).
2. Open [Incredible](https://www.incredible.one), hold your talk key (or type), and ask for the job in plain English:
   - *"Run `supplier-invoice-filer` on this month's Outlook bills."*
   - *"Schedule `monday-morning-briefing` every Monday at 07:45."*
3. Incredible runs the skill across your browser, local files, and 3,000+ connected apps, pausing whenever an approval gate triggers.

### 2. In Claude Code, Codex, Cursor, or OpenCode
Copy any skill directory into your project or global skills directory:

```bash
git clone https://github.com/incredible-one/business-agent-skills.git

# Example: install one skill into Claude Code or Codex
cp -R business-agent-skills/skills/finance-and-bookkeeping/supplier-invoice-filer ~/.claude/skills/
```

## Skill catalog (50 skills)

- [Inbox & Calendar](#inbox--calendar-7) (7 skills)
- [Finance & Bookkeeping](#finance--bookkeeping-7) (7 skills)
- [Sales & CRM](#sales--crm-6) (6 skills)
- [Operations & Back Office](#operations--back-office-5) (5 skills)
- [Hiring & HR](#hiring--hr-5) (5 skills)
- [Content & Marketing](#content--marketing-6) (6 skills)
- [Founder & Executive](#founder--executive-6) (6 skills)
- [Builders & Local Space](#builders--local-space-8) (8 skills)

### Inbox & Calendar (7)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`calendar-rescheduler`](skills/inbox-and-calendar/calendar-rescheduler/SKILL.md) | Find conflict-free meeting slots across timezones and draft polite reschedule emails, waiting for approval before sending messages or moving calendar invites. | Google Calendar, Outlook Calendar, Gmail, Outlook | Approval gate |
| [`follow-up-tracker`](skills/inbox-and-calendar/follow-up-tracker/SKILL.md) | Scan Sent mail from the last 7 to 14 days for unanswered threads, list what is waiting on a reply, and save short follow-up drafts in Drafts. | Gmail, Outlook, Local Files | Read / draft only |
| [`gmail-enquiry-drafter`](skills/inbox-and-calendar/gmail-enquiry-drafter/SKILL.md) | Draft accurate Gmail replies to inbound customer enquiries using a local pricing and FAQ Markdown file, saving every answer to Drafts for review. | Gmail, Local Files | Read / draft only |
| [`meeting-prep-brief`](skills/inbox-and-calendar/meeting-prep-brief/SKILL.md) | Build a 1-page Markdown brief 30 minutes before each external meeting by pulling recent email threads, calendar notes, and CRM context. | Google Calendar, Outlook Calendar, Gmail, Outlook, HubSpot, Pipedrive, Attio, Local Files | Read / draft only |
| [`newsletter-digest`](skills/inbox-and-calendar/newsletter-digest/SKILL.md) | Summarize subscribed industry newsletters from the past week into one Friday Markdown digest and archive the original emails once approved. | Gmail, Outlook, Local Files | Approval gate |
| [`outlook-inbox-triage`](skills/inbox-and-calendar/outlook-inbox-triage/SKILL.md) | Triage unread Outlook emails into urgent, action, and FYI buckets, write a morning summary note, and save reply drafts in Drafts without sending. | Outlook, Local Files | Read / draft only |
| [`vip-thread-monitor`](skills/inbox-and-calendar/vip-thread-monitor/SKILL.md) | Scan inbox for unread emails from key clients, investors, and board members and write an urgent summary note so critical threads never sit unnoticed. | Gmail, Outlook, Slack, Local Files | Read / draft only |

### Finance & Bookkeeping (7)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`accounting-export-sync`](skills/finance-and-bookkeeping/accounting-export-sync/SKILL.md) | Format monthly invoices, expenses, and bank entries into validated CSV or Excel import sheets tailored for Xero, QuickBooks, Fortnox, or Visma without touching live books until approved. | Excel, Xero, QuickBooks, Fortnox, Visma, Local Files | Approval gate |
| [`bank-statement-reconciler`](skills/finance-and-bookkeeping/bank-statement-reconciler/SKILL.md) | Compare an exported bank CSV against an Excel ledger, reconcile opening and closing balances, and highlight unmatched items, fee deductions, and duplicate charges. | Excel, Local Files | Read / draft only |
| [`month-end-close-checklist`](skills/finance-and-bookkeeping/month-end-close-checklist/SKILL.md) | Assemble a clean month-end closing folder by checking for missing recurring bills, categorizing uncoded expenses, reconciling totals, and writing an accountant-ready summary. | Gmail, Outlook, Excel, Xero, QuickBooks, Fortnox, Local Files | Read / draft only |
| [`overdue-invoice-chaser`](skills/finance-and-bookkeeping/overdue-invoice-chaser/SKILL.md) | Identify overdue customer invoices across Xero, QuickBooks, Fortnox, or Excel, verify against recent bank receipts so paid customers are never chased, and draft polite reminders for approval. | Xero, QuickBooks, Fortnox, Excel, Gmail, Outlook | Approval gate |
| [`receipt-to-expense-matcher`](skills/finance-and-bookkeeping/receipt-to-expense-matcher/SKILL.md) | Match email receipts and local PDFs against a monthly company-card CSV statement, rename matched files, and list every missing receipt with owner and merchant. | Gmail, Outlook, Excel, Local Files | Read / draft only |
| [`supplier-invoice-filer`](skills/finance-and-bookkeeping/supplier-invoice-filer/SKILL.md) | Download PDF supplier invoices from Gmail or Outlook, rename them cleanly into a monthly folder, and log vendor, dates, currency, net, and VAT into an Excel tracker. | Gmail, Outlook, Excel, Local Files | Read / draft only |
| [`vendor-quote-comparator`](skills/finance-and-bookkeeping/vendor-quote-comparator/SKILL.md) | Extract line items, hidden fees, payment terms, and normalized total cost from 2 to 5 PDF vendor quotes into a side-by-side Excel comparison workbook. | Excel, Local Files | Read / draft only |

### Sales & CRM (6)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`call-notes-to-crm`](skills/sales-and-crm/call-notes-to-crm/SKILL.md) | Convert raw call notes or meeting transcripts into structured CRM deal updates, owner-assigned next steps, and a client follow-up email draft, waiting for approval before updating the CRM. | HubSpot, Pipedrive, Attio, Gmail, Outlook, Local Files | Approval gate |
| [`competitor-price-monitor`](skills/sales-and-crm/competitor-price-monitor/SKILL.md) | Visit competitor pricing pages on a weekly routine, diff against last week's local Markdown snapshot, and report real plan, price, or packaging changes. | Browser, Local Files | Read / draft only |
| [`crm-enrichment-sync`](skills/sales-and-crm/crm-enrichment-sync/SKILL.md) | Fill missing website, domain, company size, headquarters, and short notes for newly added CRM contacts from public pages, with a diff table for approval before saving. | HubSpot, Pipedrive, Attio, Browser, Excel | Approval gate |
| [`inbound-lead-researcher`](skills/sales-and-crm/inbound-lead-researcher/SKILL.md) | Research new inbound leads from their website, LinkedIn, and public news into a 10-line briefing note, then stage structured fields for HubSpot, Pipedrive, or Attio approval. | Browser, HubSpot, Pipedrive, Attio, Gmail, Local Files | Approval gate |
| [`proposal-and-quote-builder`](skills/sales-and-crm/proposal-and-quote-builder/SKILL.md) | Combine client discovery notes with a local rate-card spreadsheet to generate an arithmetic-verified Markdown, PDF, or HTML client proposal ready for review. | Excel, Local Files, Browser | Read / draft only |
| [`stale-deal-reviver`](skills/sales-and-crm/stale-deal-reviver/SKILL.md) | Find open CRM deals with no activity for 14 or more days, read the last email thread for each, and save specific non-pushy check-in drafts in Drafts. | HubSpot, Pipedrive, Attio, Gmail, Outlook, Local Files | Read / draft only |

### Operations & Back Office (5)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`contract-renewal-tracker`](skills/operations-and-back-office/contract-renewal-tracker/SKILL.md) | Scan a contracts folder for end dates, auto-renewal clauses, cancellation notice deadlines, and price-uplift terms, outputting a renewal calendar CSV and Markdown watchlist. | Local Files, Excel, Google Calendar, Outlook Calendar | Read / draft only |
| [`downloads-folder-organizer`](skills/operations-and-back-office/downloads-folder-organizer/SKILL.md) | Sort messy Downloads or Desktop files into clean project, type, and date folders by presenting a full move plan first and never deleting any file without explicit approval. | Local Files | Approval gate |
| [`legacy-portal-form-filler`](skills/operations-and-back-office/legacy-portal-form-filler/SKILL.md) | Read rows from a local spreadsheet and populate web portals or legacy ERPs that have no API, pausing before final submission on every batch or record for human approval. | Browser, Excel, Local Files | Approval gate |
| [`pdf-to-excel-extractor`](skills/operations-and-back-office/pdf-to-excel-extractor/SKILL.md) | Batch-extract structured fields and line-item tables from a folder of PDFs such as purchase orders, packing lists, or bills of lading into one verified Excel workbook. | Excel, Local Files | Read / draft only |
| [`weekly-kpi-digest`](skills/operations-and-back-office/weekly-kpi-digest/SKILL.md) | Pull weekly revenue, cash, sales pipeline, support, and operations numbers from local CSVs or sheets into a crisp Friday executive Markdown report with week-over-week deltas. | Excel, HubSpot, Pipedrive, Stripe, Local Files | Read / draft only |

### Hiring & HR (5)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`candidate-status-updater`](skills/hiring-and-hr/candidate-status-updater/SKILL.md) | Update an applicant tracking sheet or ATS from interview notes and draft clear next-step or rejection emails for human approval. | Local Files, Excel, Google Sheets, Greenhouse, Ashby, Notion, Gmail, Outlook | Approval gate |
| [`cv-shortlister-to-excel`](skills/hiring-and-hr/cv-shortlister-to-excel/SKILL.md) | Read a folder of applicant PDF and DOCX resumes against a job spec Markdown file, score each candidate on explicit criteria, and output a ranked Excel shortlist with evidence. | Local Files, PDF, Word, Excel, Markdown | Read / draft only |
| [`interview-scheduler`](skills/hiring-and-hr/interview-scheduler/SKILL.md) | Match candidate availability emails against interviewer calendars, handle timezone conversion, and draft calendar invites plus confirmation emails for approval. | Gmail, Outlook, Google Calendar, Microsoft 365 Calendar, Zoom, Google Meet | Approval gate |
| [`new-hire-onboarding-pack`](skills/hiring-and-hr/new-hire-onboarding-pack/SKILL.md) | Generate a tailored Day-1 checklist, tool-access request list, and first-week intro schedule for a new hire from your local company Space files. | Local Files, Markdown, Notion, Google Calendar, Slack | Read / draft only |
| [`timesheet-anomaly-checker`](skills/hiring-and-hr/timesheet-anomaly-checker/SKILL.md) | Compare submitted weekly contractor or employee timesheets against project budgets and contracted rates, flagging overtime, missing days, or billing mismatches. | Local Files, Excel, CSV, Google Sheets, Harvest, Toggl, Clockify | Read / draft only |

### Content & Marketing (6)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`changelog-to-release-notes`](skills/content-and-marketing/changelog-to-release-notes/SKILL.md) | Turn raw git commit logs or merged PR lists into plain-English customer release notes and a short update email draft for approval. | Git, GitHub, Local Files, Markdown, Gmail, Outlook | Approval gate |
| [`competitor-launch-watcher`](skills/content-and-marketing/competitor-launch-watcher/SKILL.md) | Check competitor changelogs, pricing pages, and release blogs on a weekly routine and write a factual diff note of what actually changed. | Browser, Local Files, Markdown | Read / draft only |
| [`customer-story-drafter`](skills/content-and-marketing/customer-story-drafter/SKILL.md) | Turn a customer interview transcript or raw call notes into a structured, zero-hype case study draft using verified quotes only. | Local Files, Markdown, Word, Google Docs, Gmail | Approval gate |
| [`review-site-monitor`](skills/content-and-marketing/review-site-monitor/SKILL.md) | Check public G2, Capterra, Trustpilot, and App Store review pages weekly, log new reviews into Markdown, and draft grounded replies for human approval. | Browser, Local Files, Markdown, G2, Capterra, Trustpilot | Approval gate |
| [`seo-serp-gap-checker`](skills/content-and-marketing/seo-serp-gap-checker/SKILL.md) | Inspect the current top-ranking pages for a target search query, map what real questions they miss or answer poorly, and write a concrete article brief. | Browser, Local Files, Markdown | Read / draft only |
| [`social-post-from-notes`](skills/content-and-marketing/social-post-from-notes/SKILL.md) | Turn raw founder voice notes, meeting memos, or local Markdown scratchpads into crisp LinkedIn and X post drafts without AI cliches. | Local Files, Markdown, LinkedIn, X | Approval gate |

### Founder & Executive (6)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`board-pack-compiler`](skills/founder-and-executive/board-pack-compiler/SKILL.md) | Gather financial tables, product milestones, hiring status, and key risks from local Space files into a structured board-meeting Markdown deck outline. | Local Files, Excel, PowerPoint, Google Sheets, Notion, Markdown | Approval gate |
| [`decision-log-maintainer`](skills/founder-and-executive/decision-log-maintainer/SKILL.md) | Extract binding decisions, rationale, owners, and dates from raw meeting notes into an append-only Markdown DECISIONS.md ledger. | Local Files, Markdown, Notion, Slack | Read / draft only |
| [`investor-update-drafter`](skills/founder-and-executive/investor-update-drafter/SKILL.md) | Assemble monthly or quarterly KPIs, product wins, honest misses, cash runway, and concrete intro asks from local finance sheets and notes into a crisp investor update draft. | Local Files, Excel, Google Sheets, Markdown, Gmail, Outlook | Approval gate |
| [`monday-morning-briefing`](skills/founder-and-executive/monday-morning-briefing/SKILL.md) | Combine unread VIP emails, overdue invoices, this week's meetings, and open priorities into one scannable Monday 08:00 Markdown brief. | Gmail, Outlook, Google Calendar, Microsoft 365 Calendar, Xero, QuickBooks, Local Files, Markdown | Read / draft only |
| [`trial-to-paid-followup`](skills/founder-and-executive/trial-to-paid-followup/SKILL.md) | Review active trial accounts and onboarding notes to draft helpful, non-pushy check-in messages tailored to what each user is trying to automate. | Local Files, CSV, HubSpot, Stripe, Gmail, Outlook | Approval gate |
| [`weekly-time-audit`](skills/founder-and-executive/weekly-time-audit/SKILL.md) | Analyze last week's calendar events by business category (customers, product, hiring, admin, internal) into a plain-English Markdown time breakdown. | Google Calendar, Microsoft 365 Calendar, Local Files, Markdown | Read / draft only |

### Builders & Local Space (8)

| Skill | What it does | Apps / Files | Safety |
| --- | --- | --- | --- |
| [`api-docs-to-mcp-wrapper`](skills/builders-and-local-space/api-docs-to-mcp-wrapper/SKILL.md) | Read an OpenAPI spec or REST API reference and scaffold a minimal, safe local MCP tool server specification, schema manifest, and security checklist. | Local Files, Markdown, Browser, Git, MCP | Read / draft only |
| [`csv-cleaner-and-merger`](skills/builders-and-local-space/csv-cleaner-and-merger/SKILL.md) | Normalize messy multi-source CSV and Excel exports (encodings, dates, currencies, deduplication) into one clean UTF-8 CSV plus a verifiable diff report. | Local Files, CSV, Excel | Read / draft only |
| [`github-pr-triage`](skills/builders-and-local-space/github-pr-triage/SKILL.md) | Review open pull requests in a repository, classify risk, diff size, and CI check status, and group what needs human review first into a Markdown digest. | GitHub, Git, Local Files, Markdown | Read / draft only |
| [`obsidian-space-organizer`](skills/builders-and-local-space/obsidian-space-organizer/SKILL.md) | Audit a local Markdown Space or Obsidian vault for orphan notes, broken wikilinks, duplicate titles, and stale action items, then propose a safe cleanup plan. | Local Files, Markdown, Obsidian | Approval gate |
| [`scheduled-routine-auditor`](skills/builders-and-local-space/scheduled-routine-auditor/SKILL.md) | Inspect recurring agent routines, cron jobs, and recent run logs to catch silent failures, expired OAuth tokens, schedule drift, or noisy runs. | Local Files, Markdown, Cron, Shell, Logs | Approval gate |
| [`shareable-client-portal-page`](skills/builders-and-local-space/shareable-client-portal-page/SKILL.md) | Turn local project scope Markdown and Excel estimate rows into a clean, self-contained single-file HTML client proposal page with an interactive cost breakdown. | Local Files, Markdown, Excel, CSV, HTML, Browser | Approval gate |
| [`sop-from-screen-notes`](skills/builders-and-local-space/sop-from-screen-notes/SKILL.md) | Convert rough step-by-step walkthrough notes, Loom transcripts, or screen capture notes into a clean, reusable SKILL.md file with explicit approval gates. | Local Files, Markdown | Read / draft only |
| [`supplier-portal-order-checker`](skills/builders-and-local-space/supplier-portal-order-checker/SKILL.md) | Check open purchase order numbers against supplier web portals in the browser and update a local order-tracking sheet with current ETAs and delivery exceptions. | Browser, Local Files, Excel, CSV, Google Sheets, Gmail, Outlook | Approval gate |
## Companion starter vault

Want a ready-to-clone Obsidian / Markdown workspace (company rules, pricing, clients, projects, finance trackers, and scheduled routines) wired to these skills? See our companion MIT repo: [incredible-one/obsidian-business-os](https://github.com/incredible-one/obsidian-business-os).

## Contributing

Have a repeatable business workflow that saved your team real hours? Open a pull request following [CONTRIBUTING.md](CONTRIBUTING.md). We accept practical skills with concrete inputs, real edge cases, and clear human-approval gates.

## License

[MIT](LICENSE) - built and shared by [Incredible](https://www.incredible.one) (Norditech AB).
