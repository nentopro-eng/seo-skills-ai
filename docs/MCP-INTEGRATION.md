# Model Context Protocol (MCP) Integration Guide

Connect SEO Skills AI to **Claude Code**, **Claude Desktop**, **OpenAI Codex / ChatGPT**, **xAI Grok Remote MCP**, **Cline**, **Roo Code**, or **Cursor** via `scripts/mcp_server.py` (MCP `2025-11-25`, zero runtime dependencies).

---

## 1. Local stdio Transport (Default)

Use `.mcp.json` or `config/cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "seoskillsai": {
      "command": "python",
      "args": ["scripts/mcp_server.py"],
      "env": {
        "PYTHONPATH": "."
      }
    }
  }
}
```

Do **not** add `autoApprove` for `seo_audit` or `seo_drift`. Those tools fetch the URL you pass and must stay behind the host agent's confirmation prompt.

---

## 2. Streamable HTTP Transport (`--http`)

For HTTP-capable MCP hosts (Claude, OpenAI Responses Remote MCP, Grok Remote MCP, or `mcp-gate --http`), start the built-in stdlib Streamable HTTP server:

```bash
python scripts/mcp_server.py --http --host 127.0.0.1 --port 8765
# Or via the CLI wrapper:
npx @seoskillsai/cli mcp --http --port 8765
```

Endpoints:
- `POST /mcp` — JSON-RPC 2.0 (`initialize` returns `Mcp-Session-Id`; notifications return `202 Accepted`; supports stateful sessions and stateless requests).
- `DELETE /mcp` — Closes an active `Mcp-Session-Id` (`204 No Content`).
- `GET /healthz` — Read-only status probe returning server metadata, negotiated protocol version, and tool count.

Security defaults:
- Binds strictly to loopback (`127.0.0.1`, `localhost`, `::1`). Non-loopback binding is refused unless `--allow-non-loopback` is explicitly supplied.
- Rejects non-loopback `Host` headers (DNS-rebinding defense) and non-loopback browser `Origin` headers (override via `SEOSKILLS_MCP_ALLOWED_ORIGINS`).
- Caps JSON-RPC request bodies at 1 MiB (`413 Payload Too Large`).
- For remote cloud MCP clients, terminate TLS and authentication at a reverse proxy or tunnel in front of `127.0.0.1:8765`.

---

## 3. Available MCP Tools & Annotations

All five tools advertise explicit MCP `2025-11-25` annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) and never apply repository code patches:

| Tool Name | Parameters | `readOnlyHint` | `openWorldHint` | Description |
| :--- | :--- | :---: | :---: | :--- |
| `seo_audit` | `url: string` (required) | `true` | `true` | Full-site audit. URL must pass `scripts/url_safety.py`. |
| `seo_schema` | `schema_json: string` (required) | `true` | `false` | Validate Schema.org JSON-LD locally. No network, no file writes. |
| `seo_drift` | `url: string` (required) | `false` | `true` | Compare live URL to the local SQLite baseline. URL must pass `scripts/url_safety.py`. |
| `seo_gsc` | `site_url: string` (required), `filter?: string` | `true` | `true` | Google Search Console Search Analytics. Returns `UNAVAILABLE` without local OAuth file. |
| `seo_ga4` | `property_id?: string` | `true` | `true` | GA4 organic-search sessions. Returns `UNAVAILABLE` without local OAuth + `ga4_property_id`. |

Every tool sets `destructiveHint: false`. The server implements `initialize` (with protocol version negotiation for `2025-11-25` down to `2024-11-05`), `notifications/initialized`, `ping`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, and `prompts/get`.

---

## 4. MCP Resources & Prompts (Zero Tool Bloat)

Without adding any extra tool tokens to the 5-tool (`~483`-token) budget, `scripts/mcp_server.py` also exposes:

- **27 Read-Only Skill Resources (`resources/list`, `resources/read`):** URI scheme `seoskills://skills/<name>` serving `skills/<name>/SKILL.md` as `text/markdown` (validated against `^[a-z0-9][a-z0-9-]{0,63}$` and strictly confined inside `skills/`).
- **4 Structured Prompts (`prompts/list`, `prompts/get`):**
  - `seo_full_audit` (`url`, required) — full technical, E-E-A-T, schema, and GEO audit workflow.
  - `seo_schema_review` (`schema_json`, required) — 2026 Schema.org `@graph` validation.
  - `seo_geo_citability` (`url`, required) — 130–170 word passage citability and AI search readiness review.
  - `seo_llms_txt` (`url`, required) — `llms.txt` / `llms-full.txt` and AI crawler policy review.

---

## 5. CI-Ready Audit Output (`scripts/full_audit.py`)

```bash
python scripts/full_audit.py https://example.com --format markdown --fail-below 70
python scripts/full_audit.py https://example.com --format sarif --fail-below 70 --out audit.sarif
```

`--out` writes stay inside `SEOSKILLS_OUT_DIR` / cwd (`scripts/path_safety.py`). Exit code `2` is returned when `status != "SUCCESS"` or `health_score < --fail-below`.

### GitHub Actions SARIF Upload Recipe

```yaml
name: SEO Audit

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  audit:
    name: Run SEO Audit & Upload SARIF
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Run SEO Full Audit SARIF
        run: |
          python scripts/full_audit.py https://example.com --format sarif --fail-below 50 --out audit.sarif

      - name: Upload SARIF report
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: audit.sarif
```

---

## 6. Provider-Specific Guides

- **Anthropic Claude & Claude Code:** [docs/CLAUDE.md](./CLAUDE.md)
- **OpenAI Codex & ChatGPT:** [docs/OPENAI.md](./OPENAI.md)
- **xAI Grok:** [docs/GROK.md](./GROK.md)
