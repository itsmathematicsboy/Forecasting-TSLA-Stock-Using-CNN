# Short-Term Price Estimation of TSLA Stock Using Exponential Moving Average (EMA)

## Overview
This project explores short-term stock price estimation of Tesla, Inc. (TSLA) using the Exponential Moving Average (EMA) as a baseline time series method.  
The main objective is to evaluate how well EMA can estimate short-term price movements using limited historical data.

EMA is treated as a **trend estimation and baseline model**, not as a full forecasting model.

---

## Dataset
- Asset: **TSLA (Tesla, Inc.)**
- Market: US Stock Market
- Frequency: **Daily**
- Period: **1 year (~254 trading days)**
- Source: **Yahoo Finance (via yfinance)**

### Features Used
- Open
- High
- Low
- Close
- Volume

### Target Variable
- **Close Price**

---

## Methodology

### Exponential Moving Average (EMA)
EMA is a smoothing technique that assigns more weight to recent prices, making it responsive to short-term price changes.

In this project:
- EMA window used: **EMA(10)**
- EMA is used as a **one-step-ahead estimator** by shifting the EMA value:
