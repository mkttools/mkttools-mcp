# mkttools MCP Server

Official read-only remote Model Context Protocol (MCP) server for [mkttools.com](https://mkttools.com/), giving AI assistants structured access to Year-1 marketing software pricing, mandatory onboarding fees, seat multipliers, SAML 2.0 SSO paywalls, SOC 2 Type II status, and head-to-head comparisons across 41 MarTech platforms.

- **Remote Streamable HTTP Endpoint:** `https://mkttools.com/api/mcp`
- **Official MCP Registry ID:** `com.mkttools/mkttools` ([registry listing](https://registry.modelcontextprotocol.io/v0/servers?search=mkttools))
- **Glama Connector:** [com.mkttools/mkttools](https://glama.ai/mcp/connectors/com.mkttools/mkttools)
- **Authentication:** None required (100% public, stateless, read-only)
- **OpenAPI 3.1 Spec:** `https://mkttools.com/openapi.json`
- **Open Dataset Downloads:** [CSV Pricing Index](https://mkttools.com/api/v1/pricing-index.csv) | [JSON Catalog](https://mkttools.com/api/v1/tools.json) | [2026 Pricing & SAML SSO Study](https://mkttools.com/research/martech-pricing-index-2026/)

## Available Read-Only Tools (5)

| Tool | Title | Description |
| :--- | :--- | :--- |
| `search_marketing_tools` | Search Marketing Software Catalog | Search 41 tools by keyword, alias (`ga4`, `pardot`, `ghl`, `aeo`), sub-category, buyer segment, SAML SSO policy, billing model, category, or Year-1 USD budget. |
| `get_year1_cost` | Calculate First-Year Software Cost | Calculate an itemized Year-1 invoice in USD by tool slug, optional tier ID, and additional seat count (including mandatory onboarding fees). |
| `compare_tools` | Compare Two Marketing Tools | Compare default tiers, SAML SSO and SOC 2 terms, 6-row scorecards, buyer fit, and Year-1 scaling scenarios for two tool slugs. |
| `list_contract_traps` | List Software Plan Limits and Fees | List documented onboarding charges, usage overages, seat caps, branding fees, and renewal lock-in clauses by tool, category, or keyword. |
| `list_best_of_guides` | List Marketing Tool Buying Guides | List compact buying guide summaries across 17 curated guides, filter by category, or pass a slug to retrieve full picks and capability matrices. |

All five tools declare `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

## Quick Setup

### Claude (Web & Desktop Custom Connector)
1. Open **Settings** -> **Connectors** -> **Add custom connector**.
2. Set the server URL to `https://mkttools.com/api/mcp` with no authentication.

### ChatGPT (Apps & Connectors)
1. Open **Settings** -> **Apps & Connectors** -> **Create custom connector**.
2. Set the MCP server URL to `https://mkttools.com/api/mcp` with no authentication.

### Cursor, Cline, VS Code & Claude Code (`mcp.json`)
```json
{
  "mcpServers": {
    "mkttools": {
      "type": "http",
      "url": "https://mkttools.com/api/mcp"
    }
  }
}
```

### Quick Test via `curl`
```bash
curl https://mkttools.com/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Example Prompts
- *"Compare HubSpot Marketing Hub and Salesforce Account Engagement on Year-1 costs for 5 seats, including onboarding fees and SAML SSO."*
- *"Which marketing automation tools include SAML 2.0 SSO without upgrading to Enterprise?"*
- *"Compare Otterly.AI and Peec AI pricing and model caps for 150 daily AI search prompts."*
- *"Calculate the Year-1 bill for Klaviyo vs. Omnisend and list their biggest billing traps."*

## Documentation & Policies
- Documentation: https://mkttools.com/mcp/
- Server Card: https://mkttools.com/.well-known/mcp/server-card.json
- Privacy Policy: https://mkttools.com/privacy/
- Terms of Use: https://mkttools.com/terms/

## License
MIT License for configuration and documentation files. Open dataset licensed under CC BY 4.0 with attribution to mkttools.com.
