# 📈 Statistical Arbitrage — Crypto Mean-Reversion Strategy

> A systematic, signal-driven mean-reversion strategy applied to cryptocurrency markets (BTC, ETH, SOL, DOGE), with z-score signal generation, grid search parameter optimization, and comprehensive risk-adjusted performance analytics.

---

## 🧠 Strategy Overview

This project implements a **statistical arbitrage / mean-reversion** framework on hourly crypto OHLCV data sourced from Binance US via the `ccxt` library. The core thesis: short-term returns exhibit serial **negative autocorrelation** — assets that have moved sharply tend to revert, creating exploitable edge.

### Signal Logic

1. **Momentum Screening** — Compute rolling Pearson correlations between past returns and future 1-bar returns across multiple lookback windows (1h–72h). Filter for statistically significant signals (|t-stat| > 1.96).
2. **Z-Score Entry** — For each asset, fit a rolling mean and std over a configurable window. Enter long when z < −z_entry, short when z > +z_entry.
3. **Mean-Reversion Exit** — Exit positions when the z-score crosses zero (mean reversion confirmed).
4. **Fee Simulation** — Gross returns are reduced by configurable taker (0.10%) or maker (0.04%) fees per trade.

---

## 📊 Results — Optimal Parameters (4h, Window=120, Z=2.0)

| Symbol   | Total Trades | Buy & Hold | Gross Return | Net Return (Maker) |
|----------|-------------|------------|--------------|-------------------|
| BTC/USD  | 60          | −18.17%    | +11.15%      | **+8.52%**        |
| ETH/USD  | 114         | −21.74%    | +12.95%      | **+7.92%**        |
| SOL/USD  | 78          | −28.11%    | +29.58%      | **+10.34%**       |
| DOGE/USD | 78          | −33.04%    | +28.08%      | **+24.15%**       |

### Risk-Adjusted Metrics (DOGE/USD — Best Configuration)

| Metric              | Value    |
|---------------------|----------|
| Annualized Return   | +41.02%  |
| Annualized Vol      | 20.26%   |
| Sharpe Ratio        | **2.02** |
| Sortino Ratio       | 0.93     |
| Max Drawdown        | −5.29%   |
| Profit Factor       | 1.59     |

---

## ⚙️ Grid Search Optimization

A full parameter sweep was conducted over:

| Parameter      | Values Tested                |
|----------------|------------------------------|
| Timeframe      | `1h`, `4h`                   |
| Rolling Window | `24`, `72`, `120` bars       |
| Z-Entry Thresh | `1.5`, `2.0`, `2.5`          |
| Fee Model      | Taker (0.10%), Maker (0.04%) |

**Top result:** `DOGE/USD · 4h · Window=120 · Z=2.0 · Maker` → Net Return **+24.15%** vs Buy & Hold **−33.04%**

---

## 🗂️ Project Structure

```
statistical-arbitrage-crypto/
├── Statistical-Arbritage.ipynb   # Full research notebook
├── btc1h.csv                     # Cached BTC hourly data
└── README.md
```

---

## 🛠️ Tech Stack

| Tool          | Purpose                          |
|---------------|----------------------------------|
| `ccxt`        | Exchange connectivity (Binance US) |
| `pandas`      | Time-series manipulation         |
| `numpy`       | Signal computation & statistics  |
| `matplotlib`  | Equity curve visualization       |
| Python 3.x    | Core language                    |

---

## 🚀 Quickstart

```bash
# Clone
git clone https://github.com/KASHAPP10/statistical-arbitrage-crypto.git
cd statistical-arbitrage-crypto

# Install dependencies
pip install ccxt pandas numpy matplotlib

# Launch notebook
jupyter notebook Statistical-Arbritage.ipynb
```

> **Note:** Live data is fetched from Binance US. An API key is not required for public OHLCV data.

---

## 📐 Key Methodology

### Autocorrelation Signal Scan

```python
for lookback in [1, 2, 4, 8, 12, 24, 48, 72]:
    past   = df['close'].pct_change(lookback)
    future = df['close'].pct_change().shift(-1)
    valid  = pd.concat([past, future], axis=1).dropna()
    r      = valid.iloc[:, 0].corr(valid.iloc[:, 1])
    n      = len(valid)
    t      = r * np.sqrt(n - 2) / np.sqrt(1 - r**2)
```

Statistically significant negative autocorrelations (|t| > 1.96) identified at short lookbacks for all four assets — particularly SOL (t = −3.27) and DOGE (t = −3.42) at 1h.

### Z-Score Mean Reversion

```python
z_score = (past_return - rolling_mean) / rolling_std

if z_score > z_entry:   position = -1  # short
if z_score < -z_entry:  position = +1  # long
if position > 0 and z_score > 0:  position = 0  # exit
if position < 0 and z_score < 0:  position = 0  # exit
```

---

## 📌 Limitations & Future Work

- [ ] Extend to pairs trading (cointegration-based spread)
- [ ] Add Kalman filter for dynamic hedge ratio estimation
- [ ] Walk-forward validation to prevent lookahead bias
- [ ] Transaction cost modeling with slippage
- [ ] Live paper trading integration via ccxt

---

## 👤 Author

**Malhaar Kashyap** · UT Austin Mathematics & Economics  
[GitHub](https://github.com/KASHAPP10)

---

*This project is for educational and research purposes only. Not financial advice.*
