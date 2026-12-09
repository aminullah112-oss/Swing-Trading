# Forward validation (paper, simulated fills)

Signals recorded: 636 (623 evidence-eligible, 13 legacy excluded). Event log: verified (947 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 79, 'void': 42, 'rejected': 438, 'open': 28, 'closed': 13, 'pending': 23}.

Signals not taken, with reasons:

- entry session passed without a trigger: 79
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 80
- symbol already has an active signal: 438
- not yet triggered: 23

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 8 (avg -1.31R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 22 (avg +2.56R)
- Open, at a loss (mark-to-market): 6 (avg -0.44R)
- Never triggered (buy-stop not reached): 79
- Waiting for entry session: 23
- Not tradable (rejected, cancelled or void): 480

Closed eligible signals: 13 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.994 over 3 entry months; month-clustered 95% CI [0.213, 2.57]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.