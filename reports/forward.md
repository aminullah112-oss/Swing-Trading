# Forward validation (paper, simulated fills)

Signals recorded: 1140 (1127 evidence-eligible, 13 legacy excluded). Event log: verified (1599 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 126, 'void': 55, 'rejected': 863, 'open': 26, 'closed': 34, 'pending': 23}.

Signals not taken, with reasons:

- entry session passed without a trigger: 126
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 112
- symbol already has an active signal: 863
- not yet triggered: 23

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 17 (avg -1.33R)
- Lost: exited at a loss (trend/time exit): 16 (avg -0.53R)
- Open, in profit (mark-to-market): 18 (avg +3.11R)
- Open, at a loss (mark-to-market): 8 (avg -0.52R)
- Never triggered (buy-stop not reached): 126
- Waiting for entry session: 23
- Not tradable (rejected, cancelled or void): 918

Closed eligible signals: 34 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.355 over 3 entry months; month-clustered 95% CI [-0.482, 2.387]. Rolling expectancy (last closed): {30: -0.898}.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.