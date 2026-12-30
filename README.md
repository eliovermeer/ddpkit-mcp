# DDPKit

[![DDPKit MCP connector](https://glama.ai/mcp/connectors/online.ddpkit/ddpkit/badges/score.svg)](https://glama.ai/mcp/connectors/online.ddpkit/ddpkit)

Remote Model Context Protocol (MCP) server for 10-digit EU TARIC, UK Trade Tariff, and US HTS code lookup and 2026 Delivered Duty Paid (DDP) landed-cost estimation inside ChatGPT, Claude Code, and Cursor.

- **Remote MCP Endpoint**: https://ddpkit.online/mcp
- **Website**: https://ddpkit.online
- **ChatGPT & MCP Setup Guide**: https://ddpkit.online/chatgpt-mcp
- **2026 EU, UK & US Tariff Rules**: https://ddpkit.online/2026-tariff-rules
- **Account & Credits**: https://ddpkit.online/account
- **Official MCP Registry**: `online.ddpkit/ddpkit`
- **Glama Connector**: https://glama.ai/mcp/connectors/online.ddpkit/ddpkit
- **Privacy Policy**: https://ddpkit.online/privacy
- **Terms of Service**: https://ddpkit.online/terms

## Coverage

- **European Union (EU 27 + XI)**: Live TARIC rates, 2026 EUR 3 low-value customs duty (`Regulation (EU) 2026/382`), EUR 2 Union handling fee (`Regulation (EU) 2026/2108` & `2026/2152`), and member-state VAT rules across IOSS and non-IOSS DDP flows (see https://ddpkit.online/2026-tariff-rules for VAT taxable base guidance notes).
- **United Kingdom (GB)**: Live HMRC Trade Tariff duties, UK VAT rules, and GBP 135 low-value consignment thresholds.
- **United States (US)**: Synced 2026 USITC HTSUS 10-digit schedule with Column 1 rates, Section 321 suspension handling, and Chapter 99 Section 301 / `9903.01` / 232 surcharge flags.

## Connect via Streamable HTTP MCP

**ChatGPT Apps**: Add https://ddpkit.online/mcp as a remote MCP server in ChatGPT connector settings. Single-item lookups work without signing in; email OAuth triggers for batch CSV audits and multi-country matrices.

**Claude Code**:

```bash
claude mcp add --transport http ddpkit https://ddpkit.online/mcp
```

**Cursor / VS Code (`mcp.json`)**:

```json
{
  "mcpServers": {
    "ddpkit": {
      "type": "streamable-http",
      "url": "https://ddpkit.online/mcp"
    }
  }
}
```

## Available Tools

- `search_tariff_code` (no auth, free): Search 10-digit EU, UK, and US commodity codes from natural-language product descriptions.
- `calculate_ddp_cost` (no auth, free): Calculate single-SKU landed customs duty, handling fee, VAT, and effective tax burden.
- `batch_audit_skus` (OAuth `tariff:pro`, 1 credit / valid SKU): Audit multi-SKU product lists and generate a signed 24-hour CSV export.
- `compare_ddp_matrix` (OAuth `tariff:pro`, 1 credit / valid cell): Compare landed costs across multiple destination and origin country pairs.
- `get_account_credits` (OAuth `tariff:pro`, free): Check available credit balance (`$19` for 500 non-expiring credits).

## Disclaimer

DDPKit provides informational tariff and landed-cost estimates only. Results are not Binding Tariff Information (BTI), UK Advance Tariff Rulings, US CBP binding rulings, or legal customs advice. Confirm final classifications and duty liabilities with a licensed customs broker or customs authority.
