# JPMD on Base: The Opportunity Cost

> JPMorgan shipped a *permissioned* token (JPMD) onto a *permissionless* chain (Base) — leaving it at ~0% of an estimated $2.5B public USDC market. This repo does the opportunity-cost math.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![On-chain research](https://img.shields.io/badge/type-on--chain%20research-6f42c1)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

Base is one of the fastest-growing L2s for institutional stablecoins. JPMorgan's **JPMD** launched there — but as a permissioned deposit token, usable only by JPM clients. The result is a strategic contradiction: a closed token on an open chain. This analysis sizes what that choice costs in reach.

## 🔑 Key findings

*Figures are from `data/opportunity_cost_analysis.json` and the analysis script. See the honesty note below — the headline USDC figures are **public-market estimates**, not a live on-chain fetch.*

- **~$2.5B** estimated USDC supply on Base; **~52% (~$1.3B)** deployed in DeFi.
- **JPMD public supply: ~$0** — a permissioned token has no public transfers or DeFi presence.
- **Opportunity-cost scenarios** vs an estimated ~$10M deployment cost:
  | Share captured | Potential TVL | vs deployment |
  |---|---|---|
  | 1% | $25M | 2.5× |
  | 5% | $125M | 12.5× |
  | 15% | $375M | 37.5× |
- **DeFi breakdown (estimates):** Aave V3 $450M · Aerodrome $280M · Uniswap V3 $180M · Compound $120M · other $270M.

## 📊 Charts

| | |
|---|---|
| ![Base USDC breakdown](./charts/base_usdc_breakdown.png) | ![JPMD market share](./charts/jpmd_market_share.png) |
| ![Opportunity scenarios](./charts/opportunity_scenarios.png) | ![ROI comparison](./charts/roi_comparison.png) |

## 🧪 Method & data

- `fetch_real_base_data_dune.py` / `fetch_real_jpmd_data.py` — pull on-chain data (Base USDC: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`).
- `analyze_base_opportunity_cost.py` — market sizing + opportunity-cost scenarios.
- `create_visualizations.py` — renders the charts.

## 🚀 Reproduce

```bash
pip install requests matplotlib numpy
python fetch_real_base_data_dune.py      # optional: refresh on-chain pulls
python analyze_base_opportunity_cost.py
python create_visualizations.py
```

## ⚠️ Honesty note — read before citing

The on-chain fetch that would populate `data/jpmd_vs_usdc_real.json` currently returns **empty/zero** results, and the script **falls back to a hardcoded $2.5B USDC estimate**. So the $2.5B / 52% / protocol-level figures are **public-market estimates, not verified live on-chain reads**. The ~$10M deployment cost is unconfirmed. JPMD being permissioned means no public blockchain data exists for it. Treat everything here as a *directional* argument, not an audited measurement. Independent research, not affiliated with JPMorgan/Circle/Base, and not financial advice.

## 📄 License

Code: MIT — see [LICENSE](./LICENSE). Written analysis: CC-BY-4.0.

---

*By Adeline Wen · University of Washington CAIS Lab. Independent blockchain research.*
