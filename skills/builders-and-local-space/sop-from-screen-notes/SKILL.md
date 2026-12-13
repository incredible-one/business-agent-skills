---
name: sop-from-screen-notes
description: Convert rough step-by-step walkthrough notes, Loom transcripts, or screen capture notes into a clean, reusable SKILL.md file with explicit approval gates.
category: Builders & Local Space
apps: [Local Files, Markdown]
approval_required: false
---

# SOP from screen notes

## When to use

Use this right after you record a quick 5-minute walkthrough (or jot down bullet notes while doing a messy monthly chore yourself) and want to hand that exact process off to an AI agent so you never have to explain it from scratch again.

Example prompt:
```text
Turn my rough walkthrough notes in ./notes/how-i-reconcile-stripe-payouts.md into a reusable skill at ./skills/stripe-payout-reconciler/SKILL.md.
```

## Inputs & tools

- Raw walkthrough material (`.md`, `.txt`, or video/audio transcript) describing a task a human currently performs manually.
- Optional sample input and output files referenced in the walkthrough (so exact column names, folder paths, and file naming rules are preserved).
- Local Markdown file writer.

## Workflow

1. Read the walkthrough end to end and extract five concrete elements:
   - Trigger & frequency (when someone runs this task and what triggers it).
   - Exact inputs, apps, and file paths mentioned (plus exact tab names, sheet columns, or email filters).
   - Ordered decision steps, separating deterministic rules ("match by invoice number first, then exact amount + date within 3 days") from judgment calls.
   - Edge cases the author mentioned in passing ("Watch out for Stripe fees deducted before the wire hits the bank", "Ignore refunded rows").
   - Irreversible external actions (sending emails, paying bills, posting publicly, deleting records, modifying production DB rows).
2. Classify `approval_required`:
   - Set `approval_required: true` if the workflow sends any external message, modifies a shared production system, moves money, or deletes data.
   - Set `approval_required: false` only if the workflow reads inputs and writes new local drafts/reports.
3. Ask targeted clarifying questions (max 3) ONLY if a critical detail is completely missing (such as where output files should be saved, or what makes a row an exception). If everything needed is in the notes, write the skill immediately and list minor assumptions clearly in chat.
4. Write a clean, portable `SKILL.md` with valid YAML frontmatter (`name`, `description`, `category`, `apps`, `approval_required`) and six tight sections: `When to use`, `Inputs & tools`, `Workflow`, `Guardrails & approval gate`, and `Output format` (plus a concrete example prompt).
5. Strip personal filler from the transcript ("uh, then I usually kind of click over here") and replace vague references ("that sheet") with exact placeholder paths (`./finance/payouts.xlsx`) and real column names.

## Guardrails & approval gate

- Never overwrite an existing `SKILL.md` without asking first; if a skill with the same slug exists, save to `<slug>-draft/SKILL.md` and show a diff.
- Never hardcode passwords, API keys, personal phone numbers, or live customer PII copied from a screen transcript into the reusable skill file; replace them with clearly labeled placeholders or references to local secrets/Space files.
- Always include an explicit human stop-and-ask gate before every external send, form submission, payment, or deletion found in the walkthrough.

## Output format

Save `<output-path>/SKILL.md` and reply with a brief verification summary:

```markdown
Skill created: ./skills/stripe-payout-reconciler/SKILL.md
approval_required: false (writes local reconciliation CSV + Markdown exception note only)

Captured from your walkthrough:
- Exact matching order: invoice_id -> exact net amount + +/-3 business days -> manual flag
- Edge cases preserved: Stripe processing fee deduction, multi-currency EUR/USD payout splits, partial refunds
- Redacted from transcript: live bank account suffix and 2 customer names replaced with placeholders

Open assumptions to confirm:
1. Default output folder set to ./finance/reconciliations/YYYY-MM/
2. Threshold for flagging fee mismatch set to > $0.50 (edit line 34 if you want $0.01)
```
