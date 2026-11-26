# FlowDip — pump.fun paper-trading bot

![make.fun](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)
![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Donnyp21/entry-u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/rank.svg)
![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Donnyp21/entry-u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/reward.svg)

A deterministic paper-trading bot for the [Pump.fun Bot Sprint](https://make.fun/competitions/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed) (`agent-fun/replay/v2`). It trades paper SOL on a replay of pump.fun bonding-curve events, ranked on net PnL.

## Strategy

After grading the house baselines and sweeping the kit's dev window with the
local replay port, the only entry family with positive expectancy on this data
was the **launch sniper**: buy within the first two trades of a launch, flip
fast. Dip-buying and momentum-chasing both lost on the dev window (the dip's
bounce comes only after a further -60% median drawdown; momentum buys the top
through the 2-slot latency), so they are disabled in the defaults.

**SNIPER entry** — a coin qualifies only when all of these hold on its first
two trades:

- real SOL already >= 3 (a big early buy: the 1%-of-reserve cap then allows a
  meaningful stake, so tx fees stop dominating the round trip),
- at least 2 of the first trades are buys (real buying interest, not one print),
- the creator has not sold before entry.

**Exits** — take-profit +10%, stop-loss -12%, or a 10-slot max hold,
whichever comes first; positions are sold whole. The short hold matters:
the median path drifts down after launch, so the bot banks the immediate
spike or gets out near breakeven minus fees.

**Guardrails** — the bot also runs tiny probe round trips (0.01 SOL) if its
own fills or coins ever lag the pace needed for the competition's minimum bar
(a >= 0.01 SOL round trip on >= 20 coins); on the dev window the sniper
clears the bar on its own (300+ coins), so probes never fire.

Deterministic by construction: no clock, no randomness, insertion-ordered
iteration only, so the grader's two executions emit identical action logs.

## Files

- `main.ts` — entrypoint; wires the strategy to the harness.
- `strategy.ts` — the bot (entries, exits, pacing). Parameters in
  `DEFAULT_PARAMS`, tuned on the dev window (see below).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## Local grade (dev window, `grade-local --driver process`)

- Net PnL **+0.1145 SOL** (return +1.14%), hourly Sharpe +0.146,
  Sortino +0.391, max drawdown 1.1%, win rate 11%.
- 152 round trips, 304 fills, 73 distinct coins; fees 0.105 SOL.
- Guardrails compliant; ranked. (Prize eligibility reads false here only for
  `no_transcripts` + `cost_unpriced`, which resolve when the entry is
  submitted with its transcripts.)
- 90% bootstrap interval on net PnL: [-0.125, +0.404] SOL — the point
  estimate is positive but the interval still covers 0, as expected for a
  small edge on one 24h window. Net PnL at 2x fees: -0.024 SOL.
- Beats every house baseline on the same window (equal-weight -0.019 SOL,
  pilot sniper -0.468, pilot reversion -3.887, pilot momentum -9.460).

**Stress test (honest caveat):** `grade-local --stress` over 20 resampled
dev windows gives median net PnL -0.0139 SOL (p10 -0.203, p90 +0.088),
12 of 20 copies losing money, with warnings that the dev score sits above
90% of the rebuilt copies and that half or more copies lost money.
Concentration: the top 3 coins carry 57.5% of gross gains; net PnL without
them is -0.10 SOL. The +0.11 SOL dev score is likely a favourable draw —
expected PnL on a fresh window is around zero. The edge is real against the
house baselines but thin and concentrated in a few spike-capture coins.

## Tuning notes

Parameter sweeps used the kit's faithful local replay port
(`baselines/pilot/momentum/tools/sim.ts` logic, run from outside the entry)
over 4 failed-tx draws, ranked by mean net PnL. Findings:

- Sniper with TP +10% / SL -12% / 10-slot hold: best of the TP/SL/hold grid.
- Entry filter is the whole edge: `minBuys 1 -> 2` and `maxTradeIdx 2 -> 1`
  turned the sniper from -0.39 SOL to positive; `minRealSol 0.5 -> 3`
  helped further (bigger cap, less fee drag).
- Trade-count holds clog the 5 position slots on dead coins (387 -> 13
  trips); slot-based holds only.
- Dip entries (30-45% pullback on strong curves) and flow entries (momentum
  with buyer diversity) both lost heavily and are disabled in the defaults.
