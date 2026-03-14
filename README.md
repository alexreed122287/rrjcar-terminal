# RRJCAR Options Intelligence Terminal

Bloomberg Terminal-style options trading dashboard for long call signals with GO/NO-GO rules engine.

## Features
- Scans 317+ NYSE & NASDAQ tickers
- 12-rule GO/NO-GO buy signal engine
- Real-time Twelve Data + Polygon.io API integration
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

### 2. Connect Free APIs
You need two free API keys:

**Twelve Data** (real-time quotes + technical indicators):
1. Sign up at [twelvedata.com](https://twelvedata.com) — free tier: 800 calls/day
2. Copy your API key from the dashboard

**Polygon.io** (options chain data + Greeks):
1. Sign up at [polygon.io](https://polygon.io) — free tier: 5 calls/min
2. Copy your API key from the dashboard

**Connect to the dashboard:**
1. Open the dashboard and go to the **⚙ API** tab
2. Paste both API keys and click **SAVE & CONNECT**
3. Click **TEST CONNECTION** to verify
4. Click **START LIVE SCAN** for real-time data

All API keys are stored only in your browser's localStorage — they never leave your device.

Without API keys, the dashboard runs with simulated data so you can explore the interface.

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
