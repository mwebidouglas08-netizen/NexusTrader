# 🚀 NEXUS TRADE — Deployment Guide

## Option 1: GitHub Pages (Free Permanent URL)

```bash
# 1. Initialize git
cd nexus-trade-v2
git init
git add .
git commit -m "feat: NEXUS TRADE v2.0 — Autonomous Trading Platform"

# 2. Create repo on GitHub
# Go to https://github.com/new
# Name: nexus-trade
# Set PUBLIC (required for free GitHub Pages)
# Do NOT initialize with README

# 3. Push
git remote add origin https://github.com/YOUR_USERNAME/nexus-trade.git
git branch -M main
git push -u origin main

# 4. Enable GitHub Pages
# Repo → Settings → Pages → Source: "Deploy from a branch"
# Branch: main / root → Save
# Wait ~2 min → live at: https://YOUR_USERNAME.github.io/nexus-trade/nexus-trade.html
```

---

## Option 2: Netlify (Fastest — 15 seconds)

### Drag & Drop:
1. Go to https://app.netlify.com/drop
2. Drag your entire `nexus-trade-v2` folder onto the page
3. Done — instant live URL

### Via CLI:
```bash
npm install -g netlify-cli
netlify login
cd nexus-trade-v2
netlify deploy --prod --dir .
```

---

## Option 3: Vercel (1 minute)

```bash
npm install -g vercel
cd nexus-trade-v2
vercel --prod
```

---

## Option 4: Local Browser

Just double-click `nexus-trade.html` — it opens directly in your browser.

For a proper local server (better WebSocket support):
```bash
# Python
python3 -m http.server 8080
# Open: http://localhost:8080/nexus-trade.html

# Node.js
npx serve .
# Open: http://localhost:3000/nexus-trade.html
```

---

## Connecting Your Deriv Account

### Step 1: Get API Token
1. Log in at https://app.deriv.com
2. Go to **Account Settings → API Token**
3. Click **Create new token**
4. Name it: `NEXUS TRADE`
5. Enable: ✅ Read, ✅ Trade
6. Click **Create** and copy the token

### Step 2: Connect
1. Open NEXUS TRADE
2. Click **Connect** (top right)
3. Select **Demo Account** (recommended first)
4. Paste your token
5. Click **Connect Account →**

### Step 3: Start Trading
- Go to **Trade Now** page
- Select a market
- Click **Analyse Market Now**
- Execute manually or enable **Auto-Trade**

---

## Register Your Own Deriv App (Production)

The default `app_id=1089` is a shared demo app. For production:

1. Go to https://developers.deriv.com
2. Sign in → **My Apps → Register Application**
3. Fill:
   - App Name: NEXUS TRADE
   - Redirect URI: your deployed URL
   - Scopes: ✅ Read, ✅ Trade
4. Get your `app_id`
5. Open `nexus-trade.html` in a text editor
6. Find line: `WS_URL: 'wss://ws.derivws.com/websockets/v3?app_id=1089'`
7. Replace `1089` with your app_id

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Auth Failed" | Check token has Read + Trade permissions |
| Trades not executing | Ensure Trade permission on token |
| WebSocket drops | Check internet; app auto-reconnects |
| Balance not updating | Refresh and reconnect |
| OAuth not working | Use API token method instead |
| Charts not loading | Allow fonts.googleapis.com and cdnjs.cloudflare.com |

---

*NEXUS TRADE v2.0 — MIT License*
