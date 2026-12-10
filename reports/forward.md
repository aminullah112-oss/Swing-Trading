# Forward validation (paper, simulated fills)

Signals recorded: 674 (661 evidence-eligible, 13 legacy excluded). Event log: verified (996 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 85, 'void': 43, 'rejected': 468, 'open': 28, 'closed': 14, 'pending': 23}.

Signals not taken, with reasons:

- entry session passed without a trigger: 85
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 82
- symbol already has an active signal: 468
- not yet triggered: 23

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 9 (avg -1.34R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 24 (avg +2.21R)
- Open, at a loss (mark-to-market): 4 (avg -0.26R)
- Never triggered (buy-stop not reached): 85
- Waiting for entry session: 23
- Not tradable (rejected, cancelled or void): 511

Closed eligible signals: 14 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.895 over 3 entry months; month-clustered 95% CI [0.186, 2.476]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.