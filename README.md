# Particle Swarm Optimization for Trading Strategy Optimization

## Overview

This project investigates whether Particle Swarm Optimization (PSO)
can identify robust parameters for technical trading strategies.

Rather than evaluating optimized parameters on the same historical
data used during optimization, the project uses chronological
out-of-sample testing to examine whether PSO-selected parameters
generalize to unseen market data.

The project evaluates several strategies, including:

- Moving Average Crossover
- RSI
- Bollinger Bands
- MACD
- Momentum
- Breakout
- Mean Reversion

The primary finding is that PSO can successfully optimize strategy
parameters in-sample, but optimized performance does not necessarily
persist out-of-sample.


## Research Question

Can Particle Swarm Optimization discover technical trading-strategy
parameters that produce persistent risk-adjusted returns on unseen
financial data?


## Particle Swarm Optimization

Particle Swarm Optimization is a population-based metaheuristic
inspired by collective behavior.

Each particle represents a candidate parameter vector.

For particle i:

v_i(t+1) =
    w*v_i(t)
    + c1*r1*(pbest_i - x_i(t))
    + c2*r2*(gbest - x_i(t))

x_i(t+1) = x_i(t) + v_i(t+1)

where:

- w = inertia weight
- c1 = cognitive coefficient
- c2 = social coefficient
- pbest = particle's best-known position
- gbest = swarm's best-known position


## Methodology

Historical observations are divided chronologically into training
and testing periods.

TRAINING DATA                  TEST DATA
|----------------------------|-------------|
       PSO optimization          Evaluation

PSO only observes the training period.

1. Generate candidate strategy parameters.
2. Backtest each candidate on the training data.
3. Calculate the objective function.
4. Update particle positions and velocities.
5. Select the best training parameters.
6. Freeze those parameters.
7. Evaluate them on the unseen test period.

This prevents the test period from directly influencing the
optimization process.


## Objective Function

The primary optimization objective is the Sharpe ratio:

Sharpe = (Rp - Rf) / sigma_p

where:

- Rp = portfolio return
- Rf = risk-free rate
- sigma_p = volatility of portfolio returns

The optimizer therefore searches for the parameter vector that
maximizes in-sample risk-adjusted performance.


## Backtesting Engine

The project implements a custom backtesting system supporting:

- Long positions
- Short positions
- Transaction costs
- Trade logging
- Realized and unrealized P&L
- Equity tracking
- Maximum drawdown
- Sharpe ratio
- Buy-and-hold benchmarking

Trading signals are shifted before execution to reduce look-ahead
bias.


## Strategies

### Moving Average Crossover

Uses a short and long moving average.

Bullish signal:
Short MA > Long MA

Bearish signal:
Short MA < Long MA

PSO optimizes the lengths of both moving-average windows.


### RSI

[Briefly explain parameters and trading hypothesis.]


### Bollinger Bands

[Briefly explain parameters and trading hypothesis.]


### MACD

[Continue for remaining strategies...]


## Results

Example results:

| Strategy | Train Sharpe | Test Sharpe | Test Return |
|----------|-------------:|------------:|------------:|
| Moving Average | 0.197 | -1.076 | -17.08% |
| RSI | 0.372 | -0.480 | -4.90% |
| Bollinger Bands | 0.357 | -0.746 | -10.68% |
| MACD | -0.473 | -0.470 | -4.51% |
| Momentum | -0.140 | -0.395 | -2.74% |
| Breakout | -0.286 | -0.405 | -2.95% |
| Mean Reversion | 0.579 | -0.476 | -4.89% |

Buy-and-hold returned approximately 7.43% over the test period.


## Key Findings

### 1. Optimization does not imply profitability

PSO successfully identifies parameters that maximize the chosen
training objective. However, finding the mathematical optimum of
the training objective does not establish that the underlying
strategy contains a persistent trading edge.


### 2. In-sample performance did not generalize

Several strategies produced positive training Sharpe ratios but
negative test Sharpe ratios.

For example:

Mean Reversion:
Train Sharpe = 0.579
Test Sharpe  = -0.476

Moving Average:
Train Sharpe = 0.197
Test Sharpe  = -1.076

This suggests parameter instability, regime dependence, overfitting,
or a lack of persistent predictive information in the strategy.


### 3. Some strategies were weak even in-sample

MACD, Momentum, and Breakout produced negative optimized training
Sharpe ratios.

This suggests that PSO's inability to produce profitable
out-of-sample parameters cannot be attributed entirely to
overfitting. In some cases, the underlying strategy specification
itself performed poorly.


### 4. Buy-and-hold outperformed the optimized strategies

The benchmark produced a positive return during the test period,
while all evaluated optimized strategies produced negative returns.

This demonstrates the importance of comparing optimized strategies
against simple benchmarks.


## Limitations

The current experiment has several limitations:

- A single chronological train/test split is used.
- Results may depend heavily on the selected market regime.
- Transaction costs are simplified.
- Slippage and bid-ask spread modeling are limited.
- Parameter spaces are relatively small.
- Technical indicators alone may contain insufficient predictive
  information.
- PSO has not yet been benchmarked against exhaustive grid search
  or random search.


## Future Work

Future extensions include:

- Walk-forward optimization
- Rolling train/test windows
- PSO vs. grid search vs. random search
- Long-only vs. short-only attribution
- Win rate and profit factor
- Trade expectancy
- Average holding period
- Parameter stability analysis
- Improved position sizing
- Volatility/regime filters
- More realistic transaction-cost and slippage models


## Lessons Learned

The central lesson from this project is:

> Optimization cannot manufacture a trading edge.

Metaheuristic algorithms such as PSO can efficiently search large
parameter spaces, but they optimize the objective function presented
to them. They cannot determine whether historical relationships will
persist in unseen markets.

This project also demonstrates the importance of:

- out-of-sample validation
- avoiding look-ahead bias
- benchmark comparisons
- transaction-cost modeling
- distinguishing optimization performance from strategy performance


## Technologies

- Python
- NumPy
- pandas
- Matplotlib
- yfinance
- Object-Oriented Programming
- Particle Swarm Optimization
- Quantitative Backtesting



## Disclaimer

This project is for educational and research purposes only.
The strategies and results presented here should not be interpreted
as financial advice.
