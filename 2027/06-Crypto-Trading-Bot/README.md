# 06 — Crypto Trading Bot (Strategy Research, Reviews & New Strategies)

## Overview
- **Goal:** Keep your crypto trading bot improving steadily with **quarterly strategy reviews**, **quarterly new strategy development**, and **ongoing free quant research** — **NO LLM code**.
- **Starting State:** Bot infrastructure is already **~90% done** (no full rebuild needed).
- **Priority:** Medium (Recurring Quarterly Maintenance & Growth)
- **Target Window:** **Jan 1 – Dec 31, 2027** (4× quarterly sprints)
- **Time Budget:** **`69 hrs/year`** *(`~17.25 hrs/quarter` — `16 hrs` sprint + `1.25 hrs` extra research/audit)*

---

## Quarterly Sprint Structure (`16 hrs/quarter`)

| Block | Hours | Focus & Deliverable |
| :--- | ---: | :--- |
| **1. Strategy Review & Audit** | `4 hrs` | Review live/paper trade logs: Sharpe/Sortino, max drawdown, win rate, fee/slippage drag, and kill/adjust underperforming strategies. |
| **2. Research & Hypothesis** | `4 hrs` | Read 1–2 papers/guides below, inspect market data with Python/JS, and write a testable hypothesis (in-sample vs. out-of-sample split). |
| **3. New Strategy Dev & Backtest** | `8 hrs` | Hand-code 1 new strategy module, backtest against historical OHLCV data (including trading fees!), run walk-forward/overfitting check, and promote to **paper trading**. |

### 2027 Quarterly Calendar

| Quarter | Target Sprint Window | Hours | Focus |
| :--- | :--- | ---: | :--- |
| **Q1** | Mar 15 – Mar 28 *(wrap remaining 10% infra + Review #1)* | `16 hrs` | Finish final 10% bot infra check, Q1 metrics audit, Strategy #1 research & backtest |
| **Q2** | Jun 14 – Jun 27 *(right after Contested-Games)* | `16 hrs` | Q2 strategy review, research, Strategy #2 build & paper-trade promotion |
| **Q3** | Sep 20 – Oct 3 *(end of Airflow window)* | `16 hrs` | Q3 strategy review, research, Strategy #3 build & parameter robustness check |
| **Q4** | Dec 6 – Dec 19 *(year-end audit)* | `16 hrs` | Full-year performance audit, Q4 Strategy #4, 2028 capital/risk rules |

---

## Free Strategy Research Resources (Docs & Reading)

### Backtesting & Execution References
- [Freqtrade Official Docs](https://www.freqtrade.io/en/stable/) — Great reference for crypto strategy structure, fee/slippage modeling, hyperopt warnings, and backtesting workflows.
- [QuantConnect LEAN Docs](https://www.quantconnect.com/docs/v2) — Deep open-source documentation on event-driven backtesting, portfolio risk, and universe selection.
- [VectorBT Docs](https://vectorbt.dev/) — Fast vectorized Pandas/NumPy backtesting ideas for scanning hypotheses quickly.
- [NautilusTrader Docs](https://nautilustrader.io/docs/latest/) — Clean institutional architecture patterns for deterministic backtesting.

### Free Market Data Sources
- [CCXT Documentation](https://docs.ccxt.com/) — Unified JS/Python library to pull free OHLCV & order book data from 100+ exchanges.
- [Binance Public Data Archive](https://data.binance.vision/) — Free historical spot & futures klines/trades CSVs for clean offline backtesting.

### Strategy Ideas & Quant Literature
- [Quantpedia (Crypto Section)](https://quantpedia.com/) — Summaries of academic trading anomalies (trend-following, mean reversion, seasonality, funding/volatility patterns).
- [Trading Strategy Protocol Docs](https://tradingstrategy.ai/docs/) — Guides on quantitative backtesting pitfalls and centralized/decentralized market data parsing.

---

## Research Pitfalls to Watch
- **Overfitting:** If a strategy only works on one tweaked parameter set, it will fail live. Always hold out **out-of-sample** data.
- **Ignoring fees & slippage:** A tiny-edge scalping strategy often looks profitable on paper until maker/taker fees wipe it out.
- **Changing too many variables at once:** Document each hypothesis in a short `strategies/<name>.md` note before coding.

---

## Completion Gate (End of Each Quarter)
- [ ] Quarterly review logged with real numbers (drawdown, win rate, fee impact).
- [ ] At least 1 new hypothesis tested & documented (even rejected ideas count!).
- [ ] 1 new strategy promoted to paper trading or archived cleanly.
