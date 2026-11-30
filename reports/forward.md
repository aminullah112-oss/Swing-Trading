# Forward validation (paper, simulated fills)

Signals recorded: 431 (418 evidence-eligible, 13 legacy excluded). Event log: verified (696 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 61, 'void': 36, 'rejected': 268, 'open': 19, 'closed': 12, 'pending': 22}.

Signals not taken, with reasons:

- entry session passed without a trigger: 61
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 64
- symbol already has an active signal: 268
- not yet triggered: 22

How the filtered stocks fared:

- Won: closed in profit: 0
- Lost: stop hit: 7 (avg -1.33R)
- Lost: exited at a loss (trend/time exit): 5 (avg -0.49R)
- Open, in profit (mark-to-market): 19 (avg +2.41R)
- Open, at a loss (mark-to-market): 0
- Never triggered (buy-stop not reached): 61
- Waiting for entry session: 22
- Not tradable (rejected, cancelled or void): 304

Closed eligible signals: 12 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +1.101 over 2 entry months; month-clustered 95% CI [0.615, 1.87]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.