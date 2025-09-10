
# Walmart Stock Price Forecasting (Adj Close)

This project analyzes and forecasts Walmart’s **Adjusted Close** stock prices using time series methods. The main focus is on exploring historical data and applying an ARIMA model to predict future trends.

## Contents
- **Notebook (.ipynb):** Google Colab notebook with visualization, and ARIMA forecasting.
- **Forecast Plot:** Comparison of predicted vs. actual Adjusted Close prices with confidence intervals.

## Results
The ARIMA model was able to:
- Capture the **overall price level** of Walmart’s stock.
- Keep most actual prices within the forecast’s expected range.
- However, it struggled to follow **short-term ups and downs**, showing a flatter trend compared to the real data.

## Tools Used
- Python (Google Colab)
- Pandas, NumPy
- Matplotlib, Seaborn
- Statsmodels (ARIMA)
