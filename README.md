# KRONOS PRO - Perpetual AI Trading Analysis

**Self-contained AI trading analysis engine that runs forever on GitHub Pages.**

Connects directly to Deriv WebSocket API + Yahoo Finance for real-time data on 86 instruments. No server required. No hosting fees. Completely free and permanent.

---

## What You Get

- **86 instruments** with real-time analysis (74 Deriv + 12 US stocks)
- **Deriv WebSocket** live data feeds for synthetic indices
- **Yahoo Finance** live data feeds for forex, crypto, commodities, indices, stocks
- **Multi-timeframe analysis** (1m, 5m, 15m, 1h, 4h, 1d)
- **Pattern recognition** (Doji, Hammer, Engulfing, Morning/Evening Star, etc.)
- **Support & Resistance** detection with touch counts
- **Fibonacci levels** + Pivot Points
- **Take Profit / Stop Loss** targets with risk:reward
- **Best entry time** prediction (T+1 to T+12)
- **6 technical indicators**: RSI, MACD, ATR, Stochastic, CCI, ADX
- **Works offline** as a PWA after installation
- **Auto-refresh** every 10 seconds

---

## Deploy in 3 Steps (FREE FOREVER)

### Step 1: Create a GitHub Account
- Go to [github.com](https://github.com)
- Sign up (takes 2 minutes, completely free)

### Step 2: Create the Repository
1. Click the **+** button (top right) → **New repository**
2. Name it `kronos-pro` (or anything you want)
3. Make it **Public**
4. Click **Create repository**

### Step 3: Upload the Files
1. On your new repo page, click **uploading an existing file**
2. Drag and drop ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `README.md`
3. Click **Commit changes**

### Step 4: Enable GitHub Pages (FREE HOSTING)
1. Go to **Settings** tab in your repo
2. Click **Pages** in the left sidebar
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch, click **Save**
5. Wait 1-2 minutes
6. Your permanent URL will be: `https://YOURUSERNAME.github.io/kronos-pro/`

**This URL will work forever as long as GitHub exists.** GitHub has been around since 2008 and is owned by Microsoft. It's not going anywhere.

---

## Install on Your Galaxy A06

1. Open your GitHub Pages URL in **Chrome**
2. Tap the **3-dot menu** → **Add to Home screen** → **Add**
3. The KRONOS PRO icon appears on your home screen
4. **Works offline!** The app caches itself on your phone

---

## How Live Data Works

### Dual Data Source Connection

**Deriv WebSocket** (Synthetic Indices)
- Connects directly to `wss://ws.binaryws.com/websockets/v3`
- Receives **real tick prices** for volatility, boom/crash, step, jump indices
- Subscribes to live updates for every synthetic instrument
- Auto-reconnects if connection drops

**Yahoo Finance API** (Stocks, Forex, Crypto, Commodities, Indices)
- Fetches real market prices from `query1.finance.yahoo.com`
- Covers AAPL, TSLA, NVDA and all non-Deriv instruments
- Batched requests for efficiency, updates every 10 seconds

### Data Flow
```
Deriv WebSocket → Your Browser → Kronos AI Analysis
Yahoo Finance API → Your Browser → Kronos AI Analysis
```

Nothing in between. No proxy. No middleman. Direct real-time connections.

### What Updates Every 10 Seconds
- Kronos AI re-analyzes all instruments with latest prices
- Fresh predictions, signals, TP/SL calculations
- Indicator recalculation (RSI, MACD, etc.)
- Multi-timeframe trend re-assessment

---

## If You Ever Need to Move

Your app is completely self-contained in `index.html`. You can:
- Move to **Netlify** (drag & drop, free forever)
- Move to **Vercel** (one-click deploy, free forever)
- Move to **Cloudflare Pages** (free forever)
- Host on **any static web host** in the world

The code has zero dependencies (except the Deriv WebSocket which is external).

---

## Customization

### Change Auto-Refresh Rate
In `index.html`, find this line and change `10000` (10 seconds) to your preferred interval:
```javascript
setInterval(function(){CACHE={};renderHome();},10000);
```

### Add More Instruments
Add to the `DB` object in `index.html`. Follow the existing format:
```javascript
{s:'R_10',n:'Volatility 10',t:'derived',v:0.1}
```

---

## Disclaimer

This app is for educational and informational purposes only. Trading involves significant risk. Past performance does not guarantee future results. Always do your own research before making trading decisions.

---

## License

MIT - Use it, modify it, share it. It's yours forever.
