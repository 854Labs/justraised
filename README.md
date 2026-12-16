# JustRaised MCP Plugin & Agent Skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-854labs-justraised-0bf1fd03/badge.svg)](https://www.tensorblock.co/mcp/servers/github-854labs-justraised-0bf1fd03)

**JustRaised** provides a hosted Streamable HTTP Model Context Protocol (MCP) server (`https://justraisedfunding.com/mcp`) connecting AI coding assistants and agents directly to 4,500+ freshly funded startups, 1,310+ unannounced SEC EDGAR Form D quiet raises, 24 live primary-source buying triggers, Client-VC warm-proof ICP matching, and VC dry powder filings across **12 MCP tools**, **4 prompts**, and **2 resources**.

This public repository contains plugin manifests and reusable agent skills for **Claude Code**, **Claude**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, **Kiro**, **Kilo Code**, and **Grok Build**. The hosted JustRaised backend and database remain proprietary at [justraisedfunding.com](https://justraisedfunding.com).

## Authentication & Pricing

- **Zero-Key OAuth 2.1 (Recommended):** PKCE S256 + RFC 9728/8414 discovery + Dynamic Client Registration — sign in with one click, no manual API key copy-paste.
- **API Key Header (CI / Headless Agents):** Pass `Authorization: Bearer YOUR_JUSTRAISED_API_KEY` or `X-API-Key`.
- **Free Tier:** 1,000 API/MCP requests/month (read-only access to funded startups, SEC Form D raises, buying triggers, zero-credit contact search, people dossiers, and VC dry powder). Paid plans start at $79/month for higher quotas and verified work email unlocks. See [justraisedfunding.com/pricing](https://justraisedfunding.com/pricing).

## Quick Install

### Claude Code
```bash
claude mcp add --transport http justraised https://justraisedfunding.com/mcp
```
Or add this repository as a Claude Code plugin marketplace to get both the MCP server and all 3 workflow skills:
```bash
/plugin marketplace add 854Labs/justraised
/plugin install justraised@854labs-justraised
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "justraised": {
      "url": "https://justraisedfunding.com/mcp"
    }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/854Labs/justraised
```

### Manual Bearer Key (Headless / CI / n8n)
```json
{
  "mcpServers": {
    "justraised": {
      "url": "https://justraisedfunding.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_JUSTRAISED_API_KEY"
      }
    }
  }
}
```

## Exposed MCP Tools (12)

| Tool | Access | Description |
|---|---|---|
| `search_funded_startups` | Read-only | Filter 4,500+ funded startups by stage, raise size, country, quiet SEC Form D, still-raising, active hiring, YC batch, or outsource tag |
| `get_buying_triggers` | Read-only | Chronological stream of 24 primary-source buying triggers across Companies, People/Exec Moves, and VC Firms |
| `get_company_intel` | Read-only | Full startup briefing: SEC Form D filings, funding rounds, investors, ATS jobs, tech stack, DNS/DMARC/Lighthouse hygiene, leadership |
| `match_icp` | Read-only | Rank funded startups matching your website or offer, with Client-VC warm-proof overlap from up to 5 existing client domains |
| `search_company_contacts` | Read-only (0 credits) | Department and role contact discovery at a specific funded startup (names, titles, seniority, LinkedIn) |
| `unlock_decision_maker_contact` | Paid / Credits | Verify and unlock a decision-maker's work email on demand (requires `mcp:contacts` scope and user confirmation) |
| `get_account_status` | Read-only | Inspect plan tier, remaining monthly API quota, credit balance, and enabled OAuth scopes |
| `search_people_and_execs` | Read-only | Search founders, C-suite, and department heads across funded startups by department, role, or executive moves |
| `get_person_dossier` | Read-only | Founder/executive dossier: SEC Form D affiliations, verified socials, podcast/YouTube/HN/USPTO appearances, career moves |
| `search_vc_firms` | Read-only | Search VC firms by stage, sector, geography, Form ADV assets, deployment velocity, and fresh dry powder |
| `get_vc_portfolio_intel` | Read-only | VC firm dossier: deployment velocity heat map, Form ADV/Form D filings, partners, portfolio hiring signals, recent deals |
| `get_vc_dry_powder` | Read-only | Track fresh SEC Form D venture capital fund filings (`vc_funds`) with newly raised capital ready to deploy |

## Included Agent Skills (3)

- **`justraised-funding-signals`** — Query SEC Form D quiet raises, filter 24 live buying triggers, and assemble primary-source startup dossiers.
- **`justraised-icp-outreach`** — Run Client-VC warm-proof ICP matching, zero-credit department contact search, and confirmation-gated email unlocks.
- **`justraised-vc-dry-powder`** — Track newly raised VC funds via SEC Form D filings, analyze deployment velocity, and inspect portfolio triggers.

## Documentation, Privacy & Support

- **Developer Docs:** [https://justraisedfunding.com/developers](https://justraisedfunding.com/developers)
- **OpenAPI 3.1 Spec:** [https://justraisedfunding.com/api/v1/openapi.json](https://justraisedfunding.com/api/v1/openapi.json)
- **Privacy Policy:** [https://justraisedfunding.com/privacy](https://justraisedfunding.com/privacy)
- **Terms of Service:** [https://justraisedfunding.com/terms](https://justraisedfunding.com/terms)
- **Support:** [jrf@starterbuild.com](mailto:jrf@starterbuild.com)
- **LinkedIn:** [linkedin.com/company/just-raised-funding](https://www.linkedin.com/company/just-raised-funding)

## License

Plugin manifests and skills in this repository are licensed under the [MIT License](LICENSE). The hosted JustRaised platform, API, and compiled dataset are proprietary and governed by the [JustRaised Terms of Service](https://justraisedfunding.com/terms).
