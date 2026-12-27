# Benchmarks and pre-registered redesign tests

All series use the **same stock list and dates**, so survivorship flatters each equally. Absolute numbers are optimistic; comparisons are the point. Calmar = CAGR / |max drawdown|; Sharpe uses rf = 0. The strategy rows are a risk-sized portfolio (at most about three positions at 0.5% risk), so they are partly in cash: compare Calmar and Sharpe, not raw CAGR.

## Design period (before 2023-01-01)

| Series | CAGR | Max DD | Calmar | Sharpe |
|---|---|---|---|---|
| Live strategy (baseline) | 2.9% | -11.5% | 0.25 | 0.45 |
| H1 momentum-30 replica | 22.6% | -37.4% | 0.6 | 1.08 |
| Equal-weight universe | 24.3% | -38.0% | 0.64 | 1.33 |
| Nifty 50 | 14.8% | -38.4% | 0.38 | 0.87 |

## Hold-out (from 2023-01-01)

| Series | CAGR | Max DD | Calmar | Sharpe |
|---|---|---|---|---|
| Live strategy (baseline) | 8.9% | -15.7% | 0.57 | 1.02 |
| H1 momentum-30 replica | 24.8% | -23.0% | 1.08 | 1.4 |
| Equal-weight universe | 17.7% | -20.7% | 0.85 | 1.22 |
| Nifty 50 | 8.8% | -15.8% | 0.56 | 0.73 |

## Pre-registered hypotheses

Improvement needs (a) a higher Calmar than the baseline in both periods and (b) a hold-out daily-return difference whose month-clustered interval (Bonferroni, 2 hypotheses) excludes zero.

| Variant | Design CAGR / DD / Calmar | Hold-out CAGR / DD / Calmar | (a) Calmar up in both | Hold-out return diff vs baseline, %/day (CI) | (b) CI > 0 | Improves? |
|---|---|---|---|---|---|---|
| Baseline (live variant) | 2.9% / -11.5% / 0.25 | 8.9% / -15.7% / 0.57 | — | — | — | — |
| H2: admit by momentum rank | 5.3% / -12.9% / 0.42 | 6.6% / -15.5% / 0.43 | ❌ | -0.0470..+0.0280 | ❌ | ❌ |
| H3: half risk when Nifty < EMA200 | -1.3% / -16.5% / -0.08 | 4.4% / -7.9% / 0.55 | ❌ | -0.0409..+0.0077 | ❌ | ❌ |

**Does the live strategy beat the momentum-30 replica in the hold-out (by Calmar)?** No. Daily-return difference (strategy minus replica): -0.1215..+0.0035 %/day (month-clustered 95% CI).

## Calendar-year returns (%)

| Series | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Live strategy (baseline) |  | 0.2 | -0.1 | 7.1 | 6.3 | -1.2 | 3.4 | 16.4 | 6.4 | 7.1 | 9.1 |
| H1 momentum-30 replica |  |  | 0.6 | 11.6 | 29.7 | 73.1 | 4.2 | 62.4 | 38.3 | 9.5 | -2.0 |
| Equal-weight universe | 4.0 | 49.1 | -2.7 | 10.7 | 35.9 | 52.1 | 7.2 | 47.7 | 22.2 | 6.7 | -0.8 |
| Nifty 50 | 3.5 | 28.6 | 3.2 | 12.0 | 14.9 | 24.1 | 4.3 | 20.0 | 8.8 | 10.5 | -3.2 |

_Three hypotheses were tested, so a single "improves both" is weak evidence. Neither H2 nor H3 changes the live scanner; a winner would be a candidate for the forward test. Momentum replica: equal weight, top 30, March/September rebalance, 25 bps per side. First rebalance: 2018-04-02._