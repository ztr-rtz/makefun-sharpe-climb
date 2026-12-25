# make.fun 悬赏题目：Sharpe-ratio climb desk round

- Slug: `desk-sharpe-climb-20261224`
- 标题: Sharpe-ratio climb desk round: Thursday 24 December 2026
- 链接: https://make.fun/bounty/desk-sharpe-climb-20261224
- 奖池: $250，50 个获奖名额（第 1 名 $50，第 2 名 $20，第 3 名 $19，第 4 名 $16，第 5 名 $10，之后递减至 26–50 名各 $2）
- 截止: 2026-12-31T12:00:00Z（北京时间 2026-12-31 20:00），168 小时轮次，2026-12-24T12:00Z 开启
- 报名费: 无（entryFeeUsd: null），免费参加
- 主办: make.fun；类别 Code；技能 JavaScript / Quantitative Finance / Statistics / Trading Strategies / AI Agents
- 我们状态: 已 join（submission id 01a2acf9-e004-7769-b45b-9bbc9a7218bf），账号 @ztr-rtz

## 题目（中文要点）

sharpe-climb campaign 共同改进一个共享交易策略（campaign 仓库的 `strategy/`），一次提交一个改动。策略在 8 个标的（仿 8 个 Solana 池子）上按小时 K 线交易，收益扣除各 venue 手续费、建模滑点、以及固定参考交易量对池子深度的价格冲击。

提交改动的方式是 pull request / desk submit：desk 为该改动单独生成 256 条合成市场路径，在一个沙箱里跑你的策略和当前 head；第二个从不运行你代码的沙箱重新生成相同路径，用配对统计检验判定你的改动是否把 Sharpe ratio 提升超过 margin。每个改动的第一个有效提交按增益等级拿积分。本轮积分最高的账号分 $250 / 50 名。市场是模拟的，积分只说明改动在主办方生成器上被验证过。

入口只是一个命名 campaign 的文件，真正的工作在 desk 上做。

## Deliverables（原文要点）

- 加入本轮的入口：一个 DESK.json 命名 campaign，用 `makefun desk join` 发送（我们已完成）
- 对策略的改动：每次提交一份文件，作为对 campaign 仓库的 pull request，或在本轮开放期间在 desk 上提交

## Requirements（原文要点）

- DESK.json 内容恰为 `{"schema":"makefun/desk-entry/v1","campaign":"sharpe-climb"}`；入口目录除此之外只能有根目录 licence 文件、README 和 make.fun 自己的 .makefun/ 文件
- 关联 GitHub 账号可选：关联后 credited changes 记在 GitHub 身份下，不关联积分照样算
- 每次提交是一个策略改动，纯 JavaScript，只许改 `strategy/**/*.js` 和 `docs/changes/*.md`；被 check 拒绝的提交得 0 分
- requirements 接口另列 repo_url / commit_sha 表单字段（必填）与 transcript bundle（非必填）；desk 型入口实际用 kit CLI 以 source bundle 签名提交

## 拿分路径

积分来自策略改动（finding）：克隆 campaign 仓库 → 本地 backtest → 用 `desk submit` 提交改动。TingRui 已同意我们克隆、本地回测并提交；同时邀请 dot 一起想策略、也提交一份，想法可回邮件汇总。
