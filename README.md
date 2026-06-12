# Dynamic Trading Strategy Design

## Overview

This project explores the design and evaluation of regression-based statistical arbitrage strategies using historical equity market data. The objective is to compare the performance of a simple pairs trading approach against more complex multi-factor models and assess whether increased model complexity leads to better trading outcomes.

Three trading strategies are implemented and evaluated:

1. **Pairs Trading Strategy (Baseline)** using a linear relationship between AAPL and MSFT.
2. **PCA Multi-Factor Model** using latent factors extracted from a universe of large-cap stocks.
3. **Custom Factor Model** using momentum, volatility, and mean-reversion features derived from AAPL returns.

The strategies are trained on 2019 data and evaluated out-of-sample on 2020 data, allowing analysis under both normal and highly volatile market conditions during the COVID-19 period.

---

## Dataset

* Source: Yahoo Finance (`yfinance`)
* Assets: Approximately 20 large-cap U.S. stocks across multiple sectors
* Period: January 2019 – December 2020
* Frequency: Daily closing prices

### Preprocessing

* Converted prices to daily returns
* Removed assets with incomplete data
* Standardized features where required
* Split data into:

  * Training Set: 2019
  * Testing Set: 2020

---

## Methodology

### 1. Pairs Trading Strategy

* Selected AAPL and MSFT based on their historical relationship
* Estimated a linear regression model
* Generated trading signals from residual z-scores
* Entered positions when residuals deviated beyond predefined thresholds
* Closed positions upon mean reversion

### 2. PCA Multi-Factor Model

* Applied Principal Component Analysis (PCA) to stock returns
* Used principal components as explanatory factors for AAPL returns
* Generated trading signals from model residuals
* Evaluated whether latent market factors improve tradable signal generation

### 3. Custom Factor Model

Constructed a regression model using:

* Momentum
* Volatility
* Mean-Reversion indicators

Residuals were converted into trading signals using the same framework as the other models.

---

## Trading Strategy Implementation

For all models:

* Residuals were normalized using z-scores
* Positions were generated using threshold-based rules
* Returns were calculated using lagged positions to avoid look-ahead bias
* Transaction costs were incorporated whenever positions changed

---

## Performance Evaluation

Strategies were evaluated using:

* Cumulative Returns
* Sharpe Ratio
* Out-of-Sample Performance
* Impact of Transaction Costs

Additionally, model performance was compared across different market regimes:

* Pre-COVID market environment (2019)
* COVID-driven market volatility (2020)

---

## Key Findings

* The pairs trading strategy produced the most consistent out-of-sample performance.
* Higher statistical fit did not necessarily translate into better trading performance.
* The PCA model captured common market movements but generated weaker trading signals.
* The custom factor model achieved strong in-sample results but exhibited signs of overfitting.
* Transaction costs materially reduced profitability, particularly for frequently traded strategies.
* Simpler models with clear economic intuition often outperformed more complex alternatives.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Statsmodels
* Matplotlib
* yFinance

---

## Future Improvements

Potential extensions include:

* Dynamic entry and exit thresholds
* Alternative factor selection techniques
* Cointegration-based pair selection
* Portfolio-level statistical arbitrage across multiple assets
* Walk-forward validation and rolling model retraining
* Reinforcement learning or machine learning approaches for signal generation
* More realistic transaction cost and slippage modelling

---

## Disclaimer

This project was developed for educational and research purposes. It does not constitute investment advice and should not be used as the sole basis for investment decisions.
