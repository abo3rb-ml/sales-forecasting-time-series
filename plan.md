# Project 14: Sales Forecasting (Time Series) — Plan

> ✍️ Write sections 1, 3 and 4 **by hand** before any code is written.

## 1. The Problem
<!-- What question are we answering? Who uses the result, and what decision does it drive? -->

## 2. Required Implementations
- Baselines first: Naive (last value) and Moving Average.
- LightGBM with lag and rolling-window features.
- Time-based walk-forward validation (no random split).
- Evaluate with MAPE.

## 3. Success Metrics
<!-- Which metric will judge the result, and why that one? Set a target number. -->
<!-- Hint: when does MAPE break (e.g. days with zero sales)? -->

## 4. Pre-Data Predictions
<!-- What do you expect to happen before seeing the data? Be specific so you can be wrong. -->

## 5. Data
- **Dataset:** Store Item Demand Forecasting (Kaggle): daily sales for 50 items across 10 stores over 5 years.
- ⚠️ Verify the dataset is available before starting.

## 6. Understanding Check
- [ ] Why might a complex model fail to beat a simple baseline?
- [ ] Why is a random split wrong for time series?
