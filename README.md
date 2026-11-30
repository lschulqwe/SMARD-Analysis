# SMARD Analysis
A small project I did to get familiar with Python for data analysis, using public data on the German electricity market. AI tools were used during the project.

The notebooks are commented in German. Code and plots are in English.

## Data

Hourly data from [SMARD](https://www.smard.de) (Bundesnetzagentur): day-ahead prices for DE/LU and AT, grid load, residual load, wind and solar generation, and wind and solar forecasts.

The data is downloaded via the public SMARD API in `01_loading_data.ipynb` and is not included in this repository.
Source: Bundesnetzagentur | SMARD.de, licensed under CC BY 4.0.

## Notebooks

| Notebook | Content |
|---|---|
| `01_loading_data` | Downloading the data from the SMARD API, completeness checks |
| `02_exploring_data` | Data cleaning and exploratory analysis of prices, price spreads, daily and weekly patterns, and renewables |
| `03_price_drivers` | Regressions of the price on residual load, wind and solar; negative prices |
| `04_time_series` | Seasonal decomposition, stationarity tests, autocorrelation, volatility (GARCH) |
| `05_forecasting` | Day-ahead price forecast with naive benchmarks, linear regression and gradient boosting |

## Structure

```
notebooks/   analysis notebooks 01 to 05
src/         helper functions (data download, data quality check)
data/        local data (not tracked)
```

## Setup

```
pip install -r requirements.txt
```

Then run the notebooks in order, starting with `01_loading_data.ipynb`.
