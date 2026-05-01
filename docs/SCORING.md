# Scoring Model

## Overview

Every token that passes the initial filter gets scored across 4 dimensions. The total score (0–100) determines alert tier.

---

## Score Dimensions

### 1. KOL Score (0–30 pts)

Measures the quality and quantity of known influencer wallet activity.

```
Base points per KOL buy:
  S-Tier KOL (>1M followers)     = 15 pts
  A-Tier KOL (100k–1M)           = 10 pts
  B-Tier KOL (10k–100k)          = 5 pts
  C-Tier KOL (<10k)              = 2 pts

Multipliers:
  Same KOL also tweeted $TICKER  = ×1.5
  KOL tweeted BEFORE price move  = ×2.0 (first-mover bonus)
  Multiple KOLs (≥3)             = +5 flat bonus

Caps:
  Max from single KOL            = 15 pts
  Hard cap                       = 30 pts

Penalty:
  KOL has <50% historical accuracy = ×0.5
```

### 2. Social Velocity Score (0–30 pts)

Measures how fast the token is spreading across social platforms.

```
Twitter / X:
  >500 mentions/hr               = 15 pts
  100–500 mentions/hr            = 10 pts
  10–100 mentions/hr             = 5 pts
  <10 mentions/hr                = 1 pt

  Velocity bonus (vs prior hour):
  >500% increase                 = +8 pts
  100–500% increase              = +4 pts
  <100% increase                 = 0 pts

TikTok:
  Video with >500k views         = 10 pts
  Video with 100k–500k views     = 7 pts
  Video with 10k–100k views      = 4 pts
  Trending hashtag match         = +5 pts

Instagram:
  Influencer (>100k) posts it    = 5 pts
  Micro-influencer posts it      = 2 pts

Hard cap                         = 30 pts
```

### 3. Narrative Fit Score (0–20 pts)

Measures how well the token aligns with currently hot meta-narratives.

```
Narrative Heat Tiers (updated weekly):

  🔥🔥🔥 Tier (20 pts):
    AI Agents, AI × Crypto, Meme (when BTC is up)

  🔥🔥 Tier (14 pts):
    DePIN, RWA, Prediction Markets, DeFi Yield

  🔥 Tier (8 pts):
    Gaming/GameFi, Privacy, Layer 2

  No fit (3 pts):
    Token description unclear, no narrative hook

  Bonus (+3 pts):
    Claude judges description as "original" or "first of its kind"
    Token name directly references a trending cultural moment

  Penalty (-5 pts):
    Direct copy of an existing token name/concept
```

### 4. Volume/MC Ratio Score (0–20 pts)

Measures organic buying pressure relative to token size.

```
Vol/MC Ratio (24H volume ÷ market cap):
  > 10x                          = 20 pts
  5x–10x                         = 16 pts
  2x–5x                          = 12 pts
  1x–2x                          = 6 pts
  0.5x–1x                        = 3 pts
  < 0.5x                         = 0 pts

Bonus:
  Volume accelerating (1H > 6H avg)  = +3 pts
  New ATH volume in last hour        = +3 pts

Penalty:
  Top 10 holders own >60%            = -5 pts (concentration risk)
  Dev wallet >10%                    = -8 pts (rug risk)
  Honeypot detected                  = DISQUALIFY
```

---

## Total Score → Alert Tier

```
Total (0–100):

  80–100  ═══ ULTRA HOT 🔥🔥🔥
              Discord ping + @everyone mention
              Include full analysis

  70–79   ═══ HOT 🔥🔥
              Discord ping
              Include full analysis

  60–69   ═══ WARM 🔥
              Discord post (no ping)
              Short summary

  50–59   ═══ WATCH 👀
              Added to watchlist only
              No Discord post

  < 50    ═══ LOG
              Stored in DB, no alert
```

---

## Pre-Filter (Before Scoring)

Tokens must pass ALL of these to enter the scoring pipeline:

| Filter | Threshold | Reason |
|--------|-----------|--------|
| Market Cap | < $10M | Low-cap only |
| Volume 24H | > $50k | Minimum liquidity |
| Vol/MC Ratio | > 0.5x | Some buying pressure |
| Launch age | < 30 days | Fresh only |
| Holder count | > 50 | Not a dead wallet |
| Honeypot check | PASS | Safety gate |
| Dev sell % | < 50% sold | Dev not exiting |

---

## Score Calibration Plan

After Phase 7, backtest the scoring model against historical data:
- Pull all tokens alerted in Phase 1–6
- Check price at T+6H, T+24H, T+72H after alert
- Calculate: what score threshold gives the best T+24H return with acceptable risk?
- Adjust weights accordingly (may increase KOL weight, decrease social velocity, etc.)

Target calibration metrics:
- Alerts scoring 70+ should show positive return at T+24H in >60% of cases
- Alerts scoring 80+ should show >30% return at T+24H in >40% of cases
