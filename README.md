# Portfolio Optimization

**Author:** Shawn Wen

<p align="center">
  <img src="figures/cumulative_returns_rolling_portfolios.png" width="750">
</p>

<p align="center">
  <em>Out-of-sample cumulative returns of rolling portfolio strategies.</em>
</p>

This project analyzes a five-asset Vanguard ETF universe through three sequential notebooks: exploratory risk analysis, mean-variance portfolio optimization, and dynamic rolling-window backtesting.

---

## Overview

This project studies portfolio construction and risk management using a diversified universe of Vanguard ETFs in R. The analysis combines exploratory data analysis, modern portfolio theory, downside risk measurement, and rolling-window backtesting to evaluate both in-sample and out-of-sample portfolio performance.

The project is organized into three sequential notebooks:

1. **Data and Risk Analysis** — analyzes return behavior, volatility, dependence structure, and downside risk.
2. **Portfolio Optimization** — constructs efficient portfolios under different investment constraints using mean–variance optimization.
3. **Dynamic Portfolio Strategy** — evaluates rolling portfolio strategies through out-of-sample backtesting.

The study focuses on how diversification, portfolio constraints, and estimation uncertainty affect portfolio allocation and investment performance over time.

---

## ETF Universe

| Ticker | Asset Class |
|--------|-------------|
| VTI | U.S. Equities |
| BND | Fixed Income |
| VEA | Developed International Equities |
| VWO | Emerging Market Equities |
| VIG | Dividend-Oriented Equities |

---

## Notebooks

### 01 — Data and Risk Analysis

Exploratory analysis of ETF return behavior, volatility, and downside risk.

- Downloads monthly adjusted prices from Yahoo Finance (starting April 2020)
- Computes monthly simple returns and equity curves
- Produces diagnostic plots (histogram, boxplot, Q-Q plot, ACF) for VTI and BND
- Reports descriptive statistics: mean, volatility, skewness, kurtosis
- Estimates 95% confidence intervals for mean and volatility
- Calculates Sharpe ratios with bootstrap standard errors
- Estimates Value-at-Risk (VaR) at the 1% and 5% levels
- Computes rolling moments to examine time-varying return behavior

Key finding: VTI delivered the highest average return; BND the lowest volatility. Mean returns are estimated with substantially more uncertainty than volatility estimates.

**Key Outputs:**

- `data/prices.csv` — monthly adjusted ETF prices
- `data/returns.csv` — cleaned monthly return series
- `growth_of_1_dollar.png` — cumulative growth comparison
- `rolling_expected_returns.png` — rolling expected return estimates
- `mean_volatility_tradeoff.png` — risk-return scatterplot

---

### 02 — Portfolio Optimization

Mean-variance optimization across the five ETFs under various constraints.

- Constructs a baseline equally-weighted portfolio (EWP)
- Solves for the unconstrained global minimum variance portfolio (GMVP)
- Plots the efficient frontier with and without short-sale constraints
- Evaluates the no-short-sales GMVP (collapses to 100% BND)
- Attempts tangency portfolio construction — infeasible in the full sample because all portfolio expected returns fall below the risk-free rate
- Re-runs analysis excluding BND to assess robustness; tangency portfolio becomes feasible
- Compares VaR across EWP, GMVP, and no-short-sales GMVP for a $100,000 investment
- Examines allocation behavior under specific return targets

Key finding: BND dominates minimum-variance allocations due to its low standalone volatility. Short-sale constraints shift the efficient frontier inward and eliminate diversification benefits from leverage.

**Key Outputs:**

- `correlation_heatmap.png` — heatmap visualization of ETF return correlations
- `efficient_frontier.png` — efficient frontier with ETF allocations and benchmark portfolios
- `efficient_frontier_capital_market.png` — efficient frontier with Capital Market Line and tangency portfolio

---

### 03 — Dynamic Portfolio Strategy

Out-of-sample backtesting using a 36-month rolling estimation window.

- Implements rolling-window rebalancing: weights estimated on trailing 36 months, applied to the following month
- Strategies evaluated: Equal-Weight, rolling GMVP, rolling Tangency, 60/40 (stocks/bonds)
- Compares cumulative returns, annual volatility, Sharpe ratios, and maximum drawdown

**Out-of-sample results (backtest period starting May 2023):**

| Strategy | Annual Return | Annual Volatility | Sharpe | Max Drawdown |
|----------|--------------|-------------------|--------|--------------|
| Equal-Weight | 10.48% | 10.10% | 0.822 | 8.62% |
| GMVP | 0.45% | 6.39% | -0.241 | 5.77% |
| Tangency | 10.48% | 10.10% | 0.822 | 8.62% |
| 60/40 | **11.22%** | 10.12% | **0.893** | **7.32%** |

Key finding: The traditional 60/40 portfolio delivered the best overall out-of-sample performance. The rolling GMVP reduced volatility but at the cost of substantially weaker returns. The tangency portfolio frequently became infeasible and defaulted to equal weights.

**Key Output:** 

- `cumulative_returns_rolling_portfolios.png` — cumulative performance of rolling portfolio in the out-of-sample backtest

---

## Key Quantitative Finance Techniques

- Mean–Variance Optimization
- Efficient Frontier Construction
- Global Minimum Variance Portfolio (GMVP)
- Tangency Portfolio and Capital Market Line
- Rolling-Window Backtesting
- Value-at-Risk (VaR)
- Bootstrap Statistical Inference
- Correlation and Covariance Modeling

---

## Project Structure

```text
portfolio_optimization/
│
├── data/
│   ├── prices.csv
│   └── returns.csv
│
├── figures/
│   ├── growth_of_1_dollar.png
│   ├── rolling_expected_returns.png
│   ├── mean_volatility_tradeoff.png
│   ├── correlation_heatmap.png
│   ├── efficient_frontier.png
│   ├── efficient_frontier_capital_market.png
│   └── cumulative_returns_rolling_portfolios.png
│
├── notebooks/
│   ├── 01_data_and_risk_analysis.Rmd
│   ├── 02_portfolio_optimization.Rmd
│   └── 03_dynamic_portfolio_strategy.Rmd
│
├── output/
│   ├── 01_data_and_risk_analysis.html
│   ├── 02_portfolio_optimization.html
│   └── 03_dynamic_portfolio_strategy.html
│
└── README.md
```
---

## Potential Extensions

- Incorporate transaction costs into backtesting
- Apply shrinkage estimators (e.g. Ledoit-Wolf) to the covariance matrix
- Integrate machine learning return forecasts
