<div align="center">

# Polymarket Arbitrage Bot

[![Node](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Network](https://img.shields.io/badge/Polygon-USDC-8247E5?style=flat-square&logo=polygon&logoColor=white)](https://polygon.technology)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![License](https://img.shields.io/badge/License-ISC-blue?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)]()

</div>

---

**The orderbook knows something you don't.**

Every 5 minutes, a new BTC Up/Down market opens on Polymarket.  
Thousands of traders place bets. Most of them are guessing.

But inside the orderbook - the live, real-time feed of every bid and ask - there's a signal. A pattern in how prices shift in the seconds before a move. A directional lean visible in the depth and spread before it shows up in price.

Most traders never see it. They're watching charts, reading news, following gut instinct.

This bot reads the orderbook.

Not occasionally. Not on a delay. **Continuously. Every tick. Every update. In real time.**

It detects the lean, scores the confidence, sizes the position, and places the order - before the signal disappears into noise.

That's the edge. It was always there. Most people just didn't have the infrastructure to act on it fast enough.

---
## What The Bot Actually Does

It connects to Polymarket's live WebSocket orderbook feed the moment a market opens.  
From that point, it never stops watching.

```
[Market open detected]
  ↓
[WebSocket orderbook stream - live, every tick]
  ↓
[Price movement analysis - direction + confidence score]
  ↓
[Signal threshold crossed?]
  ├── No  → keep watching
  └── Yes → calculate position size
              ↓
            place limit order on CLOB
              ↓
            hedge opposite side if configured
              ↓
            log execution + monitor fill
```

Every 15 minutes the cycle resets with a new market.  
The bot aligns itself to the boundary, validates balance and allowances, and starts fresh.

---

## The Edge In Plain English

Polymarket's CLOB (Central Limit Order Book) shows you, in real time, every resting bid and ask - how much liquidity exists at each price level, and how it's shifting.

When large informed participants move, they leave traces in the orderbook before price moves. Spread compression. Depth imbalance. Aggressive lifting on one side.

This bot quantifies those traces into a **directional confidence score**. When the score crosses a configurable threshold, it acts. When confidence is low, it does nothing.

The result: fewer trades, but better-timed ones.

---

## What $3,000 Looks Like Running This

> Illustrative sizing - not a return guarantee. Your results depend on market conditions, configuration, and the quality of signals in any given session.

| Capital Deployed | Shares Per Side | Active Markets | Exposure Per Round |
|---|---|---|---|
| $1,000 | 5 | BTC | ~$50-100 per signal |
| $3,000 | 15 | BTC + ETH | ~$150-300 per signal |
| $5,000 | 25 | BTC + ETH + more | ~$250-500 per signal |
| $10,000+ | Custom | Multi-market | Advanced configuration |

> The bot manages position sizing automatically relative to your configured `BOT_SHARES_PER_SIDE` and balance. Start conservative - watch the first 20 signals manually - then scale.

---

## Capital Deployment Guide

| Your Balance | Reality | Stage |
|---|---|---|
| **< $500** | Small fills, some orders won't execute on thin markets | Testing only |
| **$500 - $2,000** | Functional execution, real fills, real data | First 2–3 days |
| **$2,000 - $5,000** | Meaningful signal exposure, positions that matter | After reviewing logs |
| **$5,000 - $15,000** | Full strategy deployment across multiple markets | With your own data |
| **> $15,000** | Significant orderbook impact - size carefully | Advanced, multi-market |

---

## Setup In 5 Minutes

**Prerequisites:** Node.js 18+, Polygon wallet funded with USDC, Polygon RPC endpoint.

```bash
# 1. Clone and install
git clone https://github.com/tswaim/polymarket-arbitrage-bot
cd Polymarket-Arbitrage-Bot
npm install

# 2. Configure
cp .env.example .env
```

Three values to fill in - everything else has working defaults:

```env
#  Your wallet
PRIVATE_KEY=your_private_key_here          # never commit this

# Which markets to trade 
BOT_MARKETS=btc,eth                        # comma-separated slugs

#  Position sizing
BOT_SHARES_PER_SIDE=10                     # start small, scale up

#  Leave these as defaults to start
CHAIN_ID=137
CLOB_API_URL=https://clob.polymarket.com
RPC_URL=https://polygon-rpc.com
BOT_TICK_SIZE=0.01
BOT_WAIT_FOR_NEXT_MARKET_START=true
BOT_MIN_USDC_BALANCE=100
```

```bash
# 3. Run
npm start
```

API credentials are created automatically on first run and stored locally under `src/data/`.

---

## Full Configuration Reference

<details>
<summary><strong>All environment variables</strong></summary>

| Variable | Description |
|---|---|
| `PRIVATE_KEY` | Polygon wallet private key - never share or commit |
| `BOT_MARKETS` | Comma-separated market slugs - `btc`, `eth`, etc. |
| `BOT_SHARES_PER_SIDE` | Shares per side per trade |
| `BOT_TICK_SIZE` | Price precision - default `0.01` |
| `BOT_PRICE_BUFFER` | Optional execution buffer in cents |
| `BOT_WAIT_FOR_NEXT_MARKET_START` | Align to next 15-minute boundary on start |
| `BOT_MAX_BUY_COUNTS_PER_SIDE` | Max buys per side per market - `0` = unlimited |
| `BOT_MIN_USDC_BALANCE` | Minimum balance required to start |
| `CHAIN_ID` | EVM chain ID - Polygon mainnet: `137` |
| `CLOB_API_URL` | Polymarket CLOB base URL |
| `RPC_URL` / `RPC_TOKEN` | RPC endpoint for approvals and redemptions |
| `LOG_DIR` / `LOG_FILE_PREFIX` / `LOG_FILE_PATH` | Logging configuration |

> Legacy `COPYTRADE_*` variable names are still supported for backward compatibility.

</details>

---

## Before You Scale Past $2,000

Do this first - seriously.

- [ ] Watch the first 10-20 signal detections in your terminal manually
- [ ] Verify log files are writing correctly to `LOG_DIR`
- [ ] Check your actual fill prices - understand your real execution quality
- [ ] Set `BOT_MIN_USDC_BALANCE` as a hard floor you won't drop below
- [ ] Use a dedicated wallet - never your main holdings
- [ ] Use a reliable paid RPC endpoint - free nodes drop connections at the worst times

---

## Redeem Resolved Markets

When markets resolve, claim your winnings:

```bash
npm run redeem             # redeem resolved markets
npm run redeem:holdings    # manage and redeem holdings
```

---

## Architecture

```
src/
├── index.ts                    Entry point - delegates to runner
├── app/
│   └── runner.ts               Orchestration - config, credentials,
│                               balance checks, engine startup
├── config/                     Typed .env loader
├── providers/                  CLOB HTTP + WebSocket integration
├── security/                   Wallet checks, balance validation,
│                               allowance management
├── order-builder/
│   └── trading.ts              Core strategy - orderbook analysis,
│                               price prediction, signal scoring,
│                               order placement
├── utils/                      Balance polling, logging, redemption
└── data/                       Local credentials + state (auto-created)
```

**Stack:** TypeScript (strict) · Node.js 18+ · `@polymarket/clob-client` · `ethers` · WebSocket · Polygon

---

## The Honest Part

| What people expect | What actually happens |
|---|---|
| "Every signal is a winner" | Confidence scoring filters signals - not every 15m window triggers a trade |
| "Set it and forget it" | Needs a stable RPC, running process, and occasional monitoring |
| "More capital = guaranteed more profit" | More capital = larger position sizing in both directions |
| "Orderbook signals are always clean" | Thin markets and low-liquidity windows produce noise - the confidence filter handles this |

This software is experimental. Use only with capital you can afford to lose entirely. Nothing here is financial advice.

---

## Contributing

Improved signal detection, better confidence scoring, additional market support, PnL reporting - open a PR. The strategy gets sharper with real-world stress testing.

---

<div align="center">

*The orderbook has been whispering the whole time.*  
*Most people just weren't listening.*

**[⭐ Star this repo](https://github.com/tswaim/polymarket-arbitrage-bot)** · **[View bot profile](https://polymarket.com/leaderboard)**

</div>