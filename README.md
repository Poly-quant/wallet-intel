# wallet-intel — Polymarket Wallet Intelligence CLI

> Analyze any Polymarket wallet. Decode their strategy archetype. Get honest copy-viability scoring at your bankroll.

![MIT License](https://img.shields.io/badge/license-MIT-green.svg)
![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)
![Status: Stable](https://img.shields.io/badge/status-stable-brightgreen.svg)

Built from 3 weeks of reverse-engineering the Polymarket top leaderboard. All data sources are public (Polymarket Gamma API + data-api + CLOB).

## Example

```bash
$ python wallet_intel.py 0x63ce342161250d705dc0b16df89036c8e5f9ba9a
```

```
========================================================================
POLYMARKET WALLET INTELLIGENCE — 0x63ce342...
Proxy: 0x63ce342161250d705dc0b16df89036c8e5f9ba9a
Profile: https://polymarket.com/profile/0x63ce342161250d705dc0b16df89036c8e5f9ba9a
========================================================================

LIFETIME PNL
     all: $ +2,382,780.64
   month: $         +0.00
    week: $         +0.00
     day: $         +0.00
  open position mark-to-market: $0.00

STRATEGY CLASSIFICATION (from last 500 trades)
  Archetype:          HFT MARKET MAKER
  Reasoning:          776 fills/hr at $27 median, 100% BUY = accumulator/MM
  Fills/hour:         776.0
  Median size:        $27.00
  Sell/Buy ratio:     7.6% SELLs
  Mid-price entries:  78.0% (0.30-0.70)
  Top category:       crypto

COPY-TRADE VIABILITY AT $500 RETAIL BANKROLL
  Verdict:    SKIP
  Score:      20/100
  Reasons:
    ✓ lifetime PnL +$2,382,780 — real track record
    ✗ wallet DORMANT (open value $0) — strategy not live
    ✗ MM strategy: edge = spread + rebates, NOT transferable to copiers
```

## Installation

```bash
git clone https://github.com/Poly-quant/wallet-intel
cd wallet-intel
# No dependencies besides Python 3.10+ standard library
python wallet_intel.py --help
```

## Usage

```bash
# By full proxy address
python wallet_intel.py 0x63ce342161250d705dc0b16df89036c8e5f9ba9a

# By known nickname (14 profiled wallets pre-loaded)
python wallet_intel.py kch123
python wallet_intel.py swisstony
python wallet_intel.py theo4

# List known nicknames
python wallet_intel.py
```

## What it does

For any Polymarket wallet, this tool:

1. **Pulls lifetime PnL** via `data-api.polymarket.com/profit?user=<proxy>&window={all,month,week,day}`
2. **Pulls current open-position value** via `data-api.polymarket.com/value?user=<proxy>`
3. **Samples last 500 fills** via `data-api.polymarket.com/trades?user=<proxy>&limit=500`
4. **Classifies strategy archetype** heuristically:
   - `HFT MARKET MAKER` — >100 fills/hr, small median size, 100% BUY
   - `PATIENT DIRECTIONAL` — <10 fills/hr, large median size, hold-to-resolution
   - `CRYPTO SCALPER / LATENCY-ARB` — >15% SELL rate on crypto
   - `MARKET MAKER (both-sides)` — many fills per market
   - `DIRECTIONAL TRADER` — mixed pattern
5. **Scores copy-trade viability** at $500 bankroll (0-100 scale) with specific reasons.

## What it doesn't do (yet)

- No on-chain event log analysis (only the Polymarket-indexed data-api)
- No settlement reconstruction from winning-side redemptions
- No historical tail-magnitude distribution
- No cohort-correlation (who trades with whom)
- No real-time alerts

These are in the paid research tier — see `qualifierpm.substack.com`.

## Known wallet dossiers (pre-profiled)

- `0x8dxd` — $2.38M lifetime, crypto MM, currently dormant
- `kch123` — $11M lifetime, patient NHL/NBA directional, live
- `swisstony` — $6M lifetime, HFT soccer MM, live
- `theo4` — $22M lifetime, 2024 election whale cluster, dormant
- `fredi9999` — $16M lifetime, same cluster as theo4, dormant
- `majorexploiter` — $2.4M lifetime, pre-match soccer directional, dormant
- `rep_trump` — $7M lifetime, 2024 election, dormant

Full dossiers in the Substack: [qualifierpm.substack.com](https://qualifierpm.substack.com)

## Philosophy

Every Polymarket "how to make money" guide tells you to copy the headline wallets. My read-only simulation proved that copying them at equal $10 sizing has negative expected value. This tool exists to make the opposite case — that **you can't just copy**, and here's the data showing why.

If you're about to deploy capital on a Polymarket strategy, run this tool against your target wallet first. If the viability score is SKIP, believe it.

## License

MIT. Use, modify, sell, do whatever. If you build something on top, a credit/backlink is appreciated but not required.

## Credits

Built by Qualifier PM ([@PmFirear](https://x.com/PmFirear)) as part of the Qualifier PM research series.

If the tool is useful, subscribe to the Substack at [qualifierpm.substack.com](https://qualifierpm.substack.com) — $15/mo for the full research or free newsletter for highlights.

## Contributing

PRs welcome for:
- Additional strategy archetypes (e.g., copy-trade detection via entry-correlation)
- More data source integrations (on-chain settlement, Dune dashboards)
- Multi-wallet cohort analysis
- Time-series classification (identify regime changes)

Open an issue before submitting a big PR.

## Data source reliability

All APIs used are public and rate-limit-friendly:
- Gamma API: `https://gamma-api.polymarket.com` — no auth, ~10 req/s soft limit
- Data API: `https://data-api.polymarket.com` — no auth, rate-limited per IP
- CLOB API: `https://clob.polymarket.com` — no auth required for public market state

If you hit rate limits, add delays between requests (the tool uses 0.1s by default).
