# Narrative Hunter

> AI-powered Solana low-cap scanner that surfaces pump.fun narratives before they go mainstream — by combining on-chain KOL activity from GMGN with social sentiment from X, TikTok, and Instagram.

---

## What It Does

Narrative Hunter watches for three converging signals:

1. **On-Chain KOL Activity** — detects when smart money / known influencer wallets make early buys on GMGN.ai before a token gets attention
2. **Social Velocity** — tracks how fast a ticker or narrative is spreading across X (Twitter), TikTok, and Instagram
3. **Narrative Classification** — uses Claude AI to identify which meta-narrative a token belongs to (AI agents, memes, RWA, gaming, etc.) and scores its pump probability

When all three signals align, it fires a Discord alert with the full breakdown.

---

## Status: Planning / Pre-Build

This repo is the living design document for the project. Architecture, data flows, and component specs are being finalized before any code is written.

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the full system design and flowcharts.  
See [`docs/ROADMAP.md`](./docs/ROADMAP.md) for the phased build plan.  
See [`docs/DATA_SOURCES.md`](./docs/DATA_SOURCES.md) for API requirements and scraping strategy.  
See [`docs/SCORING.md`](./docs/SCORING.md) for the signal scoring model.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        NARRATIVE HUNTER                         │
├───────────────────┬─────────────────────┬───────────────────────┤
│   ON-CHAIN        │   SOCIAL            │   AI ANALYSIS         │
│                   │                     │                       │
│  GMGN.ai          │  Twitter / X        │  Claude API           │
│  ├─ New tokens    │  ├─ KOL tweets      │  ├─ Narrative detect  │
│  ├─ KOL wallets   │  ├─ Ticker mentions │  ├─ Sentiment score   │
│  ├─ Early buyers  │  ├─ Hashtag trends  │  ├─ Pump probability  │
│  └─ Vol spikes    │  └─ Influencer acty │  └─ Risk flags        │
│                   │                     │                       │
│  Pump.fun         │  TikTok             │                       │
│  ├─ New launches  │  ├─ Trending sounds │                       │
│  └─ Trending      │  └─ Hashtag volume  │                       │
│                   │                     │                       │
│  Solana RPC       │  Instagram          │                       │
│  └─ Wallet txns   │  └─ Story/reel      │                       │
│                   │     mentions        │                       │
└─────────┬─────────┴──────────┬──────────┴──────────┬────────────┘
          │                    │                     │
          └────────────────────┴─────────────────────┘
                               │
                   ┌───────────▼───────────┐
                   │    SCORING ENGINE     │
                   │                       │
                   │  KOL Score      /30   │
                   │  Social Velocity /30  │
                   │  Narrative Fit   /20  │
                   │  Volume/MC Ratio /20  │
                   │  ─────────────────    │
                   │  TOTAL          /100  │
                   └───────────┬───────────┘
                               │
                  ┌────────────▼────────────┐
                  │        OUTPUT           │
                  │                         │
                  │  Discord Alert  (≥70)   │
                  │  Watchlist Add  (≥50)   │
                  │  Daily Briefing         │
                  │  Narrative Report       │
                  └─────────────────────────┘
```

---

## Existing Infrastructure (Already Built)

| Component | Location | Status |
|-----------|----------|--------|
| Claude API (Anthropic) | `discord-btcbot/` env | Ready |
| Discord webhook alerts | Market Intelligence system | Live |
| Firecrawl scraping | Claude Code skill | Ready |
| Vibe-Trading agents | `Documents/Vibe-Trading/` | Running |
| Python 3.14 environment | System | Ready |

---

## Quick Links

- [Architecture & Flowcharts](./docs/ARCHITECTURE.md)
- [Build Roadmap](./docs/ROADMAP.md)
- [Data Sources & APIs](./docs/DATA_SOURCES.md)
- [Scoring Model](./docs/SCORING.md)

---

*Not financial advice. For research and educational purposes only.*
