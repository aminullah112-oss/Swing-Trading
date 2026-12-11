# Forward validation (paper, simulated fills)

Signals recorded: 708 (695 evidence-eligible, 13 legacy excluded). Event log: verified (1032 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 85, 'void': 44, 'rejected': 500, 'open': 27, 'closed': 14, 'pending': 25}.

Signals not taken, with reasons:

- entry session passed without a trigger: 85
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 82
- symbol already has an active signal: 500
- not yet triggered: 25

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 9 (avg -1.34R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 24 (avg +2.21R)
- Open, at a loss (mark-to-market): 3 (avg -0.23R)
- Never triggered (buy-stop not reached): 85
- Waiting for entry session: 25
- Not tradable (rejected, cancelled or void): 544

Closed eligible signals: 14 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.925 over 3 entry months; month-clustered 95% CI [0.232, 2.476]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.