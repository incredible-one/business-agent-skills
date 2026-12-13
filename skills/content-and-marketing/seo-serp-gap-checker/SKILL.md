---
name: seo-serp-gap-checker
description: Inspect the current top-ranking pages for a target search query, map what real questions they miss or answer poorly, and write a concrete article brief.
category: Content & Marketing
apps: [Browser, Local Files, Markdown]
approval_required: false
---

# SEO SERP gap checker

## When to use

Use this skill before writing a new blog post, comparison guide, or documentation article. Instead of guessing what to write or rehashing the same generic outline as everyone else on page one, you inspect what ranks right now and find the concrete gaps where real readers still get stuck.

Example prompt:
```text
Inspect the top 8 organic results for "automate overdue invoice reminders xero" and write a content brief to ./marketing/briefs/xero-overdue-invoice-reminders.md.
```

## Inputs & tools

- One primary target query (plus 2 to 4 close secondary queries, if any) and your target reader (for example, agency founder or finance manager).
- Browser access to fetch public search results and read the top 5 to 10 organic pages.
- Optional local product facts file (`./marketing/product-facts.md`) so the brief only suggests real features you actually have.

## Workflow

1. Search the target query in a clean browser session (no personalized account bias) and record the top 8 to 10 organic results: URL, title tag, page type (vendor blog, help doc, Reddit thread, directory, comparison list), and approximate publication or last-updated date.
2. Open and skim each top-ranking page. Note:
   - What subtopics every single page covers (table stakes you must answer clearly).
   - What they gloss over or get wrong (outdated UI screenshots, missing edge cases like partial payments, no actual email wording, or ignoring human approval before emailing angry clients).
   - Any recurring follow-up questions in "People also ask" boxes or forum threads (Reddit, Xero/QuickBooks community forums) that top vendor blogs completely ignore.
3. Identify 2 or 3 concrete differentiators your article can show that competitors do not (for example, a working Markdown checklist, exact tone rules for 7-day vs 30-day reminders, or a screenshot of the approval step).
4. Write a crisp article brief to `./marketing/briefs/<query-slug>.md` containing:
   - Search intent in one sentence (what the reader is trying to finish today).
   - Competitor summary table (URL, angle, biggest weakness).
   - Proposed literal title (sentence case, no clickbait) and H2 section plan with bulleted points of what each section must prove.
   - Required primary sources, screenshots, or real examples to capture before drafting.

## Guardrails & approval gate

- Read-only web research and local Markdown brief generation. Never publish drafts or touch live CMS pages.
- If search or a competitor site triggers a CAPTCHA or bot block, stop on that URL, note `BLOCKED` in the competitor table, and work from the accessible pages. Never bypass CAPTCHAs.
- Never copy competitor headings, phrasing, or proprietary benchmarks verbatim.
- Do not invent search volume numbers or keyword difficulty scores unless pulled from an actual connected SEO tool (Ahrefs, Semrush, Search Console).

## Output format

```markdown
Brief saved: ./marketing/briefs/xero-overdue-invoice-reminders.md

Query: "automate overdue invoice reminders xero"
Intent: Finance lead wants to stop chasing late payers manually without sending robotic emails to VIP clients.

Top gaps found across 8 ranking pages:
1. None show how to pause reminders when a client replies or makes a partial payment.
2. Five of eight pages show Xero's 2023 settings menu (now moved).
3. Zero pages include an approval checkpoint before sending a 30-day escalation notice.

Proposed H2 structure (6 sections, ~1,400 words) + 3 needed screenshots written to the brief.
```
