# Time Series Analysis and Forecasting

SARIMA-based time series modeling with synthetic data generation and prediction.

## Overview

This notebook demonstrates complete time series analysis workflow:
1. Synthetic data generation with trend and seasonality
2. Component decomposition and visualization
3. Autocorrelation analysis (ACF/PACF)
4. Stationarity testing
5. SARIMA model fitting
6. 12-month forecasting with confidence intervals

## Methodology

### Data Generation

Creating 5 years of monthly data with:
- **Linear Trend**: Y_trend = 100 + 2t
- **Seasonal Pattern**: Y_seasonal = 20 * sin(2πt/12)
- **Random Noise**: Y_noise ~ N(0, 5)
- **Complete Series**: Y = Y_trend + Y_seasonal + Y_noise

### Analysis Steps

**1. Component Visualization**
- Plot complete series and individual components
- Understand contribution of each element

**2. Autocorrelation Analysis**
- ACF: Identify overall correlation structure
- PACF: Determine direct dependencies

**3. Stationarity Testing**
- Augmented Dickey-Fuller (ADF) test
- Check for unit roots

**4. SARIMA Modeling**
- Model: SARIMA(1,0,1)(1,0,1)[12]
- Parameters: p=1, d=0, q=1 (non-seasonal)
- Seasonal: P=1, D=0, Q=1, s=12
- Fit using maximum likelihood

**5. Forecasting**
- Generate 12-month predictions
- Calculate 95% confidence intervals
- Visualize historical data with forecast

## Requirements

```bash
pip install pandas numpy matplotlib statsmodels
```

## Usage

Run all cells sequentially to:
- Generate synthetic time series
- Perform complete analysis
- Produce forecast visualizations

## Key Concepts

- **Trend**: Long-term movement direction
- **Seasonality**: Regular periodic patterns
- **Stationarity**: Statistical properties constant over time
- **ARIMA**: AutoRegressive Integrated Moving Average
- **SARIMA**: Seasonal ARIMA for periodic data

## Results

The notebook provides:
- Component decomposition plots
- ACF/PACF correlograms
- Stationarity test results
- Model diagnostics (residuals, Q-Q plot)
- 12-month forecast with confidence bands
- Forecast statistics table

## Educational Goals

- Understanding time series components
- Identifying patterns through correlation analysis
- Testing statistical assumptions
- Applying SARIMA for seasonal data
- Interpreting forecast uncertainty

---

*Project for Time Series Analysis coursework*
