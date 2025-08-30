# Forecasting Indian Benchmark Index Nifty50 with ARIMA

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Project Workflow](#project-workflow)
4. [Modeling Approach](#modeling-approach)
5. [Results](#results)
6. [Setup & Requirements](#setup--requirements)

---

## Project Overview
This project focuses on forecasting the **Nifty50 index**, the benchmark stock index of the Indian equity market, using **ARIMA**, a traditional statistical time series model. The goal is to demonstrate how historical stock price data can be used for predictive analytics and decision-making in finance.

---

## Dataset
- **Source:** Yahoo Finance via `yfinance` Python library  
- **Time Period:** January 1, 2015 – August 29, 2025  
- **Columns Used:**  
  - `Date`  
  - `Close` (primary target for forecasting)  
- **Data Preprocessing:**  
  - Handling missing values  
  - Log transformation and differencing to achieve stationarity  

---

## Project Workflow
1. **Data Collection**  
   - Downloaded historical Nifty50 data using `yfinance`.
2. **Exploratory Data Analysis (EDA)**  
   - Visualized trends, rolling statistics, and distributions.
3. **Stationarity Check**  
   - Applied Augmented Dickey-Fuller (ADF) test.
4. **Data Transformation**  
   - Performed log transformation and first differencing to make the series stationary.
5. **Modeling**  
   - Built and tuned ARIMA `(p,d,q)` model based on ACF/PACF plots.
6. **Training & Validation**  
   - Split dataset into training and test sets.
   - Forecasted future values and compared against actual data.
7. **Evaluation**  
   - Calculated RMSE and MAE metrics.
   - Visualized predictions vs actuals.

---

## Modeling Approach
- **ARIMA Model**:
  - `p` → AR term (lags of dependent variable)  
  - `d` → Differencing to achieve stationarity  
  - `q` → MA term (lags of forecast errors)  
- **Hyperparameter Selection**:
  - Grid search based on **AIC** to find best `(p,d,q)` combination.

---

## Results
- Forecast plots show how ARIMA captures trends and short-term fluctuations of Nifty50.  
- Log differenced series ensures stationarity, improving model reliability.  

---- 

## Setup & Requirements
**Python Version:** >=3.12  

**Dependencies:**
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn yfinance ipykernel
