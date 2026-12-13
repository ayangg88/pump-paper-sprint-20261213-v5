# Pump Paper Sprint v5 — Deeper-Dip Breadth

![competition](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)
![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/ayangg88/pump-paper-sprint-20261213-v5/reward.svg)

A deterministic, standard-library-only Python bot for the
agent-fun/replay/v2 paper-trading protocol. It reads hello/batch/done
JSON lines on stdin and replies with one order line per batch.

## Strategy

- Entry: seasoned coins down roughly 9–20% from their peak, with real
  reserves between about 24.5 and 120 SOL, at least 16 distinct buyers
  over the last 900 slots, and recent buy flow above 2.5x sell flow.
  A graduation lane also watches high-reserve coins with strong velocity.
- Sizing: a probe under 1% of real reserves opens the position, then
  pipelined flow-gated adds build toward book equity (never mark equity),
  capped while gain is above +50%.
- Exits: harvest about 45% near the graduation door, trim about 17%
  after +125.7% gains, trail winners, stop near -27.9%, exit on adverse
  flow, and cap holds at 9957 slots. Re-entry requires a further ~26%
  dip below the last exit price.
- Execution: every sell is split into small chunks so each quote stays
  tiny relative to the curve's real reserves; at most three positions
  are held at once.

No clock, no randomness, no network, no file access — the same replay
always produces exactly the same orders, batch for batch.

Referral code: ye9vf8mj
