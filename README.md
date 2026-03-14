# Trader Performance vs Market Sentiment
### Data Science / Analytics Intern — Round-0 Assignment | Primetrade.ai

---

## Setup & How to Run

### Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### Place the CSV files in the same folder as the notebook
```
trader_behavior_insights.ipynb
historical_data.csv          ← Hyperliquid trade history
fear_greed_index.csv         ← Bitcoin Fear/Greed Index
```

### Run
Open the notebook and run: **Kernel → Restart & Run All**

---

## Dataset Schemas (Real Data)

### historical_data.csv
| Column | Description |
|--------|-------------|
| Account | Trader wallet address |
| Coin | Asset traded (@107 = BTC perp, AAVE, DYDX) |
| Execution Price | Fill price |
| Size Tokens | Position size in tokens |
| Size USD | Position size in USD |
| Side | BUY / SELL |
| Timestamp IST | Trade timestamp (DD-MM-YYYY HH:MM) |
| Start Position | Position size before trade |
| Direction | Buy / Sell / Open Long / Close Long / Spot Dust Conversion |
| Closed PnL | Realised profit/loss |
| Transaction Hash | On-chain tx hash |
| Order ID | Exchange order ID |
| Crossed | Whether order crossed the spread |
| Fee | Trading fee paid |
| Trade ID | Unique trade identifier |

### fear_greed_index.csv
| Column | Description |
|--------|-------------|
| timestamp | Unix timestamp |
| value | FGI value (0–100) |
| classification | Extreme Fear / Fear / Neutral / Greed / Extreme Greed |
| date | Date (YYYY-MM-DD) |

---

## Notebook Structure

| Section | Description |
|---------|-------------|
| **Part A** | Load, audit, clean, timestamp alignment, merge, metric engineering |
| **Part B1** | Performance (PnL, win rate, drawdown) on Fear vs Greed days |
| **Part B2** | Behavioral shifts: trade frequency, position size, long/short bias |
| **Part B3** | Coin×Direction segments + KMeans day-level clustering |
| **Part B4** | 3 key insights with charts + correlation heatmap |
| **Part C** | 2 actionable strategy recommendations |
| **BONUS** | Gradient Boosting profitability predictor |

---

## Key Insights
1. **Fear days produce significantly lower PnL and win rates**
2. **Larger position sizes during Greed amplify both gains and risk**
3. **BTC perp (@107) is the most sentiment-sensitive asset; AAVE/DYDX are more stable**

## Strategies
1. **Sentiment-Gated Risk Reduction** — Reduce BTC perp sizing 30–40% on Fear days; shift to altcoins
2. **Greed-Phase Momentum + Lock-In** — Scale longs early in Greed; take profits when FGI > 80

---

## Output Charts
- `chart_B1_performance.png` — Box plots: PnL, win rate, drawdown by sentiment
- `chart_B1b_timeline.png` — PnL timeline coloured by sentiment
- `chart_B2_behavior.png` — Behavioral shifts bar chart
- `chart_B2b_longshort.png` — Long/Short bias by sentiment
- `chart_B3_coin_segments.png` — Coin × Direction PnL and win rate
- `chart_B3_elbow.png` — KMeans elbow curve
- `chart_B3_clusters.png` — Day clustering scatter plot
- `chart_B4_insights.png` — 3-panel insight chart
- `chart_corr.png` — Correlation heatmap
- `chart_C_strategies.png` — Strategy recommendations
- `chart_bonus_model.png` — Feature importance

---

*Submitted for: Data Science / Analytics Intern | Primetrade.ai Round-0*
