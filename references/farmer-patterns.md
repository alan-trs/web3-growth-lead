# Sybil & Farmer Detection Patterns

**Framework:** Identifying fake users, calculating true user bases, and adjusting CAC for farmer-contaminated channels.

---

## Why Farmer Detection Matters

Most Web3 dashboards report wallet counts. Wallets are not users.

**The gap:** A protocol might report 23,000 "users" based on wallet connections, but IP clustering and behavioral analysis reveal only 2,000-3,000 real people. The other 20,000 wallets belong to farmers running multi-wallet setups across VPNs and scripts.

**The consequence:** Every metric built on wallet counts is wrong. CAC, retention, channel ROI, airdrop allocation — all inflated by 5-10x.

**The fix:** Track real people, not wallets. Use detection capabilities to size your actual user base.

---

## Detection Capabilities

### 1. IP-Based Multi-Wallet Clustering

**How it works:** When a user connects a wallet through your dApp, wallet attribution platforms capture the connection event alongside browser/IP metadata. If 1,000 wallets connect from the same IP address or IP range within a short window, they're flagged as a single user operating multiple wallets.

**What it catches:**
- Script-based Sybil attacks (bot farms spinning up wallets)
- Manual multi-wallet farming (one person, 10-50 wallets)
- VPN clustering (many farmers use same VPN exit nodes)

**Limitations:**
- Sophisticated farmers rotate IPs
- Shared networks (university, co-working) create false positives
- Mobile connections share carrier IPs

**Best practice:** Use IP clustering as primary filter, combine with behavioral analysis for confirmation.

### 2. Wallet-Level Attribution

**How it works:** Track the full journey from website visit to wallet connection to on-chain transaction. Map each wallet back to its acquisition source (UTM parameters, referral page, campaign ID).

**What it reveals:**
- Which channels produce wallets that actually transact
- Conversion rate by source (wallet connect → deposit → repeat transaction)
- Multi-wallet users arriving from same referral link

**Key metric:** Wallet connect-to-transaction ratio by channel. If a channel produces 10,000 wallet connections but only 500 transactions, the channel is 95% noise.

### 3. Testnet vs Mainnet Patterns

**How it works:** Compare wallet activity on testnets (free transactions, no real value) vs mainnet (real money, real commitment).

**Farmer signal:** Wallets with heavy testnet activity but zero mainnet transactions are farming airdrops. They'll complete testnet tasks for potential token allocation but never risk real capital.

**Clean signal:** Wallets that transact on mainnet (especially repeat transactions with real value) are genuine users regardless of testnet activity.

**Pattern to watch:** High testnet activity without mainnet follow-through indicates farming behavior. In one case study, roughly 6% of active wallets showed testnet-only swap patterns with zero mainnet transactions — a clear farming indicator.

### 4. Deposit Behavior Analysis

**How it works:** Track whether wallet-connected users actually deposit/transact or just connect and leave.

**Farmer pattern:** Connect wallet → complete minimum qualifying actions → never return.

**Genuine pattern:** Connect wallet → explore → transact → return within 30 days → increase transaction size.

**Threshold:** If >70% of wallets from a channel never complete a single meaningful transaction, the channel is farmer-dominated.

### 5. Wallet Funding Patterns

**How it works:** Analyze where wallet funds come from. Sybil wallets are typically funded from a single source wallet in batch patterns (same amounts, same timing, same token).

**What it catches:**
- Batch-funded wallet farms (100 wallets each receiving 0.01 ETH from same address)
- Recycled funds (wallet A → wallet B → wallet C → back to A)
- Dust attacks (micro-deposits to qualify for airdrop criteria)

---

## Real-World Pattern: Social vs High-Intent Channels

### Anonymized Case Study

A bridge protocol analyzed two acquisition channels side by side:

**Social media channel (Twitter/X campaigns):**
- ~24,000 total wallet connections
- ~13,000 wallets with any on-chain activity
- ~3,500 wallets with actual deposits (~15% of active)
- ~800 wallets with testnet-only swaps (farming signal)
- **Estimated real users after IP clustering:** 2,000-3,000
- **Farming rate:** ~85%

**AI-integrated discovery channel (ChatGPT plugin/integration):**
- 1,518 total wallet connections
- 910 wallets with deposits (60% conversion)
- Minimal testnet-only activity
- **Estimated real users:** 1,200-1,400
- **Farming rate:** ~15%

### What This Tells Us

| Metric | Social Channel | AI Channel |
|---|---|---|
| Raw wallets | ~24,000 | ~1,500 |
| Deposits | ~3,500 (15%) | ~900 (60%) |
| Farming rate | ~85% | ~15% |
| Real users (est.) | 2,000-3,000 | 1,200-1,400 |
| Quality | Tier 2 (awareness) | Tier 1 (high intent) |

**Key insight:** The social channel LOOKS 15x bigger by wallet count. But the AI channel produced nearly as many real users (1,200 vs 2,000-3,000) at 60% deposit rate vs 15%.

**Dashboard vs reality:** If you report "23K users from Twitter" to your board, you're off by 8-10x. True user acquisition from that channel is 2,000-3,000.

---

## Impact on CAC Calculation

### The 6.7x Problem

If 85% of a channel's wallets are farmers, your true CAC is dramatically higher than dashboards show.

**Example:**
- Channel spend: $10,000
- Dashboard wallets: 1,000
- Dashboard CAC: $10/user
- Farmer rate: 85%
- Real users: 150
- **True CAC: ~$67/user (6.7x dashboard)**

### CAC Adjustment Formula

```
True CAC = Channel Spend ÷ (Total Wallets × (1 - Farmer Rate))
```

**Applied to our case study social channel:**
- Spend: $50,000
- Wallets: ~24,000
- Farmer rate: 85%
- Real users: ~24,000 × 0.15 = ~3,600
- True CAC: $50,000 ÷ 3,600 = **~$14/user**
- Dashboard CAC: $50,000 ÷ 24,000 = **~$2/user**

**The gap:** 6.7x between dashboard CAC and true CAC. Every dollar "efficiently spent" on this channel was actually 6.7x more expensive than reported.

### Channel Comparison (Adjusted for Farming)

| Channel | Spend | Dashboard CAC | Farmer Rate | True CAC | Verdict |
|---|---|---|---|---|---|
| Social media | $50K | $2.10 | 85% | $14.02 | Overpriced awareness |
| AI integration | $5K | $3.29 | 15% | $3.88 | Efficient high-intent |
| Ecosystem referral | $0 | $0 | 10% | $0 | Best ROI (free) |
| Quest platform | $8K | $1.60 | 90% | $16.00 | Kill immediately |

---

## Decision Framework: Track Real People, Not Wallets

### Step 1: Identify Your Farmer Rate by Channel

Run this analysis for every acquisition channel:

1. **Pull wallet connections** by source (UTM tracking, wallet attribution)
2. **Check transaction rate** (wallets that actually deposited/transacted)
3. **Apply IP clustering** (how many unique people vs unique wallets?)
4. **Check testnet patterns** (heavy testnet, zero mainnet = farmer)
5. **Calculate farmer rate:** 1 - (real transacting users ÷ total wallets)

### Step 2: Adjust All Metrics

Once you know farmer rates by channel:
- **Adjust CAC:** True CAC = spend ÷ real users
- **Adjust retention:** 30-day retention of REAL users (not wallets)
- **Adjust airdrop allocation:** Don't reward farmers
- **Adjust partnership ROI:** Which partners send real users vs farmed wallets?

### Step 3: Channel Decisions

| Farmer Rate | Decision | Reasoning |
|---|---|---|
| **<20%** | Scale | Clean channel, metrics are reliable |
| **20-50%** | Optimize | Acceptable if true CAC is still profitable. Implement stricter filters. |
| **50-70%** | Investigate | True CAC may be 2-3x dashboard. Test filtering before cutting. |
| **>70%** | Kill or restructure | True CAC is 3-10x dashboard. Not salvageable without fundamental channel change. |

---

## Detection Checklist (Pre-Airdrop / Pre-TGE)

Before distributing tokens or calculating user metrics, run this checklist:

- [ ] **IP clustering analysis:** Group wallets by IP/device fingerprint. How many unique people?
- [ ] **Transaction rate by channel:** Which channels produce transacting users vs empty wallets?
- [ ] **Testnet vs mainnet comparison:** Flag wallets with testnet-only activity
- [ ] **Wallet funding pattern check:** Batch-funded wallets from same source?
- [ ] **Deposit amount distribution:** Are deposits minimum viable amounts (farming) or varied real amounts?
- [ ] **Temporal clustering:** 1,000 wallets connecting in 10 minutes = scripted attack
- [ ] **Repeat behavior analysis:** Which wallets return within 30 days? (Genuine users return; farmers don't)

---

## Anti-Patterns

### 1. Reporting Wallet Count as User Count
**Problem:** Board sees "50K users," reality is 5K-10K people.
**Fix:** Always report "estimated real users" alongside wallet count. Include farmer rate.

### 2. Calculating CAC on Raw Wallets
**Problem:** CAC looks great ($2/user), reality is terrible ($15/user).
**Fix:** Use farmer-adjusted CAC for ALL channel decisions (see `cac-model.md`).

### 3. Airdropping to Unfiltered Wallet Lists
**Problem:** 80% of tokens go to farmers who dump immediately.
**Fix:** Run Sybil detection BEFORE airdrop. Filter by: real transactions, mainnet activity, IP uniqueness, repeat behavior.

### 4. Ignoring Farming in "Successful" Campaigns
**Problem:** Campaign hits wallet targets, team celebrates, no one checks if wallets are real.
**Fix:** Every campaign report must include farmer rate estimate. No celebration without transaction rate data.

### 5. Using Quest Platforms Without Filtering
**Problem:** Quest platforms generate massive wallet counts (10K+), but <10% are genuine users.
**Fix:** If using quests, require mainnet transactions (not just testnet/social tasks). Or skip quests entirely and use partnerships (see `partnership-4week.md`).

---

## Tools & Platforms

### Wallet Attribution Tools
- IP-based multi-wallet detection (real-time, not reactive)
- Wallet-level attribution (visitor → wallet → transaction)
- Campaign UTM tracking with Sybil filtering
- Custom events for on-chain action tracking

### Complementary Tools
- **Dune Analytics:** On-chain query for wallet behavior patterns (transaction frequency, amounts, timing)
- **Chainalysis / Nansen:** Wallet labeling (known farmers, exchange wallets, whale tracking)
- **Custom scripts:** Wallet funding analysis (trace funding sources for batch patterns)

### DIY Detection (If No Budget for Tools)
1. **Export wallet list** from your dApp's analytics
2. **Check transaction rate:** wallets with ≥1 real transaction ÷ total wallets
3. **Time-cluster analysis:** Group wallets by connection timestamp. Spikes = scripted.
4. **Funding source check:** Pick 50 random wallets, trace their ETH source on Etherscan. Same source = Sybil.
5. **Repeat behavior:** How many wallets return within 14 days? <10% return = mostly farmers.

---

## Key Takeaways

1. **Wallets are not users.** True user base is typically 10-30% of wallet count for social/quest channels.
2. **85% farming is common** on social media and quest platform channels. Don't be surprised; be prepared.
3. **High-intent channels are clean.** AI integrations, ecosystem referrals, and organic search produce 50-85% genuine users.
4. **True CAC = 3-10x dashboard CAC** when farming is not filtered. Always adjust.
5. **Track real people, not wallets.** IP clustering + behavioral analysis = actual user count.
6. **Run Sybil detection BEFORE airdrops/TGE.** After distribution, it's too late.

**See also:**
- `cac-model.md` for fully-loaded CAC calculation with farmer adjustment
- `incentive-meta.md` for incentive mechanisms that attract fewer farmers
- `tge-checklist.md` for pre-TGE Sybil detection checklist
- `channel-tiers.md` for channel classification by conversion quality
