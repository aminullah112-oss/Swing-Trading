# Forward validation (paper, simulated fills)

Signals recorded: 949 (936 evidence-eligible, 13 legacy excluded). Event log: verified (1372 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 117, 'void': 55, 'rejected': 694, 'open': 24, 'closed': 25, 'pending': 21}.

Signals not taken, with reasons:

- entry session passed without a trigger: 117
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 101
- symbol already has an active signal: 694
- not yet triggered: 21

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 15 (avg -1.32R)
- Lost: exited at a loss (trend/time exit): 9 (avg -0.50R)
- Open, in profit (mark-to-market): 19 (avg +2.85R)
- Open, at a loss (mark-to-market): 5 (avg -0.47R)
- Never triggered (buy-stop not reached): 117
- Waiting for entry session: 21
- Not tradable (rejected, cancelled or void): 749

Closed eligible signals: 25 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.572 over 3 entry months; month-clustered 95% CI [-0.39, 2.552]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.