# Forward validation (paper, simulated fills)

Signals recorded: 1044 (1031 evidence-eligible, 13 legacy excluded). Event log: verified (1489 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 123, 'void': 55, 'rejected': 777, 'open': 26, 'closed': 30, 'pending': 20}.

Signals not taken, with reasons:

- entry session passed without a trigger: 123
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 108
- symbol already has an active signal: 777
- not yet triggered: 20

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 15 (avg -1.32R)
- Lost: exited at a loss (trend/time exit): 14 (avg -0.52R)
- Open, in profit (mark-to-market): 19 (avg +2.97R)
- Open, at a loss (mark-to-market): 7 (avg -0.32R)
- Never triggered (buy-stop not reached): 123
- Waiting for entry session: 20
- Not tradable (rejected, cancelled or void): 832

Closed eligible signals: 30 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.492 over 3 entry months; month-clustered 95% CI [-0.313, 2.548]. Rolling expectancy (last closed): {30: -0.888}.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.