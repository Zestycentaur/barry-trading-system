# ⚡ Barry — Autonomous Trading System

> A fully autonomous crypto and equity trading bot built on the APEX framework. Runs 24/7, makes independent trading decisions across 10+ assets, and manages its own risk.

**Status:** Live paper trading on $100K Alpaca account | 1+ year in development

---

## What Is Barry?

Barry is not a script that places trades. It's a decision-making system.

Every 15 minutes Barry:
1. Pulls live market data across crypto and equity assets
2. Evaluates 4 active trading strategies simultaneously
3. Scores confluence — how many signals agree
4. Checks the current market regime (bull/bear/neutral)
5. Manages open positions (adjusts stops, takes partials, exits)
6. Logs every decision with reasoning

No human intervention required.

---

## The APEX Framework

Barry runs on **APEX** (Autonomous Profit Execution System) — a custom framework built around three principles:

- **Regime awareness** — strategies that work in bull markets get paused in bear markets
- **Confluence scoring** — never enters on a single signal, requires 3/4 strategies to agree
- **Risk-first execution** — every trade sized to risk exactly 1.25% of capital, hard stops enforced

---

## Active Strategies

| Strategy | Assets | Win Rate (Backtest) | Notes |
|---|---|---|---|
| **PHANTOM_BOUNCE** | SOL, AVAX, LINK, BNB | — | Bounce off key support levels |
| **VENOM_PDL** | BTC, ETH, SOL, AVAX, LINK, BNB | — | Previous day low reclaim |
| **BBSQ** | BTC, ETH, SOL, AVAX, LINK, BNB | — | Bollinger Band squeeze breakout |
| **RSI2_STOCK** | SOXL, AMD, NVDA, MSFT, PLTR + 8 more | — | Mean reversion on oversold stocks |

**Regime-paused (bear market):**
- SESSMOM — Session open momentum
- VWAP_RECLAIM — 88.9% WR in backtests, paused below BTC 200d EMA

---

## The Backtesting Pipeline

Barry's strategies were validated using an institutional-grade backtesting pipeline built from scratch. Not a simple backtest — a full statistical validation system.

**What the backtester measures:**

| Component | What It Tests |
|---|---|
| **CPCV** | Combinatorial Purged Cross-Validation — avoids data leakage |
| **Walk-Forward** | Validates out-of-sample performance window by window |
| **Monte Carlo** | Simulates 1,000 random equity paths, finds true risk range |
| **Deflated Sharpe Ratio (DSR)** | Adjusts for multiple testing — kills false positives |
| **Probabilistic Sharpe Ratio (PSR)** | Confidence interval on Sharpe — is the edge real? |
| **Max Drawdown** | Worst-case capital loss under realistic conditions |

**Friction model:** Volatility-scaled — `Price ± (Commission + Fees + Spread/2 + VolatilityMultiplier × ATR)`

This matters because most backtests ignore fees and slippage. Barry's accounts for them.

---

## David — The Scout Bot

Barry has a companion bot called **David** that runs a 5-minute cycle across 12 crypto pairs using looser filters.

**David's job:** Trade frequently to collect live market data. Not for profit — for signal validation.

David's results feed back into Barry's strategy tuning. It's a live data collection system disguised as a trading bot.

---

## Risk Management

- **Position size:** 1.25% risk per trade (hard-coded, non-negotiable)
- **Max positions:** Configurable — prevents overexposure
- **Regime gate:** Strategies pause automatically in bear market (BTC < 200d EMA)
- **Cooldown:** 14-day minimum between stops on same asset
- **Paper trading first:** All strategies run on paper before any real capital

---

## Tech Stack

| Component | Technology |
|---|---|
| Execution | Alpaca Markets API (paper + live) |
| Market Data | CCXT (crypto), Alpaca data feeds |
| Strategy Engine | Python — custom framework |
| Backtester | Python — 37-file institutional pipeline |
| Memory | JSON-based state persistence |
| Scheduler | OpenClaw cron infrastructure |
| Monitoring | Telegram alerts via OpenClaw |

---

## Architecture

```
Market Data (CCXT / Alpaca)
        ↓
Regime Detection (BTC 200d EMA)
        ↓
Strategy Evaluation (4 active strategies per asset)
        ↓
Confluence Scoring (3/4 required to enter)
        ↓
Position Sizing (1.25% risk, ATR-based stops)
        ↓
Order Execution (Alpaca API)
        ↓
Position Management (partial exits, stop adjustments)
        ↓
Logging + Telegram Alerts
```

---

## Development Timeline

| Phase | Status |
|---|---|
| Core bot architecture | ✅ Complete |
| Institutional backtesting pipeline | ✅ Complete |
| Paper trading ($100K Alpaca) | ✅ Running |
| Strategy validation (50+ trades) | 🔄 In progress |
| Parity testing (backtest vs live) | 🔄 In progress |
| Live trading deployment | ⏳ After validation |

---

## Key Lessons

**What I learned building this:**

- Backtests lie. Walk-forward validation and DSR are the only honest tests.
- Win rate is meaningless without position sizing. A 60% WR with bad sizing loses money.
- Regime awareness is the difference between a strategy that works and one that blows up.
- Paper trading exposes bugs that backtesting never finds — execution timing, API failures, data gaps.
- Building autonomous systems means writing for failure. What happens when the API is down? When data is stale? When a position is already open?

---

## Built By

Nate Green — self-taught AI systems builder from Barling, Arkansas.

No CS degree. Built everything through obsession, iteration, and a lot of late nights.

Part of an AI portfolio targeting remote AI engineering roles.

[LinkedIn](https://linkedin.com/in/YOUR_PROFILE) · [DocQuery — RAG App](https://github.com/YOUR_USERNAME/rag-chat-app)
