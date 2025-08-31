# ASX Factor Investing (mini-AQR)

**Goal:** Test if simple factors (Momentum, Value, Quality) work on ASX stocks.

## Day 1 — What’s done
- Data pipeline from Yahoo Finance → monthly prices/returns (with ASX200 benchmark).
- Momentum (12–1) backtest with 10 bps/side trading costs.
- Basic report: momentum vs ASX200, drawdowns, and L/S alpha vs market (HAC).

## Reproduce
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install pandas numpy yfinance matplotlib statsmodels pyyaml pyarrow
cd asx-factors
python -m src.pull_prices
python -m src.momentum_backtest
python -m src.momentum_report

