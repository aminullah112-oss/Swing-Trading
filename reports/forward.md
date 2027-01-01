# Forward validation (paper, simulated fills)

Signals recorded: 1141 (1128 evidence-eligible, 13 legacy excluded). Event log: verified (1606 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 129, 'void': 55, 'rejected': 863, 'open': 24, 'closed': 36, 'pending': 21}.

Signals not taken, with reasons:

- entry session passed without a trigger: 129
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 112
- symbol already has an active signal: 863
- not yet triggered: 21

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 18 (avg -1.33R)
- Lost: exited at a loss (trend/time exit): 17 (avg -0.56R)
- Open, in profit (mark-to-market): 19 (avg +3.00R)
- Open, at a loss (mark-to-market): 5 (avg -0.27R)
- Never triggered (buy-stop not reached): 129
- Waiting for entry session: 21
- Not tradable (rejected, cancelled or void): 918

Closed eligible signals: 36 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.380 over 3 entry months; month-clustered 95% CI [-0.446, 2.403]. Rolling expectancy (last closed): {30: -0.885}.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.