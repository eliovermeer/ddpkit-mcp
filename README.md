# DDPKit

Remote Model Context Protocol (MCP) server for 10-digit EU TARIC, UK Trade Tariff, and US HTS code lookup and 2026 Delivered Duty Paid (DDP) landed-cost estimation inside ChatGPT, Claude, and MCP clients.

- **Remote MCP Endpoint**: https://ddpkit.online/mcp
- **Website**: https://ddpkit.online
- **Account & Credits**: https://ddpkit.online/account
- **Privacy Policy**: https://ddpkit.online/privacy
- **Terms of Service**: https://ddpkit.online/terms

## Coverage

- **European Union (EU 27)**: Live TARIC rates, 2026 EUR 3 low-value customs duty (`Regulation (EU) 2026/382`), EUR 2 Union handling fee (`Regulation (EU) 2026/2108`, excluded from VAT base), and member-state VAT rules across IOSS and non-IOSS DDP flows.
- **United Kingdom**: Live HMRC Trade Tariff duties, UK VAT rules, and GBP 135 low-value consignment thresholds.
- **United States**: Synced 2026 USITC HTSUS 10-digit schedule with Column 1 rates, Section 321 suspension handling, and Chapter 99 Section 301 / 232 surcharge flags.

## Connect via Streamable HTTP MCP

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

- `search_tariff_code` (no auth): Search 10-digit EU, UK, and US commodity codes from natural-language product descriptions.
- `calculate_ddp_cost` (no auth): Calculate single-SKU landed customs duty, handling fee, VAT, and effective tax burden.
- `batch_audit_skus` (OAuth `tariff:pro`): Audit multi-SKU product lists and generate a signed 24-hour CSV export.
- `compare_ddp_matrix` (OAuth `tariff:pro`): Compare landed costs across multiple destination and origin country pairs.
- `get_account_credits` (OAuth `tariff:pro`): Check available credit balance and recent ledger activity.

## Disclaimer

DDPKit provides informational tariff and landed-cost estimates only. Results are not Binding Tariff Information (BTI), UK Advance Tariff Rulings, US CBP binding rulings, or legal customs advice. Confirm final classifications and duty liabilities with a licensed customs broker or customs authority.
