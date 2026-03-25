# 13-Dimension Marketing Health Diagnostic

This framework provides a comprehensive audit of Web3 project marketing health across 13 critical dimensions. Each dimension is scored 1-10 based on observable signals and best practices.

**Usage:** Agent asks 5-7 smart questions covering all dimensions, scores based on answers + any URLs/data provided, then loads relevant frameworks for dimensions scoring ≤5.

---

## Protocol-Type Context (v0.1 Guidance)

When scoring, adjust expectations based on project type:

**DeFi / Infrastructure:**
- Twitter: Lower follower counts acceptable (5-15K strong for technical audience). Weight engagement quality over volume.
- Community: Governance participation and developer activity matter more than Discord size.
- KOL: Technical evangelists > consumer influencers. Developer advocates are Tier 1.
- On-Chain: TVL, unique depositors, and protocol revenue matter more than holder count.

**NFT / Gaming / Consumer:**
- Twitter: Higher follower expectations (30K+ for traction). Visual content and meme engagement critical.
- Community: Discord activity (DAU/MAU) is the key metric, not governance.
- KOL: Consumer influencers and streamers are Tier 1. Paid promo can work IF authentic.
- On-Chain: Active users and transaction frequency matter more than TVL.

**L2 / Developer Platform:**
- Twitter: Developer audience (2-5K engaged devs = strong). Weight GitHub stars and dev tool adoption.
- Community: Developer forums, hackathon participation, and SDK downloads are primary metrics.
- KOL: Mostly irrelevant. Developer relations and technical content matter more.
- On-Chain: Number of deployed contracts, active dapps, and TVL bridged are key.

These are guidelines, not hard rules. Use judgment based on the specific project.

---

## Dimension 1: Narrative Clarity

**What it measures:** How clearly the project communicates what it does, who it's for, and why it matters.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- One-sentence pitch is instantly clear (non-technical person understands)
- Value proposition obvious within 5 seconds of landing page
- Founder can explain the problem/solution in <30 seconds
- Differentiation from competitors is crystal clear
- Messaging consistent across all channels

**7-8: Strong**
- Clear pitch but takes 10-15 seconds to grasp
- Value prop requires some technical knowledge
- Positioning is clear but could be sharper
- Some messaging inconsistency across channels

**5-6: Adequate**
- Takes 30+ seconds to understand what the product does
- Value prop exists but buried in jargon
- Pitch varies depending on channel
- Requires explanation to understand differentiation

**3-4: Weak**
- Confusing or vague pitch ("decentralized infrastructure for Web3")
- Value prop unclear even after reading docs
- Inconsistent messaging creates confusion
- Hard to understand who it's for

**1-2: Critical**
- No clear pitch exists
- Website/Twitter doesn't explain what the product does
- Random buzzwords with no coherent narrative

### Map to Frameworks
- Score ≤5 → Load `kpi-framework.md` + `founder-funnel.md`

---

## Dimension 2: Twitter/X Presence

**What it measures:** Quality and effectiveness of the project's primary social channel.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- 50K+ followers with strong engagement (>1% ER for large accounts)
- Daily posting with consistent quality
- Active founder account (10K+ followers, engaging regularly)
- Community responds organically
- Threads get meaningful discussion

**7-8: Strong**
- 10K-50K followers with decent engagement (>1.5% ER)
- 3-5x/week posting, mostly valuable content
- Founder visible but not highly active
- Some organic community amplification

**5-6: Adequate**
- 1K-10K followers, low engagement (<1% ER)
- Inconsistent posting (sporadic or announcement-only)
- Founder account exists but inactive
- Limited organic discussion

**3-4: Weak**
- <1K followers or dead account
- Weeks between posts
- No founder presence
- Zero community engagement

**1-2: Critical**
- No Twitter account or suspended
- Bot followers only

### Map to Frameworks
- Score ≤5 → Load `channel-tiers.md` + `audience-quality.md`

---

## Dimension 3: Website Quality

**What it measures:** First impression quality, trust signals, conversion optimization.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Professional, modern design
- Clear H1 and CTA above fold
- Fast load (<2s), mobile-optimized, SSL
- Trust signals visible (audits, investors, team)

**7-8: Strong**
- Good design, minor issues
- Clear value prop, CTA present
- Load time 2-4s, mobile works

**5-6: Adequate**
- Functional but dated
- Value prop not prominent
- Slow load (4-6s), missing trust signals

**3-4: Weak**
- Poor design, broken elements
- Unclear value prop, very slow

**1-2: Critical**
- No website or completely broken

### Map to Frameworks
- Score ≤5 → General best practices (agent provides recommendations)

---

## Dimension 4: PR & Media Coverage

**What it measures:** Earned media coverage and press presence.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- 5+ tier-1 media mentions (CoinDesk, The Block, Decrypt)
- Organic coverage, founder interviews

**7-8: Strong**
- 3-4 tier-1 mentions
- Mix of tier-1 and tier-2 coverage

**5-6: Adequate**
- 1-2 tier-1 mentions
- Mostly tier-2 coverage

**3-4: Weak**
- Only paid press releases

**1-2: Critical**
- Zero media presence

### Map to Frameworks
- Score ≤5 → Load `partnership-4week.md`

---

## Dimension 5: SEO & Discoverability

**What it measures:** Organic search presence.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Brand name ranks #1
- Strong blog, docs indexed

**7-8: Strong**
- Brand search top 3
- Some content indexed

**5-6: Adequate**
- Brand search mixed results
- Limited content

**3-4: Weak**
- Poor brand search
- No indexed content

**1-2: Critical**
- Not indexed

### Map to Frameworks
- Score ≤5 → General SEO best practices

---

## Dimension 6: Trust & Transparency

**What it measures:** Security, team visibility, trustworthiness.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Smart contract audits published
- Full team page, credible founder (50K+ followers)
- Bug bounty program, credible investors

**7-8: Strong**
- Audit completed or in progress
- Team page, founder visible (10K+)

**5-6: Adequate**
- Team page with limited info
- Founder <10K followers
- No audit yet

**3-4: Weak**
- Anonymous team, no audit plans

**1-2: Critical**
- Red flags (fake team, no security)

### Map to Frameworks
- Score ≤5 → Flag as critical risk

---

## Dimension 7: KOL & Influencer Strategy

**What it measures:** Advocacy from credible ecosystem voices.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- 5+ credible KOLs organically mentioning
- Authentic advocacy, integrations

**7-8: Strong**
- 3-4 KOLs with authentic engagement

**5-6: Adequate**
- 1-2 KOL mentions, mostly paid

**3-4: Weak**
- Only paid posts, low quality

**1-2: Critical**
- Zero KOL presence

### Map to Frameworks
- Score ≤5 → Load `founder-funnel.md`

---

## Dimension 8: Community Engagement

**What it measures:** Quality and health of community.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Multi-platform presence
- Active daily conversation, peer-to-peer help
- High-quality discussions

**7-8: Strong**
- 2-3 platforms active
- Regular discussion, some peer help

**5-6: Adequate**
- 1-2 platforms
- Mostly announcements

**3-4: Weak**
- Barely active, only team posts

**1-2: Critical**
- No community or dead

### Map to Frameworks
- Score ≤5 → Load `community-devrel.md`

---

## Dimension 9: On-Chain Activity

**What it measures:** Real product usage visible on-chain.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- 50K+ holders, $100M+ TVL
- Growing activity, network effects

**7-8: Strong**
- 10K-50K holders, $10M-100M TVL
- Steady growth

**5-6: Adequate**
- 1K-10K holders, $1M-10M TVL
- Flat growth

**3-4: Weak**
- <1K holders, <$1M TVL

**1-2: Critical**
- No on-chain presence

### Map to Frameworks
- Score ≤5 → Load `farmer-patterns.md` + `audience-quality.md`

---

## Dimension 10: Tokenomics & Incentives

**What it measures:** Token design quality and alignment.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Clear tokenomics, strong utility
- Aligned incentives, sustainable emissions

**7-8: Strong**
- Documented tokenomics, some utility

**5-6: Adequate**
- Basic tokenomics, limited utility

**3-4: Weak**
- Poorly designed, no utility

**1-2: Critical**
- Scam-like design

### Map to Frameworks
- Score ≤5 → Load `tge-checklist.md` + `incentive-meta.md`

---

## Dimension 11: GTM Execution

**What it measures:** Launch execution and growth strategy quality.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Coordinated multi-channel launch
- Clear roadmap, post-launch momentum
- Iterating based on feedback

**7-8: Strong**
- Planned launch, roadmap exists
- Some momentum, iteration visible

**5-6: Adequate**
- Basic launch, vague roadmap
- Slow momentum

**3-4: Weak**
- Uncoordinated launch, no roadmap

**1-2: Critical**
- No launch plan

### Map to Frameworks
- Score ≤5 → Load `rice-framework.md`

---

## Dimension 12: Competitive Positioning

**What it measures:** Clarity of differentiation.

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Clear defensible differentiation
- Unique value prop

**7-8: Strong**
- Differentiation exists
- Competitive awareness

**5-6: Adequate**
- Differentiation unclear

**3-4: Weak**
- No clear differentiation

**1-2: Critical**
- Copycat with no value

### Map to Frameworks
- Score ≤5 → Load `rice-framework.md`

---

## Dimension 13: Chart/Price Action

**What it measures:** Market performance (post-token only).

### Scoring Criteria (1-10)

**9-10: Exceptional**
- Strong uptrend, low volatility

**7-8: Strong**
- Positive trend, moderate volatility

**5-6: Adequate**
- Flat/mixed, high volatility

**3-4: Weak**
- Downtrend, dying volume

**1-2: Critical**
- Death spiral

### Map to Frameworks
- No specific framework (outcome metric)

---

## Diagnostic Question Flow

Ask **5-7 smart questions** covering all 13 dimensions:

1. "What's your project, and what does it do in one sentence?" → Narrative
2. "What's your website and Twitter handle?" → Website, Twitter
3. "Is your product live? What's your TVL or holder count?" → On-Chain
4. "Do you have a token? Ticker and tokenomics link?" → Tokenomics, Chart
5. "Is your team public? Any audits?" → Trust
6. "Any media coverage or KOL mentions?" → PR, KOL
7. "Where's your community? How active?" → Community, GTM, Competitive
