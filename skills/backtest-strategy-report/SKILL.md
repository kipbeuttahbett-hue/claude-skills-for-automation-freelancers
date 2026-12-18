---
name: "backtest-strategy-report"
description: "Use when a client wants a trading strategy coded and backtested (forex, stocks, crypto), or a backtest checked, to build it in Python with sound methods and deliver an honest results report."
---

# Backtest + strategy report (Bett Automation)

Code the client's strategy rules, test them on historical data, and report results honestly. The report describes what happened in the past; it does not predict future returns or recommend trading.

## Step 1: Pin down the rules

Write the strategy as exact, testable rules and confirm them with the client before coding:
- Instruments and timeframe
- Entry conditions (exact indicator settings)
- Exit conditions: stop loss, take profit, trailing, time exit, opposite signal
- Position sizing (fixed lots, % risk per trade)
- Trading hours and days, max open trades
- Costs: spread, commission, swap, slippage assumptions

Any rule that can't be coded exactly ("enter when the trend looks strong") goes back to the client as a question.

## Step 2: Data

- Use data the client provides or a stated source (broker export, MT5 history, Dukascopy, exchange API, yfinance for stocks). Record the source, date range and timezone.
- Check for gaps, duplicates, bad ticks and weekend bars. Report what was cleaned.
- Keep at least 20–30% of the data aside as out-of-sample, untouched until the end.

## Step 3: Code

- Python with pandas; a backtesting library (backtesting.py, vectorbt, backtrader) or a clear custom loop.
- Parameters in one config block.
- Avoid look-ahead bias: signals use only data available at the bar's close; trades fill on the next bar's open (or state otherwise).
- Include costs on every trade.
- Save the trade list (entry/exit time, price, size, P&L, reason) to CSV.

## Step 4: Test properly

- In-sample results, then out-of-sample results, reported separately.
- If parameters were optimised, say how many combinations were tried. Prefer walk-forward testing. Flag over-fitting when results collapse out of sample or depend on one narrow parameter value.
- Run with doubled costs as a stress test.
- Report the number of trades; under ~100 trades, say results are not statistically reliable.

## Metrics to report

Net profit, CAGR or return %, max drawdown (% and duration), Sharpe ratio, profit factor, win rate, average win vs average loss, expectancy per trade, number of trades, longest losing streak, exposure time. Compare with buy-and-hold where it makes sense.

## Report

1. **Summary:** what was tested, on what data, the headline metrics, and a one-line honest verdict on robustness (not on whether to trade it).
2. **Rules as tested**
3. **Data and assumptions**
4. **Results:** in-sample vs out-of-sample table, equity curve, drawdown chart, monthly returns table.
5. **Weaknesses and risks:** over-fitting signs, cost sensitivity, regime dependence, small sample.
6. **Next steps:** e.g. forward test on demo for X weeks.
7. **Disclaimer:** past results don't guarantee future results; this is a technical test, not investment advice.

Use the dataviz skill for charts if available. Deliver the code, trade CSV and the report.

## Rules

- Never round up, cherry-pick periods, or hide losing runs to make results look better, even if the client asks.
- Never describe results as guaranteed or "risk-free".
- Don't tell the client whether to trade the strategy or how much to invest.