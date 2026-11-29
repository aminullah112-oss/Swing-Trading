# Benchmarks and pre-registered redesign tests

All series use the **same stock list and dates**, so survivorship flatters each equally. Absolute numbers are optimistic; comparisons are the point. Calmar = CAGR / |max drawdown|; Sharpe uses rf = 0. The strategy rows are a risk-sized portfolio (at most about three positions at 0.5% risk), so they are partly in cash: compare Calmar and Sharpe, not raw CAGR.

## Design period (before 2023-01-01)

| Series | CAGR | Max DD | Calmar | Sharpe |
|---|---|---|---|---|
| Live strategy (baseline) | 5.0% | -11.1% | 0.45 | 0.71 |
| H1 momentum-30 replica | 22.6% | -37.4% | 0.6 | 1.08 |
| Equal-weight universe | 23.1% | -38.0% | 0.61 | 1.27 |
| Nifty 50 | 14.1% | -38.4% | 0.37 | 0.83 |

## Hold-out (from 2023-01-01)

| Series | CAGR | Max DD | Calmar | Sharpe |
|---|---|---|---|---|
| Live strategy (baseline) | 7.7% | -15.7% | 0.49 | 0.9 |
| H1 momentum-30 replica | 24.9% | -23.0% | 1.08 | 1.4 |
| Equal-weight universe | 18.5% | -20.7% | 0.9 | 1.26 |
| Nifty 50 | 9.3% | -15.8% | 0.59 | 0.77 |

## Pre-registered hypotheses

Improvement needs (a) a higher Calmar than the baseline in both periods and (b) a hold-out daily-return difference whose month-clustered interval (Bonferroni, 2 hypotheses) excludes zero.

| Variant | Design CAGR / DD / Calmar | Hold-out CAGR / DD / Calmar | (a) Calmar up in both | Hold-out return diff vs baseline, %/day (CI) | (b) CI > 0 | Improves? |
|---|---|---|---|---|---|---|
| Baseline (live variant) | 5.0% / -11.1% / 0.45 | 7.7% / -15.7% / 0.49 | — | — | — | — |
| H2: admit by momentum rank | 1.5% / -19.1% / 0.08 | 7.2% / -10.9% / 0.66 | ❌ | -0.0361..+0.0293 | ❌ | ❌ |
| H3: half risk when Nifty < EMA200 | 3.0% / -13.2% / 0.22 | 4.4% / -7.9% / 0.56 | ❌ | -0.0353..+0.0111 | ❌ | ❌ |

**Does the live strategy beat the momentum-30 replica in the hold-out (by Calmar)?** No. Daily-return difference (strategy minus replica): -0.1288..+0.0003 %/day (month-clustered 95% CI).

## Calendar-year returns (%)

| Series | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Live strategy (baseline) |  | -1.7 | 9.4 | 2.7 | 14.9 | 0.4 | 1.8 | 24.5 | 9.1 | 9.0 | 3.8 |
| H1 momentum-30 replica |  |  | 0.6 | 11.6 | 29.7 | 73.1 | 4.2 | 62.4 | 38.3 | 9.5 | -3.3 |
| Equal-weight universe | -0.3 | 49.1 | -2.7 | 10.7 | 35.9 | 52.1 | 7.2 | 47.7 | 22.2 | 6.7 | 0.8 |
| Nifty 50 | 0.7 | 28.6 | 3.2 | 12.0 | 14.9 | 24.1 | 4.3 | 20.0 | 8.8 | 10.5 | -2.0 |

_Three hypotheses were tested, so a single "improves both" is weak evidence. Neither H2 nor H3 changes the live scanner; a winner would be a candidate for the forward test. Momentum replica: equal weight, top 30, March/September rebalance, 25 bps per side. First rebalance: 2018-04-02._