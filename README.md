# DDPKit

[![DDPKit MCP connector](https://glama.ai/mcp/connectors/online.ddpkit/ddpkit/badges/score.svg)](https://glama.ai/mcp/connectors/online.ddpkit/ddpkit)

Free EU 27 TARIC, UK Trade Tariff, and US 2026 HTSUS 10-digit lookup and Delivered Duty Paid (DDP) landed-cost calculator — available both on the web (zero signup) and as a remote Streamable HTTP MCP server for ChatGPT, Claude Code, and Cursor.

- **Free Web Calculator**: https://ddpkit.online/calculator
- **Remote MCP Endpoint**: https://ddpkit.online/mcp
- **ChatGPT & MCP Setup Guide**: https://ddpkit.online/chatgpt-mcp
- **2026 EU, UK & US Tariff Rules**: https://ddpkit.online/2026-tariff-rules
- **Free SimplyDuty & Border.bot Alternative**: https://ddpkit.online/alternatives/free-simplyduty-borderbot-alternative
- **2026 欧盟小包 DDP 中文计算器**: https://ddpkit.online/zh/eu-2026-ddp-calculator
- **Official MCP Registry**: `online.ddpkit/ddpkit`
- **Glama Connector**: https://glama.ai/mcp/connectors/online.ddpkit/ddpkit
- **2026 Reference Datasets & Bilingual Guides**: https://github.com/eliovermeer/eu-uk-us-2026-ddp-tariff-reference

## Coverage (Rules Verified Dec 31, 2026)

- **European Union (EU 27 + XI)**: Live TARIC rates, 2026 EUR 3 low-value customs duty (`Regulation (EU) 2026/382`), EUR 2 Union handling fee (`Regulation (EU) 2026/2108` & `2026/2152`, included in Non-IOSS import VAT base under EU VAT Directive Art. 86(1)(b)), and active anti-dumping alerts across IOSS (€46.65 sample) and Non-IOSS DDP (€47.60 sample).
- **United Kingdom (GB)**: Live HMRC Trade Tariff duties, UK VAT rules, and GBP 135 low-value consignment thresholds.
- **United States (US)**: Synced 2026 USITC HTSUS 10-digit schedule with Column 1 rates, Section 321 suspension handling, and Chapter 99 Section 301 / `9903.01` / 232 surcharge flags.

## Agent Skill, Config & Live-Verified Test Vectors

- [`skills/ddpkit/SKILL.md`](./skills/ddpkit/SKILL.md) — Agent Skill workflow for calling `search_tariff_code`, `calculate_ddp_cost`, `batch_audit_skus`, `compare_ddp_matrix`, and `get_account_credits`.
- [`mcp_config.json`](./mcp_config.json) & [`glama.json`](./glama.json) — Remote Streamable HTTP client config and Glama maintainer metadata.
- [`test-vectors/ddp-2026-reference-test-vectors.json`](./test-vectors/ddp-2026-reference-test-vectors.json) — 14 deterministic EU, UK, and US test cases verified against `https://ddpkit.online/api/estimate`.
- Companion datasets & country tables: [`eliovermeer/eu-uk-us-2026-ddp-tariff-reference`](https://github.com/eliovermeer/eu-uk-us-2026-ddp-tariff-reference).
- `v1.1` Reference datasets (`eu-uk-us-2026-ddp-tariff-reference`): EU €150 category cliff across 10 SKUs (`eu-2026-150eur-cliff-by-category`), CN/VN/BD/IN/TR sourcing origin switching (`origin-switching-cn-vn-bd-in-tr-2026`), low-value anti-dumping cases (`eu-2026-trade-remedies-anti-dumping-low-value-cases`), B2C mixed-parcel vs. B2B warehouse break-even (`eu-2026-b2c-parcel-vs-b2b-warehouse-breakeven`), plus EN/ZH/DE guides.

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
