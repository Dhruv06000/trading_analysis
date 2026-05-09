# Bitcoin Market Sentiment × Hyperliquid Trader Performance Analysis

Exploring the relationship between the Bitcoin Fear & Greed Index and trader performance on Hyperliquid — a data analysis assignment submission.

---

## Datasets

| File                        | Description                                                         |
| --------------------------- | ------------------------------------------------------------------- |
| `data/historical_data.csv`  | Hyperliquid historical trade data (211K+ rows, May 2023 – May 2025) |
| `data/fear_greed_index.csv` | Bitcoin Fear & Greed Index (daily classification + score)           |

---

## Setup

### Requirements

```bash
pip install -r requirements.txt
```

### How to Run

1. Clone this repo and place both CSV files inside the `data/` folder.

2. Launch Jupyter:

```bash
jupyter notebook analysis.ipynb
```

3. Create the charts folder:

```bash
mkdir charts
```

4. Run all cells top to bottom (`Kernel → Restart & Run All`).

Charts are saved automatically to the `charts/` folder.

---

## Project Structure

```
trading_analysis/
├── analysis.ipynb          # Main analysis notebook
├── README.md               # This file
├── ANALYSIS_SUMMARY.md     # 1-page write-up: methodology, insights, recommendations
└── charts/
    ├── 01_avg_pnl_by_sentiment.png
    ├── 02_win_rate_by_sentiment.png
    ├── 03_direction_by_sentiment.png
    ├── 04_trade_size_by_sentiment.png
    ├── 05_heatmap_trader_sentiment.png
    ├── 06_monthly_pnl_sentiment.png
    └── 07_top_coins_fear_vs_greed.png
```

---

## Key Findings (Quick View)

| Metric            | Best Sentiment | Worst Sentiment        |
| ----------------- | -------------- | ---------------------- |
| Avg PnL per trade | Fear ($126)    | Extreme Greed ($46)    |
| Win Rate          | Fear (88.6%)   | Greed (76.1%)          |
| W/L Ratio         | Fear (0.96)    | Extreme Greed (0.52)   |
| Avg Trade Size    | Fear ($7,816)  | Extreme Greed ($3,112) |

> Fear is consistently the best environment for profitable trading. Extreme Greed is the danger zone.

See `ANALYSIS_SUMMARY.md` for full insights and strategy recommendations.
