# NIFTY Options Trading Bot

An automated intraday options trading system for NSE NIFTY50, built on top of the Upstox API. This is a personal project — started it to understand how algo trading systems are actually structured, and ended up going pretty deep into options pricing, risk math, and low-latency Java patterns.

> ⚠️ **Note:** This repo contains architecture and design documentation only. Trading logic is kept private.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | Java 17 | Ta4j library, thread control, long-running process |
| Broker | Upstox v2 REST + WebSocket | Good API docs, free historical data |
| Indicators | Ta4j | Saves reimplementing RSI/ADX/ATR from scratch |
| Concurrency | `ScheduledExecutorService` | Two independent loops at different frequencies |
| Deployment | AWS EC2 t2.micro | Always-on, market hours don't overlap my dev machine |

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     BotEngine (Main)                         │
│                                                              │
│   ┌───────────────────────┐   ┌───────────────────────────┐ │
│   │  Analysis Loop        │   │  Exit Management Loop     │ │
│   │  scheduleAtFixedRate  │   │  scheduleAtFixedRate      │ │
│   │  → every 60s          │   │  → every 1s               │ │
│   │  (no open position)   │   │  (open position only)     │ │
│   └──────────┬────────────┘   └─────────────┬─────────────┘ │
│              │                              │               │
│   ┌──────────▼──────────────────────────────▼─────────────┐ │
│   │                  State (volatile / AtomicBoolean)      │ │
│   │   hasOpenPosition | currentOptionKey | stopLossPrice   │ │
│   │   buyPrice | remainingQty | cachedOptionAtr | dailyPnL │ │
│   └───────────────────────────┬───────────────────────────┘ │
└───────────────────────────────┼─────────────────────────────┘
                                │
              ┌─────────────────┼──────────────────┐
              │                 │                  │
     ┌────────▼──────┐  ┌───────▼──────┐  ┌───────▼──────┐
     │ MarketData    │  │ CandleService│  │ OrderService │
     │ Service (LTP) │  │ (Historical) │  │ (Place/Exit) │
     └───────────────┘  └──────────────┘  └──────────────┘
              │                 │
              └────────┬────────┘
                       │
            ┌──────────▼──────────┐
            │   Upstox REST API   │
            │   + Token Manager   │
            │   (auto-refresh)    │
            └─────────────────────┘
```

---

## Signal Pipeline

Every 60 seconds, the analysis loop runs through these stages in order. Any failed stage short-circuits and skips to the next cycle.

### Stage 1 — Hard Gates

Checked before any API call to avoid wasting quota:

- Skip 9:15–9:30 (open auction noise)
- Daily P&L ≤ -20% → bot stops for the day
- 3 consecutive losses → circuit breaker, no new entries
- 4-minute cooldown after every exit
- Max 5 trades/day

### Stage 2 — VIX Regime

```
VIX < 11  → skip (no volatility, options barely move)
VIX > 26  → skip (too wide spreads, unpredictable moves)
11–26     → proceed
```

VIX is fetched via LTP call on `NSE_INDEX|India VIX`. If the fetch fails, it's non-blocking — bot continues without VIX filter rather than stopping entirely.

### Stage 3 — HTF Trend (5m + 15m)

Both timeframes are classified independently:

```
BULLISH  → price > VWAP  AND  EMA9 > EMA21  AND  DI+ > DI-
BEARISH  → price < VWAP  AND  EMA9 < EMA21  AND  DI- > DI+
NEUTRAL  → anything else
```

**Rule:** If either TF is NEUTRAL, or they conflict → skip. No trade.

The reason DI is in the trend definition: EMA cross alone fires too early in slow markets. DI divergence shows actual directional buying/selling pressure, not just price drifting across a moving average.

### Stage 4 — 1m Entry Conditions

Once HTF is aligned, five things must hold on 1m:

| Condition | Bullish | Bearish |
|-----------|---------|---------|
| EMA 9/21 | 9 > 21 | 9 < 21 |
| Price vs VWAP | Above | Below |
| Price vs SMA20 | Above | Below |
| Gaussian Band | Price > upper band | Price < lower band |
| StochRSI (K vs D) | K > D, K in 30–85 | K < D, K in 15–70 |

The Gaussian band uses a weighted moving average with Gaussian weights instead of uniform — gives more weight to recent bars but smoother than EMA. Upper/lower bands are at ±2σ of the weighted distribution.

StochRSI zone matters: K > D alone isn't enough. If K is already at 95, momentum is probably exhausted. The zone filter prevents entering at the tail end of a move.

### Stage 5 — Scoring (Max 14 points)

All conditions above are binary gates. Scoring adds a second layer of confidence:

```
Price ROC (3-bar)       → +2  (highest weight — price must be moving)
ADX 1m > 20             → +1
RSI in healthy zone     → +1  (50–78 bull, 22–50 bear)
Volume > 1.1x avg       → +1
DI gap (DI+ - DI-) > 3  → +1  (directional pressure confirmed)
EMA separation > 0.05%  → +1  (not a marginal cross)
ADX 5m > 22             → +2
ADX 15m > 24            → +2
DI gap widening         → +1  (trend accelerating, not peaking)
ATR > 20-bar avg ATR    → +1  (real expansion, not noise)
PCR from option chain   → +1
Session bonus           → +1  (9:30–11 or 14–15:15)
```

**Threshold:** ≥ 7 normally. Drops to 6 when ADX > 28 on all three TFs and DI is widening — very strong trend warrants slightly lower bar.

---

## Options Pricing & Strike Selection

ATM strike selected by rounding index price to nearest 50:

```java
int atmStrike = (int)(Math.round(indexPrice / STRIKE_STEP) * STRIKE_STEP);
```

Before placing, option health is validated:
- ≥ 15 candle bars (liquidity check)
- Price > SMA10 × 0.98
- RSI between 30–78
- ATR > 0.8 (option is moving)
- No consecutive flat candles

If health check fails or throws exception → trade skipped. Fail-safe, not fail-open.

---

## Position Sizing

Working backwards from risk budget:

```
risk_budget   = capital × 0.10

delta         = 0.50 − max(0, VIX − 15) × 0.005
              → ranges 0.35–0.65 based on VIX

option_risk   = ATR(14) × 1.5 × delta
risk_per_qty  = max(option_risk, ltp × 0.08)   ← 8% floor

num_lots      = risk_budget / (risk_per_qty × 75)
              → capped at 6 lots max
              → reduced by 1 if VIX > 18
```

Capital guard: if `ltp × qty > capital × 0.70` → resize down to 60% capital max.

**Slippage — VIX adjusted:**
```
VIX < 14  → +0.3% above LTP
VIX 14–18 → +0.5%
VIX > 18  → +0.8%
```

---

## Exit Management

Exit loop runs every 1s, with 500ms minimum gap between LTP calls.

**Partial booking at T1:**
```
T1 = entry + (option_risk × 1.5)   → 50% sold here
SL → moved to breakeven + 1%
```

**Three-stage trailing stop:**
```
+5%  profit → SL = entry cost
+10% profit → SL = peak − (option_ATR × 2.2)
+20% profit → SL = peak − (option_ATR × 1.6)   ← tighter
```

Option ATR cached for 60s max to avoid hitting historical API on every exit tick.

**Momentum stall exit:**

When in profit, if ADX drops below 85% of entry ADX AND DI gap shrinks below 80% of where it was 3 bars ago → SL snaps to `peak − ATR × 1.2`. Catches trend exhaustion faster than waiting for the full trail to be hit.

**P&L calculation — split legs:**
```java
double partialPnL = (target1Price − buyPrice) × partialQty;
double exitPnL    = (exitPrice    − buyPrice) × remainingQty;
double totalPnL   = partialPnL + exitPnL;
```
Important to keep these separate — using `currentQty` for the exit leg after a partial exit double-counts the filled portion.

---

## Concurrency Model

Two scheduled tasks running in parallel on a shared thread pool:

```java
// Task 1: analysis — every 60s, only when no position open
scheduler.scheduleAtFixedRate(() -> {
    if (!hasOpenPosition) analyzeMarket(token);
}, 0, 60, TimeUnit.SECONDS);

// Task 2: exit management — every 1s, only when position is open
scheduler.scheduleAtFixedRate(() -> {
    if (hasOpenPosition) manageExit(token);
}, 1, 1, TimeUnit.SECONDS);
```

State shared between tasks:
- `volatile boolean` for primitives like `hasOpenPosition`, `stopLossPrice`
- `AtomicBoolean` for `isTrading` because start/stop needs compare-and-set semantics:

```java
// Guarantees only one start() call succeeds even if called concurrently
if (!isTrading.compareAndSet(false, true)) return;
```

Plain `volatile boolean` would have a check-then-act race condition here.

---

## API Rate Limit Strategy

Upstox historical API allows ~10 calls/min per endpoint. With a 60s analysis cycle:

| Call | Frequency | Notes |
|------|-----------|-------|
| 1m candles (index) | Every 60s | Always fetched |
| 5m candles (index) | Every 60s | Always fetched |
| 15m candles (index) | Every 60s | Always fetched |
| VIX LTP | Every 60s | Non-blocking on failure |
| Option chain | Every 60s | Only if signal present |
| Option health (candles) | Per trade attempt | One-time |
| Option ATR (candles) | Every 60s during trade | Cached, not every tick |

Max ~7 historical calls per 60s window. LTP calls in exit loop throttled to 500ms minimum:

```java
if (System.currentTimeMillis() - lastLtpFetchMs < 500) return;
```

---

## Deployment — AWS EC2

Running on a **t2.micro** (1 vCPU, 1GB RAM). The JVM + Ta4j loading multiple BarSeries simultaneously was hitting memory limits during market hours — process was getting killed by the OOM killer.

**Fix — swap space:**

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Persist across reboots
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

free -h   # verify
```

After swap, tuned JVM flags:

```bash
java -Xms128m -Xmx512m -XX:+UseG1GC -jar bot.jar
```

`-Xmx512m` keeps heap bounded so the OS has headroom. `-XX:+UseG1GC` works better here than the default GC because the bot has long idle periods between trades — G1 handles that mixed heap pattern without long stop-the-world pauses.

Running as background process with logging:

```bash
nohup java -Xms128m -Xmx512m -XX:+UseG1GC -jar bot.jar > bot.log 2>&1 &
```

Cron job restarts it daily at 9 AM IST in case of overnight crash:

```bash
# crontab -e
30 3 * * 1-5 /home/ubuntu/restart_bot.sh   # 9:00 AM IST = 03:30 UTC, Mon–Fri
```

---

## Backtest Setup

Separate Python backtest to validate signal logic before running live.

**Options pricing:**
- Entry: Black-Scholes with intraday IV multiplier (×1.10 at open/close, ×0.92 during lunch)
- Exit: BS with remaining DTE at exit bar — theta decay is implicit, not approximated separately
- Bid-ask spread: modeled as % of option price scaled by VIX
- Slippage: applied on buy side only

**Why synthetic data instead of historical?**
Clean tick-level historical options data for NIFTY is expensive. And since ATM strike changes every 50 index points, you need a pricing model anyway to map index moves to option P&L. BS gives a reasonable approximation for validating signal logic — it's not perfect but good enough to see if the strategy has edge.

30-day simulation across four regimes: trending up, trending down, ranging, mixed. Results were directionally in line with what the signal logic should produce.

---

## What I'd Change

- **WebSocket for LTP** instead of REST polling in the exit loop — Upstox supports it, would remove the 500ms throttle hack entirely
- **Previous day's OHLC for pivots** — currently using a rolling intraday window as an approximation. Real pivot points need yesterday's data, which means a separate daily bar fetch at market open
- **Structured logging** — right now it's plain stdout with timestamp prefix. Should be Logback with JSON output for easier grep/parsing

---

## Disclaimer

Personal learning project. Not financial advice. Options trading involves significant risk of loss.
