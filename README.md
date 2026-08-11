# Stockholm Rent Analysis and Forecasting

An exploratory time-series analysis of rental prices in Stockholm using official data from Statistics Sweden (SCB).

The project examines rental price trends from 2016 to 2025 and uses an ARIMA model to produce short-term forecasts for 2026–2028.

## Project Objective

The main objectives of this project are to:

- Explore how rental prices in Stockholm have changed over time.
- Analyze annual changes and patterns in rental prices.
- Examine whether the rent time series is stationary.
- Apply an ARIMA time-series model for short-term forecasting.
- Demonstrate an end-to-end workflow using real-world public data.
  
## Data

The data was obtained from Statistics Sweden (SCB) through the PxWeb API.

The dataset covers Stockholm County from 2016 to 2025 and contains:

- Region
- Rent type
- Year
- Rent per square metre

Two rental measures are included:

- Annual rent per square metre
- New rent per square metre

## Methodology

The analysis was conducted in four stages:

1. **Data Collection** — Rental data was retrieved from the SCB PxWeb API.
2. **Exploratory Data Analysis** — Trends, descriptive statistics, and annual growth rates were examined.
3. **Stationarity Analysis** — The Augmented Dickey-Fuller (ADF) test was used to investigate stationarity.
4. **Time-Series Forecasting** — An ARIMA(1,1,1) model was fitted to the annual rent series to generate short-term forecasts.

## Key Results

The exploratory analysis identified a clear upward trend in Stockholm rental prices over the study period.

### Rental Price Trend

![Stockholm rental price trend](images/Figure_1.png)

For annual rent per square metre:

- Mean: 1,347.2 SEK/m²
- Minimum: 1,150 SEK/m²
- Maximum: 1,655 SEK/m²
- Standard deviation: 166.77 SEK/m²

The original series was found to be non-stationary using the Augmented Dickey-Fuller test.

An ARIMA(1,1,1) model was subsequently fitted to the annual rent series.

### ARIMA Forecast

| Year | Forecasted Annual Rent (SEK/m²) |
|------|--------------------------------:|
| 2026 | 1,748.11 |
| 2027 | 1,838.54 |
| 2028 | 1,926.36 |

![ARIMA forecast for Stockholm rent](images/Figure_2.png)

The model projects continued growth in annual rent per square metre. However, these forecasts should be interpreted cautiously because only ten annual observations were available for model estimation.

## Full Analysis

The complete analysis, including EDA, stationarity testing, ARIMA modeling, diagnostics, and forecasting, is available in:

[View the full analysis notebook](notebooks/rent_analysis.ipynb)

## Technologies

- Python
- Pandas
- Matplotlib
- Statsmodels
- Jupyter Notebook
- SCB PxWeb API

## Limitations

The primary limitation of this analysis is the small sample size. The time series contains only ten annual observations (2016–2025), which limits the reliability of statistical tests and forecasting models.

The ARIMA forecasts should therefore be interpreted as an illustration of time-series methodology rather than precise predictions of future Stockholm rents.

## Future Work

Future extensions could include:

- Longer historical time series
- Municipality-level comparisons within Stockholm County
- Comparison with other Swedish counties
- Inflation-adjusted rental prices
- Household income and housing affordability indicators
- Population and housing supply data