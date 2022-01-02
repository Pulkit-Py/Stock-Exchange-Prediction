# Stock Exchange Prediction

A Jupyter notebook that models the daily closing price of Indian (NSE) stocks with **XGBoost**, using daily price data for 23 companies from 2000 to April 2021.

> For learning only. This is not financial advice.

## What it does

1. Loads the price history of the company you choose
2. Explores the data with a correlation heatmap and a closing price chart
3. Builds features: 3-day rolling means, 7-day rolling standard deviations, month, day and weekday
4. Trains an `XGBRegressor` on data before 2018 and validates it on 2018 onwards
5. Plots feature importance and actual vs predicted prices

## Dataset

The CSV files are in [`dataset/stock_dataset`](dataset/stock_dataset). Enter one of these symbols when the notebook asks:

`AXISBANK` `BAJAJ-AUTO` `BAJAJFINSV` `BPCL` `BRITANNIA` `COALINDIA` `DRREDDY` `HDFC` `HINDALCO` `HINDUNILVR` `INDUSINDBK` `INFY` `KOTAKBANK` `MARUTI` `POWERGRID` `SBIN` `SHREECEM` `TATAMOTORS` `TECHM` `ULTRACEMCO` `UPL` `VEDL` `ZEEL`

Some companies start later than 2000. `INFRATEL.csv` is empty, so it cannot be used.

## Run it

```bash
git clone https://github.com/Pulkit-Py/Stock-Exchange-Prediction.git
cd Stock-Exchange-Prediction
pip install notebook numpy "pandas<2" matplotlib seaborn scikit-learn "xgboost<2" tensorflow
jupyter notebook main.ipynb
```

The notebook was written for older versions of pandas and XGBoost, so use a Python version that supports them. TensorFlow is imported but not used for the model, so you can delete that import and skip installing it.

## Limitations

- The features include the same day's open, high, low and VWAP. The model therefore estimates a day's close from that day's trading and **does not forecast future prices**.
- Training and validation prices are scaled separately, which makes the validation score look better than it would in real use.

## Ideas for improvement

- Use only information from previous days
- Fit the scaler on training data only
- Compare against a simple baseline, such as yesterday's close

## Author

[Pulkit Saini](https://github.com/Pulkit-Py)
