# SMARD Analysis
A small project I did to understand the basics of Python for data analysis with the help of AI (Claude), using public data on the German electricity market. It is, of course, not meant to be a complete analysis and, as a learning project, it may contain mistakes; the focus was on getting familiar with Python and on working with AI. 

The notebooks are commented in German; code and plots are in English.

## Data

Hourly data from [SMARD](https://www.smard.de) (Bundesnetzagentur): day-ahead prices for DE/LU and AT, grid load, residual load, wind and solar generation, and wind and solar forecasts.

The data is downloaded via the public SMARD API in `01_loading_data.ipynb` and is not included in this repository. Source: Bundesnetzagentur | SMARD.de, licensed under CC BY 4.0.


## Notebooks

| Notebook | Content |
|---|---|
| `01_loading_data` | Downloading the data from the SMARD API, completeness checks |
| `02_exploring_data` | Data cleaning and exploratory analysis of prices, price spreads, daily and weekly patterns, and renewables |
| `03_price_drivers` | Regressions of the price on residual load, wind and solar; negative prices |
| `04_time_series` | Seasonal decomposition, stationarity tests, autocorrelation, volatility (GARCH) |
| `05_forecasting` | Day-ahead price forecast with naive benchmarks, linear regression and gradient boosting |
