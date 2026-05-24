# ⚡ NEXUS TRADE v2.0 — Autonomous Trading Intelligence

> Single-file, fully self-contained AI trading platform for Deriv.
> No build tools. No dependencies to install. Open in browser and trade.

---

## 🚀 Quick Start (30 seconds)

1. **Download** `nexus-trade.html`
2. **Open** it in any modern browser (Chrome, Edge, Firefox)
3. **Click Connect** → paste your Deriv API token → choose Demo or Real
4. **Start trading** manually or enable Auto-Trade mode

---

## 🌐 Deploy Online (Free)

### Netlify Drop (Easiest — 10 seconds)
1. Go to https://app.netlify.com/drop
2. Drag `nexus-trade.html` onto the page
3. Done — you get a live URL instantly

### GitHub Pages
```bash
git init
git add nexus-trade.html README.md
git commit -m "NEXUS TRADE v2.0"
git remote add origin https://github.com/YOUR_USERNAME/nexus-trade.git
git push -u origin main
# Then: Repo → Settings → Pages → Branch: main → Save
# Live at: https://YOUR_USERNAME.github.io/nexus-trade/nexus-trade.html
```

### Vercel
```bash
npx vercel --prod
# Select nexus-trade.html as the entry point
```

---

## 🔐 Getting Your Deriv API Token

1. Go to **https://app.deriv.com/account/api-token**
2. Click **Create new token**
3. Name: `NEXUS TRADE`
4. Enable: ✅ **Read** + ✅ **Trade**
5. Copy the token
6. Open NEXUS TRADE → **Connect** → paste token → select **Demo** first

> ⚠️ Always test on DEMO before using real funds.

---

## 📋 Full Feature List

### Markets (80+ instruments)
- **Synthetics** — Volatility 10/25/50/75/100 (1s & standard), Boom 300/500/1000, Crash 300/500/1000, Jump 10/25/50/75/100, Step Index, Range Break
- **Forex** — EUR/USD, GBP/USD, USD/JPY, AUD/USD, USD/CAD, NZD/USD, EUR/GBP, EUR/JPY, GBP/JPY, USD/CHF
- **Crypto** — BTC/USD, ETH/USD, XRP/USD, LTC/USD
- **Commodities** — Gold, Silver, Palladium, Platinum
- **Indices** — Wall Street 30, US 500, US Tech 100, UK 100, Germany 40, Japan 225, Hong Kong 50

### Trade Types
- **Rise / Fall** (CALL / PUT)
- **Digits** — Odd, Even, Over, Under, Matches, Differs
- **Accumulators** — Growth rates 1%–5%
- **Touch / No Touch**
- **Multipliers**
- **High / Low**

### AI Analysis Engine (11 Indicators)
| Indicator | What it detects |
|-----------|----------------|
| RSI (14 & 7) | Overbought/oversold reversals |
| MACD (12/26/9) | Trend crossovers & momentum |
| Bollinger Bands | Squeeze, breakout, %B position |
| EMA 9/21 Cross | Golden/death cross |
| Stochastic K/D | Crossovers in extreme zones |
| Williams %R | Fast momentum at extremes |
| CCI | Commodity Channel Index |
| Trend Strength | ADX-like directional scoring |
| Support/Resistance | Dynamic S/R proximity |
| Digit Frequency | Statistical bias (synthetics) |
| Candle Patterns | Hammer, engulfing, doji, crows |

### AI Bots (6 Strategies)
| Bot | Strategy | Market |
|-----|----------|--------|
| PHANTOM RSI | RSI reversal → Digits Odd/Even | VOL 50 (1s) |
| NEXUS SCALPER | EMA 9/21 crossover | Boom 500 |
| DIGIT ORACLE | Frequency analysis | VOL 25 (1s) |
| GHOST ACCUM | BB squeeze → Accumulator | VOL 100 (1s) |
| BB BOUNCER | Bollinger breakout + MACD | EUR/USD |
| CRASH RIDER | Crash spike detection | Crash 1000 |

Each bot supports:
- Configurable stake, take profit, stop loss
- Martingale on loss (configurable)
- Min confidence threshold
- Max trades limit
- Real-time trade log

### Trade Rules Engine
Define custom automated rules with:
- Market selection
- Contract type
- Stake amount
- Take profit / Stop loss
- Active time window (e.g. 08:00–17:00)
- Min AI confidence filter
- Max execution count

### Dashboard
- Live price chart (real WebSocket ticks)
- Live trade feed
- Market sentiment chart
- Hot signals panel
- Real-time P&L, balance, win rate

### Analytics
- Win/Loss doughnut chart
- Cumulative P&L curve
- Top markets bar chart
- Trade types pie chart
- Hourly performance

---

## ⚙️ Register Your Own Deriv App

For production use, register your app at **https://developers.deriv.com**:
1. Create App → get your `app_id`
2. Open `nexus-trade.html` in a text editor
3. Find: `WS_URL: 'wss://ws.derivws.com/websockets/v3?app_id=1089'`
4. Replace `1089` with your app_id

---

## ⚠️ Risk Disclaimer

Trading binary options and CFDs involves **significant financial risk**.
NEXUS TRADE provides AI analysis tools only — not financial advice.
Past signal performance does not guarantee future results.
**Always start with Demo. Never risk money you cannot afford to lose.**

---

## 📄 License
MIT — Free to use, modify, and deploy.
