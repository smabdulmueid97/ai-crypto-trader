![ai-crypto-trader — paper trading, live prices, honest signals](assets/banner.webp)

**🚀 Try the live app — [see it in action](https://ai-crypto-trader-6f1vtvwa8-ggq3.vercel.app)**

![Live](https://img.shields.io/badge/Live-Vercel-222222?style=flat-square&logo=vercel&logoColor=white) ![License: MIT](https://img.shields.io/github/license/smabdulmueid97/ai-crypto-trader?style=flat-square) ![Stars](https://img.shields.io/github/stars/smabdulmueid97/ai-crypto-trader?style=flat-square)

# ai-crypto-trader

**Paper trading, live prices, honest signals. No real money.**

Set a budget and a target, let a rule-based signal engine trade on live Binance prices — or trade manually. See whether you beat your starting capital before the clock runs out.

🔗 **Live: https://ai-crypto-trader-6f1vtvwa8-ggq3.vercel.app**

Install • Use it • How it works • Rules • Layout

---

```mermaid
flowchart LR
    A[Set budget<br/>target + time limit] --> B[Signal engine<br/>scores 0-100]
    B --> C[Auto or manual<br/>buy / sell]
    C --> D[Session ends<br/>target, stop-loss or time]
```

## 🚀 Install (30 seconds)

```
git clone https://github.com/smabdulmueid97/ai-crypto-trader.git
cd ai-crypto-trader
npx serve .
# or just open index.html in a browser
```

No build step, no API keys, no backend.

## 💬 Use it

1. Set your budget, target, and time limit — then Start.
2. The signal engine scores the market 0–100 on every check and buys or sells within your size, stop-loss, and take-profit limits.
3. Watch the portfolio: current value, P&L, progress to target, trade history.
4. Session ends when you hit the target, hit the stop-loss, or run out of time.

## 🧭 How it works

- **Live prices** — BTC, ETH, SOL, BNB, XRP, DOGE from Binance (CoinGecko fallback), with a 1-minute candle chart and buy/sell markers
- **Rule-based signal engine** — EMA 12/26 + RSI 14 + MACD + volume → a 0–100 score and a BUY / SELL / HOLD signal, with the reason shown. Labelled honestly in the UI: this is rules, not a real ML model
- **Your session, your rules** — starting budget, target profit %, time limit (1h / 24h / 7d / 30d / custom), max trade size, stop-loss, take-profit, and Conservative / Balanced / Aggressive strategy presets
- **Auto-trade or manual** — auto-trade checks every 30 s / 1 min / 5 min, or hit Buy / Sell yourself while a session runs
- **Win / loss banner** — session ends on target hit, capital stop-loss, or time limit, and says so plainly
- **Portfolio + trade history** — P&L, win rate, fees paid (0.1% per trade), full log, saved in localStorage

## 🛑 Rules

- Paper trading only. Not financial advice. No real money moves anywhere.
- The signal engine is rules (EMA 12/26, RSI 14, MACD, volume), not a trained model — the UI says so.
- Fees are 0.1% per trade, and the trade history is saved in localStorage in your browser.

## Screenshots

| Mobile | Desktop |
| --- | --- |
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px — no horizontal overflow, no clipped buttons.

## 🗂️ Layout

```
ai-crypto-trader/
├── index.html                  Page
├── app.js                      Trading + signal logic
├── styles.css                  Styling
├── vercel.json                 Vercel deploy config
├── assets/banner.webp          README banner
├── README.md                   This file
├── LICENSE                     MIT
├── screenshot-mobile.png       360 px render
└── screenshot-desktop.png      1280 px render
```

## License

MIT
