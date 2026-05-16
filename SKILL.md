---
name: garch-quant-vol-report
description: Generate weekly volatility surface arbitrage + cross-asset carry strategy report with 8 charts. GARCH Quant brand. Data sources: yfinance (US options/ETFs), Tushare Pro (A-share), Alpha Vantage/Twelve Data (fallback).
tags: [quant, volatility, options, arbitrage, carry, python, matplotlib, yfinance, tushare]
required_environment_variables:
  - AV_KEY          # Alpha Vantage API key
  - TD_KEY          # Twelve Data API key
  - TS_TOKEN        # Tushare Pro token
optional_environment_variables:
  - EM_UT           # EastMoney UT — auto-generated if not set
---

# GARCH Quant Volatility Report

Weekly automated report combining:
1. **Part 1** — Implied Volatility Surface Arbitrage (SPY options, IV smile, skew)
2. **Part 2** — Cross-Asset Volatility Carry Strategy (CSI 300 / TLT / Gold)

Output: 8 PNG charts + formatted text report.

## Setup

```bash
# Install dependencies
pip install numpy pandas yfinance requests matplotlib

# Set required env vars
export AV_KEY="your_alpha_vantage_key"
export TD_KEY="your_twelve_data_key"
export TS_TOKEN="your_tushare_pro_token"
```

## Run

```bash
python ~/.hermes/skills/garch-quant-vol-report/scripts/vol_suite.py
```

Charts → `/tmp/chart{NAME}.png` (8 total)  
Report → `/tmp/vol_suite_report.txt`

## Architecture

**Data Sources (priority order)**
| Asset | Source | Fallback |
|-------|--------|----------|
| SPY options | yfinance (cached 24h) | Synthetic |
| A-share ETF | Tushare Pro | EastMoney |
| US ETF (TLT/GLD) | yfinance | Twelve Data |
| VIX | yfinance ^VIX | Alpha Vantage |

**Report Pipeline**
- SPY options: disk cache → yfinance (24h TTL)
- A-share: Tushare → EastMoney → synthetic
- Vol Carry signal: 30d rolling correlation (CSI 300 vs TLT) < −0.2

## De-sensitization

All API keys loaded from environment variables — no hard-coded tokens in script. EM_UT (EastMoney user-type) also loaded from env with auto-generated fallback.