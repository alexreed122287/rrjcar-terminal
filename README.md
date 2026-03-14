# RRJCAR Options Intelligence Terminal

Bloomberg Terminal-style options trading dashboard for long call signals with GO/NO-GO rules engine.

## Features
- Scans 317+ NYSE & NASDAQ tickers
- 12-rule GO/NO-GO buy signal engine
- Real-time Tradier API integration
- Option cost, Greeks, liquidity analysis
- ½ EMA exit signals + bearish indicator monitoring
- GEX levels & unusual options flow
- Market breadth, sector heat maps
- Evening watchlist generator
- 2:00 PM CST push notifications
- Expectancy & profit factor tracking
- Mobile responsive with hamburger menu

## Setup

### 1. Deploy via GitHub Pages
1. Push this repo to GitHub
2. Go to Settings > Pages
3. Set Source to "main" branch, root folder
4. Your dashboard will be live at `https://yourusername.github.io/rrjcar-terminal/`

### 2. Connect Tradier API
1. Get a free API token at [developer.tradier.com](https://developer.tradier.com)
2. Open the dashboard and go to the **⚙ API** tab
3. Paste your token and click **SAVE & CONNECT**
4. Click **TEST CONNECTION** to verify
5. Click **START LIVE SCAN** for real-time data

Your API key is stored only in your browser's localStorage — it never leaves your device.

### 3. CORS Proxy (if needed)
If you get CORS errors on GitHub Pages, you can use a simple proxy:

```bash
# Install and run cors-anywhere locally
npx cors-anywhere
```

Or deploy a minimal Cloudflare Worker proxy.

## Option Criteria
- Delta >= 0.70 (deep ITM)
- Extrinsic value <= 30%
- ~30 DTE (25-35 day range)
- Open Interest > 1,000
- Daily volume > 500
- Bid-ask spread < 2%

## Exit Rules
- **Primary**: Price drops below ½ EMA value from entry
- **Secondary**: MACD bearish cross, RSI divergence, bearish engulfing after 2PM CST, support break with volume

## Roll Strategy
- Roll to higher strike at ½ ATR or 1 ATR profit target
- Only if DTE >= 7 and all trend indicators bullish
