# Forecasting VOO prices with ARIMA and SARIMA

A learning notebook that takes the daily closing price of VOO, an S&P 500 index fund, through a classic time series workflow: a stationarity test, differencing, autocorrelation plots, model fitting and evaluation on the last 20% of the data.

| Model | Test RMSE |
|---|---|
| ARIMA(1, 1, 1) | 28.68 |
| SARIMA, 12-step season | 16.13 |

The data comes from the [Stock Market Dataset](https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset) on Kaggle. This is an exercise, not a trading model: neither result is compared with a simple last-price baseline.
