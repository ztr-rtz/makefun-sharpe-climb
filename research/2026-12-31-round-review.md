# Sharpe-climb — 31 December 2026 local review

Scope: public synthetic market samples only. No live orders, funds, desk submissions, wallet operations or winning claims. This is a record of **rejected local experiments**, not a proposed entry. Do not share a candidate across competition accounts; the new round permits a team to enter under one account.

## Rules checked

- [Official new round](https://make.fun/bounty/desk-sharpe-climb-20261231), opened 2026-12-31, ends 2027-01-07 at 20:00 China time. $250 USDC, ten $25 places; one credited change per account in this round.
- New official limit: average L1 distance to the head at most 0.10; aim below 0.09 in public tests. Paired clustered test must exceed max(0.10, 5% of head Sharpe) at the official critical 4.65 (with additional far-head rule), mean gross ≥0.5, invested share ≥0.5, positive doubled-cost gain and the code gate. The official hidden check uses 256 fresh synthetic paths, not the public samples. Local use of the public backtester is free.
- Current upstream snapshot: [1beae75ac46bc7f42640af9b60b82e747ae8de5a](https://github.com/makedotfun/sharpe-climb/tree/1beae75ac46bc7f42640af9b60b82e747ae8de5a); downloaded via GitHub archive, archive SHA256 eb52b593de66b13c6d3a691d976b98a1481ecaf37a67d53f00cbd9833e85ae06. Node v24.24.0. The strategy files were identical to the prior local snapshot aafda5b4c6c7b2895965ceee9ff869ad481bce4e, but current samples/harness differ; previous absolute Sharpe is not directly comparable.

## Method

Three independently motivated, single-change alternatives started from the same clean head. No changes were made to the grading engine or sample files. No search of hidden paths, seeds or check internals.
1. **Stress risk budget**: in joint-book's target refresh, multiply accepted target weights by 0.92 in the currently observed stress state only; held inventory matches the resulting target. Hypothesis: lower drawdown variance in observed stress. Countereffect: additional adjustment turnover.
2. **Cost horizon**: joint-book HOLD=67 → 45, a shorter earnings horizon raises the penalty on short-payback trades. Hypothesis: better net efficiency. Countereffect: less responsive to genuine drift.
3. **Missing observation neutrality**: in volatility filter's GARCH recursion, use the unconditional expected shock on bars flagged invalid (MARKET.square/OWN.square), instead of treating carried prices as real observed shocks. Hypothesis: avoid spuriously resetting variance around data gaps. Causal: the flag is known at the close.

Commands, from unpacked head's parent:
```sh
node head/tools/backtest.mjs --json
node head/tools/backtest.mjs --head head/strategy --candidate <candidate>/strategy --json
# Copy sample-*.json unchanged to two directories, even filename indices and odd indices.
node head/tools/backtest.mjs --head head/strategy --candidate <candidate>/strategy --data split-a --json
node head/tools/backtest.mjs --head head/strategy --candidate <candidate>/strategy --data split-b --json
```

32 public paths, 10,752 scored hours (336 scored hours per public path, not the server's 504). The harness ran both arms twice; outputs were deterministic. The two 16-path subsets test sensitivity but are still public in-sample data, not independent secret validation.

## Results

Baseline annualised Sharpe 5.428142; mean gross 0.939156; invested 100%; turnover 0.007895/h. Full-sample absolute gain floor 0.271407.

| Candidate | Sharpe | Delta | Cluster SE | Book move | Double-cost delta | Decision |
|---|---:|---:|---:|---:|---:|---|
| Stress risk budget | 5.201071 | -0.227071 | 0.197529 | 0.049235 | -0.589749 | Reject |
| Cost horizon | 5.364702 | -0.063440 | 0.106349 | 0.101392 | +0.153731 | Reject; movement cap also fails |
| Missing observation neutrality | 5.502578 | +0.074435 | 0.064097 | 0.028898 | +0.076470 | Reject; below margin |

All three passed exposure floors, were deterministic, and failed the local paired acceptance test. For missing-observation neutrality the tested t statistic was -3.073; two cost passes are not sufficient.

| Candidate | Even-path delta (16) | Odd-path delta (16) |
|---|---:|---:|
| Stress risk budget | -0.105493 | -0.401556 |
| Cost horizon | -0.233073 | +0.117703 |
| Missing observation neutrality | +0.200709 | -0.040616 |

Missing-observation neutrality is the strongest local direction but its split signs disagree. Do not submit it or alter bytes to reroll server tests. No official quality gate was run on these rejected changes, and no hidden check was attempted. A future test should be independently justified, retested against then-current head, and stopped if the local gain remains unconvincing.
