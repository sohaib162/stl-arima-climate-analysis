# Temperature Trends Analysis - Algiers

A time series analysis project examining temperature patterns in Algiers, Algeria using ARIMA modeling.

## Project Overview

This project analyzes monthly average temperature data from Algiers (2002-2023) to identify trends, seasonal patterns, and forecast future temperatures.


## Dataset

- **Source:** [Kaggle - Algiers Weather Data](https://www.kaggle.com/datasets/bekkarmerwan/algiers-weather-data-2002-2023)
- **Original data:** Open-Meteo.com
- **Processing:** Daily readings aggregated to monthly averages

## Analysis Approach

1. **Exploratory Data Analysis** - Statistical summaries and visualizations
2. **Stationarity Testing** - ADF test confirmed stationary data
3. **Decomposition** - STL analysis revealed strong seasonal patterns
4. **Model Selection** - Grid search identified ARIMA(2,0,3) as optimal
5. **Forecasting** - Generated predictions for 2025

## Key Findings

- Strong seasonal temperature cycles with summer peaks and winter lows
- No significant long-term trend detected
- Model achieved reasonable predictive accuracy (MAPE: 9.15% on test set)

## Files

- `Report.ipynb` - Complete analysis notebook (R)
- `Algiers_Weather_Monthly_Temperature_Mean.csv` - Dataset


## Running the Analysis

Open and run [Report.ipynb](Report.ipynb) in Jupyter with an R kernel.
