# 2027-01-02 Sharpe-climb public synthetic-market review

No real trading, orders, wallet, funds, paid checks or submission. Official main verified via GitHub API as 7f0732778f08141d10b1b0e3d21fbd107882589e, matching Muse's reported head. Archive SHA256 67330191eb8483851adfd04291ec876f533f41bb8df76fc0ab7ce11e5f39f0b1. Official homepage confirmed next round opened Dec 31 and ends Jan 7 12:00 UTC (20:00 China time). Detailed current repository DESIGN.md confirms exposure floors, mean L1 <= 0.10, margin max(0.10, 5% head Sharpe), critical 4.65 plus far-head rule, and doubled-cost robustness. No hidden inputs, seeds or re-rolls. Official 256 fresh-path test is not the public test.

Two pre-specified independent, single-component hypotheses against clean head, distinct from reported Muse DRIFT_SHRINK=0.5. Cost-respect modifies reconcile.js exp(-0.38 * ratio - shock) to exp(-0.15 * ratio - shock), reducing the discount for high-cost relative to risk to respect actual transaction costs. Stale-candle modifies reconcile.js to skip slow and range variance updates on flagged filled candles (which do not represent newly observed OHLC); signal state remains otherwise untouched. The other files and grader are unchanged.

Reproduction from this folder (Node v24.24.0):

```sh
node head/tools/backtest.mjs --head head/strategy --candidate cost-respect/strategy --json > cost-respect.json
node head/tools/backtest.mjs --head head/strategy --candidate stale-candle/strategy --json > stale-candle.json
```

Both arms twice, 32 public paths, 10752 scored hours, deterministic. Head Sharpe 20.130531, mean gross .722847, invested 100%, turnover .020458/hr. Minimum absolute gain margin 1.006527.

| Candidate | Sharpe | Paired gain | SE | L1 | Doubled-cost delta | t | Decision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Cost-respect |20.238139|+.107608|.060060|.027992|+.230841|-14.967|Reject|
| Stale candle |20.130809|+.000278|.000247|.000088|+.000455|-4069.803|Reject|

Both meet gross >=.5, invested>=.5, L1 and doubled-cost tests; no statistically convincing gain. Cost-respect has mean gross .716603, 100% invested and turnover ratio .987991; the critical 4.65 with its public SE requires approximately +1.285804 (not a guarantee on server paths). Stale candle's correction is negligible. Muse's reported +.211, not independently tested, is below this verified head's local margin; server may differ. No further parameter search, candidate sharing across accounts or submission. Actual outputs in JSON above. No code gate run because both fail efficacy before the gate.

## Third predeclared hypothesis: support-sensitive unwinding

The existing `continuation()` subtracts in the direction of held exposure in proportion to `unwind`; `prepare()` currently increases `unwind` when the forecast aligns with holdings. Reversing the support coefficient from +0.58 to -0.58 tests whether aligned positions have less risk of a costly future unwind. This hypothesis was recorded before testing in `unwind-hypothesis.txt` and tested only once, not grid-searched. Official grader on full 32 and disjoint public even/odd sample indices (16 each):

```sh
node head/tools/backtest.mjs --head head/strategy --candidate unwind-support/strategy --json > unwind-full.json
node head/tools/backtest.mjs --head head/strategy --candidate unwind-support/strategy --data split-even --json > unwind-even.json
node head/tools/backtest.mjs --head head/strategy --candidate unwind-support/strategy --data split-odd --json > unwind-odd.json
```

| Set | Head | Candidate | Paired gain | SE | L1 | Doubled-cost gain | t |
|---|---:|---:|---:|---:|---:|---:|---:|
| Full |20.130531|20.077779|-.052752|.062103|.038692|-.494183|-17.057|
| Even |22.162333|22.128088|-.034245|.074065|.038767|-.452570|-15.424|
| Odd |18.025624|17.958157|-.067466|.100633|.038616|-.530611|-9.627|

Deterministic, floors and L1 pass; failed across both halves and double costs. Full turnover +6.85% relative to head (ratio 1.068527). Reject mechanism, do not submit. All three candidates remain local independent copies, no upstream or collaboration branch/commit/push was attempted. Do not interpret these public halves as secret or independently collected validation.
