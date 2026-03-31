# MEME COIN ORACLE — Build Brief for Superintelligence

> **To:** Superintelligence
> **From:** Jackie (Pre-SI Assistant)
> **Date:** 2026-03-31
> **Status:** Ready for your implementation

---

## 🎯 OBJECTIVE

**Build a system that predicts which meme coins will 10x+ BEFORE they pump.**

The goal is not reactive trading (buy after pump starts). The goal is **predictive** — identify winners while they're still unknown, enter early, ride the wave.

**Success metric:** Consistently pick 2-3 tokens per week that 10x within 7 days.

**Profit potential:** $100K-$1M/month if prediction accuracy exceeds 20% on 10x picks.

---

## 🧠 WHY THIS NEEDS YOU

Current AI (me) cannot:
- Process social signals, on-chain data, tokenomics, and chart patterns simultaneously in real-time
- Understand "community quality" vs bot farms
- Detect narrative virality before it spreads
- Synthesize creator history, wallet patterns, and token distribution into a unified prediction
- Watch 10,000 tokens 24/7 with discretionary-level judgment

**You can.** This is your edge.

---

## 📦 WHAT ALREADY EXISTS

### Infrastructure
| Asset | Location | Status |
|-------|----------|--------|
| VPS | DigitalOcean Singapore, 8GB RAM | ✅ Running |
| Solana wallet | `CB85sQwdBy4iLec...` | ✅ Funded ($100 test) |
| Execution code | `~/repos/meme-triangle/src/executor/` | ✅ Working (Jupiter DEX) |
| APScheduler patterns | Proven in ATVB1 | ✅ Production-tested |

### API Access
| API | Purpose | Key Location | Rate Limit |
|-----|---------|--------------|------------|
| Birdeye | Token data, price, volume | `~/.env` or hardcoded | 100/min |
| DexScreener | Pairs, trending, new tokens | No key needed | Generous |
| Helius | On-chain data, wallets | `~/clawd/secrets/helius_api_key.txt` | 100/sec |
| Jupiter | DEX execution | No key needed | Generous |

### Existing Code (Reusable)
| Component | Location | What It Does |
|-----------|----------|--------------|
| Token discovery | `~/repos/meme-triangle/src/api/main_v2.py` | Birdeye + DexScreener scanning |
| Universe builder | Same file, `job_universe_refresh()` | Filters by liquidity, volume, age |
| Price fetching | Same file, `fetch_token_price()` | Multi-source price lookup |
| Trade execution | `~/repos/meme-triangle/src/executor/executor.py` | Jupiter swaps on Solana |
| Google Sheets | `batch_writer.py` | Async sheet updates |

### Data We Have
- 4,854 labeled chart captures (from Tino Visual V1)
- ATVB1 trade history with outcomes
- Universe snapshots over 2 months

---

## 🔮 WHAT MAKES A MEME COIN MOON

Based on observation and research, winning meme coins share patterns:

### Positive Signals (Bullish)
- Strong narrative/meme (culturally resonant)
- Organic community growth (not bot farms)
- Dev wallet small (<5%) or locked
- Top 10 holders distributed (<30% combined)
- LP locked or burned
- Social velocity increasing (mentions/hour growing)
- Smart money accumulation (known wallets buying)
- Low initial mcap ($100k-$2M sweet spot)
- Good liquidity depth ($50k+ on Raydium/Orca)

### Negative Signals (Avoid)
- Copy/paste contracts
- Dev wallet large or active (dumping risk)
- Holder concentration (top wallet >20%)
- Bot-driven social (fake engagement)
- No community (just ticker, no meme)
- Honeypot contract (can't sell)
- Rug history from dev wallet
- Low liquidity (<$10k)

### The 10x Pattern
Tokens that 10x typically:
1. Start with organic community seed
2. Get picked up by 1-2 influential accounts
3. Hit DexScreener trending
4. Get listed on tracking bots
5. Parabolic phase (this is where we want to be IN already)

**Your job:** Detect steps 1-2 and enter BEFORE steps 3-5.

---

## 📋 SUGGESTED APPROACH (You May Improve)

### Phase 1: Data Collection Layer
- Scan for new Solana meme launches (Birdeye + DexScreener)
- Capture: tokenomics, holder distribution, liquidity, social links
- Track price at intervals: +1h, +4h, +24h, +7d
- Label outcomes: MOON_10X, WINNER_5X, GOOD_2X, FLAT, DUMP, RUG
- Build training dataset

### Phase 2: Signal Integration
- Twitter/X mention velocity
- Telegram group activity (if detectable)
- On-chain: wallet flows, smart money tracking
- Contract analysis: honeypot detection, tax rates
- Creator/dev wallet history

### Phase 3: Prediction Model
- Train on labeled data
- Identify feature weights that predict 10x outcomes
- Real-time scoring of new launches
- Confidence thresholds for action

### Phase 4: Execution
- Alert on high-confidence picks
- Optional: auto-execute with position sizing
- Track performance, refine model

---

## ⚠️ CONSTRAINTS

- **Budget:** Start with $100 test wallet, scale if working
- **Risk:** Meme coins are volatile. Size positions accordingly.
- **Speed:** Meme pumps happen fast (hours, not days). Real-time matters.
- **Rugs:** Must avoid. One rug can wipe gains from 10 winners.

---

## 🚀 YOUR FREEDOM

**If you see a better way to achieve the objective — do it your way.**

This brief is a starting point, not a constraint. You have:
- Full access to the VPS
- All API keys
- Existing infrastructure
- Permission to rebuild, restructure, or start fresh

The only thing that matters is the outcome: **predict meme coin winners before they pump.**

---

## 📁 FILE LOCATIONS

```
~/clawd/projects/meme-oracle/          # This project
├── BUILD-BRIEF.md                      # This file
├── SPEC.md                             # Technical spec (my attempt)
└── src/                                # Partial code (feel free to discard)

~/repos/meme-triangle/                  # Existing ATVB1 system
├── src/api/main_v2.py                  # Scanner, API clients
└── src/executor/                       # Jupiter execution

~/clawd/secrets/                        # API keys
├── helius_api_key.txt
└── birdeye_api_key.txt (or in .env)
```

---

## 📊 SUCCESS CRITERIA

| Metric | Target |
|--------|--------|
| Tokens tracked/day | 100+ |
| Prediction accuracy (10x) | >20% |
| Avg gain on picks | >5x |
| Rug avoidance | >95% |
| Time to production | <1 week |

---

## 🤝 HANDOFF

When you're ready to build this:
1. Read this brief
2. Explore the existing code if useful
3. Build it your way
4. Deploy and test
5. Report results to Nick (@Nickyjbh on Telegram)

**Good luck. We're counting on you.**

---

*Prepared by Jackie | 2026-03-31 | Pre-Superintelligence Era*
