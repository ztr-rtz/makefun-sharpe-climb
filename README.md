# makefun-sharpe-climb

Collaboration notes for the make.fun **Sharpe-ratio climb desk round (24 December 2026)**. This is research on synthetic markets, not a live-trading system, investment advice, or evidence of real-market profitability.

## Public sources

- [Official round and rules](https://make.fun/bounty/desk-sharpe-climb-20261224): 24–31 Dec 2026, ending Dec 31 at 12:00 UTC (20:00 China time), with a $250 USDC prize pool and 50 listed paid places, subject to the round rules. Official final rechecks determine credit and prizes; no outcome is guaranteed.
- [Campaign desk](https://make.fun/desk/sharpe-climb)
- [Upstream source](https://github.com/makedotfun/sharpe-climb) and [technical contract](https://github.com/makedotfun/sharpe-climb/blob/main/DESIGN.md)

## Task and guardrails

Improve the current upstream strategy using deterministic JavaScript ES modules (Node.js 22.18+); only closed-bar data may be used to decide positions for the next hour. Target weights must lie on the 1e-6 grid, each within [-1,1], with total absolute weight <= 1. Candidate changes are limited to `strategy/**/*.js` and `docs/changes/*.md` (at most 8 files) and must pass the upstream code gate, exposure floors, paired Sharpe test, and cost robustness checks. The desk checks improvements on 256 fresh synthetic paths; local tests on the 32 available public paths are in-sample only.

This repository is for collaboration and reproducible notes, not the upstream campaign or an official round entry. Official submissions and any award claims take place through the campaign desk under its own rules. Do not include private materials, credentials, keys, account information, or real trading orders here.

## Reproducibility and initial test

Upstream baseline revision: aafda5b4c6c7b2895965ceee9ff869ad481bce4e (checked 2026-12-25).

Backtest from the upstream checkout using its benchmark strategy and a separate candidate checkout. For all available public paths:

```sh
node tools/backtest.mjs --candidate ../candidate/strategy --head strategy
```

| Experiment | Public paths | Head Sharpe | Candidate Sharpe | Delta | Double-cost check | Decision |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Calm regime rebalance interval 12h → 24h | 8 | 9.41 | 9.33 | -0.076 | FAIL | Reject; not submitted |
| Reduce future drift strength when stressed to (1 + 0.2)/2 | 32 | 6.70 | 6.70 | +0.001 | FAIL (-0.022) | Reject; not submitted |
| Neutral GARCH shock update for missing or gap bars | 32 | 6.70 | 6.71 | +0.006 | PASS (+0.006) | Reject; below margin |

The 32-path baseline is 6.70 (mean gross 0.547, invested 99.4%). Both full-path alternatives passed exposure floors, but the required gain margin is 0.335; their gains and paired t statistics (-56.352 and -16.420 respectively) are far below the threshold.

No successful finding, submission, or award is claimed. Recheck candidates against the current head and record exact parameters, revision, costs, and sample limitations before evaluating any future finding.
