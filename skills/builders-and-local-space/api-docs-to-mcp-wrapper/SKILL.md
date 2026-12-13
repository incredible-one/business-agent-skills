---
name: api-docs-to-mcp-wrapper
description: Read an OpenAPI spec or REST API reference and scaffold a minimal, safe local MCP tool server specification, schema manifest, and security checklist.
category: Builders & Local Space
apps: [Local Files, Markdown, Browser, Git, MCP]
approval_required: false
---

# API docs to MCP wrapper

## When to use

Use this skill when your company relies on an internal service, ERP, or niche SaaS that is not yet in your connected app catalog, and you want to expose a small, well-scoped set of Model Context Protocol (MCP) tools to your local agents without wrapping 200 noisy endpoints blindly.

Example prompt:
```text
Read ./docs/fortnox-openapi.yaml and scaffold a minimal local MCP server spec + TypeScript starter in ./mcp-servers/fortnox-mcp/ covering only read-only invoices, customers, and draft invoice creation.
```

## Inputs & tools

- API documentation source: local OpenAPI 3.x / Swagger JSON or YAML file, or public REST API reference URLs.
- Narrow list of business workflows to support (aim for 3 to 8 concrete tools, never a 1-to-1 dump of every REST route).
- Target runtime preference (default: local stdio MCP server in TypeScript or Python) and output directory.

## Workflow

1. Read the API spec and extract authentication rules (Bearer token, OAuth2 refresh flow, API key header, tenant header), base URL, pagination style (cursor vs offset), rate limits (for example, `429 Retry-After`), and error payload shape.
2. Design a tight tool surface (3 to 8 tools max) separated cleanly by risk:
   - Read tools (`list_*`, `get_*`, `search_*`): safe, idempotent, paginated with sensible default limits (for example, `limit=25`, max `100`) so an agent never blows context on a 50,000-row response.
   - Write/mutate tools (`create_draft_*`, `update_*`): strictly scoped, require explicit input validation, and carry a clear `dry_run` flag or draft-only constraint wherever the upstream API supports drafts. Never expose destructive `delete_*` or `send_payment` endpoints unless explicitly requested.
3. For each tool, write a strict JSON Schema (`inputSchema`) with explicit types, enums, ISO date formats, required fields, and short plain descriptions (no bloated nested objects that confuse tool callers).
4. Scaffold four clean files in `<output-dir>/`:
   - `SPEC.md`: exact endpoints wrapped, auth environment variables needed (never hardcoded), rate-limit handling, and which tools require human approval in the host client.
   - `tools.manifest.json`: machine-readable tool names, descriptions, JSON input schemas, and `readOnlyHint` / `destructiveHint` annotations.
   - Minimal server entrypoint (`src/index.ts` or `server.py`) implementing stdio MCP transport, strict env-var check on startup, exact HTTP error surfacing (status + upstream message, never silent catches), and structured logging to `stderr` (never `stdout`, which corrupts stdio JSON-RPC framing).
   - `CHECKLIST.md`: smoke test commands against a sandbox/test account before connecting production credentials.

## Guardrails & approval gate

- This skill scaffolds local files only. Never read live production API keys, never register the MCP server into global agent configs automatically, and never run write calls against a live production API without human approval.
- Never write logs to `stdout` in a stdio MCP server; `stdout` is strictly reserved for JSON-RPC messages.
- Verify every endpoint path, HTTP method, and required header directly against the provided spec; mark any undocumented field as `VERIFY_IN_SANDBOX`.

## Output format

```markdown
MCP wrapper scaffolded at: ./mcp-servers/fortnox-mcp/
Files written: SPEC.md, tools.manifest.json, src/index.ts, package.json, CHECKLIST.md

Tool surface (4 tools):
- fortnox_list_invoices (readOnlyHint: true) -> GET /3/invoices (default limit 25)
- fortnox_get_invoice (readOnlyHint: true) -> GET /3/invoices/{DocumentNumber}
- fortnox_search_customers (readOnlyHint: true) -> GET /3/customers
- fortnox_create_draft_invoice (readOnlyHint: false, approval required) -> POST /3/invoices (draft only, never posts/books)

Required env vars (add to local secrets, never commit):
- FORTNOX_ACCESS_TOKEN
- FORTNOX_CLIENT_SECRET

Next step: run the read-only sandbox check in CHECKLIST.md before wiring into your local MCP settings.
```
