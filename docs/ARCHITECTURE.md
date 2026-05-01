# Architecture & System Design

## System Overview

Narrative Hunter is a three-layer intelligence system. Data is collected from on-chain and social sources, processed by a scoring engine, and delivered as actionable alerts.

---

## Full System Flowchart

```mermaid
flowchart TD
    subgraph INGEST["🔍 DATA INGESTION LAYER"]
        direction TB
        
        subgraph ONCHAIN["On-Chain Sources"]
            G1[GMGN.ai\nNew Tokens Feed]
            G2[GMGN.ai\nKOL Wallet Tracker]
            G3[GMGN.ai\nSmart Money Alerts]
            P1[Pump.fun\nNew Launches]
            P2[Pump.fun\nTrending Tickers]
            S1[Solana RPC\nWallet Tx Monitor]
        end

        subgraph SOCIAL["Social Sources"]
            T1[Twitter / X\nKOL Accounts Feed]
            T2[Twitter / X\nTicker Search]
            T3[Twitter / X\nTrending Hashtags]
            TK1[TikTok\nTrending Sounds]
            TK2[TikTok\nCrypto Hashtags]
            IG1[Instagram\nStory Mentions]
            IG2[Instagram\nReel Engagement]
        end
    end

    subgraph PROCESS["⚙️ PROCESSING LAYER"]
        direction TB
        
        subgraph EXTRACT["Data Extraction"]
            E1[Token Metadata\nExtractor]
            E2[KOL Wallet\nMapper]
            E3[Social Post\nParser]
            E4[Narrative\nKeyword Tagger]
        end

        subgraph ENRICH["Enrichment"]
            EN1[Cross-reference\nKOL wallet ↔ X handle]
            EN2[Token ↔ Social\nMention Linker]
            EN3[Historical\nPattern Matcher]
        end
    end

    subgraph AI["🤖 AI ANALYSIS LAYER (Claude)"]
        direction TB
        C1[Narrative\nClassifier]
        C2[Sentiment\nScorer]
        C3[Pump Probability\nPredictor]
        C4[Risk Flag\nDetector]
        C5[Brief\nGenerator]
    end

    subgraph SCORE["📊 SCORING ENGINE"]
        direction TB
        SC1[KOL Score\n0–30 pts]
        SC2[Social Velocity\n0–30 pts]
        SC3[Narrative Fit\n0–20 pts]
        SC4[Volume/MC Ratio\n0–20 pts]
        SC5[TOTAL SCORE\n0–100 pts]
    end

    subgraph OUT["📤 OUTPUT LAYER"]
        direction TB
        O1{Score ≥ 70?}
        O2[Discord\nHot Alert 🔥]
        O3{Score ≥ 50?}
        O4[Discord\nWatchlist Add 👀]
        O5[Daily\nNarrative Briefing]
        O6[Watchlist\nCSV / JSON]
    end

    %% Ingest → Process
    ONCHAIN --> E1
    ONCHAIN --> E2
    SOCIAL  --> E3
    SOCIAL  --> E4

    %% Extract → Enrich
    E1 & E2 --> EN1
    E3 & E4 --> EN2
    EN1 & EN2 --> EN3

    %% Process → AI
    EN3 --> C1
    EN3 --> C2
    EN3 --> C3
    EN3 --> C4
    C1 & C2 & C3 & C4 --> C5

    %% AI → Score
    C1 --> SC3
    C2 --> SC2
    C3 --> SC4
    EN1 --> SC1
    SC1 & SC2 & SC3 & SC4 --> SC5

    %% Score → Output
    SC5 --> O1
    O1 -->|Yes| O2
    O1 -->|No| O3
    O3 -->|Yes| O4
    O3 -->|No| O6
    C5 --> O5
```

---

## Component Detail

### Layer 1: Data Ingestion

#### On-Chain: GMGN.ai
GMGN is the primary on-chain signal source. It aggregates Solana wallet activity and tags wallets belonging to known KOLs (Key Opinion Leaders), smart money, and early buyers.

| Signal | What We Extract | How |
|--------|----------------|-----|
| New token listings | Contract address, launch time, initial liquidity | Scrape trending/new feed |
| KOL early buys | Which KOL wallets bought, how much, at what MC | Scrape token page / smart money tab |
| Volume spikes | 5m, 1H, 24H volume vs market cap | API / scrape |
| Holder distribution | Top 10 holders %, dev wallet % | Token detail page |
| Smart money score | GMGN's own smart money rating | Scrape badge |

#### On-Chain: Pump.fun
| Signal | What We Extract | How |
|--------|----------------|-----|
| New launches | Token name, ticker, description, creator wallet | Public API |
| Trending | Tokens with accelerating buy volume | Public API |
| Graduation candidates | Tokens near bonding curve completion | Public API |

#### On-Chain: Solana RPC
| Signal | What We Extract | How |
|--------|----------------|-----|
| KOL wallet txns | Real-time buys/sells from tracked wallets | Helius / QuickNode webhook |
| Dev wallet moves | Creator selling / adding liquidity | RPC subscription |

---

#### Social: Twitter / X
The highest-signal social layer for crypto.

| Signal | What We Extract | How |
|--------|----------------|-----|
| KOL tweets | Posts from 200+ tracked crypto influencers | X API v2 / scrape |
| Ticker mentions | Count and velocity of `$TICKER` mentions | X API search |
| Trending hashtags | What's blowing up in crypto Twitter right now | X API trends |
| Engagement ratio | Likes + RTs relative to account size | API metrics |
| First-mover KOL | Which KOL mentioned it first (before price move) | Timestamp analysis |

**KOL Tier List (to be maintained):**

| Tier | Followers | Weight | Examples |
|------|-----------|--------|---------|
| S-Tier | >1M | 3x multiplier | Major alpha callers |
| A-Tier | 100k–1M | 2x multiplier | Mid-tier influencers |
| B-Tier | 10k–100k | 1x multiplier | Niche callers |
| C-Tier | <10k | 0.5x multiplier | Early/unknown |

---

#### Social: TikTok
TikTok is increasingly the first place retail discovers narratives.

| Signal | What We Extract | How |
|--------|----------------|-----|
| Trending sounds | Music/audio going viral (often precedes meme coins) | Public trending page |
| Crypto hashtags | `#solana`, `#memecoin`, `#[ticker]` view count | Web scrape / TikTok API |
| Video velocity | How fast a coin-related video gains views | Monitor over time |
| Creator tier | Creator follower count when posting about coin | Profile scrape |

---

#### Social: Instagram
Lower signal than X/TikTok for crypto but catches lifestyle/influencer crossover pumps.

| Signal | What We Extract | How |
|--------|----------------|-----|
| Story mentions | Crypto influencers posting ticker in stories | Meta Graph API / scrape |
| Reel engagement | View/like count on crypto content | Scrape |
| Hashtag volume | Posts under `#[ticker]` | Scrape |

---

### Layer 2: Processing

#### KOL Wallet Mapper
Maintains a database linking:
```
Twitter handle ↔ Wallet address ↔ Historical accuracy ↔ Tier
```
Sources: GMGN smart money labels, community databases, manual curation.

#### Narrative Keyword Tagger
Pre-defined narrative buckets that Claude uses to classify tokens:

| Narrative | Keywords | Current Heat |
|-----------|----------|-------------|
| AI Agents | agent, mcp, llm, gpt, claude, copilot | 🔥🔥🔥 |
| DeFi Yield | yield, apy, vault, restaking, lrt | 🔥🔥 |
| RWA | real world, tokenized, gold, treasury | 🔥🔥 |
| Gaming / GameFi | game, nft, play, metaverse | 🔥 |
| Meme / Culture | meme, dog, cat, pepe, trump, celebrity | 🔥🔥🔥 |
| DePIN | node, network, compute, bandwidth | 🔥🔥 |
| Privacy | zk, private, anon, mixer | 🔥 |
| Prediction Markets | predict, bet, odds, election | 🔥🔥 |

---

### Layer 3: AI Analysis (Claude)

Each token that passes the ingestion layer is sent to Claude with the following structured prompt:

```
You are a crypto narrative analyst specializing in Solana low-cap meme coins.

Token: {name} ({ticker})
Contract: {address}
Description: {description}
Launch: {time_ago}
Market Cap: ${mc}
Volume 24H: ${vol}
KOL Buyers: {kol_list}
X Mentions (24H): {x_count} | Velocity: {x_velocity}
TikTok Mentions: {tik_count}

Analyze:
1. NARRATIVE: Which meta does this token fit? (AI/Meme/RWA/Gaming/DePIN/other)
2. SENTIMENT: Bullish/Neutral/Bearish — score 1-10
3. PUMP PROBABILITY: Score 1-10 for 24-72H pump potential
4. RED FLAGS: Rug indicators, dev wallet %, honeypot risk
5. ONE LINE: Single sentence summary for Discord alert
```

---

### Layer 4: Scoring Engine

```
KOL Score (0–30):
  S-tier KOL buy    = 15 pts
  A-tier KOL buy    = 10 pts
  B-tier KOL buy    = 5 pts
  Multiple KOLs     = +5 bonus
  KOL tweeted it    = +5 bonus

Social Velocity (0–30):
  X mentions >100/hr       = 15 pts
  X mentions 10–100/hr     = 8 pts
  TikTok video >100k views = 10 pts
  TikTok trending hashtag  = 5 pts
  Instagram engagement     = up to 5 pts

Narrative Fit (0–20):
  Hot narrative (AI/Meme)  = 20 pts
  Warm narrative           = 12 pts
  Cold/no narrative        = 5 pts

Volume/MC Ratio (0–20):
  Vol/MC > 5x              = 20 pts
  Vol/MC 2–5x              = 12 pts
  Vol/MC 1–2x              = 6 pts
  Vol/MC < 1x              = 2 pts

TOTAL: 0–100
  ≥ 70 → Hot Alert 🔥 (Discord ping)
  50–69 → Watchlist Add 👀
  < 50 → Log only
```

---

### Layer 5: Output

#### Discord Alert Format (Score ≥ 70)
```
🔥 NARRATIVE HUNTER ALERT

Token: $TICKER (TokenName)
Chain: Solana | MC: $XXk | Vol: $XXk
Score: 82/100

KOL Activity:
  • @KOL1 bought 2.3 SOL @ $XXk MC
  • @KOL2 tweeted "check $TICKER"

Social:
  • X mentions: 340/hr (+820% vs 1H ago)
  • TikTok: 1 video, 280k views

Narrative: AI Agents 🤖
Sentiment: 8.5/10 Bullish

Claude says: "AI agent token with early KOL buys
before any CoinGecko listing — classic early-stage setup"

Risk Flags: None detected
Entry: $0.00XXX | MC: $XXXk
GMGN: [link] | Pump.fun: [link] | X: [link]
```

#### Daily Narrative Briefing
Sent at 8 AM UTC — summarizes:
- Top 3 narratives gaining momentum
- KOL wallet activity summary
- Tokens added to watchlist overnight
- Any hot alerts from prior 24H

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Python 3.12+ |
| Scheduling | APScheduler / cron |
| Web scraping | Firecrawl, Playwright |
| On-chain data | GMGN API, Helius RPC |
| AI analysis | Anthropic Claude API (claude-sonnet-4-6) |
| Storage | SQLite (local) → Postgres (scale) |
| Alerts | Discord webhooks |
| KOL database | JSON → SQLite |
| Config | `.env` file |

---

## Open Questions (To Resolve Before Build)

- [ ] X API access level? (Basic = 500k tweets/mo read, Pro = 1M/mo)
- [ ] Helius or QuickNode for Solana RPC webhooks?
- [ ] GMGN: scrape vs reverse-engineer their hidden API?
- [ ] TikTok: public trending scrape vs TikTok Research API (restricted)?
- [ ] Instagram: Meta Graph API vs cautious scraping?
- [ ] Storage: start with SQLite or jump to Postgres immediately?
- [ ] KOL list: start with manual curation or pull from GMGN labels?
- [ ] Should this extend the Discord bot or be a standalone service?
