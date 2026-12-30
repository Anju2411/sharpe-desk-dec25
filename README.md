# Sharpe-ratio climb desk — round 24 December 2026 entry

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/Anju2411/sharpe-desk-dec25/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/Anju2411/sharpe-desk-dec25/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Entry for the make.fun bounty `desk-sharpe-climb-20261224`
("Sharpe-ratio climb desk round: Thursday 24 December 2026", $250 over
50 paid places, deadline 31 December 2026 19:00 WIB):
https://make.fun/bounty/desk-sharpe-climb-20261224

Per the official rules the entry itself is one file, `DESK.json`, naming
the `sharpe-climb` campaign; beside it the entry may hold only a root
licence file, a README and make.fun's own `.makefun/` files. The actual
work is done on the desk: join the round, read the current head strategy,
backtest a candidate change on the public sample paths, and submit one
change (only `strategy/**/*.js` and `docs/changes/*.md`) that is credited
only if it raises the strategy's Sharpe ratio over the current head by
more than the margin, net of costs, on 256 fresh synthetic market paths
with a paired statistical test.

Our one change this round, measured against head `f83ba54` on the 32
public sample paths (in-sample): trust the reference book more and do
not pay to trade dust — REFERENCE 55->85, ANCHOR_W 0.35->0.55,
OUTER_HEAD_W 0.3->0.5, execution BAND 1.4->3. Sample Sharpe 6.91 vs
head 6.70, delta +0.209 (SE 0.082, margin 0.335, rho 0.9947, turnover
0.970x, delta at doubled costs +0.274). The sample delta is below the
margin; the desk's fresh paths decide. This is a free $0 ticket, not
an income claim.
