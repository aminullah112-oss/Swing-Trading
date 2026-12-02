# Forward validation (paper, simulated fills)

Signals recorded: 492 (479 evidence-eligible, 13 legacy excluded). Event log: verified (770 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 66, 'void': 38, 'rejected': 318, 'open': 20, 'closed': 13, 'pending': 24}.

Signals not taken, with reasons:

- entry session passed without a trigger: 66
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 68
- symbol already has an active signal: 318
- not yet triggered: 24

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 8 (avg -1.31R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 14 (avg +2.87R)
- Open, at a loss (mark-to-market): 6 (avg -0.51R)
- Never triggered (buy-stop not reached): 66
- Waiting for entry session: 24
- Not tradable (rejected, cancelled or void): 356

Closed eligible signals: 13 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.734 over 3 entry months; month-clustered 95% CI [-0.661, 1.834]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.