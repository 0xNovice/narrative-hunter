# Data Sources & API Requirements

## On-Chain Sources

### GMGN.ai
- **URL:** https://gmgn.ai/?chain=sol
- **What it provides:** New Solana tokens, smart money / KOL wallet activity, volume spikes, holder data, rug risk scores
- **Access method:** Two options under investigation:
  1. **Hidden API** — GMGN uses internal REST endpoints (discoverable via browser DevTools → Network tab). Likely no auth required for public data.
  2. **Firecrawl-Interact** — browser automation to scrape the JS-rendered feed
- **Rate limits:** Unknown — will test and add delays accordingly
- **Key endpoints to discover:**
  - New token feed (sorted by launch time)
  - Trending feed (sorted by volume velocity)
  - Token detail (KOL buyers, holder %, smart money score)
  - Smart money wallet list

### Pump.fun
- **URL:** https://pump.fun
- **API:** Public REST API available (no auth required)
- **Key endpoints:**
  ```
  GET https://frontend-api.pump.fun/coins?offset=0&limit=50&sort=last_trade_timestamp&order=DESC
  GET https://frontend-api.pump.fun/coins/{address}
  GET https://frontend-api.pump.fun/coins/{address}/trades
  ```
- **What it provides:** New launches, bonding curve progress, recent trades, creator wallet, description
- **Rate limits:** Not documented — be conservative with polling

### Solana RPC (Optional — Phase 4+)
- **Provider options:** Helius (recommended), QuickNode, Alchemy
- **What it provides:** Real-time wallet transaction webhooks — subscribe to KOL wallet addresses and get notified on every buy/sell
- **Auth:** API key required
- **Cost:** Helius free tier covers ~100k requests/month; paid plans for webhooks
- **Use case:** Catch KOL buys BEFORE GMGN updates their UI

---

## Social Sources

### Twitter / X
- **Priority:** Highest — X is the primary price discovery layer for crypto
- **Access options:**

  | Option | Cost | Rate Limit | Notes |
  |--------|------|-----------|-------|
  | X API v2 Basic | Free | 500k tweets/month read | Requires dev account approval |
  | X API v2 Pro | $100/month | 1M tweets/month | Better for real-time |
  | Nitter scraping | Free | Depends on instance | Unofficial, may break |
  | Direct scraping | Free | Risk of blocks | Use with rotating proxies |

- **Key searches:**
  - `$TICKER` — direct ticker mentions
  - `ticker` + `solana` — narrative mentions
  - Monitor 200+ KOL accounts for any crypto content
  - Trending topics in crypto category

- **Action required:** Create account at developer.x.com and apply for Basic access (free)

### TikTok
- **Priority:** High — where retail narratives are born
- **Access options:**

  | Option | Cost | Notes |
  |--------|------|-------|
  | TikTok Research API | Free (academic) | Restricted to researchers, apply required |
  | Public trending page scrape | Free | Works without auth, public data |
  | Hashtag search scrape | Free | Risky, anti-bot |

- **Recommended approach:** Scrape public trending page + hashtag search using Playwright/Firecrawl
- **Key signals:**
  - `#solana`, `#memecoin`, `#crypto`, `#[ticker]` hashtag view counts
  - Video velocity on coin-related content
  - Sound/audio trends (meme sounds often precede meme coin launches)

### Instagram
- **Priority:** Medium — lower signal than X/TikTok but catches lifestyle influencer crossovers
- **Access options:**

  | Option | Cost | Notes |
  |--------|------|-------|
  | Meta Graph API | Free | Requires Facebook developer account + app review |
  | Instagram Basic Display API | Free | Only own account data — not useful |
  | Public scraping | Free | Heavily anti-bot, use cautiously |

- **Recommended approach:** Start with Meta Graph API for public business accounts; fall back to cautious scraping for personal influencer accounts
- **Key signals:** Story mentions, reel posts, hashtag post count under `#[ticker]`

---

## API Keys Required

| Service | Required | Where to Get | Cost |
|---------|----------|-------------|------|
| Anthropic (Claude) | YES | Already have | Already paid |
| Discord Webhook | YES | Already have | Free |
| Twitter / X API | Recommended | developer.x.com | Free (Basic) |
| Helius (Solana RPC) | Optional | helius.dev | Free tier available |
| Meta Graph API | Optional | developers.facebook.com | Free |
| TikTok Research API | Optional | developers.tiktok.com | Free (apply) |
| Firecrawl | YES | Already configured | Already have |

---

## Data Schema (Draft)

### Token Record
```json
{
  "address": "So1...",
  "name": "Token Name",
  "ticker": "TICKER",
  "chain": "solana",
  "launch_time": "2026-05-01T14:00:00Z",
  "market_cap_usd": 250000,
  "volume_24h_usd": 890000,
  "vol_mc_ratio": 3.56,
  "holder_count": 412,
  "top10_holder_pct": 34.2,
  "dev_wallet_pct": 5.1,
  "pump_fun_address": "...",
  "gmgn_url": "https://gmgn.ai/sol/token/...",
  "narrative_tags": ["ai_agents", "meme"],
  "kol_buyers": [
    {
      "wallet": "Abc...",
      "handle": "@kol_handle",
      "tier": "A",
      "amount_sol": 2.3,
      "buy_mc": 180000,
      "timestamp": "2026-05-01T13:45:00Z"
    }
  ],
  "social": {
    "x_mentions_1h": 340,
    "x_velocity_pct": 820,
    "x_kol_mentions": 2,
    "tiktok_videos": 3,
    "tiktok_views": 280000,
    "instagram_posts": 0
  },
  "score": {
    "kol": 25,
    "social_velocity": 28,
    "narrative_fit": 20,
    "vol_mc": 16,
    "total": 89
  },
  "claude_analysis": {
    "narrative": "AI Agents",
    "sentiment": 8.5,
    "pump_probability": 7.8,
    "risk_flags": [],
    "one_liner": "AI agent token with early KOL buys before CoinGecko listing"
  }
}
```

### KOL Record
```json
{
  "wallet": "Abc...",
  "handle": "@handle",
  "display_name": "Influencer Name",
  "tier": "A",
  "followers": 450000,
  "total_calls": 48,
  "winning_calls": 31,
  "accuracy_rate": 0.646,
  "avg_return_24h": 0.38,
  "last_buy": "2026-05-01T13:45:00Z",
  "last_buy_token": "TICKER"
}
```
