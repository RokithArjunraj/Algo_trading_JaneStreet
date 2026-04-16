# Algorithmic Trading Strategy — NIFTY 500 (Jane Street - IITB Case Comp)

A systematic, backtested algorithmic trading system for Indian equities (NIFTY 500), built with a Jane Street-inspired multi-strategy framework. Implements three volatility-regime-based strategies with 16 technical indicators, market regime filtering, and rigorous train/test evaluation.

---

## Overview

The system classifies stocks into three volatility regimes (Low, Medium, High) and applies a tailored trading strategy to each. A market regime filter using NIFTY 50 index data enforces directional bias — long-only in bull markets, short-only in bear markets, or both in neutral regimes.

**Universe:** NIFTY 500 constituents (~500 NSE-listed stocks)  
**Data:** Daily OHLCV, sourced via TvDatafeed  
**Train period:** Jan 2012 – Dec 2019  
**Test period:** Jan 2020 – present  
**Benchmark:** NIFTY 50 Buy & Hold  

---

## Technical Indicators Used

| Category | Indicators |
|---|---|
| Momentum | MACD, MACD Signal, RSI, Rate of Change (ROC) |
| Trend | EMA, Moving Average (MA), ADX, Trend Noise Ratio |
| Volatility | ATR, Volatility, Keltner Channels, Range Expansion |
| Volume | VWAP, Volume Z-Score |
| Price Action | Gap, Breadth |

---

## Strategy Architecture

### Three Volatility-Based Strategies

**Low Strategy** — applied to low-volatility stocks  
Trend-following signals using MACD crossovers, EMA alignment, and volume confirmation. Conservative position sizing with tight ATR-based stops.

**Medium Strategy** — applied to mid-volatility stocks  
Momentum-based entries using RSI, VWAP deviation, and ADX trend strength filter. Balances capture of trending moves with regime awareness.

**High Strategy** — applied to high-volatility stocks  
Mean-reversion and breakout signals using Keltner channels, Range Expansion, and Volume Z-Score. Wider stops, smaller position sizes.

### Market Regime Filter
NIFTY 50 index is used to determine market-wide regime:
- Bull regime → `direction = "long"` across all strategies
- Bear regime → `direction = "short"` across all strategies  
- Neutral → `direction = "both"`

### Stock Selection
Before backtesting, stocks are filtered for liquidity and volatility constraints, then assigned to a strategy based on their computed volatility regime.

---

## Repository Structure

```
Algo_trading_JaneStreet/
├── Algo_Trading_Final.ipynb     ← Main notebook (full pipeline)
├── ind_nifty500list.csv         ← NIFTY 500 constituents (NSE, Nov 2024)
├── Data/
│   ├── Raw/
│   │   ├── Prices/              ← Per-stock daily OHLCV (.parquet)
│   │   └── NIFTY_50.parquet     ← Index data for benchmark + regime filter
│   └── Processed/
│       └── Prices_all.parquet   ← Merged master file (auto-generated)
```

---

## Setup & Usage

### Requirements
```bash
pip install pandas numpy polars pandas-ta backtesting matplotlib seaborn
pip install tvDatafeed
```

### Running the Notebook
1. Clone the repo
2. The `Data/` folder with pre-downloaded parquet files is included — no re-download needed
3. Open `Algo_Trading_Final.ipynb` and run all cells
4. If you want to refresh data, delete `Data/Processed/Prices_all.parquet` and re-run

### Data Download (optional — only if refreshing)
Data is fetched via TvDatafeed from TradingView. No API key required for basic usage:
```python
from tvDatafeed import TvDatafeed, Interval
tv = TvDatafeed()
```

---

## Evaluation

Backtesting is done using the `backtesting.py` library. Each strategy is evaluated on the held-out test set (2020 onwards) with metrics including:
- Sharpe Ratio
- Max Drawdown
- Total Return vs NIFTY 50 benchmark
- Win Rate

Train/test split is strict — no lookahead bias. Indicators are computed with a 252-day (1 year) lookback buffer before the train start date.

---

## Notes

- Pre-extracted data covers ~500 NSE stocks, downloaded November 2024
- Stocks with insufficient history or liquidity are filtered before backtesting
- The `backtesting.py` library handles position sizing, order execution simulation, and performance reporting
