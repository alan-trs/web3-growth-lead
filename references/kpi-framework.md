# KPI Framework for Web3 Protocols

## Overview

Choosing the right KPIs is the difference between growing with clarity and growing with delusion. In Web3, the right North Star metric depends on your protocol type, and confusing vanity metrics with real metrics is the fastest way to waste budget.

This framework covers: North Star selection by protocol type, leading vs lagging indicators, vanity metrics to ignore, and retention/activation metrics that actually predict growth.

## North Star Metric by Protocol Type

Your North Star is the single metric that best captures the value your protocol delivers to users. Everything else ladders up to it.

| Protocol Type | North Star Metric | Why This One |
|---|---|---|
| **DEX** | Trading Volume x Unique Traders | Volume alone can be wash-traded. Unique traders confirms real usage. The product measures liquidity depth and price execution. |
| **Bridge** | Monthly Active Bridgers (MAB) x Average Bridge Value | Combines scale (how many users) with quality (how much they bridge). Can't be gamed by dust transactions. |
| **L1/L2** | Active Addresses x Transaction Count | Active addresses = adoption. Transaction count = usage depth. Together they show whether people are building and using the chain. |
| **Lending** | TVL x Utilization Rate | TVL alone can be incentive-inflated. Utilization rate confirms capital is actually being borrowed and used, not just parked for points. |
| **NFT Marketplace** | Trading Volume x Unique Buyers/Sellers | Similar to DEX logic. Volume = market health. Unique participants = real market, not wash trading. |

**Why compound metrics:** Single metrics are gameable. Volume can be wash-traded. TVL can be incentive-farmed. Active addresses can be sybil-attacked. Compound metrics (metric A x metric B) are harder to fake because gaming both dimensions simultaneously is expensive.

**How to use:** Pick one compound North Star. Report it weekly. Every growth initiative should ultimately move this number. If an experiment doesn't ladder to the North Star (even indirectly), question why you're running it.

## Leading vs Lagging Indicators

Marketing controls leading indicators. Results show in lagging indicators. If you only track lagging metrics, you're driving by looking in the rearview mirror.

| Lagging Indicators (Outcomes) | Leading Indicators (Activities) |
|---|---|
| Total Value Locked / Bridged | New wallet connections by source |
| Revenue / Fees generated | Transaction initiation rate (wallet connect → first action) |
| Market cap / Token price | Partnership referral traffic volume |
| Total unique users (cumulative) | Weekly new users by channel |
| 90-day retention rate | 7-day activation rate |

### How to Use This Table

**Step 1:** Identify your lagging indicator (usually your North Star or a component of it).

**Step 2:** Map 2-3 leading indicators that *predict* movement in the lagging one.

**Step 3:** Focus marketing effort on moving the leading indicators. Measure lagging indicators monthly to confirm the relationship holds.

**Example for a bridge protocol:**
- **Lagging:** Monthly Active Bridgers x Average Bridge Value
- **Leading 1:** New wallet connections from ecosystem partnerships (predicts MAB growth)
- **Leading 2:** Transaction completion rate (predicts bridge value and retention)
- **Leading 3:** Content engagement on security-focused posts (predicts trust-driven conversion)

**The trap:** Many teams track lagging indicators and then try to "move" them directly. You can't directly move TVL with marketing. You can move wallet connections, which move first-time transactions, which move TVL. Work the chain, don't skip to the end.

## Vanity Metrics to Ignore

These metrics feel good but tell you almost nothing about real growth. Track them if you want, but never use them as success criteria for growth experiments.

### 1. Raw Follower Count (Without Quality Assessment)
**Why it's vanity:** 100K followers means nothing if 60% are bots, 30% are inactive, and 10% are engaged. A protocol with 5K high-quality followers (builders, investors, active DeFi users) will outperform one with 100K low-quality followers on every conversion metric.

**What to track instead:** Audience quality rating. Percentage of "smart followers" (crypto-relevant accounts: builders, investors, operators). Engagement rate on product-related posts (not memes).

### 2. Discord/Telegram Member Count (Without Engagement)
**Why it's vanity:** Discord raiders and airdrop farmers inflate member counts. A 50K-member server with 200 daily active users is worse than a 2K-member server with 500 daily actives.

**What to track instead:** Daily active users (DAU) / Monthly active users (MAU) ratio. Message quality (help requests, feature discussions, governance participation vs "gm" spam). Help-to-spam ratio in support channels.

### 3. Total Transactions (Without Unique User Breakdown)
**Why it's vanity:** One user making 1,000 transactions looks the same as 1,000 users making 1 transaction each. The growth implications are completely different.

**What to track instead:** Unique transacting wallets per period. Transactions per unique user (engagement depth). New vs returning user transaction split.

### 4. Impressions (Without Engagement Rate Context)
**Why it's vanity:** 1M impressions with 0.1% engagement is worse than 50K impressions with 5% engagement. Impressions measure reach; engagement measures resonance.

**What to track instead:** Engagement rate (likes + comments + saves + shares / impressions). Click-through rate on product links. Conversion rate from impression → wallet connect (if trackable).

### 5. TVL Growth (Without Source Attribution)
**Why it's vanity:** TVL that comes from incentive farming (points, airdrops) evaporates when incentives end. TVL from organic usage and genuine yield-seeking is sticky.

**What to track instead:** TVL by source (incentivized vs organic). TVL retention after incentive changes. Utilization rate (capital being used, not just parked).

## Retention Metrics

Acquisition without retention is a leaky bucket. These metrics tell you whether users are staying.

### 30-Day Repeat Rate
**Definition:** Percentage of users who transact in Month 1 and also transact in Month 2.

**Benchmark:**
- **>25% from organic channels:** Healthy. Users find genuine value.
- **15-25%:** Acceptable for early-stage. Room for improvement.
- **<15%:** Warning sign. Either product-market fit is weak or you're acquiring the wrong users.

**Why it matters:** Retention is the ultimate test of product-market fit. High acquisition + low retention = you're spending money to fill a leaky bucket. Fix retention before scaling acquisition.

**Segment by channel:** Retention from ecosystem partnerships should be higher than retention from paid ads. If it's not, your partnerships might be sending the wrong audience.

### Cohort Analysis
**Definition:** Track behavior of users acquired in the same period (week or month) over time.

**What to look for:**
- **Improving cohorts:** Each new weekly cohort retains better than the last. This means your product is improving and you're getting better at acquiring the right users.
- **Declining cohorts:** Each new cohort retains worse. You're either degrading product quality or acquiring lower-quality users (incentive farmers, wrong audience).
- **Flat cohorts:** Retention is stable but not improving. Product is fine, but you're not learning. Investigate what would make users come back more often.

**Best practice:** Run cohort analysis weekly. Compare retention curves for users from different channels (partnerships vs paid vs organic). This reveals which channels drive the highest-quality users, not just the most users.

## Activation Metrics

Activation measures how quickly and successfully new users complete their first meaningful action. Poor activation kills growth even when acquisition is strong.

### Time to First Transaction
**Definition:** Time from first site visit (or wallet connect) to first completed on-chain transaction.

**Benchmark:**
- **<3 minutes:** Excellent. Flow is frictionless, user intent is high.
- **3-10 minutes:** Acceptable. Some friction exists (gas, wallet setup, UI confusion).
- **>10 minutes:** Problem. Users are struggling. Audit the flow.

**Why it matters:** Every minute of friction loses users. If wallet connect → first transaction takes 10 minutes, you're losing 50%+ of potential conversions. Optimize this ruthlessly.

### Completion Rate
**Definition:** Percentage of users who start the core action (connect wallet, initiate transaction) and successfully complete it.

**Benchmark:**
- **>80%:** Excellent. Flow works, minimal drop-off.
- **60-80%:** Acceptable. Some users hit issues (gas estimation, wallet compatibility, mobile UX).
- **<60%:** Problem. Significant friction in the flow. Audit each step for drop-off.

**Where to look for drop-off:**
1. Wallet connect → transaction initiation (trust gap, unclear CTA)
2. Transaction initiation → approval (gas estimation, token approval confusion)
3. Approval → confirmation (transaction speed, error handling)

**Fix priority:** Drop-off at Step 1 (trust/UX) is a marketing problem. Drop-off at Steps 2-3 (gas/speed) is a product/eng problem. Know which team should own the fix.

## Putting It Together: KPI Dashboard Template

| Category | Metric | Target | Frequency | Owner |
|---|---|---|---|---|
| **North Star** | [Compound metric for your protocol type] | [Set based on current baseline + growth target] | Weekly | CEO/Growth Lead |
| **Leading** | New wallet connections by channel | +10% week-over-week | Weekly | Marketing |
| **Leading** | Partnership referral traffic | >500/week per active partner | Weekly | BD/Partnerships |
| **Leading** | Content engagement rate | >3% on product-related posts | Weekly | Content |
| **Activation** | Time to first transaction | <3 minutes | Weekly | Product |
| **Activation** | Completion rate (connect → transact) | >80% | Weekly | Product |
| **Retention** | 30-day repeat rate | >25% (organic channels) | Monthly | Growth |
| **Retention** | Cohort retention curves | Improving week-over-week | Monthly | Growth/Data |
| **Lagging** | TVL / Volume / Active addresses | [Protocol-dependent] | Monthly | Finance/Growth |

**Review cadence:**
- **Daily:** Leading indicators (wallet connects, traffic, engagement) during active campaigns
- **Weekly:** North Star, activation metrics, partnership performance
- **Monthly:** Retention cohorts, lagging indicators, budget ROI, channel re-classification

## Summary

1. **Pick one North Star** based on protocol type. Make it compound (two dimensions) so it's hard to game.
2. **Focus marketing on leading indicators.** You can't directly move TVL. You can move wallet connections and conversion rates, which move TVL.
3. **Ignore vanity metrics.** Follower count, member count, impressions, and raw transaction volume lie to you. Qualify everything with engagement, quality, and uniqueness.
4. **Measure retention early.** If 30-day repeat rate is <15%, fix product-market fit before scaling acquisition. Acquiring users who leave is expensive and pointless.
5. **Optimize activation.** Time to first transaction <3 minutes, completion rate >80%. Every second of friction costs users.
6. **Segment everything by channel.** The same metric can look great blended but terrible when you see that 80% of value comes from one channel and the rest are dead weight.

Your KPI framework is not a reporting exercise. It's a decision-making tool. Every number should tell you what to do next: scale, optimize, kill, or investigate.
