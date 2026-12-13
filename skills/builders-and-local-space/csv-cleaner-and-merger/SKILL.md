---
name: csv-cleaner-and-merger
description: Normalize messy multi-source CSV and Excel exports (encodings, dates, currencies, deduplication) into one clean UTF-8 CSV plus a verifiable diff report.
category: Builders & Local Space
apps: [Local Files, CSV, Excel]
approval_required: false
---

# CSV cleaner and merger

## When to use

Use this when combining exports from different systems (for example, Stripe payouts, bank statements, CRM contacts, and supplier spreadsheets) where one file uses semicolons and European decimal commas (`1.250,50`), another uses `MM/DD/YYYY`, and duplicate rows sneak in across overlapping export ranges.

Example prompt:
```text
Merge and clean all CSV and XLSX files in ./data/raw-leads-q4/ using email as the deduplication key, normalize dates to ISO YYYY-MM-DD, and write ./data/clean/leads-q4-merged.csv plus a diff report.
```

## Inputs & tools

- Two or more source `.csv`, `.tsv`, or `.xlsx` files in a local folder.
- Target schema (either stated in the prompt or in a local `schema.md` file): target column names, primary deduplication key (for example, `email` or `invoice_id`), and date/currency format rules.
- Local script execution (Python `csv`/`openpyxl`) to transform data deterministically rather than editing rows by hand.

## Workflow

1. Inspect every input file before writing a single output row:
   - Detect encoding (UTF-8, UTF-8 with BOM, Windows-1252 / Latin-1) and delimiter (`,`, `;`, `\t`).
   - Print the exact header row, row count, and 3 sample rows per file to map source columns onto the target schema. If a column mapping is ambiguous (for example, `Amount` vs `Net Amount`), stop and ask before merging.
2. Normalize fields deterministically in code:
   - Text: trim leading/trailing whitespace, collapse internal newlines inside CSV cells unless explicitly kept, preserve accents/UTF-8 characters cleanly.
   - Dates: parse explicit source format per file (never guess whether `04/05/2026` is April 5 or May 4; verify from rows where day > 12 or ask) and convert every date to ISO `YYYY-MM-DD`.
   - Money: separate currency code (`USD`, `EUR`, `SEK`) into its own `currency` column and convert numeric amounts into standard decimal format (`1250.50`) without currency symbols or thousands separators.
   - Emails/IDs: lowercase and trim emails; preserve leading zeros on postal codes, phone numbers, and invoice IDs (never let Excel cast `00412` into `412`).
3. Deduplicate on the chosen key using an explicit rule (default: keep the row with the latest `updated_at` timestamp, or fill blank fields from older rows without overwriting non-blank newer values). Log every merged duplicate into a separate `duplicates-removed.csv` file so nothing disappears silently.
4. Quarantine unparseable rows (bad date, missing primary key, broken column count) into `quarantine-rows.csv` with the exact source filename, line number, and failure reason.
5. Write the clean output as standard RFC 4180 UTF-8 CSV (`,` delimiter, `\n` line endings) alongside `merge-report.md`.

## Guardrails & approval gate

- Never modify, overwrite, or delete the original source files. Always write outputs into a separate clean directory.
- Row accounting must balance to the exact integer: `total_input_rows == clean_output_rows + duplicate_rows_collapsed + quarantined_rows`. If the sum does not match, fail the run and debug the script.
- Never silently drop rows with missing keys or corrupt dates; always write them to `quarantine-rows.csv`.

## Output format

```markdown
Merge complete: ./data/clean/leads-q4-merged.csv (UTF-8, RFC 4180)
Supporting files: ./data/clean/duplicates-removed.csv | ./data/clean/quarantine-rows.csv | ./data/clean/merge-report.md

Row accounting (verified):
- Input files: 3 (hubspot.csv: 1,420 | event-list.xlsx: 385 | web-export.csv: 612) -> 2,417 total rows
- Clean output rows: 2,104
- Duplicates collapsed (key: email): 298
- Quarantined rows: 15 (11 missing email, 4 unparseable date)
- Balance check: 2,104 + 298 + 15 = 2,417 (PASS)

Normalizations applied:
- web-export.csv decoded from Windows-1252, semicolon delimiter -> UTF-8 comma
- Dates standardized from DD.MM.YYYY and MM/DD/YYYY -> YYYY-MM-DD
```
