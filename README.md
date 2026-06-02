# Bitcoin Sentiment vs Trader Performance Analysis

## Project Overview
This project analyzes the relationship between Bitcoin Fear & Greed Index sentiment and trader performance using Hyperliquid historical trading data.

The goal is to understand:

- How market sentiment affects trader profitability
- Whether traders perform better during Fear or Greed periods
- Long vs Short position behavior across sentiments
- Trade size patterns under different market conditions
- Performance of top traded coins under different sentiments

---

## Dataset

### 1. Fear & Greed Index
Contains:
- Date
- Fear & Greed Score
- Sentiment Classification

### 2. Hyperliquid Historical Trades
Contains:
- Account
- Coin
- Direction
- Size USD
- Closed PnL
- Timestamp

---

## Analysis Performed

### Data Cleaning & Preparation
- Converted timestamps
- Merged trades with sentiment data
- Removed missing sentiment records

### PnL vs Market Sentiment
- Average PnL
- Total PnL
- Win Rate

### Long vs Short Analysis
- Opening Long vs Opening Short behavior
- Closing Long vs Closing Short profitability

### Trade Size Analysis
- Average trade size
- Median trade size
- Outlier detection

### Coin Analysis
Top traded coins:
- BTC
- ETH
- SOL
- HYPE
- @107

### Activity Analysis
- Trading activity by day of week
- Sentiment-based trade volume

---

## Key Findings

- Extreme Greed showed the highest average trader profitability.
- Fear periods also produced strong profits.
- Short trades performed better during Fear.
- Long trades performed better during Greed.
- SOL showed the strongest performance during Greed.
- BTC remained relatively stable across sentiments.
- Trading activity was highest on weekdays, especially Wednesday.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Author

Deepak Kawate
