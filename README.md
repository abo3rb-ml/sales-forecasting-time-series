# Sales Forecasting (Time Series)

> Project 14 of my ML roadmap, Part 6: Experiments & Time

Forecast sales starting from simple baselines, then LightGBM with lag features, validated with a time-based walk-forward split.

## 🎯 Goals
- Baselines first: Naive (last value) and Moving Average.
- LightGBM with lag and rolling-window features.
- Time-based walk-forward validation (no random split).
- Evaluate with MAPE.

## 🧠 Understanding Check
- Why might a complex model fail to beat a simple baseline?
- Why is a random split wrong for time series?

## 📂 Project Structure
- `plan.md`: problem, metric and predictions (written before any code)
- `src/`: scripts, added step by step
- `reports/`: generated charts
- `lessons.md`: what I learned

## 📊 Data
Store Item Demand Forecasting (Kaggle): daily sales for 50 items across 10 stores over 5 years.

## 🚀 How to Run
```bash
pip install -r requirements.txt
```
_Run steps will be added as the project is built._

## 🚧 Status
Planning: `plan.md` must be completed before writing any code.
