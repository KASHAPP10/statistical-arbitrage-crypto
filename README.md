# Statistical Arbitrage & Cross-Sectional Mean Reversion in Crypto

An institutional-grade statistical arbitrage framework evaluating cross-sectional mean-reversion strategies across major cryptocurrency trading pairs.

## 📌 Project Overview
This project explores time-series and cross-sectional mean reversion across 10 major crypto assets (`BTC`, `ETH`, `SOL`, `DOGE`, `ADA`, `XRP`, `LTC`, `LINK`, `AVAX`, `DOT`) using 4-hour OHLCV data. 

The strategy ranks assets based on rolling Z-scores, taking market-neutral long positions in oversold assets and short positions in overbought assets.

## 🛠️ Key Methodology & Institutional Enhancements

* **Cross-Sectional Portfolio Construction:** Replaced single-asset backtesting with a dollar-neutral 10-coin portfolio (Long top $N$ oversold, Short top $N$ overbought).
* **Strict Out-of-Sample (OOS) Testing:** Chronological 70% Train / 30% Test split to prevent look-ahead bias and over-fitting during hyperparameter grid searches.
* **Realistic Fee & Slippage Drag:** Evaluates strategy turnover across gross (0 bps), maker (4 bps), taker (10 bps), and conservative all-in (20 bps) fee tiers.
* **Daily Resampled Metrics:** Aggregates sub-daily returns to daily frequencies (`.resample('1D').sum()`) with annualization ($\sqrt{365}$) for realistic Sharpe ratio estimation.
* **Benchmark Relative Attribution:** Uses OLS regression against BTC daily returns to isolate Beta ($\beta$), Annualized Alpha ($\alpha$), and Alpha $t$-statistics.

## 📊 Performance Summary (Out-of-Sample Holdout)

Evaluating optimal parameters on the unseen 30% test split under a conservative **20 bps fee assumption**:

| Metric | Holdout Result |
| :--- | :--- |
| **Annualized Net Return** | -98.49% |
| **Daily Resampled Sharpe** | -6.33 |
| **Max Drawdown** | -52.28% |
| **Beta vs. BTC** | 0.23 |
| **Annualized Alpha** | -402.82% |
| **Alpha $t$-stat** | -2.48 |

### 💡 Key Takeaway
While high-frequency cross-sectional mean reversion demonstrates strong **gross alpha** (0 bps), high portfolio turnover (~3,185x capital) causes total net decay under taker fee assumptions. This highlights the critical importance of transaction cost modeling in quantitative strategy development.

## 🚀 How to Run Locally

```bash
# Clone the repository
git clone [https://github.com/KASHAPP10/statistical-arbitrage-crypto.git](https://github.com/KASHAPP10/statistical-arbitrage-crypto.git)
cd statistical-arbitrage-crypto

# Install required packages
pip install pandas numpy ccxt statsmodels matplotlib
