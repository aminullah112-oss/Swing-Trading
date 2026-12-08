# Forward validation (paper, simulated fills)

Signals recorded: 605 (592 evidence-eligible, 13 legacy excluded). Event log: verified (910 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 76, 'void': 42, 'rejected': 414, 'open': 25, 'closed': 13, 'pending': 22}.

Signals not taken, with reasons:

- entry session passed without a trigger: 76
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 77
- symbol already has an active signal: 414
- not yet triggered: 22

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 8 (avg -1.31R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 21 (avg +2.55R)
- Open, at a loss (mark-to-market): 4 (avg -0.39R)
- Never triggered (buy-stop not reached): 76
- Waiting for entry session: 22
- Not tradable (rejected, cancelled or void): 456

Closed eligible signals: 13 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +1.028 over 3 entry months; month-clustered 95% CI [0.185, 2.601]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.