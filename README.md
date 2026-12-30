# FinanceForecaster

A 4-week data science internship project with SkillMe. I use real stock prices for Apple (AAPL) and Nvidia (NVDA) to explore trends, create features, build a simple forecasting model and finish with a dashboard.

> **Disclaimer:** This project is for educational purposes only and is **not financial advice**.

## Progress

| Week | Task | Status |
|---|---|---|
| 1 | [Pull stock data and explore trends](notebooks/week_one_stocks_trends.ipynb) | Done |
| 2 | [Clean data and engineer trading features](notebooks/week_two_features.ipynb) | Done |
| 3 | [Forecast prices with linear regression](notebooks/week_three_forecasting.ipynb) | Done |
| 4 | Streamlit dashboard and write-up | Not started |

## Week 2 result

The graph shows each stock's closing price with its 20-day and 50-day averages. A buy signal appears when the 20-day average crosses above the 50-day average, and a sell signal when it crosses below.

![Apple and Nvidia prices with buy and sell signals](reports/stock_price_ma.png)

| Stock | Buy signals | Sell signals |
|---|---|---|
| Apple | 6 | 7 |
| Nvidia | 6 | 6 |

## Week 3 result

I trained a linear regression model for each stock to predict the next day's closing price. I tested it on the last 91 days and compared it with a naive guess that the price will stay the same as today.

| Stock | Model MAE | Naive MAE | Model RMSE | Naive RMSE |
|---|---|---|---|---|
| Apple | 3.63 | **3.56** | 4.66 | **4.60** |
| Nvidia | 5.31 | **4.99** | 7.66 | **7.29** |

These are average mistakes in dollars, so lower is better. **The model did not beat the naive guess for either stock.** Its predictions often follow sharp price moves about one day late.

![Actual and predicted prices for Apple and Nvidia](reports/actual_vs_predicted.png)

## How to run

You need Python 3 and an internet connection.

```
git clone https://github.com/Taongajere/finance-forecaster.git
cd finance-forecaster
python -m venv .venv
.venv\Scripts\activate
pip install pandas numpy matplotlib seaborn yfinance scikit-learn ipykernel
```

On Mac or Linux, use `source .venv/bin/activate` instead of `.venv\Scripts\activate`.

Then open a notebook from the `notebooks` folder in VS Code or Jupyter, choose the `.venv` kernel and click **Run All**.

The Week 2 and Week 3 notebooks use the files already saved in `data/raw`, so you can run either one on its own. Running Week 1 again downloads newer prices over the saved ones, and the Week 2 and Week 3 results will no longer match.

## Folders

| Folder | Contents |
|---|---|
| `data/raw` | Downloaded prices, and the Week 2 features for each stock |
| `data/intermediate` | Cleaned prices, with the missing trading day added |
| `notebooks` | One notebook per week |
| `reports` | Saved graphs |
| `src` | Folder paths used by the notebooks |
