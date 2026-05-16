# GARCH Quant Volatility Report Skill

Weekly automated volatility surface + cross-asset carry strategy report with 8 charts.

## Quick Start

```bash
# Install dependencies
pip install numpy pandas yfinance requests matplotlib

# Set required env vars (all from environment — no hardcoded tokens)
export AV_KEY="your_alpha_vantage_key"        # Required: Alpha Vantage API key
export TD_KEY="your_twelve_data_key"           # Required: Twelve Data API key
export TS_TOKEN="your_tushare_pro_token"       # Required: Tushare Pro token
export EM_UT="your_eastmoney_ut"               # Optional: auto-generated if blank

# Run
python ~/.hermes/skills/garch-quant-vol-report/scripts/vol_suite.py
```

## What It Does

**Part 1 — Implied Volatility Surface Arbitrage**
- Fetches real-time SPY options chain via yfinance (disk-cached 24h)
- Falls back to synthetic IV surface if rate-limited
- Charts: IV Smile, 3D IV Surface, Arbitrage Signals

**Part 2 — Cross-Asset Volatility Carry Strategy**
- Live data: A-share ETFs (CSI 300/Gold/Money Market) via Tushare, US assets via yfinance
- Signal: CSI 300–TLT 30d correlation < −0.2 → reduce equity exposure
- Charts: Cross-Asset Performance, Rolling Corr & Vol, Vol Carry Backtest, Sharpe Comparison, Vol Term Structure

## Output

| Output | Path |
|--------|------|
| Charts (8 PNG) | `/tmp/chart{NAME}.png` |
| Text report | `/tmp/vol_suite_report.txt` |

Chart list:
1. `chart1_iv_smile.png` — IV Smile by Strike & Tenor
2. `chart2_iv_surface_3d.png` — 3D Implied Volatility Surface
3. `chart3_arbitrage_signals.png` — Volatility Skew & Arbitrage Signals
4. `chart4_asset_performance.png` — Cross-Asset Normalized Performance
5. `chart5_correlation_volatility.png` — Rolling Correlation & Annualized Vol
6. `chart6_vol_carry_backtest.png` — Vol Carry Strategy vs Benchmark NAV
7. `chart7_performance_summary.png` — Sharpe Ratio Comparison
8. `chart8_term_structure.png` — Realized Vol Term Structure & Corr Signal

## Data Sources

| Source | Coverage | Auth |
|--------|----------|------|
| yfinance | SPY options, TLT, GLD, VIX | None |
| Tushare Pro | A-share ETFs & index (510300/511880/518880) | Token required |
| Alpha Vantage | Price fallback for US assets | Key required |
| Twelve Data | Price fallback for US assets | Key required |
| EastMoney | A-share fallback | UT auto-generated |

## Skill Structure

```
garch-quant-vol-report/
├── SKILL.md              # Skill metadata
├── README.md             # This file
└── scripts/
    └── vol_suite.py      # Main report script (env-var driven, no hardcoded tokens)
```