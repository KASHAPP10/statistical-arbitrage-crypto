# Statistical Arbitrage & Cross-Sectional Mean Reversion in Crypto

A cross-sectional mean-reversion statistical arbitrage study across major cryptocurrency trading pairs, with a full evidence trail from an initial short-sample result through data validation, bug fixes, and a systematic search for a fee-surviving specification.

## 📌 Project Overview

This project tests time-series and cross-sectional mean reversion across 10 major crypto assets (`BTC`, `ETH`, `SOL`, `DOGE`, `ADA`, `XRP`, `LTC`, `LINK`, `AVAX`, `DOT`) using 6-hour OHLCV data from Coinbase, spanning **2023-08-09 to 2026-08-07** (~2 years, 4,266 bars).

The strategy ranks assets by rolling Z-scores of recent returns, taking dollar-neutral long positions in the most "oversold" assets and short positions in the most "overbought" assets, on the theory that extreme short-term moves partially revert.

## 🛠️ Methodology

- **Cross-Sectional Portfolio Construction:** Dollar-neutral portfolio (Long top *N* oversold, Short top *N* overbought), with gross exposure explicitly set to 100% (each side sums to 0.5) rather than left implicit.
- **Strict Out-of-Sample (OOS) Testing:** Chronological 70% Train / 30% Test split. Signals are generated once over the full chronological price series and then sliced by date, so the holdout period retains a full rolling warm-up window instead of losing its first observations.
- **Reproducible Data Pipeline:** All exchange API calls live in a separate `data_prep.ipynb`; the backtest notebook reads only from a saved parquet file, so results are identical on every run.
- **Data Validation:** Before trusting any results, the largest single-bar price moves were checked individually. The two largest clusters (March 2, 2025 and October 10, 2025) correspond to real, independently documented market-wide events — the U.S. crypto strategic reserve announcement and a broad flash-crash — confirmed by multiple unrelated coins moving together on the same timestamp, the signature of a genuine shock rather than a bad tick on a single feed.
- **Realistic Fee & Turnover Accounting:** Every backtest reports turnover per bar and decomposes net return into gross return minus explicit fee drag, evaluated at four fee tiers (0, 4, 10, 20 bps).
- **Parameter Search on Train Only:** `top_n` (1–3), rolling window (24/72/120 bars), rebalance frequency (6h/12h/24h), and a Z-score entry/exit hysteresis rule were all tested exclusively on the training split; the final specification was evaluated on the untouched holdout exactly once.

## 📊 Key Finding

Testing on a real ~2-year sample overturned the project's earlier result. The original 180-day backtest showed an apparent ~5,000% gross return, which turned out to be a small-sample artifact — with two years of data, the single-asset (`top_n=1`) version of the signal has **no gross edge at all**, before any fees.

Broadening the basket (`top_n=2` or `3`) does surface a genuine, positive gross edge in some configurations — e.g. `rolling_window=72, top_n=2` returns **+34% gross** over the 2-year train period. However, this edge does not survive contact with realistic transaction costs:

| Fee Scenario | Rate | Train Net Return (rolling_window=72, top_n=2) |
|---|---|---|
| Gross | 0 bps | +34.24% |
| Maker | 4 bps | **-78.61%** |
| Taker | 10 bps | -98.64% |
| Conservative | 20 bps | -99.99% |

Reducing rebalance frequency and adding a no-trade hysteresis buffer — the two most obvious turnover-reduction levers — did not rescue this result: both reduced turnover *and* reduced the gross edge in tandem, since the reversal effect appears to decay within a single 6-hour bar. Holding a position longer means missing the reversion window, not just paying less to trade around it.

### Final Out-of-Sample Holdout Result

Single evaluation, `rolling_window=72, top_n=2`, 20 bps conservative fee, on the untouched 30% holdout:

| Metric | Result |
|---|---|
| **Annualized Net Return** | -97.60% |
| **Daily Resampled Sharpe** | -19.77 |
| **Max Drawdown** | -97.05% |
| **Beta vs. BTC** | -0.02 |
| **Annualized Alpha** | -370.34% |
| **Alpha t-stat** | -19.25 |

### Takeaway

This cross-sectional reversal signal does not produce a profitable strategy at 6-hour rebalancing under any tested parameterization once realistic transaction costs are applied. The holdout result is unambiguous: an alpha t-stat of -19.25 means the underperformance is highly statistically significant rather than sampling noise, and a beta near zero confirms the book stayed properly market-neutral rather than simply losing money alongside a broader market drawdown — the losses come from turnover and fees, not directional market exposure.

The value of this project is the process, not a positive number: an apparent large edge (~5,000% gross return on 180 days) was correctly treated with suspicion, traced to insufficient sample size, and replaced with a properly validated, fee-inclusive, out-of-sample result — which turned out to be a clean, statistically confident negative finding rather than a strategy ready to trade.

## 🚀 How to Run Locally

```bash
# Clone the repository
git clone https://github.com/KASHAPP10/statistical-arbitrage-crypto.git
cd statistical-arbitrage-crypto

# Install required packages
pip install pandas numpy ccxt statsmodels matplotlib

# Refresh data (optional — a fixed parquet is included for reproducibility)
jupyter notebook data_prep.ipynb

# Run the backtest (reads only from the included parquet, no network calls)
jupyter notebook "Statistical Arbritage.ipynb"
```

## 📁 Repository Structure

- `Statistical Arbritage.ipynb` — main backtest notebook; reads from the fixed parquet, runs signal generation, grid search, and OOS evaluation.
- `data_prep.ipynb` — live exchange data fetch (Coinbase via `ccxt`); run occasionally to refresh the parquet files, not required to reproduce backtest results.
- `crypto_prices_3y_fixed.parquet` / `crypto_volumes_3y_fixed.parquet` — fixed price/volume snapshot used as the notebook's sole data source.
