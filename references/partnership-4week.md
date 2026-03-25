# 4-Week Partnership Launch Playbook

## Why Partnerships Win in Web3

Partnerships are the highest-ROI growth channel in crypto. Not because they're easy, but because they exploit three structural advantages unique to Web3:

### 1. Conversion Multiple (10-20x)
Ecosystem referral traffic converts 10-20x better than cold traffic. A user arriving from a trusted protocol's dashboard (Tier 1 channel) converts at 40-60%, vs 2-4% from social media awareness (Tier 2).

**Why:** The referral bypasses the trust gap. When a major L1/L2 or DeFi protocol officially links to your product, the user thinks "if [Protocol X] trusts them, I can too." That endorsement is worth more than any ad creative.

### 2. Wallet Attribution
In Web2, partnership attribution is messy (multi-touch, cookie decay, cross-device). In Web3, you can track a user from partner page → wallet connect → on-chain transaction with perfect attribution. You know exactly which partners drive real users and how much value each generates.

**Why this matters:** You can calculate precise ROI per partnership, kill underperformers early, and double down on winners with confidence. No guessing.

### 3. Trust Bypass
Crypto users are paranoid (for good reason—exploits, rug pulls, phishing). Cold traffic faces a massive trust barrier. But ecosystem referrals bypass it entirely because the user is already within a trusted environment.

**The compounding effect:** As you add more partnerships, each one reinforces the others. "If [Protocol A], [Protocol B], and [Protocol C] all integrate with them, they must be legit." Network effects apply to trust, not just users.

---

## Pre-Requisites: Before You Start

Don't launch partnership outreach until you have:

1. **Working product** — Partners won't risk their reputation linking to something broken.
2. **At least 1 proof point** — Even one existing integration with decent conversion gives you credibility to pitch others.
3. **Tracking infrastructure** — UTM parameters configured, analytics in place, wallet-level attribution ready. You need to prove ROI to partners and to yourself.
4. **Clear value proposition** — What does the partner's audience gain by using your protocol? Not "we're great," but "your users need [specific action] and we're the best way to do it."
5. **Lightweight integration option** — Partners won't dedicate eng resources to you unless you're massive. Have a simple option ready (iframe, deeplink with pre-filled parameters, referral link).

---

## Week 1: Target Selection and Outreach

### Day 1-2: Build Target List

**Identify 10-15 potential partners.** Prioritize by:

1. **Audience overlap** — Do their users need your protocol? A lending protocol's users likely need to bridge assets. A DEX's users might need cross-chain liquidity. Match the use case.

2. **Audience quality** — Check partner's audience quality (smart followers, engagement quality, bot ratio). No point partnering with a protocol that has 100K followers but 80% bots.

3. **Integration complexity** — Prefer partners where integration is lightweight (simple link, iframe, deeplink). Avoid partners that require 6 weeks of eng work for v1.

4. **Competitive dynamics** — Don't approach a protocol that's already deeply integrated with your main competitor (unless you have a compelling differentiation story).

5. **Network effects** — Start with protocols in your primary ecosystem (same L1/L2). Ecosystem partnerships have built-in alignment and often support from the chain's foundation/grants program.

**Scoring template:**

| Partner | Audience Fit (1-5) | Quality (1-5) | Integration Ease (1-5) | Competitive Risk (1-5) | Total | Priority |
|---|---|---|---|---|---|---|
| [Protocol A] | 5 | 4 | 4 | 5 | 18 | High |
| [Protocol B] | 4 | 3 | 5 | 4 | 16 | High |
| [Protocol C] | 3 | 4 | 3 | 3 | 13 | Medium |

**Narrow to top 5.** You can't effectively manage more than 5 partnership launches simultaneously.

### Day 3-4: Craft Pitch

**The pitch framework:**

1. **Context** (1 sentence): What you are and why you're reaching out.
   *"We're [protocol type] on [chain], and we think there's a natural fit between our users."*

2. **Proof** (1-2 sentences): What's already working.
   *"We're already the recommended [action] provider for [existing partner]. Their integration converts at [40-60%] because their users need exactly what we provide."*

3. **Offer** (1-2 sentences): What you'll do for them.
   *"We'd love to build a co-branded integration for your users. We handle the technical setup, create joint content, and share attribution data so you can see the impact."*

4. **Ask** (1 sentence): What you need from them.
   *"Would you be open to a 20-minute call this week to explore this?"*

**What NOT to do:**
- Don't send a 500-word pitch. Keep it under 150 words.
- Don't lead with what you need. Lead with what you offer.
- Don't pitch via cold email if you have a warm connection. Telegram DMs, conference introductions, or mutual contacts are 5x more effective.
- Don't pitch partnerships you can't fulfill. If you promise a "deep integration" but can only deliver a referral link, you'll burn trust.

### Day 5-7: Outreach and Follow-Up

**Channel priority for outreach:**
1. **Warm intro** via mutual contact (highest response rate)
2. **Telegram DM** to BD/partnerships lead (standard in crypto)
3. **Twitter DM** (lower response rate, but works for smaller protocols)
4. **Email** (lowest response rate in crypto, but some teams prefer it)

**Follow-up cadence:**
- Day 1: Initial outreach
- Day 3: Light follow-up if no response ("Just bumping this - happy to share more details")
- Day 7: Final follow-up ("Totally understand if timing doesn't work. We're here whenever it makes sense.")
- After Day 7: Move to next target. Don't chase.

**Expect 30-40% response rate, 15-20% meeting rate.** From 5 outreach targets, expect 2-3 meetings. That's normal.

---

## Week 2: Build Integration

### Day 8-10: Alignment Meeting

**Meeting agenda (30 min max):**

1. **Introductions** (2 min): Who you are, who they are.
2. **Mutual benefit** (5 min): Why this partnership helps both sides. Be specific: "Your users need to [action]. We're the best way to do that on [chain]."
3. **Integration options** (10 min): Present 2-3 tiers:
   - **Light** (1 week): Referral link on their docs/resources page. Zero eng effort on their side.
   - **Medium** (2 weeks): Co-branded landing page (yourprotocol.com/partner). Iframe or deeplink with pre-filled parameters.
   - **Deep** (4+ weeks): SDK integration, embedded widget in their UI. Requires their eng team.
4. **Tracking setup** (5 min): How you'll measure success (UTM structure, campaign IDs, shared dashboard).
5. **Timeline** (3 min): Agree on launch target (ideally within 2 weeks).
6. **Next steps** (5 min): Who does what by when.

**Pro tip:** Always start with the Light option. It ships fast, proves the model, and gives you data to justify deeper integration later. Don't propose the Deep option first unless you're partnering with a top-10 protocol that expects it.

### Day 10-12: Technical Build

**Light integration (no partner eng needed):**
- Create co-branded landing page: `yourprotocol.com/partnername`
- Pre-fill parameters (chain, token, action type) so users land in the right context
- Add partner logo, brief explanation, primary CTA
- Set up UTM tracking: `?utm_source=partnername&utm_medium=referral&utm_campaign=launch`

**Medium integration (minimal partner eng):**
- Build iframe or widget that partner can embed
- Provide embed code (copy-paste, no custom dev)
- Co-branded design (your UI + their colors/logo)
- Test across browsers and mobile
- Confirm wallet compatibility (MetaMask, Coinbase Wallet, WalletConnect, etc.)

**Tracking setup (non-negotiable):**

```
UTM Structure:
- utm_source: partner name (lowercase, no spaces)
- utm_medium: referral
- utm_campaign: partnership-launch-[partnername]-[date]
- utm_content: [placement] (e.g., docs-page, dashboard, blog-post)

Campaign ID:
- Create unique campaign ID in your analytics platform
- Map to specific partner for attribution

Full-funnel tracking:
1. Partner page click (UTM captured)
2. Landing page view
3. Wallet connect
4. Transaction initiated
5. Transaction completed
6. Transaction value (if applicable)
```

### Day 12-14: Content Preparation

**Joint content for launch:**

1. **Twitter thread** (co-authored or co-promoted):
   - Announce partnership
   - Explain benefit to users
   - Include direct link to co-branded page
   - Tag both protocols, relevant ecosystem accounts

2. **Farcaster post** (if both protocols are active):
   - Similar to Twitter but can leverage Frames for in-feed interaction

3. **Discord/Telegram announcement** (both communities):
   - Pin in relevant channels
   - Brief explanation + link
   - Encourage community members to try it

4. **Blog post** (optional for larger partnerships):
   - Longer-form explanation of integration
   - Use cases, benefits, how-to guide
   - SEO value (ranks for "[partner] + [your protocol]" searches)

---

## Week 3: Launch

### Day 15-17: Soft Launch

**Soft launch to community first (24-48 hours before public):**
- Share in your Discord/Telegram with early access framing
- Monitor for bugs, UX issues, wallet compatibility problems
- Fix critical issues before public launch

**Checklist before public launch:**
- [ ] Co-branded page loads correctly on desktop + mobile
- [ ] UTM tracking fires on all clicks
- [ ] Wallet connect works (MetaMask, Coinbase Wallet, WalletConnect minimum)
- [ ] Transaction flow completes end-to-end
- [ ] Analytics dashboard shows data flowing
- [ ] Partner has approved all co-branded content
- [ ] Joint content is drafted and scheduled

### Day 17-19: Public Launch

**Launch sequence:**
1. Partner publishes their announcement (their audience sees it first)
2. You retweet/amplify (shows partnership is mutual)
3. Joint Twitter Space or Farcaster AMA (optional, high engagement)
4. Discord/Telegram cross-promotion (both communities)
5. Blog posts go live (if applicable)

**Day 1-3 post-launch: Monitor closely.**
- Check conversion rate hourly for first 24 hours
- Watch for UX issues (users reporting errors, wallet problems)
- Respond to community questions in both Discords/Telegrams
- Track traffic volume (is the partner actually driving users?)

### Day 19-21: Early Data Review

**Metrics to track daily:**

| Metric | Target | Red Flag |
|---|---|---|
| Partner page → landing page click-through | >50% | <30% (placement issue) |
| Landing page → wallet connect | >60% | <40% (UX issue) |
| Wallet connect → transaction initiated | >70% | <50% (friction in flow) |
| Transaction initiated → completed | >80% | <60% (gas/speed issue) |
| **End-to-end conversion** | **>40%** | **<25%** |
| Daily traffic from partner | >100/day | <50/day |

**If conversion >40%:** Partnership is working. Continue to Week 4 for scale assessment.

**If conversion 25-40%:** Investigate drop-off points. Fix UX issues (mobile, wallet compatibility, gas estimation). Re-assess at Day 28.

**If conversion <25%:** Serious concern. Audit entire flow:
- Is the partner page placement visible? (Maybe it's buried in a sub-menu.)
- Is the landing page clear? (Does the user understand what to do?)
- Is the wallet flow smooth? (Test on multiple wallets and devices.)
- Are users genuine? (Check for farming patterns—wallets that connect but never transact.)

---

## Week 4: Measure and Decide

### Day 22-25: Full Performance Review

**Compile 2-week performance data:**

| Metric | Value | Benchmark | Assessment |
|---|---|---|---|
| Total visitors from partner | [X] | >500/week | Volume check |
| End-to-end conversion | [X]% | >40% | Quality check |
| Unique transacting users | [X] | >200 | Scale check |
| Average transaction value | $[X] | Protocol-dependent | Value check |
| Cost (if any: BD time, content, incentives) | $[X] | <$20/user | ROI check |
| Farmer ratio (connected but never transacted) | [X]% | <30% | Quality check |

### Day 25-28: Kill or Scale Decision

#### Kill Criteria (Day 14+)

**Kill immediately if ANY of these are true after 2+ weeks:**

1. **Conversion <25%** AND you've already audited UX (mobile, wallets, flow). If the problem is structural (wrong audience, misaligned use case), no amount of optimization will fix it.

2. **Traffic <500/week** after 2 weeks. The partner either doesn't have the audience, or the placement is too buried. Ask for better placement; if they won't provide it, move on.

3. **Farmer ratio >70%.** If most users connect wallets but never transact, the traffic isn't genuine. Check IP clustering and behavioral patterns.

4. **Partner is unresponsive.** If they won't promote, won't fix placement issues, and don't engage in optimization, the partnership is one-sided. Cut and move to next target.

**When you kill:**
- Politely inform partner: "We're pausing this integration to focus on higher-performing channels. Happy to revisit in the future."
- Reallocate budget and effort to scaling proven partnerships.
- Document learnings: what went wrong, what you'd do differently.

#### Scale Criteria (Day 28+)

**Scale aggressively if ALL of these are true:**

1. **Conversion >40%** consistently over 2+ weeks. This confirms the audience-product fit.

2. **Traffic >500/week** and growing or stable. Volume is sufficient to justify deeper investment.

3. **Farmer ratio <30%.** Traffic is genuine, transacting users.

4. **Partner is engaged.** They promote, respond to issues, and are open to deeper integration.

**How to scale:**
1. **Replicate the playbook** with 3-5 similar partners. If this partner's audience converts at 40%, similar protocols in the same ecosystem likely will too.
2. **Deepen the integration.** Move from Light (referral link) to Medium (co-branded page) or Deep (embedded widget). Deeper integrations typically increase conversion 10-20%.
3. **Co-marketing amplification.** Joint content series, co-hosted events, cross-community campaigns.
4. **Negotiate revenue share** (if applicable). Proven conversion gives you leverage to propose performance-based compensation.
5. **Track cohort retention.** Are partnership-referred users coming back after 30 days? Retention >20% = high-quality acquisition.

---

## Tracking Setup: Complete Guide

### UTM Structure

**Standard UTM parameters for all partnership links:**

```
Base URL: https://yourprotocol.com/partnername

Parameters:
?utm_source=[partnername]        # Which partner (lowercase, hyphenated)
&utm_medium=referral             # Always "referral" for partnerships
&utm_campaign=[campaign-id]      # Unique campaign identifier
&utm_content=[placement]         # Where on partner site (docs, dashboard, blog)
```

**Examples:**
```
https://yourprotocol.com/partnera?utm_source=partnera&utm_medium=referral&utm_campaign=partnership-partnera-2025q1&utm_content=dashboard
https://yourprotocol.com/partnerb?utm_source=partnerb&utm_medium=referral&utm_campaign=partnership-partnerb-2025q1&utm_content=docs-page
```

### Campaign ID Convention

Use a consistent naming convention so you can query and compare:

```
Format: partnership-[partnername]-[quarter/date]
Examples:
- partnership-uniswap-2025q1
- partnership-aave-2025q2
- partnership-base-2025q1-v2 (if relaunched)
```

### Full-Funnel Event Tracking

Set up custom events at each funnel stage:

| Event | Trigger | Data Captured |
|---|---|---|
| `partner_click` | User clicks partner link | utm_source, utm_campaign, timestamp |
| `landing_view` | Co-branded page loads | partner, device, browser, referrer |
| `wallet_connect` | User connects wallet | wallet_address, wallet_type, chain |
| `tx_initiated` | User initiates transaction | wallet, action_type, amount, token |
| `tx_completed` | Transaction confirmed on-chain | tx_hash, amount, gas_cost, time_to_complete |
| `tx_failed` | Transaction failed | wallet, error_type, stage_of_failure |

### Sybil Detection Layer

For every partnership, run basic sybil checks:

1. **IP clustering:** >5 wallets from same IP = likely single user or bot farm
2. **Behavioral patterns:** Wallet connects but never transacts (>48 hours) = probable farmer
3. **Transaction patterns:** Minimum viable transactions (dust amounts) = gaming referral program
4. **Temporal clustering:** 50+ wallet connects within 10 minutes = automated

Flag sybil-suspected users separately. Calculate "clean CAC" (excluding flagged users) alongside raw CAC.

---

## Partnership Tracker Template

Copy this template for each partnership. Update weekly.

```markdown
# Partnership: [Partner Name]
**Status:** [Outreach / Building / Launched / Scaling / Killed]
**Launch Date:** [Date]
**Integration Type:** [Light / Medium / Deep]
**Partner Contact:** [Name, Telegram/email]

## Week 1: Target & Outreach
- [ ] Audience overlap check completed
- [ ] Pitch drafted and sent
- [ ] Meeting scheduled
- [ ] Integration tier agreed
- [ ] Timeline confirmed

## Week 2: Build
- [ ] Co-branded landing page live
- [ ] UTM tracking configured
- [ ] Wallet connect tested (3+ wallet types)
- [ ] Mobile experience verified
- [ ] Joint content drafted
- [ ] Partner approved all materials

## Week 3: Launch
- [ ] Soft launch to community (24-48hr)
- [ ] Critical bugs fixed
- [ ] Public launch executed
- [ ] Joint content published
- [ ] Community announcements posted
- [ ] Day 1-3 monitoring complete

## Week 4: Measure & Decide
- [ ] 2-week performance data compiled
- [ ] Conversion rate: ___% (target: >40%)
- [ ] Traffic volume: ___/week (target: >500)
- [ ] Farmer ratio: ___% (target: <30%)
- [ ] Decision: KILL / OPTIMIZE / SCALE

## Metrics Dashboard
| Week | Visitors | Conversions | Rate | Farmer % | Notes |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |

## Learnings
[What worked, what didn't, what to replicate]
```

---

## Common Partnership Mistakes

### Mistake 1: Starting with Deep Integration
**Problem:** You propose an SDK integration to a partner you've never worked with. They say "sounds great, let's schedule eng time in 3 months." Three months later, priorities shifted and nothing shipped.

**Fix:** Always start Light (referral link). Prove the model in 2 weeks. Use conversion data to justify deeper integration.

### Mistake 2: No Tracking from Day 1
**Problem:** You launch a partnership, traffic looks great, but you can't attribute conversions to the partner vs other sources. You can't prove ROI.

**Fix:** UTM tracking is non-negotiable before launch. If you can't measure it, don't launch it.

### Mistake 3: One-Sided Partnerships
**Problem:** You're promoting the partner in your channels, but they buried your link in a sub-menu nobody visits.

**Fix:** Agree on placement and promotion commitments upfront. If partner won't commit to visible placement, they're not serious. Move to next target.

### Mistake 4: Not Killing Underperformers
**Problem:** "It's only been 3 weeks, maybe it needs more time." Meanwhile, you're investing BD time and content effort into a partnership converting at 10%.

**Fix:** Kill criteria exist for a reason. If conversion <25% after 2 weeks AND you've audited UX, the audience-product fit isn't there. Cut cleanly, reallocate to proven channels.

### Mistake 5: Ignoring Farmer Risk
**Problem:** Partnership drives 5,000 wallet connects in week 1. Looks amazing. But 4,000 of them never transact.

**Fix:** Always check farmer ratio alongside conversion rate. High wallet connects with low transactions = farming or wrong audience. Investigate before scaling.

---

## Summary: The 4-Week Cadence

| Week | Focus | Key Deliverables |
|---|---|---|
| **Week 1** | Target & Outreach | Top 5 partners identified, pitches sent, 2-3 meetings booked |
| **Week 2** | Build Integration | Co-branded page live, UTM tracking configured, content drafted |
| **Week 3** | Launch & Monitor | Public launch, daily monitoring, community engagement |
| **Week 4** | Measure & Decide | 2-week data review, kill/scale decision, replication plan |

**After Week 4:**
- **Killed partnerships:** Document learnings, move to next target.
- **Scaling partnerships:** Deepen integration, replicate playbook with 3-5 similar partners, start next 4-week cycle.

**Target cadence:** Launch 2-3 new partnerships per month. Kill 1, scale 1, iterate 1. After 3 months, you should have 3-5 proven Tier 1 partnerships driving 40-60% conversion.

Partnerships are not a "set and forget" channel. They require active management, measurement, and iteration. But the ROI (10-20x conversion vs cold traffic) makes them the highest-leverage growth activity for most Web3 protocols.
