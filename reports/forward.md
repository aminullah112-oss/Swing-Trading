# Forward validation (paper, simulated fills)

Signals recorded: 781 (768 evidence-eligible, 13 legacy excluded). Event log: verified (1124 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 89, 'void': 44, 'rejected': 566, 'open': 35, 'closed': 17, 'pending': 17}.

Signals not taken, with reasons:

- entry session passed without a trigger: 89
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 93
- symbol already has an active signal: 566
- not yet triggered: 17

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 10 (avg -1.32R)
- Lost: exited at a loss (trend/time exit): 6 (avg -0.41R)
- Open, in profit (mark-to-market): 26 (avg +2.28R)
- Open, at a loss (mark-to-market): 9 (avg -0.27R)
- Never triggered (buy-stop not reached): 89
- Waiting for entry session: 17
- Not tradable (rejected, cancelled or void): 610

Closed eligible signals: 17 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.802 over 3 entry months; month-clustered 95% CI [0.172, 2.68]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.