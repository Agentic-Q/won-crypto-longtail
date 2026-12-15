# Won Crypto — Solana Long-Tail Survival Radar

A new, clearly separate feature of **Won Crypto**, built during the
**Long Tail Hackathon (CoinGecko × Superteam Earn)** window for the
*Analytics, Data & Media* track.

- Won Crypto (the original airdrop / bounty / meme-curation dashboard) was
  built on **12 December 2026**, inside the hackathon window (from 1 Dec).
- This **Solana Long-Tail Survival Radar** feature is new work built on
  **14 December 2026**, specifically for this hackathon, and is separate from
  the original dashboard's feeds.

## What it does

1. **New & trending Solana pools feed** — snapshot + cache design: data is
   fetched on open / manual refresh and labelled with its snapshot time,
   instead of polling per visitor (friendly to free Demo-key limits).
2. **Survival score (our own heuristic)** — clearly labelled as a Won Crypto
   heuristic, *not* a CoinGecko field. Inputs are shown on every card:
   liquidity, volume/liquidity ratio, pool age, and buy/sell activity.
   No fake precision.
3. **Token/pool detail + OHLCV chart** — click a card for pool address,
   price, FDV, and a 48-hour hourly OHLCV chart.
4. **Indonesian daily recap generator** — one-click copyable recap text
   (top survival scores, low-score warnings) for sharing. This media angle
   is the differentiator: long-tail Solana analytics in Bahasa Indonesia.

## How CoinGecko API is used

Core data comes from CoinGecko's onchain endpoints (plan "All", so a free
Demo key suffices):

- `GET /api/v3/onchain/networks/solana/trending_pools`
- `GET /api/v3/onchain/networks/solana/new_pools`
- `GET /api/v3/onchain/networks/solana/pools/{address}/ohlcv/hour`

The Demo key is sent as the `x-cg-demo-api-key` header. **No API key is
committed to this repo.** In this standalone demo the visitor may paste their
own Demo key; it is stored only in their browser's `localStorage`. For a
server deployment, read it from an environment variable instead — see
`.env.example`.

If no key is configured, the demo falls back to the public GeckoTerminal API
(CoinGecko's onchain data family) and labels that fallback honestly in the UI,
so the demo always shows real data with a visible source + timestamp.

Deliberately **not** used (Analyst+ only): megafilter, top holders, wallet
PnL/balances/trades.

Attribution: "Data: CoinGecko API" is shown in the UI and in generated recaps.

## How Solana is used

All pools, prices, liquidity, volume, transactions, and OHLCV data are for
Solana pools (`networks/solana`). The product is a screening/curation tool for
Solana's long-tail token launches: which new pools look like they might
survive, and which look fragile.

## Screenshots

![Trending Solana pools with survival scores](screenshots/feed.jpg)
![Pool detail with 48h OHLCV chart](screenshots/detail-ohlcv.jpg)
![Indonesian daily recap generator](screenshots/recap.jpg)

## Run it

Static site, no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or deploy the folder to any static host (e.g. GitHub Pages).

## Disclaimer

The survival score is a heuristic for curation, not financial advice.
Always verify at the source before acting.
