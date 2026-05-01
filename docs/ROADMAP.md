# Build Roadmap

## Philosophy

Build in thin vertical slices — each phase delivers a working, useful output before the next begins. No phase leaves the system in a broken state.

---

## Phase 1: Foundation — GMGN + Discord Alert
**Goal:** Get a working alert firing to Discord using only GMGN data. No social layer yet.  
**Deliverable:** Discord message when a token on GMGN has KOL buys + high volume.

```mermaid
flowchart LR
    A[GMGN.ai\nScraper] --> B[Token\nFilter]
    B --> C{KOL buy\ndetected?}
    C -->|Yes| D[Claude\nQuick Score]
    D --> E[Discord\nAlert]
    C -->|No| F[Discard]
```

**Tasks:**
- [ ] Reverse-engineer or scrape GMGN trending/new feed
- [ ] Extract: token name, MC, volume, KOL buyers, smart money score
- [ ] Build basic filter: MC < $5M, Vol/MC > 2x, at least 1 KOL buyer
- [ ] Wire Claude to generate 1-line summary
- [ ] POST to Discord webhook
- [ ] Run on 15-minute cron schedule

**Estimated effort:** 2–3 sessions

---

## Phase 2: Pump.fun Monitor
**Goal:** Catch tokens at the very earliest stage — right at launch on pump.fun.  
**Deliverable:** Alert within minutes of a new pump.fun launch gaining traction.

```mermaid
flowchart LR
    A[Pump.fun\nAPI Poll] --> B{Graduation\nvelocity?}
    B -->|Fast| C[GMGN\nCross-check]
    C --> D[Claude\nNarrative Tag]
    D --> E[Discord\nEarly Alert]
    B -->|Slow| F[Watch\nQueue]
```

**Tasks:**
- [ ] Connect to Pump.fun public API
- [ ] Monitor bonding curve progress velocity (tokens moving fast toward graduation)
- [ ] Cross-reference with GMGN for smart money activity
- [ ] Classify narrative from token name/description using Claude
- [ ] Alert with "pre-graduation" tag

**Estimated effort:** 1–2 sessions

---

## Phase 3: Twitter / X Social Layer
**Goal:** Add social velocity signal from X — the highest-signal social platform for crypto.  
**Deliverable:** Score includes X mention count, velocity, and KOL tweet detection.

```mermaid
flowchart LR
    A[Token\nfrom Phase 1/2] --> B[X Search\nAPI / Scrape]
    B --> C[Count Mentions\n& Velocity]
    B --> D[Check KOL\nAccounts]
    C & D --> E[Social\nScore]
    E --> F[Updated\nTotal Score]
```

**Tasks:**
- [ ] Set up X API Bearer token OR configure scraping fallback
- [ ] Search `$TICKER` mentions — count per hour, velocity vs prior hour
- [ ] Monitor KOL account list (200+ accounts) for ticker mentions
- [ ] Detect first-mover KOL (who mentioned it before the pump)
- [ ] Add social score to total (0–30 pts)
- [ ] Update Discord alert template with social data

**Estimated effort:** 2 sessions  
**Dependency:** X API key (or scraping setup)

---

## Phase 4: KOL Database
**Goal:** Build and maintain a database of KOL wallet addresses linked to their X handles and tier ratings.  
**Deliverable:** System knows which wallets belong to which influencers and weights them accordingly.

```mermaid
flowchart TD
    A[GMGN Smart\nMoney Labels] --> D[KOL Database]
    B[Community\nWallet Lists] --> D
    C[Manual\nCuration] --> D
    D --> E[wallet_address\ntwitter_handle\ntier\naccuracy_score]
    E --> F[Score\nEngine]
```

**Tasks:**
- [ ] Seed list: pull GMGN's labeled "smart money" wallets
- [ ] Map wallets to X handles (manual + community sources)
- [ ] Assign tiers: S/A/B/C based on follower count + historical accuracy
- [ ] Track accuracy: did their buys lead to pumps? Update score over time
- [ ] SQLite schema: `kols(wallet, handle, tier, accuracy, last_buy, total_calls, winning_calls)`

**Estimated effort:** 1–2 sessions

---

## Phase 5: TikTok Trend Detector
**Goal:** Surface tokens gaining traction on TikTok before they hit crypto Twitter.  
**Deliverable:** TikTok signal feeds into social velocity score.

```mermaid
flowchart LR
    A[TikTok\nTrending Page] --> B[Extract\nHashtags & Sounds]
    B --> C[Match vs\nKnown Tokens]
    C --> D[New token\nmatch found?]
    D -->|Yes| E[Boost Social\nVelocity Score]
    D -->|No| F[Watch for\nNew Narratives]
    F --> G[Narrative\nSeed List]
```

**Tasks:**
- [ ] Scrape TikTok trending hashtags (public, no auth needed)
- [ ] Search TikTok for crypto-related content around known tickers
- [ ] Track video view velocity (scrape same video at T+1H, T+6H)
- [ ] Feed into social velocity score
- [ ] Add "TikTok signal" badge to Discord alert

**Estimated effort:** 1–2 sessions

---

## Phase 6: Instagram Layer
**Goal:** Catch crossover moments when lifestyle influencers post about a token.  
**Deliverable:** Instagram mention detection adds to social score.

**Tasks:**
- [ ] Determine access method: Meta Graph API vs cautious scraping
- [ ] Monitor crypto-adjacent influencer accounts (fitness, luxury, finance lifestyle)
- [ ] Detect story/reel posts mentioning crypto tickers
- [ ] Weight lower than X (Instagram crypto signal is noisier)

**Estimated effort:** 2 sessions  
**Dependency:** Meta API access decision

---

## Phase 7: Full Scoring + Daily Briefing
**Goal:** Complete all scoring dimensions and add the daily narrative briefing.  
**Deliverable:** Full 0–100 score running, daily 8 AM UTC briefing in Discord.

```mermaid
flowchart TD
    A[All Data\nSources Live] --> B[Scoring Engine\nFull 4 Dimensions]
    B --> C{Score}
    C -->|≥70| D[Hot Alert 🔥\nDiscord Ping]
    C -->|50-69| E[Watchlist 👀\nDiscord Post]
    C -->|<50| F[Log Only]
    G[Nightly Cron] --> H[Daily Briefing\n8AM UTC]
    H --> I[Top Narratives\nKOL Summary\nWatchlist Update]
```

**Tasks:**
- [ ] Finalize scoring formula weights (adjust based on Phase 1–6 data)
- [ ] Build daily briefing generator (Claude writes narrative summary)
- [ ] Add watchlist persistence (SQLite)
- [ ] Build token history tracker (did watchlist tokens pump?)
- [ ] Accuracy reporting: how often do alerts lead to 2x+?

**Estimated effort:** 2 sessions

---

## Phase 8: Learning Loop
**Goal:** System gets smarter over time by tracking which alerts were correct.  
**Deliverable:** Self-improving accuracy scores, KOL tier adjustments, narrative heat updates.

**Tasks:**
- [ ] Check every alerted token 24H, 48H, 72H after alert — did it pump?
- [ ] Update KOL accuracy scores automatically
- [ ] Adjust narrative heat scores based on sector performance
- [ ] Weekly accuracy report to Discord
- [ ] Fine-tune scoring weights based on historical results

**Estimated effort:** 2–3 sessions

---

## Timeline Summary

| Phase | What | Sessions |
|-------|------|---------|
| 1 | GMGN scraper + Discord alert | 2–3 |
| 2 | Pump.fun monitor | 1–2 |
| 3 | Twitter/X social layer | 2 |
| 4 | KOL database | 1–2 |
| 5 | TikTok trend detector | 1–2 |
| 6 | Instagram layer | 2 |
| 7 | Full scoring + daily briefing | 2 |
| 8 | Learning loop | 2–3 |
| **Total** | | **~15–20 sessions** |

**Minimum Viable Product** (Phases 1–3): ~5–7 sessions to a working alert system.
