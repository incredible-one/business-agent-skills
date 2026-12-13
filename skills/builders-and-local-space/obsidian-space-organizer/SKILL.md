---
name: obsidian-space-organizer
description: Audit a local Markdown Space or Obsidian vault for orphan notes, broken wikilinks, duplicate titles, and stale action items, then propose a safe cleanup plan.
category: Builders & Local Space
apps: [Local Files, Markdown, Obsidian]
approval_required: true
---

# Obsidian Space organizer

## When to use

Run this monthly (or whenever finding a client note takes three searches) across your local Markdown Space or Obsidian vault. It maps structural decay without silently moving files or breaking your active links.

Example prompt:
```text
Audit my local vault at ./space/ (ignoring .obsidian/ and archive/), write a cleanup plan to ./space/_audit-2026-12-13.md, and wait for my approval before moving or editing any note.
```

## Inputs & tools

- Root path of the local Markdown Space or Obsidian vault.
- Exclusion list (always exclude `.obsidian/`, `.trash/`, `.git/`, `node_modules/`, and any `templates/` or `archive/` folder unless explicitly included).
- Local file scanner and Markdown parser.

## Workflow

1. Index every `.md` file in scope: relative path, filename stem, YAML frontmatter (`tags`, `status`, `updated`), outgoing links (both `[[wikilinks]]`, `[[note|alias]]`, `[[note#heading]]`, and relative `[text](path.md)` links), and open checkboxes (`- [ ]`).
2. Run five concrete integrity checks:
   - `Broken links`: target note or heading does not resolve to any file in the vault. Check case mismatches (safe on macOS default APFS, broken on Linux/Git) and unresolved image embeds (`![[screenshot.png]]`).
   - `Orphan notes`: notes with zero incoming links and not listed in any folder MOC/index (`README.md`, `INDEX.md`), excluding daily notes (`YYYY-MM-DD.md`).
   - `Duplicate filenames`: two notes with the same basename in different folders, which makes short `[[wikilinks]]` ambiguous.
   - `Stale open tasks`: unchecked `- [ ]` items inside files untouched for more than 45 days.
   - `Frontmatter drift`: inconsistent tag casing (`#Client` vs `#client`) or missing required fields if the vault defines a schema.
3. Build a concrete, reversible cleanup plan grouped by risk:
   - Safe auto-fixes (exact path updates for unambiguous broken links, tag case normalization).
   - Human calls (archiving stale project folders, merging duplicate notes, closing abandoned tasks).
4. Write the full report to `<vault>/_audit-YYYY-MM-DD.md` and pause before executing any file move, rename, edit, or deletion.

## Guardrails & approval gate

- Audit phase is strictly read-only. Never delete, move, rename, or rewrite any note until the user approves the exact list of actions (or approves specific sections like "Apply safe link fixes only").
- Never touch `.obsidian/` plugin configs, workspaces, or `.git/` history.
- Before applying approved moves or renames, update every incoming wikilink and relative Markdown link in the same pass so no new broken links are introduced.

## Output format

```markdown
Vault audit complete: ./space/ (314 Markdown files scanned, 0 modified)
Full report saved: ./space/_audit-2026-12-13.md

Findings:
- Broken links: 7 (5 unambiguous rename targets, 2 missing files)
- Orphan notes: 14 (excluding daily notes)
- Duplicate basenames: 2 (`pricing.md` in ./sales/ and ./product/)
- Stale unchecked tasks (>45 days old): 19 across 6 notes

Proposed actions awaiting approval:
1. [Safe] Fix 5 broken links where exact target moved to ./clients/active/.
2. [Review] Archive 4 completed Q3 client folders to ./archive/2026-Q3/.
3. [Review] Rename ./product/pricing.md -> ./product/pricing-model.md to remove wikilink ambiguity.

Reply with which numbered items to apply (or "none").
```
