# Trader Performance vs Market Sentiment
**Primetrade.ai — Data Science Intern Assignment**

---

## Setup

```bash
pip install pandas numpy matplotlib seaborn
```

## How to Run

1. Clone / download this repo.
2. Place your two CSV files in the same folder as the notebook:
   - `sentiment.csv` — Bitcoin Fear/Greed sentiment dataset
   - `trader.csv` — Hyperliquid historical trades dataset
3. Open `Partho_Trader_Sentiment_Analysis.ipynb` in Jupyter:
   ```bash
   jupyter notebook trader_sentiment_analysis.ipynb
   ```
4. Run all cells top-to-bottom (`Kernel → Restart & Run All`).
5. Five charts will be saved to the working directory automatically.

---

## Methodology

**Data Preparation:**  
Both datasets were loaded, audited for missing values and duplicates, and timestamps were normalised to daily UTC dates. The two datasets were inner-joined on date, giving a clean merged dataframe of daily trader metrics aligned with the sentiment label for that day.

**Key metrics computed per trader per day:** daily PnL (sum of `closedPnL`), win rate (% of trades with positive PnL), average trade size, average leverage, long/short ratio, and trade count.

**Analysis:**  
- Compared PnL, win rate, and a drawdown proxy (loss-day rate) between Fear and Greed days.  
- Compared behavioral metrics (leverage, frequency, long bias, size) across sentiment regimes.  
- Segmented traders into three groups: high vs low leverage, frequent vs infrequent, and consistent winners vs inconsistent (Sharpe-like proxy = avg daily PnL / std of daily PnL).

---
## Workflow
- Data cleaning and preprocessing
- Merging sentiment and trader datasets
- Behavioral analysis (PnL, trade size, frequency)
- Trader segmentation
- Strategy recommendations
- Exploratory predictive model

## Key Insights
- Market sentiment impacts trader profitability
- Traders reduce exposure during fear periods
- Profitability concentrated among small group of traders

## Strategy Ideas
- Reduce risk during fear sentiment
- Increase controlled exposure during greed
- Allocate capital toward consistent performers

## Tech Used
Python, Pandas, Matplotlib, Seaborn, Scikit-learn

