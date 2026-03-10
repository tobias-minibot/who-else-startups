# Who Else? -- Decision Validation

**One-line description:** Find people who faced the same life decision with the same constraints you have -- not reviews, but peer-matched decision intelligence.

---

## Problem

Reviews are broken. They tell you about the product, not about people like you.

You need to pick a school for your kid. You read 200 reviews on GreatSchools. They tell you the average parent thinks it's a 4.2. But you're a single parent, working remotely, with a kid on the autism spectrum, moving from a big city to a small town. None of those 200 reviewers share your situation. The 4.2 is meaningless to you.

This problem scales across every major life decision:

- **Choosing a doctor:** A 4.8-star surgeon means nothing if no one with your specific condition and insurance situation reviewed them.
- **Buy vs. rent:** The "right" answer depends entirely on your career stability, family plans, local market dynamics, and risk tolerance -- not on a generic calculator.
- **Moving cities:** Austin is "great" -- but for whom? A 25-year-old software engineer? A 50-year-old teacher with aging parents?
- **Career changes:** Should you leave law for tech? The answer is completely different for someone with $200K in loans vs. someone with savings.

Every review platform, every comparison site, every recommendation engine commits the same error: they aggregate across people and erase the context that actually matters. They answer "is this good?" when the real question is "is this good *for someone like me*?"

The internet has a trillion opinions. It has almost zero infrastructure for matching you to the opinions that actually apply to your life.

---

## Solution

**Who Else?** matches you to people who faced the same decision under similar life constraints -- then lets you learn from their experience.

Here is how it works:

1. **Describe your decision and situation.** Not a search query -- a structured intake. "I'm choosing between three universities for my daughter. She has ADHD, we're middle-income, we live in the Midwest, and she wants to study environmental science. We care most about support services and campus culture, less about rankings."

2. **AI-powered context matching.** Our system doesn't match on keywords or demographics alone. It matches on *decision-relevant context*: the constraints, priorities, tradeoffs, and life circumstances that actually shape whether a choice works out. We use LLMs to parse unstructured life situations into structured decision vectors, then find alignment across users.

3. **See people like you.** You get matched to 12 parents who faced a strikingly similar choice. Three of them chose University A. Five chose University B. Four chose University C. You can see their reasoning, their constraints, their outcomes, and -- if they opt in -- talk to them directly.

4. **Outcome tracking.** Six months later, a year later -- did it work out? Who Else? follows up. This creates a living dataset of *decisions and their consequences*, indexed by the life context of the person who made them.

The core product is a **decision peer network**, not a review platform. We are not asking "rate this thing." We are asking "tell us about a choice you made, why you made it, and how it turned out -- so someone in your shoes can learn from it."

---

## Why Now

Three converging forces make this possible today and not five years ago:

1. **LLMs can parse complex life context.** Before 2023, matching on "single parent, remote worker, kid with ADHD, moving from Chicago to Vermont" would have required rigid taxonomies and structured forms. Now, a user can describe their situation in natural language, and an LLM can extract the decision-relevant dimensions, weight them, and find meaningful matches. This is the enabling technology.

2. **Review fatigue is peaking.** Consumer trust in reviews has collapsed. Amazon fake reviews. Yelp pay-to-play allegations. Google Maps review bombing. People are actively seeking alternatives -- they just don't have one yet. Reddit's growth as a "real advice" platform is the proof point: people want to hear from *real people in real situations*, not aggregated stars.

3. **Decision complexity is rising.** Remote work blew open the "where to live" decision. Healthcare costs make "which doctor/plan" decisions higher-stakes. The college debt crisis makes "which school" existential. Student loan forgiveness uncertainty, shifting job markets, housing affordability crisis -- people face more consequential decisions with less reliable information than at any point in modern history.

4. **The STS insight is newly actionable.** Science-Technology-Society studies have long understood that knowledge systems are fundamentally about social alignment -- "who else thinks this, who else did this, who else faced this." That theoretical insight can now be operationalized with AI matching, embedding models, and graph-based recommendation systems.

---

## Market Size

**Decision support and reviews** is a massive, fragmented market:

- **Online reviews market:** $4.5B (2025), growing 10%+ annually. Yelp alone does $1.3B in revenue.
- **College admissions advisory:** $2.5B in the US alone. Families pay $5K-$50K for private counselors who essentially do manual "who else?" matching.
- **Healthcare decision support:** $3B+ market. Companies like Amino, Ribbon Health, and Garner Health are funded but none do peer matching.
- **Real estate advisory / relocation:** $15B+ market including relocation services, real estate tech, and comparison platforms.
- **Financial decision platforms:** NerdWallet ($600M revenue), Bankrate, The Points Guy -- all content-based, none peer-matched.

**Total addressable market:** $25B+ across decision verticals, with the potential to become the infrastructure layer for every major life decision.

**Our wedge:** We start with one vertical (university selection) where the pain is acute, the decision is high-stakes, and the users are concentrated and reachable.

---

## Business Model

**Three revenue streams, scaling with the platform:**

### 1. Freemium Consumer Product
- **Free tier:** Describe your decision, get matched to 3 peer experiences. See aggregated patterns ("7 out of 10 people in your situation chose X").
- **Premium tier ($15/month or $99/year):** Unlimited matches, direct messaging with matched peers, outcome tracking, decision journaling, AI-synthesized insights across your peer cohort.
- **One-time decision packages ($29-$49):** Deep-dive on a single major decision (e.g., "University Decision Pack" with 20+ matched peers, outcome data, and a synthesized recommendation report).

### 2. Affiliate and Referral Revenue
- When users make decisions that involve purchases (choosing a mortgage lender, selecting an insurance plan, picking a moving company), we refer to vetted partners. This is the NerdWallet model, but with dramatically better targeting because we understand the user's full context.
- Projected take rate: 15-25% of referred transaction value on financial products.

### 3. B2B / Institutional Licensing
- **Universities:** "See which students *like your applicants* thrived here." Admissions offices and student success teams pay for anonymized, aggregated decision intelligence. $25K-$100K/year per institution.
- **Healthcare systems:** "Patients with your profile had the best outcomes with Dr. X." HIPAA-compliant peer matching for treatment decisions. $50K-$200K/year per health system.
- **Employers / HR platforms:** "Employees in similar roles and life stages made these relocation/benefit decisions." Integrated into HR tools. $10K-$50K/year per enterprise client.
- **Real estate platforms:** Embed "who else?" matching into Zillow, Redfin, or Realtor.com. Licensing deal or rev-share.

**Unit economics target (Year 2):**
- Consumer ARPU: $40/year (blended free + premium)
- CAC: $15 (organic + content-driven growth)
- LTV: $120 (3-year retention on decisions that recur)
- B2B ACV: $50K (blended across verticals)

---

## Traction Plan

**Phase 1 (Months 1-6): University Selection Vertical**

Why start here:
- **Acute pain.** Families spend months agonizing over college choice. They pay thousands for consultants. The stakes feel existential.
- **Concentrated users.** High school juniors and seniors, their parents. Reachable through school counselors, Facebook parent groups, college prep communities, and TikTok/Instagram education creators.
- **Rich context.** University decisions involve dozens of variables (finances, geography, major, learning style, campus culture, disability services, career outcomes) -- perfect for demonstrating the power of contextual matching over star ratings.
- **Built-in outcome tracking.** Students can report back after 1, 2, and 4 years. Did the choice work out?

Go-to-market:
1. **Seed the network.** Partner with 5-10 college counselors and 20-30 parent communities. Recruit 500 "decision contributors" -- people who already made a university choice and will share their context and outcome. Compensate early contributors ($25 gift cards, free premium access).
2. **Launch a "Who Else Chose?" tool.** Enter your kid's profile and situation. See matched peers who made similar decisions. Free for the first 3 matches.
3. **Content engine.** Publish "decision stories" -- anonymized narratives of real families' university decisions, indexed by context. SEO play: "best college for introverted STEM student from rural area" is a query no one answers well today.
4. **Campus partnerships.** Approach 10 universities with a pitch: "We can show prospective students who thrived here -- students *like them*." Offer free pilot, convert to paid at $25K/year.

**Targets by Month 6:**
- 2,000 decision contributors (people who shared their past decisions)
- 10,000 registered users (people seeking peer matches)
- 500 premium subscribers or decision pack purchases
- 3 university pilot partnerships
- $50K ARR

**Phase 2 (Months 6-12): Expand to Healthcare + Real Estate**

Apply the same playbook to "choosing a doctor/specialist" and "choosing where to live." Healthcare has even higher stakes; real estate has even larger transaction values.

**Phase 3 (Year 2+): Platform and API**

Open the matching engine to any decision vertical. Build an API so other platforms can embed "who else?" matching. Become the infrastructure layer.

---

## Why This Team

**Founder background: Science-Technology-Society (STS) Studies**

This is not a technical insight dressed up as a startup. It is a *theoretical* insight made actionable by new technology.

STS research has spent decades studying how knowledge systems actually work -- not how we think they work. The core finding, across hundreds of studies of how people evaluate information, make decisions, and trust recommendations: **it always reduces to "who else?"**

- Who else used this? (trust)
- Who else decided this? (validation)
- Who else is like me? (relevance)
- Who else had this outcome? (prediction)

Every review site, every recommendation engine, every decision tool is an impoverished version of this question. They give you averages when you need alignment. They give you ratings when you need resemblance. They give you popularity when you need peers.

The founder's academic training provides:
- **Deep understanding of how people actually process information and make decisions** -- not the rational-actor model, but the real, messy, social, contextual process.
- **Framework for what "similarity" means in decision contexts** -- not just demographics, but life circumstances, constraints, values, and priorities.
- **Ethical grounding.** STS scholars think seriously about power, bias, and the politics of classification. This platform will handle sensitive personal information and make consequential matches. It needs a founder who understands the stakes, not just the technology.

The technical co-founder (to be recruited) brings AI/ML expertise in embedding models, contextual matching, and recommendation systems. But the strategic insight -- the "why" of this company -- comes from STS.

---

## Competitive Landscape

| | What they do | What they miss |
|---|---|---|
| **Yelp** | Aggregate star ratings for local businesses | No context matching. A 4-star restaurant means nothing without knowing if the reviewer shares your taste, budget, and dietary needs. Reviews are about the product, not the match. |
| **Reddit** | Crowdsourced advice in community threads | Unstructured, unsearchable, unverified. You might find someone like you -- or you might not. No matching, no outcome tracking, no way to filter by relevance to your situation. |
| **NerdWallet** | Content-driven comparison for financial products | Editorial recommendations, not peer matching. "Best credit card for travel" -- but best for whom? Their business model (affiliate revenue) means they recommend what pays, not what fits. |
| **College Confidential / Niche** | School reviews and rankings | Same aggregation problem as Yelp, applied to education. Rankings erase context. A #20 school might be #1 for a specific student's needs. |
| **Nextdoor** | Neighborhood-based social network | Geographic matching only. Doesn't understand decision context. Useful for finding a plumber, useless for deciding whether to move to the neighborhood. |
| **ChatGPT / AI assistants** | Synthesize general knowledge | Can reason about your situation but has no real peer data. It can tell you what to consider, but it can't tell you what someone like you actually did and how it turned out. |

**Our moat:**
1. **Network effects.** Every decision shared makes the next match better. This compounds.
2. **Contextual matching model.** Our AI doesn't just match on demographics -- it matches on the full decision context. This is hard to replicate without the STS framework for understanding what "similar situation" means.
3. **Outcome data.** Over time, we build the world's largest dataset of *decisions and their consequences*, indexed by life context. No one else is collecting this.
4. **Trust.** People share sensitive context (finances, health, family situations). Trust takes years to build and seconds to lose. First-mover advantage matters here.

---

## Vision

**The world's decision graph.**

Today, the internet can tell you what is popular. It cannot tell you what worked for people like you.

Who Else? builds the missing layer: a structured, searchable, AI-matched network of human decisions and their outcomes, indexed by the life context of the people who made them.

In five years, before anyone makes a major life decision -- which school, which doctor, where to live, whether to change careers, which treatment to pursue -- they check Who Else? Not for reviews. Not for rankings. For *peers*. People who stood where they stand, faced what they face, and can tell them what happened next.

In ten years, Who Else? is infrastructure. The "who else?" matching layer is embedded in every platform where decisions happen -- healthcare portals, real estate listings, university admissions, financial planning tools, HR systems. The question "who else was in my situation, and what did they do?" becomes as natural and accessible as a Google search.

The insight is simple: **the most valuable information on the internet is not facts, not opinions, not ratings. It is the experience of someone who was in your exact situation.** We are building the system that finds that person.

Who Else?
