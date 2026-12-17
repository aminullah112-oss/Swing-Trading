# Forward validation (paper, simulated fills)

Signals recorded: 849 (836 evidence-eligible, 13 legacy excluded). Event log: verified (1221 events). Every fill here is simulated; none is a broker fill.

By status: {'expired': 98, 'void': 51, 'rejected': 618, 'open': 30, 'closed': 19, 'pending': 20}.

Signals not taken, with reasons:

- entry session passed without a trigger: 98
- entry was simulated on an unfinished session bar; the official bar decides: 3
- aggregate open-risk budget 1.5% of capital would be exceeded: 97
- symbol already has an active signal: 618
- not yet triggered: 20

How the filtered stocks fared:

- Won: closed in profit: 1 (avg +0.51R)
- Lost: stop hit: 11 (avg -1.31R)
- Lost: exited at a loss (trend/time exit): 7 (avg -0.50R)
- Open, in profit (mark-to-market): 23 (avg +2.46R)
- Open, at a loss (mark-to-market): 7 (avg -0.23R)
- Never triggered (buy-stop not reached): 98
- Waiting for entry session: 20
- Not tradable (rejected, cancelled or void): 669

Closed eligible signals: 19 of 100 needed; first eligible signal 2026-10-14; 182 days required.

Average R including open trades: +0.765 over 3 entry months; month-clustered 95% CI [0.098, 2.467]. Rolling expectancy (last closed): needs 30+ closed.

Taken-signal equity drawdown 0.0% of capital (now +0.0%). Gap-through-stop exits: 2. Partial fills: 0.

Interpretation: below ~100 closed signals over at least 182 days these figures say almost nothing about edge.