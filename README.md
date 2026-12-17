# Stock Analyzer Dashboard

Type a ticker and see the price chart, the company's ratios and its recent news on one page. Built with Streamlit. The interface is in Spanish.

![Dashboard](screenshot.png)

*Screenshot made with synthetic data.*

## What it shows

- **Technical signal.** Four rules (RSI, MACD, Bollinger Bands and the 20/50-day moving averages) each add or subtract up to 2 points. A total of +4 or more is BUY, -4 or less is SELL, and anything in between is HOLD.
- **Valuation.** P/E, P/B, PEG, ROE and net margin add up to a verdict, from undervalued to very overvalued. Every ratio appears next to its reference value.
- **News sentiment.** Recent headlines in English, scored from -1 to +1 with VADER.

## Run it

```bash
git clone https://github.com/diegofcaleya/stock-analyzer-dashboard.git
cd stock-analyzer-dashboard
pip install -r requirements.txt
streamlit run app.py
```

Prices and ratios come from Yahoo Finance through `yfinance`. For the news section, create a free [NewsAPI](https://newsapi.org) key and put it in a `.env` file:

```
NEWSAPI_KEY=your_key
```

Without a key, everything else still works.

## Limits

- The signal has not been backtested. The rules and thresholds are common rules of thumb, not something I estimated from data.
- Some rules pull in opposite directions: RSI and Bollinger reward a falling price, while the moving averages reward a rising one. That is why most stocks end up as HOLD.
- The valuation uses the same thresholds for every sector, so banks and tech companies are judged by the same ruler.
- VADER was built for social media, not for financial news.

This is a learning project, not investment advice.

## Code

| File | What it does |
|---|---|
| `app.py` | Page layout and charts |
| `modules/data.py` | Downloads prices and company data |
| `modules/indicators.py` | Moving averages, Bollinger Bands, RSI and MACD |
| `modules/signals.py` | Turns the indicators into BUY, HOLD or SELL |
| `modules/valuation.py` | Scores the ratios |
| `modules/news.py` | Finds headlines and scores their sentiment |
