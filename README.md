# The Quant Papers

An annotated index of **135 quantitative-finance papers** you should read in
2027 — sourced from [localquant.dev](https://localquant.dev) by @localminimaa
(no paywalls, verified links only). This repo organizes them into 7 categories,
summarizes the ones that matter for *building*, and links each to its
implementation in the sibling projects.

## The 7 categories

| Category | Count | The takeaway |
|---|---|---|
| **Factors** | 43 | Value, momentum, carry, low-vol, quality — the proven cross-sectional alphas |
| **Microstructure** | 31 | How order books, spread, and impact actually work (for execution + market making) |
| **Risk** | 23 | Volatility models + the "don't fool yourself" backtest math |
| **Machine learning** | 15 | Modern cross-sectional prediction, deep LOB models, RL trading |
| **Classics** | 10 | Markowitz, CAPM, Black-Scholes, EMH, prospect theory |
| **Portfolio** | 7 | Kelly, Black-Litterman, HRP, volatility-managed sizing |
| **Stat arb** | 6 | Pairs, cointegration, residual/mean-reversion trading |

Full list with citations + URLs: `papers.json`.

## The five ideas that actually repeat across the list

1. **Momentum** — the single most robust signal (a century of evidence, all asset classes)
2. **Value** — cheap beats expensive everywhere
3. **Carry** — earn the risk premium for holding the thing people avoid
4. **Low-volatility / Betting-Against-Beta** — low-beta *levered* beats high-beta
5. **Mean reversion / stat arb** — short-term overreaction → pairs/cointegration trades

## The meta-lesson (more valuable than any single strategy)

The edge isn't the signal — it's the **disciplined, multiple-testing-aware way
you validate it**. Deflated Sharpe, Probability of Backtest Overfitting, the
Harvey-Liu-Zhu t-stat hurdle, and "publication destroys predictability" all
point the same way: a backtest you searched for is optimistic. This is why the
`backtest-validator` repo exists and why it's wired into every strategy here.

## The build map

| Paper cluster | Project | Status |
|---|---|---|
| Deflated Sharpe / PBO / multiple testing | `backtest-validator` | ✅ built + tested |
| Time-series momentum (Moskowitz-Ooi-Pedersen) | `momentum-engine` | ✅ built + backtested |
| Pairs / cointegration (Gatev, Avellaneda-Lee) | `pairs-arb` | ✅ built + backtested |
| Avellaneda-Stoikov | `market-maker` | ✅ built + simulated |

## How to monetize (in order of realism)

1. **Trade it** — deploy the strategies that *survive validation* on a live stack
2. **Content** — quant explainer videos from this index (audience → brand → affiliate/course)
3. **Product** — a public quant-tools index (the localquant.dev playbook itself)

## Honest current backtest results (2027-01-01, crypto, daily)

- Momentum (6 assets): avg deflated Sharpe **0.333** — below the trust bar
- Pairs (3 pairs): deflated Sharpe **0.000** — no edge

These are *correct* findings, not failures: the validator's whole job is to stop
you from trading a strategy that only looks good because you searched for it.
