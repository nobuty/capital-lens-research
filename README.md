# CapitalLens | Portfolio Risk & Research Lab

An independent, AI-assisted portfolio prototype using deterministic **synthetic** return data across four Kenya-inspired illustrative exposures: equities, sovereign bonds, money market instruments, and a USD-linked sleeve. Not affiliated with any investment bank. All data is fictional; this is not live market research, a backtest of actual instruments, or investment advice.

## Live demo

https://capitallens-research.centeredmug64.chatgpt.site

## What the dashboard demonstrates

- Long-only weights validated to 100%, normalizing optional draft weights and applying presets.
- Daily-rebalanced, KES-based portfolio and 70/30 synthetic equity/bond benchmark over 63, 126 or 252 generated weekdays.
- Compounded return, value, active return, annualized sample volatility, max drawdown, historical 95% VaR and expected shortfall.
- Exact linked KES attribution (before display rounding) and instantaneous preset stress scenarios.
- Download filtered analysis and raw synthetic data; no accounts or external dependencies.

## Reproduce

Serve the static files in repository root using a local HTTP server, e.g. `python3 -m http.server 8000 `, then open localhost:8000.
Run `node --test model.test.mjs` using Node 20+.

The model is in `model.mjs`. `sample-returns.csv` contains rounded synthetic daily inputs; the browser uses full-precision generated returns (seed 7919). Generated business weekdays are not an official exchange trading calendar.

## Method

Daily portfolio return = sum(weight × asset return). The portfolio and benchmark compound daily, with constant weights reset every observation; no fees, taxes or costs. Starting value is 100 for comparison. Active return = difference in total returns, not a risk-adjusted score. Volatility uses sample variance multiplied by 252 before square root. Maximum drawdown includes the starting index as a possible peak.

For empirical 95% VaR, sort the simulated daily returns and take the loss at the least-severe observation in the worst ceil(5% × n) observations; expected shortfall averages the same tail. Both are floored at zero. This coarse empirical estimator is sensitive to window size and is not a forward risk forecast.

Multi-period KES attribution sums each day's opening portfolio value times weight times asset daily return; it reconciles with end-to-start portfolio P&L. Stress tests are separate instantaneous weighted shocks applied to starting capital, not appended to the historical path.

## Reconciliation example

Default weights 45% equity, 30% bonds, 15% cash, 10% USD. For KSh 1,000,000 across 252 simulated weekday observations:
- Total portfolio return +13.61%; synthetic benchmark +16.15%.
- Annualized volatility 8.84%; maximum drawdown −4.93%.
- Ending value KSh 1,136,077; linked P&L KSh 136,077 before rounding.
- Hypothetical equity sell-off (−12%, −2%, 0%, +4% respectively) gives −5.60% / −KSh 56,000 stress impact.

Ten executable unit tests cover data determinism, allocations, correct compounding, risk estimates, attribution reconciliation, scenario results and CSV checks.

## Scope

Static front end only; no brokerage connectivity, order execution, portfolio advice, private financial data, actual client work or employer affiliation. The design and implementation were developed with AI assistance as a personal educational portfolio prototype.
