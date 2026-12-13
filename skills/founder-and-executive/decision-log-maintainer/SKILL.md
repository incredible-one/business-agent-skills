---
name: decision-log-maintainer
description: Extract binding decisions, rationale, owners, and dates from raw meeting notes into an append-only Markdown DECISIONS.md ledger.
category: Founder & Executive
apps: [Local Files, Markdown, Notion, Slack]
approval_required: false
---

# Decision log maintainer

## When to use

Use this skill after leadership meetings, product reviews, or architecture discussions so key calls stop disappearing inside 40-page meeting transcripts and nobody re-litigates the same choice three months later without knowing why it was made.

Example prompt:
```text
Read ./meetings/2026-12-11-pricing-review.md and append any binding decisions to ./company/DECISIONS.md without touching earlier entries.
```

## Inputs & tools

- One or more meeting notes, call transcripts, or thread exports (`.md`, `.txt`, or Notion pages).
- Existing append-only ledger (`./company/DECISIONS.md`). If the file does not exist yet, create it with a header and start numbering at `DEC-001`.

## Workflow

1. Read the tail of `./company/DECISIONS.md` to get the last assigned ID (for example, `DEC-041`) and scan recent entries so you do not log a duplicate decision that was already recorded last week.
2. Read the source meeting note carefully and separate actual decisions from open brainstorms:
   - Log only statements where the group or owner settled on a path ("We will raise Pro from $40 to $50 on Jan 1", "We are dropping the Slack v1 integration").
   - Ignore tentative ideas ("Maybe we should look into...", "Let's think about..."). Put unresolved choices in a short `Open / undecided` note in chat rather than polluting the ledger.
3. For each binding decision, extract five concrete fields:
   - `ID & Date`: sequential ID (`DEC-042`) and ISO date (`2026-12-11`).
   - `Decision`: one plain, unambiguous sentence stating what was decided.
   - `Why / Trade-off`: the concrete reason or constraint that drove the call, plus the main alternative rejected.
   - `Owner & Scope`: who owns execution and what systems, teams, or timelines it affects.
   - `Source`: exact relative path or link to the meeting note.
4. Check if a new decision reverses or updates an earlier entry in `DECISIONS.md`. Never rewrite or delete the old entry; append the new entry with `Supersedes: DEC-019` so the full history stays intact.
5. Append the new entries to the bottom of `./company/DECISIONS.md`.

## Guardrails & approval gate

- Append-only rule: never edit, renumber, or delete prior rows in `DECISIONS.md`.
- If a meeting note shows disagreement with no clear final decision maker, do not force it into the ledger. Flag it in your reply as `Ambiguous - needs owner confirmation`.
- Never publish or broadcast `DECISIONS.md` to external channels automatically.

## Output format

Append entries in a consistent Markdown structure inside `./company/DECISIONS.md`:

```markdown
## DEC-042 (2026-12-11) - Require card upfront for 7-day Pro trial
- Decision: Require a payment card before starting the 7-day Pro trial, effective 2026-12-15.
- Why: Cardless trials produced 82% throwaway signups and burned support hours; card-upfront matches competitors and lets us offer full Pro limits during trial. Rejected alternative: keeping cardless Starter tier with tight usage caps.
- Owner: Philip (billing + onboarding flow)
- Supersedes: DEC-018
- Source: ./meetings/2026-12-11-pricing-review.md
```

In chat, confirm the count appended, any `Supersedes` links added, and any ambiguous items left out for confirmation.
