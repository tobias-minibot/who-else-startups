# Who Else? — YC Application

## Company

**Who Else?** — Match open source contributors by what they're actually building.

---

## One-Line Description

Who Else? uses AI to match developers across repositories, issues, and interests so they can find collaborators, avoid duplicate work, and accelerate open source.

---

## Problem

Open source is the backbone of modern software. Over 100 million developers use GitHub. Yet the ecosystem has a fundamental coordination failure: **contributors work in silos.**

- Two developers on opposite sides of the world fix the same bug independently. Neither knows the other exists.
- A maintainer drowns in issues while a qualified contributor three repos away is looking for exactly that kind of problem to solve.
- Companies build internal tools that duplicate existing open source efforts because they never found the right project.
- Junior developers want mentorship but have no way to find senior contributors working in their area of interest.

GitHub is a collaboration tool once you've found each other. But **discovery is broken.** There is no mechanism to answer the most basic question in open source: *"Who else is working on this problem?"*

The result is massive duplication of effort, mass maintainer burnout, abandoned projects that could have been saved, and billions of dollars in wasted engineering time.

---

## Solution

Who Else? is an AI-powered platform that matches developers based on what they're actually working on and interested in — not just keywords or stars.

**How it works:**

1. **Connect your GitHub.** We analyze your repositories, pull requests, issues, code reviews, and commit patterns.
2. **AI builds your developer graph.** Our models understand the semantic meaning of your work — not just the language or framework, but the problems you're solving, the patterns you use, and the domains you operate in.
3. **Get matched.** See developers working on similar problems, complementary projects, or the exact issue you're stuck on. Get notified when someone starts working in your space.

**Key features:**

- **Collaborator matching** — Find developers solving similar problems across the entire open source ecosystem.
- **Duplicate detection** — Get alerted when someone else is building what you're building, before you waste weeks.
- **Mentorship pairing** — Match experienced contributors with developers learning in the same domain.
- **Project discovery** — Surface repos and issues that match your skills and interests, not just trending projects.
- **Team assembly** — For maintainers: find contributors with the exact skills your project needs.

The core insight comes from Science-Technology-Society (STS) studies: every internet platform, every knowledge system, every productive network ultimately reduces to the same question — *"Who else?"* Finding alignment among people is the prerequisite to everything else. Search engines answer "what?" Social networks answer "who do I already know?" Nobody answers "who else is working on this?" for builders. We do.

---

## Why Now

Three things converged to make this possible:

1. **AI can finally understand code context.** Large language models can read a codebase and understand what it does semantically — not just pattern-match on keywords. We can compare two projects written in different languages solving the same underlying problem and recognize the connection.

2. **GitHub's API is rich and mature.** The GitHub GraphQL API, event streams, and ecosystem (Actions, Discussions, Sponsors) provide dense signal about what developers are actually doing, thinking about, and caring about. This data has never been systematically used for matching.

3. **Open source is exploding.** GitHub crossed 100M developers. The number of public repositories grows exponentially. The coordination problem gets worse every year. The ecosystem desperately needs a discovery layer, and the incumbents aren't building it.

---

## Market Size

- **Developer tools market:** $25B in 2025, growing at 20%+ CAGR.
- **Developer recruiting/talent market:** $15B+ annually. Companies spend enormous sums finding engineering talent.
- **Open source ecosystem value:** Estimated $8.8 trillion in economic value. Even capturing a tiny fraction of the coordination savings is massive.
- **Bottom-up:** 100M+ GitHub developers. Even at low conversion, a freemium model at $10-20/mo for power users and $500-2000/mo per seat for enterprise yields a multi-billion-dollar opportunity.

---

## Business Model

**Freemium with enterprise tiers.**

| Tier | Price | Features |
|------|-------|----------|
| **Free (Individual)** | $0 | Connect 1 GitHub account. See top matches. Basic duplicate alerts. |
| **Pro (Individual)** | $15/mo | Unlimited matches. Advanced filters. Mentorship pairing. Priority notifications. API access. |
| **Team (Companies)** | $50/seat/mo | Internal + external matching. Team skill mapping. Recruit contributors. Dependency risk insights. |
| **Enterprise** | Custom | SSO, compliance, dedicated support. Talent pipeline analytics. Open source strategy consulting. |

**Revenue wedges:**

- **Recruiting:** Companies pay to identify and reach out to contributors with specific skills. This alone is a massive market. We don't sell data — we facilitate opt-in introductions.
- **Sponsored matching:** Companies can boost visibility of their open source projects to attract contributors.
- **Insights:** Aggregated, anonymized ecosystem analytics for enterprises managing open source strategy.

---

## Traction Plan

**Phase 1: Seed the network (Months 1-6)**
- Launch GitHub App integration. One-click connect.
- Target the top 500 most active open source projects. Reach out to maintainers directly — they feel the coordination pain most acutely.
- Publish weekly "Who Else?" reports showing interesting cross-repo connections to build awareness.
- Open source our matching algorithm to build trust with the developer community.

**Phase 2: Grow organically (Months 6-12)**
- GitHub Marketplace listing.
- Integrate into developer workflows: VS Code extension, CLI tool, CI/CD action.
- Launch mentorship matching as a viral feature — every match creates two engaged users.
- Community partnerships: sponsor hackathons, integrate with Hacktoberfest.

**Phase 3: Monetize (Months 12-18)**
- Launch Pro tier.
- Launch Team tier targeting companies with active open source programs (Google, Microsoft, Meta, Shopify, etc.).
- Begin recruiting product for engineering-heavy companies.

**Target metrics at 18 months:** 500K connected GitHub accounts, 50K monthly active users, $500K ARR.

---

## Why This Team

The founding team brings a rare combination:

- **STS (Science-Technology-Society Studies) background.** This isn't just a technical problem — it's a social coordination problem. The "who else?" insight comes from deep study of how knowledge networks form, how communities of practice emerge, and why existing platforms fail at facilitating genuine alignment among people. Understanding the sociology of open source is as important as understanding the code.

- **Deep technical ability.** Building semantic code understanding, graph-based matching at scale, and real-time processing of GitHub's event stream requires serious engineering. We have it.

- **Open source credibility.** We're building this because we've lived the problem. We've been the developer who spent two weeks on a feature only to discover someone else shipped the same thing. We've been the maintainer who couldn't find help. We know the community because we are the community.

The STS lens is our unfair advantage. Every other team in this space thinks the problem is technical (better search, better recommendations). We understand that the problem is fundamentally about **social coordination in decentralized knowledge production** — and that changes everything about how you build the product.

---

## Competitive Landscape

| Competitor | What They Do | Why We Win |
|-----------|-------------|-----------|
| **GitHub Explore** | Surfaces trending repos | Shallow. Based on stars and activity, not semantic matching. Doesn't connect people. |
| **GitHub Search** | Keyword search across repos | Keyword-based. Can't find semantically similar work across different languages or naming conventions. |
| **LinkedIn** | Professional networking | Doesn't understand code. Profiles are self-reported. No signal on what people actually build. |
| **StackOverflow** | Q&A for developers | Answers questions, doesn't connect builders. No repository-level understanding. |
| **Gitpod / Codespaces** | Cloud dev environments | Solves a different problem entirely. No discovery or matching. |
| **OSS Insight** | Analytics on open source | Backward-looking analytics, not forward-looking matching. |

**Our moat:**
- **Network effects.** Every developer who connects makes matches better for everyone else. Classic two-sided network.
- **Data compounding.** The longer a developer is on the platform, the richer their profile becomes. Switching costs increase.
- **Semantic understanding.** Our AI models improve with every match, every interaction. The matching gets smarter over time.
- **Community trust.** By open-sourcing our core algorithm and being transparent about data use, we build trust that proprietary competitors can't.

---

## Vision

Open source won the technical layer of software. Linux runs the cloud. React runs the web. Python runs AI. But the **social layer** of open source is still stuck in 2008. We rely on word of mouth, Twitter threads, and conference hallway conversations to find each other.

Who Else? is the social infrastructure for open source.

**Year 1:** The best way to find collaborators on GitHub.
**Year 3:** The essential coordination layer for the entire open source ecosystem. Every maintainer uses it. Every company with an open source program subscribes.
**Year 5:** The platform expands beyond code. Researchers finding collaborators across papers. Designers finding collaborators across projects. Anyone building in public, finding the people they should be building with.

The internet gave us access to all the world's information. Social networks gave us access to the people we already know. **Who Else? gives builders access to the people they don't yet know but should.**

Every great collaboration in history started with someone asking: *"Who else is working on this?"*

We're building the infrastructure to answer that question at global scale.

---

*Who Else? — Find your people. Build together.*
