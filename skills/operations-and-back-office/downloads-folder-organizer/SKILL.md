---
name: downloads-folder-organizer
description: Sort messy Downloads or Desktop files into clean project, type, and date folders by presenting a full move plan first and never deleting any file without explicit approval.
category: Operations & Back Office
apps: [Local Files]
approval_required: true
---

# Downloads folder organizer

## When to use

Use this on Friday afternoons (or whenever `~/Downloads` or `~/Desktop` crosses 100 random files) to put invoices, contracts, slide decks, screenshots, and installers into predictable folders without accidentally losing an active document.

Example prompt: "Inspect my `~/Downloads` folder, propose a clean organization plan grouped into `~/Documents/Inbox-Sorted/` by category and year-month, and wait for my yes before moving any files."

## Inputs & tools

- Target messy folder(s) (default: `~/Downloads`; optionally `~/Desktop`).
- Target destination root (default: `~/Documents/Sorted/` or an existing `Space/` folder tree specified by the user).
- Optional rules file `Space/ops/filing-rules.md` mapping recurring vendor/project keywords to specific folders.

## Workflow

1. Scan the target folder (top-level files and folders; do not recursively open `.app` bundles, git repositories, or code folders). Record filename, extension, file size, modified date, and SHA-256 hash for exact-duplicate detection.
2. Skip files that are actively in use or unsafe to move:
   - Partial browser downloads (`.crdownload`, `.part`, `.download`).
   - Mounted disk images or currently open Office lock files (`~$*.docx`, `~$*.xlsx`).
   - Files modified within the last 10 minutes (likely still being exported or attached to an email).
3. Classify every eligible file by reading filename, metadata, and (for ambiguous PDFs like `document (3).pdf` or `scan_0042.pdf`) the first page text:
   - `Finance/YYYY-MM/` (invoices, receipts, bank CSVs, tax forms).
   - `Contracts-and-Legal/` (NDAs, MSAs, signed PDFs, SOWs).
   - `Presentations-and-Docs/` (decks, Word docs, spreadsheets, proposals).
   - `Media-and-Screenshots/` (PNG, JPG, MOV, MP4, grouped by `YYYY-MM`).
   - `Installers-and-Archives/` (`.dmg`, `.pkg`, `.exe`, `.msi`, `.zip` installers).
   - `Needs-Review/` (anything unclear so nothing gets hidden in the wrong bucket).
4. Handle filename collisions and exact duplicates safely:
   - If two files have identical SHA-256 hashes (for example, `Invoice.pdf` and `Invoice (1).pdf`), put the extra copy in a `Duplicates-To-Review/` holding folder rather than deleting it.
   - If two different files share a target filename, append `_YYYYMMDD` or `_2` instead of overwriting.
5. Present the complete move plan grouped by destination folder, including total file count, disk space per bucket, exact duplicates found, and a copy-paste rollback log path (`~/.cache/folder-organizer/moves-YYYY-MM-DD.csv`).
6. Wait for explicit user approval. Once approved, execute moves only (never `rm`), log every `old_path -> new_path` pair into the rollback CSV, and confirm zero files were overwritten or deleted.

## Guardrails & approval gate

- Never move, rename, or delete a single file before the user approves the proposed move plan.
- Moves only: never delete installers, duplicates, or screenshots automatically. If the user wants to reclaim disk space from old `.dmg`/`.exe` installers or verified duplicates, present that list as a separate second confirmation step.
- Never touch hidden dotfiles, system folders, `.git` repos, or application bundles.

## Output format

```markdown
# Move plan: ~/Downloads (114 items scanned)

Eligible to organize: 108 files (2.4 GB). Skipped: 6 items (2 active `.crdownload` files, 4 project folders left untouched).

## Proposed destinations
- `~/Documents/Sorted/Finance/2026-12/` -> 18 files (14 PDFs renamed from `download (N).pdf`, 4 bank CSVs)
- `~/Documents/Sorted/Contracts-and-Legal/` -> 5 files (signed NDAs and Q1 vendor SOWs)
- `~/Documents/Sorted/Presentations-and-Docs/` -> 21 files (slide decks, specs, Excel sheets)
- `~/Documents/Sorted/Media-and-Screenshots/2026-12/` -> 39 files (184 MB)
- `~/Documents/Sorted/Installers-and-Archives/` -> 16 files (1.9 GB - `.dmg` and `.zip` packages)
- `~/Documents/Sorted/Duplicates-To-Review/` -> 9 exact hash duplicates (0 deleted)

## Sample renames for opaque filenames
- `document (7).pdf` -> `Finance/2026-12/2026-12-03_Stripe_Invoice.pdf`
- `scan_019.pdf` -> `Contracts-and-Legal/2026-11-28_Acme_NDA_Signed.pdf`

**Approval needed:** Reply "move" to execute these 108 moves (every move is logged to `moves-2026-12-14.csv` for undo). Nothing will be deleted.
```
