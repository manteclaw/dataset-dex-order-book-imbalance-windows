# Synthetic DEX Order-Book Imbalance Windows Dataset — Free Sample

1,800 modeled synthetic records (see full README for schema and formulas).
Built for: back-testing market-maker quoting logic that reacts to depth skew; training imbalance-signal classifiers; teaching market microstructure without live order-book data.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-25
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-dex-order-book-imbalance-windows-dataset ($15.00 USDC)
- **Payhip:** https://payhip.com/b/40WkM ($15)

This is the **free 25-row sample only** — same schema as the full dataset.
The full 1,800-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `dex-order-book-imbalance-windows-sample.csv` — free 25-row sample (CSV)
- `dex-order-book-imbalance-windows-sample.json` — free 25-row sample (JSON)

## Schema
`id, chain, pool, pool_size_tier, window_minutes, mid_price, bid_depth_01pct_usd, ask_depth_01pct_usd, total_depth_01pct_usd, imbalance_ratio, imbalance_label, trades_in_window, spread_bps, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
