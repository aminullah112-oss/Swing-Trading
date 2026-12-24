# Forward validation (paper, simulated fills)

Signals recorded: 1013 (1000 evidence-eligible, 13 legacy excluded). Event log: verified (1444 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 119, 'void': 55, 'rejected': 750, 'open': 25, 'closed': 27, 'pending': 24}.

Signals not taken, with reasons:

- entry session passed without a trigger: 119
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 104
- symbol already has an active signal: 750
- not yet triggered: 24

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 15 (avg -1.32R)
- Lost: exited at a loss (trend/time exit): 11 (avg -0.54R)
- Open, in profit (mark-to-market): 20 (avg +3.21R)
- Open, at a loss (mark-to-market): 5 (avg -0.21R)
- Never triggered (buy-stop not reached): 119
- Waiting for entry session: 24
- Not tradable (rejected, cancelled or void): 805

Closed eligible signals: 27 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.728 over 3 entry months; month-clustered 95% CI [-0.226, 3.022]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.