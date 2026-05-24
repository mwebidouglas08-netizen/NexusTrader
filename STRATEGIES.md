# 🧠 NEXUS TRADE — AI Strategy & Bot Guide

## How the Analysis Engine Works

NEXUS TRADE fetches **250 real-time ticks** and **100 candles** from Deriv's
WebSocket API, runs 11 technical indicators simultaneously, scores each for
bullish/bearish bias, and produces a weighted **composite confidence score**.

---

## Indicator Weights

| Indicator | Weight | Signal Triggers |
|-----------|--------|----------------|
| MACD (12/26/9) | 20% | Crossover = full weight; histogram direction = 65% |
| RSI (14) | 18% | <30 oversold, >70 overbought = full; <45/>55 = 50% |
| Bollinger Bands | 15% | Outside band = full; near band = 60%; inside = neutral |
| EMA 9/21 Cross | 16% | Golden/death cross = full; above/below = 60% |
| Stochastic K/D | 12% | Extreme crossover = full; extreme zone = 70% |
| Trend Strength | 10% | Scaled by trend strength % |
| Digit Frequency | 10% | Statistical bias >54% even/odd or >55% over/under |
| Williams %R | 8% | <-80 or >-20 = full weight |
| CCI | 8% | <-100 or >+100 = full weight |
| Support/Resistance | 8% | Near S/R level = full weight |
| Candle Patterns | 8% | Pattern count × direction |

**Total: 133 possible points**

---

## Confidence Score Meaning

| Score | Label | Recommended Action |
|-------|-------|-------------------|
| 85–97% | STRONG BUY / STRONG SELL | Execute with confidence |
| 72–84% | BUY / SELL | Good signal — trade |
| 60–71% | MODERATE | Trade with smaller stake |
| 50–59% | NEUTRAL | Skip — insufficient signal |

---

## Bot Strategies in Detail

### 🔵 PHANTOM RSI
**Market:** Volatility 50 (1s) | **Type:** Digits Odd/Even | **Conf:** ≥72%

**Logic:**
1. Fetches 250 live ticks from Deriv WebSocket
2. Calculates RSI(14) on tick prices
3. If RSI < 50: trade **DIGIT ODD** (price more likely to end on odd digit)
4. If RSI > 50: trade **DIGIT EVEN**
5. Exploits the statistical mean-reversion tendency in synthetic indices
6. Skips if composite confidence < 72%

**Why it works:** Synthetic indices use a certified random number generator.
RSI provides a short-term momentum filter to time digit trades when the
market is in transition rather than trending.

---

### 🟣 NEXUS SCALPER
**Market:** Boom 500 | **Type:** Rise/Fall | **Conf:** ≥75%

**Logic:**
1. Calculates EMA(9) and EMA(21) on live tick data
2. On **golden cross** (EMA9 crosses above EMA21): executes **CALL**
3. On **death cross** (EMA9 crosses below EMA21): executes **PUT**
4. Requires MACD histogram to confirm direction
5. On Boom indices, looks for pre-spike accumulation patterns

**Why it works:** EMA crossovers on 1-second ticks capture micro-trends.
Boom 500 has predictable spike behaviour that EMA crossovers can detect.

---

### 🟢 DIGIT ORACLE
**Market:** Volatility 25 (1s) | **Type:** All Digit Types | **Conf:** ≥65%

**Logic:**
1. Analyses last 100 ticks' final digits statistically
2. Counts Even (0,2,4,6,8) vs Odd (1,3,5,7,9) frequency
3. If even digits appear >54% → trade **DIGIT EVEN**
4. If odd digits appear >54% → trade **DIGIT ODD**
5. If digits >5 appear >55% → trade **DIGIT OVER 4**
6. If digits <5 appear >55% → trade **DIGIT UNDER 5**
7. Falls back to even/odd if no strong bias

**Why it works:** While truly random over infinite samples, short windows
(100 ticks) show statistical clustering that can be exploited for 5-tick trades.

---

### 🟡 GHOST ACCUM
**Market:** Volatility 100 (1s) | **Type:** Accumulators | **Conf:** ≥80%

**Logic:**
1. Calculates ATR (Average True Range) for volatility measurement
2. Detects Bollinger Band squeeze (low bandwidth = low volatility)
3. During squeeze + uptrend confirmation: starts **Accumulator at 2% growth**
4. Requires 80%+ confidence (most conservative bot)
5. Take profit and stop loss set per configuration

**Why it works:** Accumulators profit as long as price stays within barriers.
Low-volatility periods (BB squeeze) reduce the chance of barrier breach.

---

### 🩷 BB BOUNCER
**Market:** EUR/USD | **Type:** Rise/Fall | **Conf:** ≥74%

**Logic:**
1. Calculates Bollinger Bands (20-period, 2 std deviations)
2. Price below lower band → **CALL** (bounce up expected)
3. Price above upper band → **PUT** (mean reversion expected)
4. MACD histogram must confirm (positive for CALL, negative for PUT)
5. Also uses Williams %R as secondary filter

**Why it works:** Price reverts to the mean after touching Bollinger extremes
~70% of the time on forex in normal market conditions.

---

### 🔴 CRASH RIDER
**Market:** Crash 1000 | **Type:** PUT (Fall) | **Conf:** ≥70%

**Logic:**
1. Monitors for upward drift in Crash index (pre-spike accumulation)
2. RSI > 60 signals overextension before crash spike
3. Enters **PUT** to capture the inevitable downward spike
4. Uses trend strength to avoid entering during already-falling phases

**Why it works:** Crash indices have predictable downward spikes on average
every 1000 ticks. RSI overextension identifies the best entry timing.

---

## Manual Rules Strategy Examples

### Beginner: Simple VOL 50 Digits
```
Label:        VOL 50 Even Strategy
Market:       Volatility 50 (1s)
Type:         DIGIT EVEN
Stake:        $1.00
Duration:     5 ticks
Take Profit:  $30
Stop Loss:    $15
Time:         00:00 – 23:59 (all day)
Min Conf:     65%
Max Trades:   30
```

### Intermediate: London Session EUR/USD
```
Label:        London Open EURUSD
Market:       EUR/USD
Type:         CALL (Rise)
Stake:        $2.00
Duration:     5 minutes
Take Profit:  $40
Stop Loss:    $20
Time:         08:00 – 11:00
Min Conf:     74%
Max Trades:   10
```

### Advanced: Boom 500 Spike Catcher
```
Label:        Boom 500 Pre-Spike
Market:       Boom 500
Type:         CALL (Rise)
Stake:        $3.00
Duration:     5 ticks
Take Profit:  $60
Stop Loss:    $30
Time:         00:00 – 23:59
Min Conf:     78%
Max Trades:   20
```

---

## Risk Management Best Practices

### Stake Sizing
- Demo testing: $1–5 per trade
- Real (conservative): $0.35–$1 per trade
- Real (moderate): $1–$5 per trade
- Never risk >2% of balance per trade

### Daily Limits
| Level | Take Profit | Stop Loss |
|-------|-------------|-----------|
| Conservative | 5% of balance | 3% of balance |
| Moderate | 10% of balance | 5% of balance |
| Aggressive | 20% of balance | 10% of balance |

### Martingale Warning
Martingale doubles your stake after each loss. With 3 steps:
- Base: $1 → Loss
- Step 1: $2 → Loss
- Step 2: $4 → Loss
- Step 3: $8 → Loss = -$15 total from 4 trades

**Only use Martingale with very small base stakes and conservative stop loss.**

---

## Confidence Threshold Recommendations

| Account Type | Recommended Min Conf |
|--------------|---------------------|
| Demo (learning) | 65% |
| Demo (serious testing) | 70% |
| Real (conservative) | 78% |
| Real (moderate) | 74% |
| Real (aggressive) | 68% |

Higher confidence = fewer trades but higher quality signals.

---

*Always test every strategy on DEMO for at least 100 trades before going real.*
*Past performance of any strategy does not guarantee future results.*
