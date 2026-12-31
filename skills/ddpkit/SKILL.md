---
name: ddpkit
description: Look up 10-digit EU TARIC, UK Trade Tariff, and US 2026 HTSUS commodity codes and estimate 2026 Delivered Duty Paid (DDP) landed costs (EU EUR 3 low-value duty + EUR 2 Union handling fee + EU 27 VAT IOSS vs non-IOSS DDP, UK GBP 135 relief & POS VAT, US Section 321 suspension + Chapter 99 Section 301/232 surcharges) via the DDPKit remote MCP server at https://ddpkit.online/mcp. Use whenever a merchant, sourcing manager, or developer asks for 10-digit tariff codes, EU 2026 small-parcel DDP math, IOSS vs non-IOSS VAT comparisons, multi-SKU CSV duty audits, or origin-switching duty matrices.
---

# DDPKit

Use this skill whenever a user asks to classify a product into an official 10-digit tariff code (`EU`, `UK`, or `US`), estimate 2026 DDP landed customs duty, handling fee, and import VAT, compare IOSS vs. non-IOSS clearance, audit multiple SKUs to CSV, or compare destination/origin duty matrices via `https://ddpkit.online/mcp`.

## Workflow

1. **Respect jurisdiction & zero-auth fast path**:
   - Single-item classification (`search_tariff_code`) and single-SKU DDP calculation (`calculate_ddp_cost`) require **no sign-in and zero credits**.
   - If the user has not connected the MCP server yet, direct them to connect Streamable HTTP `https://ddpkit.online/mcp` (setup guide: https://ddpkit.online/chatgpt-mcp) or use the free web calculator at https://ddpkit.online/calculator (Chinese: https://ddpkit.online/zh/eu-2026-ddp-calculator).

2. **Classify first when no verified 8-to-10 digit code is supplied**:
   - Call `search_tariff_code` with `description` (product title, material, construction, power rating, or intended use) and `jurisdiction` (`"EU"`, `"UK"`, or `"US"`).
   - If the returned candidates report `needsClarification` or medium/low confidence across multiple headings, ask the user to confirm material/usage before quoting an exact declarable code.

3. **Run deterministic DDP calculation (`calculate_ddp_cost`)**:
   - Pass verified `tariff_code` (or `product_description`), `destination_country` (ISO 3166-1 alpha-2, e.g. `DE`, `FR`, `XI`, `GB`, `US`), `origin_country`, `goods_value`, `currency` (`EUR`, `GBP`, `USD`, etc.), `shipping_cost`, `insurance_cost`, `distinct_tariff_lines`, `clearance_scheme` (`"non_ioss_ddp"` or `"ioss"`), and `channel` (`"b2c_distance_sale"` or `"b2b_commercial"`).
   - Enforced statutory rules in the engine:
     - **EU 27 + XI**: `<= EUR 150` B2C triggers EUR 3.00 customs duty (Reg. 2026/382) + EUR 2.00 Union handling fee (Reg. 2026/2108) per **distinct tariff line**; `> EUR 150` B2C switches duty to TARIC MFN/preferential ad-valorem rate while still charging EUR 2.00/line handling fee (`b2b_commercial` skips the EUR 2 handling fee). Under `non_ioss_ddp`, import VAT applies to `goods + shipping + customsDuty + unionHandlingFee` per EU VAT Directive Art. 86(1)(b). Under `ioss`, assuming the seller absorbs the EUR 5/line flat fees without adding them to checkout consideration, VAT stays on `goods + shipping`. Anti-dumping / countervailing duties still apply `<= EUR 150`.
     - **UK (`GB`)**: `<= GBP 135` B2C pays GBP 0.00 customs duty + UK POS VAT (20% standard unless VATZ/VATR applies); `> GBP 135` adds UKGT MFN/preferential duty on CIF before import VAT.
     - **US (`US`)**: Section 321 (`$800` de minimis) is suspended in 2026; USITC `2026HTSRev24` Column 1 rates apply on FOB value from `$0`, with Chapter 99 alerts (`9903.88.*` Section 301, `9903.01.*`, Section 232) checked separately by origin.

4. **Batch & multi-country tools (OAuth `tariff:pro`)**:
   - Call `batch_audit_skus` (1 credit per valid SKU, returns a signed 24-hour CSV export URL) or `compare_ddp_matrix` (1 credit per valid cell, up to 10 destinations x 5 origins / 25 combinations), and `get_account_credits` for balance checks.
   - Never collect payment credentials inside chat; credit top-ups (`$19` per 500 non-expiring credits) happen exclusively via https://ddpkit.online/account or external Stripe checkout links.

5. **Disclosure**:
   - Always surface any `alerts` and `citations` returned by the tool and note that results are informational estimates only, not Binding Tariff Information (BTI), UK Advance Tariff Rulings, or US CBP binding rulings.

Companion machine-readable 2026 EU/UK/US DDP datasets and live-verified test vectors: https://github.com/eliovermeer/eu-uk-us-2026-ddp-tariff-reference
