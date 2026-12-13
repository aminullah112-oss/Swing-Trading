# Backtest: baseline

Config: `{"min_score": 72, "trigger": "none", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 13730 | 29% | +0.00 (-0.02..+0.02) | 1.0 | -3.19 |
| Design period | 8561 | 29% | -0.03 (-0.05..+0.00) | 0.93 | -3.19 |
| Hold-out (from 2023-01-01) | 5169 | 30% | +0.04 (-0.00..+0.09) | 1.12 | -2.94 |
| Score: 72-79 | 3674 | 31% | -0.00 (-0.05..+0.04) | 0.99 | -2.94 |
| Score: 80-89 | 6457 | 28% | +0.00 (-0.03..+0.04) | 1.01 | -2.61 |
| Score: 90+ | 3599 | 28% | +0.00 (-0.05..+0.05) | 1.0 | -3.19 |
| Setup: BREAKOUT_CONT | 602 | 33% | +0.06 (-0.13..+0.26) | 1.1 | -2.61 |
| Setup: COMPRESSION | 153 | 33% | +0.17 (-0.14..+0.47) | 1.31 | -1.8 |
| Setup: PULLBACK_EMA20 | 6370 | 27% | -0.04 (-0.07..-0.00) | 0.89 | -3.19 |
| Setup: PULLBACK_EMA50 | 4548 | 30% | -0.03 (-0.06..+0.01) | 0.92 | -2.43 |
| Setup: TRENDING | 2057 | 32% | +0.14 (+0.05..+0.22) | 1.28 | -2.94 |
| Regime: bear | 1659 | 30% | -0.03 (-0.09..+0.04) | 0.93 | -2.94 |
| Regime: bull | 12071 | 29% | +0.00 (-0.02..+0.03) | 1.01 | -3.19 |
| Exit: ema20 | 11981 | 30% | -0.04 (-0.05..-0.02) | 0.87 | -2.94 |
| Exit: ema20_pending | 3 | 33% | +0.24 (-1.14..+1.62) | 1.8 | -0.72 |
| Exit: end_of_data | 30 | 87% | +2.15 (+1.23..+3.07) | 51.92 | -0.47 |
| Exit: gap_stop | 70 | 0% | -0.97 (-1.15..-0.79) | 0.0 | -3.19 |
| Exit: stop | 1338 | 0% | -1.11 (-1.12..-1.10) | 0.0 | -2.62 |
| Exit: time | 308 | 100% | +6.31 (+5.88..+6.73) | None | 1.21 |
| Year: 2017 | 176 | 36% | +0.20 (+0.01..+0.40) | 1.65 | -1.32 |
| Year: 2018 | 1357 | 25% | -0.19 (-0.24..-0.14) | 0.53 | -1.84 |
| Year: 2019 | 1492 | 26% | -0.11 (-0.17..-0.06) | 0.69 | -2.31 |
| Year: 2020 | 1400 | 33% | +0.17 (+0.09..+0.26) | 1.51 | -3.19 |
| Year: 2021 | 2526 | 30% | +0.04 (-0.02..+0.09) | 1.1 | -1.84 |
| Year: 2022 | 1610 | 28% | -0.10 (-0.16..-0.05) | 0.73 | -1.8 |
| Year: 2023 | 1705 | 33% | +0.33 (+0.22..+0.44) | 2.0 | -2.22 |
| Year: 2024 | 1631 | 29% | -0.06 (-0.12..+0.01) | 0.85 | -2.62 |
| Year: 2025 | 934 | 26% | -0.13 (-0.20..-0.06) | 0.66 | -2.94 |
| Year: 2026 | 899 | 27% | -0.14 (-0.22..-0.06) | 0.66 | -2.0 |

Portfolio: `{"accepted": 936, "rejected_by_limits": 12794, "final_equity": 478003.0, "total_return_pct": -15.4, "cagr_pct": -1.8, "max_drawdown_pct": -26.4, "longest_drawdown_days": 2128, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 30.4, "max_exposure_pct": 52.8, "time_in_cash_pct": 1.4, "avg_positions": 2.54}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.9, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.