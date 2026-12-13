---
name: board-pack-compiler
description: Gather financial tables, product milestones, hiring status, and key risks from local Space files into a structured board-meeting Markdown deck outline.
category: Founder & Executive
apps: [Local Files, Excel, PowerPoint, Google Sheets, Notion, Markdown]
approval_required: true
---

# Board pack compiler

## When to use

Use this 5 to 7 days before a quarterly board meeting to assemble the pre-read packet from scattered department files so founders spend their time sharpening strategic discussion topics rather than copying numbers between spreadsheets and slides.

Example prompt:
```text
Compile the Q4 2026 board pack outline from ./finance/q4-close.xlsx, ./product/q4-milestones.md, ./hiring/pipeline.xlsx, and ./board/q3-minutes.md. Save to ./board/2026-Q4/board-pack-outline.md.
```

## Inputs & tools

- Prior board meeting minutes (`./board/<prev-quarter>/minutes.md`) to carry forward open action items and resolutions.
- Quarterly financial model / budget-vs-actuals workbook (`q4-close.xlsx`).
- Product roadmap/milestones Markdown, GTM/pipeline summary, and hiring tracker.
- Local Markdown writer (and optional `.pptx` slide generator if requested after outline sign-off).

## Workflow

1. Read last quarter's board minutes first and list every open action item with owner and current status (`Done`, `In progress`, `Slipped`). This becomes Slide 2 so accountability starts the meeting.
2. Assemble the packet in standard board pre-read order, one section per slide (target 10 to 14 slides max):
   - Slide 1: Cover, date, attendees, and formal approvals needed (option grants, budget sign-off, equity resolutions).
   - Slide 2: Executive summary (3 wins, 3 misses, and 2 topics that need actual board debate, not just status updates).
   - Slide 3: Open actions from last board meeting.
   - Slides 4-5: Financial summary (P&L vs budget, cash & runway, variance explanations for any line off by >10%).
   - Slides 6-7: Commercial / GTM (pipeline coverage, conversion rates, churn reasons with concrete customer examples).
   - Slides 8-9: Product & engineering (what shipped vs Q4 plan, upcoming quarter bets, key reliability or security milestones).
   - Slide 10: Team & hiring (headcount vs plan, open critical roles, attrition).
   - Slide 11: Top 3 risks and concrete mitigations.
   - Slide 12: Deep-dive discussion topic (1 or 2 strategic questions framed with options, trade-offs, and management's recommendation).
3. Tag every table and chart with its exact source file and tab name (for example, `Source: q4-close.xlsx -> Tab: BvA_Q4`) so finance can audit every cell in minutes.
4. Where a department file is missing or incomplete, insert a visible `[MISSING INPUT: <owner> to supply <item>]` callout at the top of the file and on that slide. Never fill gaps with guessed numbers.

## Guardrails & approval gate

- Never email the board pack, upload it to an external data room, or share links with board members without explicit founder approval.
- Keep confidential HR matters (individual compensation, performance issues, legal disputes) in a separate `Executive Session` appendix file rather than mixing them into the general slide deck.
- Verify that budget-vs-actual signs match accounting conventions (clearly state whether parentheses mean unfavorable variance or negative cashflow).

## Output format

Save `./board/<quarter>/board-pack-outline.md` and return a readiness checklist:

```markdown
Board pack outline saved: ./board/2026-Q4/board-pack-outline.md (12 slides + Appendix)

Source audit:
- Financials: q4-close.xlsx (BvA_Q4, Cash_Forecast) - verified, 2 lines >10% variance explained
- Prior actions: q3-minutes.md - 4 of 5 closed, 1 carried over (SOC 2 renewal timing)
- Hiring: pipeline.xlsx - 2 open roles mapped

Missing inputs blocking final PDF/deck:
- [MISSING INPUT] GTM Q1 quota plan (owner: David)
- [MISSING INPUT] Draft option grant table for formal resolution (owner: Legal)

Ready to review the outline before generating slides or sharing?
```
