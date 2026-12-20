# Universe / survivorship check

Equal-weight buy-and-hold of the 159 stocks in today's universe (daily rebalanced, no costs) versus the Nifty.
The gap is an **upper bound** on survivorship effects: it also contains real size/style differences (this list is mid-cap heavy).

| Period | Universe CAGR / maxDD | Nifty CAGR / maxDD | Universe excess CAGR |
|---|---|---|---|
| Full history | 21.4% / -38.0% | 12.3% / -38.4% | 9.1 pts |
| Hold-out (from 2023-01-01) | 18.4% / -20.7% | 9.3% / -15.8% | 9.1 pts |

**Do the passing variants beat what the universe alone delivered?** Hold-out portfolio CAGR vs Nifty, next to the universe excess above. Note the strategy portfolio holds at most ~3 positions at 0.5% risk, so it is rarely more than half invested; compare drawdown as well.

| Variant | Hold-out portfolio CAGR | Excess over Nifty | Beats universe excess? |
|---|---|---|---|
| none/ema50/h120 | 1.6% | -7.7 pts | no |
| none/none/h120 | 8.7% | -0.6 pts | no |
| prior_high/ema50/h40 | 2.3% | -7.0 pts | no |
| prior_high/ema50/h120 | 8.3% | -1.0 pts | no |
| prior_high/none/h120 | 9.0% | -0.3 pts | no |

Reading it: if the universe alone beat the Nifty by about as much as a passing variant did, the variant has shown no edge beyond "these stocks went up". Beating it does not prove the edge is real: data without delisted names can still flatter every row.