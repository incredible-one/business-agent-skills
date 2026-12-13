---
name: customer-story-drafter
description: Turn a customer interview transcript or raw call notes into a structured, zero-hype case study draft using verified quotes only.
category: Content & Marketing
apps: [Local Files, Markdown, Word, Google Docs, Gmail]
approval_required: true
---

# Customer story drafter

## When to use

Use this skill right after a 20-minute customer call when you have a raw transcript and want a publishable case study draft ready to send to the customer for quote sign-off, without inflating their numbers or putting stiff marketing words in their mouth.

Example prompt:
```text
Turn ./marketing/interviews/2026-12-10-bergen-logistics-transcript.md into a case study draft at ./marketing/case-studies/bergen-logistics-draft.md, plus an approval email to Henrik at Bergen Logistics.
```

## Inputs & tools

- Raw call transcript (`.md`, `.txt`, `.vtt`, or `.docx`) with speaker labels and timestamps.
- Basic verified account facts: company name, size/location, customer's exact job title, and any metrics they confirmed in writing.
- Local Markdown file writer and Gmail/Outlook draft access for the customer sign-off email.

## Workflow

1. Read the full transcript from top to bottom. Extract only facts spoken by the customer (never promote an interviewer's leading question into a customer claim).
2. Build a private verification table first:
   - Every metric mentioned (hours saved, invoices processed, turnaround time) paired with the exact transcript timestamp and speaker line. If the customer said "probably around four or five hours a week", keep "4 to 5 hours a week" instead of rounding up to "5+ hours".
   - Every direct quote candidate copied word-for-word. Light grammar cleanup (removing "um", "like", or false starts) is allowed only if you keep the original meaning and mark it clearly for customer review.
3. Structure the case study into four grounded sections:
   - Snapshot block: company, industry, team size, tools connected, and the single clearest before/after result.
   - The problem before: the concrete manual routine that was breaking down (specific spreadsheets, inbox volume, late Friday bottlenecks).
   - What they changed: the exact workflow they set up, step by step, in plain language.
   - What changed after: measured outcomes plus 2 or 3 short verbatim customer quotes.
4. Run a strict hype check: cut every invented adjective ("effortless", "dramatic", "transformed"). Let the specific before/after facts carry the story.
5. Draft a brief sign-off email to the customer attaching or linking the draft and listing every direct quote and number they need to approve before publication.

## Guardrails & approval gate

- Never publish a case study, customer logo, or quote without both internal approval and written sign-off from the customer.
- Never fabricate a quote, merge two separate remarks into one quote without brackets (`[...]`), or round vague estimates into hard percentages.
- Redact sensitive customer details (client names, internal pricing, employee names mentioned in passing) unless explicitly cleared.
- Pause for human approval before sending the sign-off email to the customer.

## Output format

Write `./marketing/case-studies/<customer-slug>-draft.md` with an inline quote-audit appendix at the bottom (marked `INTERNAL - REMOVE BEFORE PUBLISHING`):

```markdown
Draft saved: ./marketing/case-studies/bergen-logistics-draft.md

Quote & metric audit (for internal check before sending to customer):
- Metric: "Cut Monday invoice matching from ~3 hours to 25 minutes" -> verified at [11:42] Henrik Solberg.
- Metric: "40+ supplier PDFs/week" -> verified at [04:18] Henrik Solberg.
- Redacted: Mentioned client "Nordic Freight" at [14:05] -> replaced with "a regional carrier" in draft.

Sign-off email draft ready for henrik@bergenlogistics.no (Subject: Quick quote check for our short story together).
Approve to send the draft to Henrik for review?
```
