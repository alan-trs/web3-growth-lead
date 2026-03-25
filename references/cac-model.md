# Customer Acquisition Cost (CAC) Model

**Framework:** Calculating true customer acquisition cost in Web3, including fully-loaded variants and bridge-specific models.

---

## Why Standard CAC Is Misleading in Crypto

**Standard CAC formula:**
```
CAC = Marketing Spend ÷ New Users
```

**The problem:** This formula lies in three ways:
1. **It ignores overhead.** Salaries, tools, conferences, OPEX are real costs not captured in "marketing spend."
2. **It counts wallets, not users.** A farmer with 50 wallets is counted as 50 "users" (see `farmer-patterns.md`).
3. **It treats all users equally.** A $100 bridger and a $50,000 bridger both count as "1 user," but their value differs by 500x.

**The fix:** Fully-loaded CAC with farmer adjustment and value segmentation.

---

## Fully-Loaded CAC

### Formula

```
Fully-Loaded CAC = ALL Costs ÷ New Transacting Users

Where ALL Costs includes:
  + Marketing spend (ads, partnerships, KOLs, events)
  + Marketing team salaries (pro-rated if shared)
  + Tools & platforms (analytics tools, Dune, CRM)
  + OPEX (conferences, swag, travel, content production)
  + Engineering time (if marketing required dev work)

Where New Transacting Users:
  = Users who completed at least 1 meaningful on-chain transaction
  (NOT wallet connections, NOT signups, NOT testnet-only activity)
```

### Why "Transacting Users" Not "Wallet Connections"

| Metric | Dashboard Looks Like | Reality |
|---|---|---|
| Wallet connections | 10,000 "users" | Includes farmers, bots, tire-kickers |
| Signups | 5,000 "users" | Includes people who bounced immediately |
| **Transacting users** | **1,200 users** | **People who put real money in** |

**Rule:** Only count users who completed a real on-chain transaction. Everything else is noise.

### Worked Example

**Monthly costs (total):**

| Category | Amount |
|---|---|
| Paid ads (Twitter, Hypelab) | $25,000 |
| Partnership co-marketing | $15,000 |
| Content production | $8,000 |
| Marketing team (2 people, pro-rated) | $25,000 |
| Tools (analytics tools, Dune) | $5,000 |
| Conferences + travel | $7,000 |
| Engineering support (20% of 1 dev) | $5,000 |
| **Total** | **$90,000** |

**User acquisition:**

| Metric | Count |
|---|---|
| Wallet connections | 15,000 |
| Signups (completed onboarding) | 5,000 |
| First transaction | 2,400 |
| After Sybil filtering (farmer removal) | **1,200** |

**CAC comparison:**

| Method | Formula | CAC |
|---|---|---|
| Dashboard CAC | $25K ads ÷ 15K wallets | **$1.67** |
| Standard CAC | $25K ads ÷ 2,400 transactors | **$10.42** |
| Fully-loaded CAC | $90K total ÷ 2,400 transactors | **$37.50** |
| Farmer-adjusted fully-loaded | $90K total ÷ 1,200 real users | **$75.00** |

**The gap:** Dashboard says $1.67. Reality is $75.00. That's a 45x difference.

Your board sees $1.67 CAC and thinks you're crushing it. Your CFO sees $75 and knows the truth.

---

## Why Fully-Loaded CAC Matters

### 1. True Cost Visibility

Spending $25K/month on ads but $90K total? Your real acquisition cost is 3.6x what ads-only reporting shows. This matters for:
- **Fundraising:** Investors who understand unit economics will ask for fully-loaded numbers
- **Budget decisions:** Cutting ads saves $25K but the other $65K still exists
- **Hiring justification:** Is adding a $12K/month marketer worth it if CAC barely improves?

### 2. Payback Velocity

**Formula:**
```
Payback Period = Fully-Loaded CAC ÷ Monthly Revenue Per User
```

**Example:**
- Fully-loaded CAC: $75
- Monthly revenue per user: $15 (fees, spread, protocol revenue)
- Payback: $75 ÷ $15 = **5 months**

**Target:** Breakeven in <6 months per weekly cohort. This is the benchmark from top exchange growth leaders: "We don't spend a single dollar that cannot be measured quantifiably."

### 3. Weekly Cohort Tracking

Don't calculate CAC monthly. Track weekly cohorts:

| Week | Users Acquired | Cost | CAC | Revenue Week 1 | Revenue Month 1 | Payback |
|---|---|---|---|---|---|---|
| W1 | 300 | $22.5K | $75 | $2,100 | $4,500 | 5 months |
| W2 | 280 | $21K | $75 | $1,960 | $4,200 | 5 months |
| W3 | 350 | $26.2K | $75 | $3,500 | $5,250 | 5 months |
| W4 | 270 | $20.2K | $75 | $1,890 | $4,050 | 5 months |

**Why weekly:** Monthly hides variance. Week 3 might have a partnership launch (lower CAC, higher revenue). Week 4 might be post-campaign decay (higher CAC, lower revenue). Weekly tracking reveals what's actually working.

---

## Bridge-Specific Variant: Cost Per $1K Bridged

### Why Standard CAC Breaks for Bridges

Standard CAC treats every user as equal. For bridges, this is nonsense:

| User | Bridge Amount | CAC | Value Assessment |
|---|---|---|---|
| User A | $100 | $75 | Terrible ROI |
| User B | $5,000 | $75 | Decent ROI |
| User C | $50,000 | $75 | Incredible ROI |

Same CAC, 500x difference in value. Standard CAC can't distinguish these users.

### Cost Per $1K Bridged Formula

```
Cost per $1K Bridged = Total Spend ÷ (Total $ Bridged ÷ 1,000)
```

**Example:**
- Total spend: $90K
- Total bridged volume: $4.5M
- Cost per $1K bridged: $90K ÷ 4,500 = **$20 per $1K bridged**

### Channel Comparison (Bridge-Specific)

| Channel | Spend | Volume Bridged | Cost/$1K | Verdict |
|---|---|---|---|---|
| Ecosystem partnerships | $15K | $2.8M | **$5.36** | Scale aggressively |
| Twitter ads | $25K | $400K | **$62.50** | Cut 80%, retarget only |
| AI integration | $5K | $600K | **$8.33** | Scale (high-intent users bridge more) |
| Quest platform | $8K | $50K | **$160.00** | Kill immediately |
| Organic/direct | $0 | $650K | **$0** | Best ROI (invest in brand) |

**Insight:** Ecosystem partnerships cost $5.36 per $1K bridged vs quest platforms at $160. That's a 30x difference invisible in standard CAC.

### Why Volume Matters More Than Headcount

**Protocol economics:** Most bridges earn fees as % of bridged volume (0.05-0.3%). Revenue is proportional to volume, not user count.

```
Revenue = Bridged Volume × Fee Rate
```

A single $50K bridger generates more revenue than 500 users bridging $100 each, at the same or lower acquisition cost.

**Implication:** Optimize for volume per user, not user count. This means:
- Target DeFi power users (large wallets, frequent bridging)
- Partner with protocols that serve high-value users
- Measure channel quality by volume generated, not wallets connected

---

## Channel Segmentation

### How to Calculate CAC by Channel

**Step 1:** Attribute costs per channel
- Direct ad spend: easy (platform reports)
- Shared costs: pro-rate by effort allocation
  - Example: 2-person team spends 50% on partnerships, 30% on content, 20% on ads
  - Partnership cost: salaries × 50% + direct partnership spend
  - Content cost: salaries × 30% + production costs
  - Ads cost: salaries × 20% + ad spend

**Step 2:** Count transacting users per channel
- Use UTM attribution to map users to acquisition source
- Only count users with ≥1 real transaction
- Apply farmer filtering (see `farmer-patterns.md`)

**Step 3:** Calculate fully-loaded CAC per channel

| Channel | All-In Cost | Real Users | Fully-Loaded CAC | Action |
|---|---|---|---|---|
| Partnerships | $30K | 600 | $50 | Scale (Tier 1 conversion) |
| Content/SEO | $15K | 200 | $75 | Optimize (improve conversion) |
| Paid ads | $35K | 300 | $117 | Cut 80% (high CAC, low intent) |
| Organic/direct | $10K* | 100 | $100 | Fix (landing page/positioning) |

*Organic has zero ad spend but still carries salary/tool costs

### Channel Decision Rules

| Fully-Loaded CAC | Payback | Decision |
|---|---|---|
| <$50 | <3 months | **Scale:** Increase budget, replicate playbook |
| $50-100 | 3-6 months | **Optimize:** Improve conversion, test variations |
| $100-200 | 6-12 months | **Investigate:** Is this awareness (long payback OK) or direct (too expensive)? |
| >$200 | >12 months | **Kill:** Reallocate budget to sub-$50 channels |

---

## Common Gaps & Fixes

### Gap 1: Tracking Deposits but Not Amounts

**Problem:** You know 1,200 users deposited, but not how much each deposited. You can't calculate cost per $1K bridged or segment by value.

**Fix:** Implement custom event tracking (custom event tracking) to capture transaction amounts at point of action. This is the single most important data gap to close for bridges and DeFi protocols.

### Gap 2: No Attribution by Channel

**Problem:** You know total CAC but not which channels are efficient vs wasteful.

**Fix:** UTM tracking on all links + wallet attribution tools. Every user should be traceable to an acquisition source.

### Gap 3: Ignoring Overhead in CAC

**Problem:** Ad spend CAC looks great ($10), fully-loaded is terrible ($75). Team doesn't realize the gap.

**Fix:** Build a monthly cost spreadsheet with ALL line items. Update it monthly. Present fully-loaded CAC to leadership, not just ad spend CAC.

### Gap 4: No Farmer Adjustment

**Problem:** CAC calculated on all wallets including farmers. Real CAC is 3-10x higher.

**Fix:** Run farmer detection monthly (see `farmer-patterns.md`). Apply farmer rate to all CAC calculations.

### Gap 5: No Cohort Tracking

**Problem:** Average CAC hides whether recent cohorts are better or worse than older ones.

**Fix:** Weekly cohort tracking. Each week's users tracked separately for CAC, retention, revenue, payback.

---

## Scaling CAC: What Changes with Budget

### Sub-$20K Monthly Budget
- **Focus:** Partnerships (lowest CAC), content (zero ad spend)
- **Biggest cost:** Team salaries (often 50%+ of fully-loaded CAC)
- **Key metric:** CAC per channel to find the ONE channel worth scaling
- **Target:** Fully-loaded CAC <$100 (acceptable for early-stage)

### $20K-100K Monthly Budget
- **Focus:** Scale best channel, test 2-3 new ones
- **Danger:** Adding channels increases OPEX without proportional user growth
- **Key metric:** Payback velocity (<6 months per cohort)
- **Target:** Fully-loaded CAC <$75, declining month-over-month

### $100K+ Monthly Budget
- **Focus:** Efficiency at scale, multi-channel attribution
- **Danger:** Diminishing returns per channel (saturation)
- **Key metric:** Marginal CAC (cost of NEXT user, not average)
- **Target:** Fully-loaded CAC <$50, positive unit economics proven

**Reference:** One major exchange scaled from $20M to $150M annual marketing budget in 2 years, maintaining <6 month payback velocity across all cohorts by tracking fully-loaded CAC weekly.

---

## Implementation Checklist

### Week 1: Set Up Tracking
- [ ] Define "transacting user" for your protocol (what counts as meaningful action?)
- [ ] Implement UTM tracking on all marketing links
- [ ] Set up wallet attribution (wallet attribution tools)
- [ ] If bridge/DeFi: implement transaction amount tracking (custom events)

### Week 2: Build Cost Model
- [ ] List ALL costs: ads, salaries, tools, OPEX, eng time, events
- [ ] Allocate shared costs to channels (pro-rate by effort)
- [ ] Create monthly spreadsheet with all line items

### Week 3: First Calculation
- [ ] Pull transacting user counts by channel
- [ ] Apply farmer filtering (see `farmer-patterns.md`)
- [ ] Calculate fully-loaded CAC per channel
- [ ] Calculate cost per $1K bridged (if applicable)
- [ ] Calculate payback velocity per channel

### Week 4: Decision Making
- [ ] Rank channels by fully-loaded CAC
- [ ] Identify kill candidates (CAC >$200, payback >12 months)
- [ ] Identify scale candidates (CAC <$50, payback <3 months)
- [ ] Reallocate budget from killed → scaled channels
- [ ] Set up weekly cohort tracking going forward

---

## Key Takeaways

1. **Dashboard CAC lies.** Fully-loaded CAC is typically 3-10x what ad-spend-only reports show.
2. **Track transacting users, not wallets.** Farmer adjustment changes CAC by 3-10x (see `farmer-patterns.md`).
3. **Payback velocity <6 months.** The benchmark from top exchange leadership. Weekly cohort tracking is non-negotiable.
4. **Cost per $1K bridged > standard CAC** for bridges and volume-dependent protocols. Same-CAC users can differ 500x in value.
5. **Channel segmentation reveals truth.** Partnerships at $50 CAC vs paid ads at $117 CAC = different universe. Total averages hide this.
6. **Overhead is real cost.** Salaries + tools + OPEX often exceed ad spend. Ignoring them is self-deception.

**See also:**
- `farmer-patterns.md` for Sybil detection and farmer rate calculation
- `channel-tiers.md` for channel classification by conversion quality
- `budget-allocation.md` for how to reallocate budget based on CAC analysis
- `kpi-framework.md` for payback velocity and North Star metrics
