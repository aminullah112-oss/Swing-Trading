# Forward validation (paper, simulated fills)

Signals recorded: 920 (907 evidence-eligible, 13 legacy excluded). Event log: verified (1328 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 109, 'void': 55, 'rejected': 670, 'open': 24, 'closed': 24, 'pending': 25}.

Signals not taken, with reasons:

- entry session passed without a trigger: 109
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 100
- symbol already has an active signal: 670
- not yet triggered: 25

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 15 (avg -1.32R)
- Lost: exited at a loss (trend/time exit): 8 (avg -0.49R)
- Open, in profit (mark-to-market): 21 (avg +2.54R)
- Open, at a loss (mark-to-market): 3 (avg -0.38R)
- Never triggered (buy-stop not reached): 109
- Waiting for entry session: 25
- Not tradable (rejected, cancelled or void): 725

Closed eligible signals: 24 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.604 over 3 entry months; month-clustered 95% CI [-0.248, 2.376]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.