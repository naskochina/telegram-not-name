# NSK Scanner → Telegram

Server-side crypto market scanner that runs on GitHub Actions. Fetches market data from CoinGecko, scores coins by trend persistence, and sends formatted alerts to Telegram.

## Features

- **Trend Scoring (0–10)**: Log-linear regression on 24h or 7d sparklines
  - R² (cleanliness): 45%
  - Consistency (direction agreement): 30%
  - Strength (magnitude): 25%
- **Dual Rankings**: Top falling (shorts) vs. top rising (longs)
- **Smart Filters**: Excludes stablecoins, wrapped tokens, low-liquidity coins
- **BTC Regime Context**: Indicates bull/bear/sideways market
- **Error Notifications**: Sends alerts to Telegram if scan fails

## Setup

### 1. Telegram Bot

1. Create a bot via [@BotFather](https://t.me/botfather) on Telegram
2. Get your `BOT_TOKEN` (format: `123456:ABC-DEF...`)
3. Get your `CHAT_ID` (forward a message to [@userinfobot](https://t.me/userinfobot))

### 2. GitHub Secrets

Add to your repo settings (**Settings → Secrets and variables → Actions**):
- `TG_BOT_TOKEN`: Your Telegram bot token
- `TG_CHAT_ID`: Your chat ID (can be negative)

### 3. GitHub Actions Workflow

Create `.github/workflows/scan.yml`:

```yaml
name: NSK Scan

on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
      - run: node scan.js
        env:
          TG_BOT_TOKEN: ${{ secrets.TG_BOT_TOKEN }}
          TG_CHAT_ID: ${{ secrets.TG_CHAT_ID }}
```

## Configuration

Edit `scan.js` constants (lines 7–10):

```javascript
const PER_LIST     = 8;        // Coins per direction in message
const MIN_RATING   = 5;        // Minimum score threshold (0–10)
const MIN_LIQUIDITY = 3e6;     // Minimum 24h volume USD
const PERIOD_HOURS = 24;       // Window: 24 or 168 (7d)
```

## Local Testing

```bash
npm install
export TG_BOT_TOKEN="your_token"
export TG_CHAT_ID="your_chat_id"
npm run scan
```

## Algorithm

1. Fetches top 250 coins by market cap from CoinGecko
2. Filters by stability, wrapping, and liquidity
3. Extracts log-price sparkline (24h or 7d)
4. Fits linear regression + calculates consistency & strength
5. Scores and ranks by direction
6. Sends formatted Telegram message

## Disclaimers

- **Past trend ≠ future**: Momentum mean-reverts
- **No derivatives data**: Doesn't see funding rates or borrow availability
- **Not financial advice**: Use for research only
- **Rate limits**: CoinGecko API ~50 calls/min free tier

## License

MIT
