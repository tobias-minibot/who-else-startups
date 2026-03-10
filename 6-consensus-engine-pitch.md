# Who Else? — The Consensus Engine

**One-line description:** Replace broken polls with living opinion maps that show who agrees with whom, and why.

---

## Problem

Polling is fundamentally broken. Every survey, every poll, every feedback form commits the same error: it forces complex human beliefs into binary buckets. Yes or no. Agree or disagree. 1 through 5.

The result? Numbers that lie.

"52% support the housing policy." What does that mean? It means nothing. It hides the fact that supporters disagree violently about *why* they support it. It hides the fact that some opponents would flip if one clause changed. It hides the fact that the most interesting insight — the unexpected coalition between libertarians and progressives who agree for completely different reasons — is invisible.

Polls flatten complexity. They destroy the structure of opinion. And then leaders, product managers, and researchers make decisions based on these structureless numbers.

The core failures:

- **Binary collapse.** Rich, nuanced positions get crushed into yes/no.
- **No structure.** You learn what percentage thinks X, but not *who* thinks X or *why* they cluster together.
- **No discovery.** Polls test hypotheses the pollster already has. They can't surface beliefs nobody thought to ask about.
- **No coalition mapping.** You never see where unexpected agreement exists — which is exactly where opportunity lives.
- **Response theater.** People perform opinions in polls rather than express them. The format itself distorts the data.

Market research, policy development, product feedback, media coverage of public opinion — all of it runs on broken infrastructure. The $80B+ market research industry is built on tools that systematically destroy the most valuable signal in human opinion.

---

## Solution

**Who Else?** is an opinion mapping platform. Instead of asking "what do you think?" we ask "who else thinks this?"

Here is how it works:

1. **Submit your view.** Users describe their position on a topic in natural language. Not a checkbox. Not a scale. Their actual thinking.
2. **AI interprets and positions.** Our engine uses language models to understand the semantic content of each response — the values, reasoning, priorities, and tradeoffs embedded in what someone wrote.
3. **See the opinion landscape.** Every participant sees a real-time visual map of all positions. Similar views cluster together. Distant views drift apart. The topology of opinion becomes visible.
4. **Find your cluster.** You can see who else holds views like yours. You can see what specifically you agree on and where you diverge. You can see the bridge positions — the views that connect otherwise distant groups.
5. **Surface consensus and fault lines.** The platform identifies areas of broad agreement (even among people who think they disagree) and areas of genuine, irreducible disagreement.

The output is not a percentage. It is a map. A living, navigable map of how a population actually thinks.

For enterprises, we layer analytics on top: cluster demographics, sentiment trajectories over time, coalition stability scores, and bridging opportunity identification.

---

## Why Now

Three things converged:

1. **LLMs can finally parse nuanced opinion.** For the first time, we can process free-text responses at scale and extract meaningful semantic structure. Five years ago this was impossible. Two years ago it was expensive. Now it is table stakes.

2. **Polis proved the concept but never commercialized.** Polis (used by the Taiwanese government for vTaiwan) demonstrated that opinion mapping works and produces better outcomes than traditional polling. But it remained an open-source research tool. Nobody built the enterprise product. Nobody built the go-to-market. The technology validation exists; the business does not.

3. **Trust in polling has collapsed.** After repeated high-profile polling failures (2016, 2020, Brexit), institutions are actively seeking alternatives. The demand side is primed. Research buyers know their current tools are broken and are willing to pay for something better.

4. **The "vibes" era demands structure.** Culture has shifted toward qualitative understanding ("reading the room") but lacks tools to do it rigorously. Who Else? gives structure to vibes.

---

## Market Size

- **Market research industry:** ~$80B globally and growing. This is our primary beachhead.
- **Polling and survey software:** ~$5B (SurveyMonkey, Qualtrics, Typeform, etc.)
- **Enterprise feedback management:** ~$12B
- **Public opinion and political polling:** ~$1.5B
- **Total addressable market:** $80B+ across market research, enterprise feedback, and policy research
- **Serviceable addressable market:** $15B in survey/feedback software where we directly replace or augment existing tools
- **Initial beachhead:** $500M in enterprise opinion research for product and policy decisions

---

## Business Model

**B2B SaaS — tiered:**

| Tier | Price | Features |
|------|-------|----------|
| **Public / Freemium** | Free | Create opinion maps with up to 100 participants. Community topics. Basic visualization. |
| **Pro** | $299/mo | Up to 1,000 participants per map. Custom topics. Export data. API access. |
| **Enterprise** | $2,500-15,000/mo | Unlimited participants. Advanced analytics (cluster demographics, temporal tracking, coalition scoring). SSO. Dedicated support. Custom integrations. |
| **Enterprise Plus** | Custom pricing | Managed opinion research programs. White-label. On-premise deployment. Consulting on interpretation. |

**Revenue drivers:**
- Per-seat licensing for internal use (product teams, HR, strategy)
- Per-study pricing for market research use cases
- Data licensing (anonymized, aggregated opinion structure data) as a future revenue stream
- API access for developers embedding opinion mapping in their own products

**Unit economics target:** 80%+ gross margins (software + AI inference costs). LTV:CAC of 5:1 within 18 months of launch.

---

## Traction Plan

**Phase 1 (Months 1-3): One anchor partnership.**
Partner with a single high-credibility institution — a media organization (e.g., The Economist, Pew) or a policy institute (e.g., Brookings, New America). Run one flagship public opinion map on a live policy debate. Generate a viral, visually striking output that demonstrates the product.

**Phase 2 (Months 4-6): Enterprise pilot program.**
Convert inbound interest from Phase 1 into 5-10 paid enterprise pilots. Focus on product teams at mid-to-large companies who currently use SurveyMonkey or Qualtrics for user research and know it is inadequate.

**Phase 3 (Months 7-12): Scale and systematize.**
Build self-serve onboarding. Launch freemium tier. Begin outbound sales to market research firms and consulting companies. Target $500K ARR by end of year one.

**Phase 4 (Year 2): Platform play.**
Open API. Enable third parties to build on our opinion mapping infrastructure. Pursue government and multilateral contracts (UN, World Bank, national statistical agencies).

---

## Why This Team

The founder's background is in Science-Technology-Society (STS) Studies — the academic discipline that studies exactly one thing: how humans form consensus about knowledge, technology, and policy.

This is not a coincidence. It is the reason the company exists.

STS provides the theoretical foundation that makes this product possible:

- **Understanding consensus formation.** STS scholars have spent decades studying how groups of people come to agree or disagree. This is not just a technical problem (clustering algorithms). It is a sociotechnical problem (how do you represent opinion in a way that is honest, navigable, and actionable?). The founder has deep expertise in exactly this.
- **Knowing what polls get wrong and why.** The critique of quantitative opinion measurement is a core STS research area. The founder does not just intuit that polls are broken — they can articulate the epistemological failure modes and design around them.
- **Sensitivity to power and framing.** STS trains you to see how the design of a measurement tool shapes what it measures. This is critical for building an opinion mapping tool that does not just reproduce the biases of traditional polling in a prettier interface.
- **Network in policy and research.** STS sits at the intersection of academia, policy, and technology governance. The founder has direct connections to the institutions that are our first customers.

The core insight behind Who Else? — that all internet and knowledge systems ultimately reduce to the "who else?" operation, finding alignment among people — is an STS insight. It comes from years of studying how Wikipedia works, how scientific consensus forms, how technology standards get set. Every one of these processes is, at bottom, a consensus engine. We are just making it explicit.

---

## Competitive Landscape

| Competitor | What they do | Our advantage |
|-----------|-------------|---------------|
| **SurveyMonkey / Typeform** | Traditional survey tools. Multiple choice, Likert scales, NPS. | They force binary/scalar responses. We capture natural language and show structure. They give you percentages; we give you maps. |
| **Qualtrics** | Enterprise experience management. Sophisticated surveys with analytics. | Qualtrics is powerful but still fundamentally a survey tool. It cannot surface opinion structure that was not pre-hypothesized in the survey design. We can. |
| **Polis** | Open-source opinion mapping. Used by Taiwan's vTaiwan. | Polis proved the concept. But it is an open-source research tool, not a product. No enterprise features, no sales team, no SaaS model, no LLM-powered interpretation. We are the commercial realization of what Polis demonstrated. |
| **Remesh** | AI-powered audience research. Live conversations with large groups. | Remesh is closer to us but focused on moderated live sessions. We are asynchronous, persistent, and self-serve. Different use case, different scale. |
| **Deliberative democracy platforms (Loomio, Decidim)** | Tools for group decision-making, often in civic contexts. | These are process tools (facilitate a deliberation). We are insight tools (reveal the structure of opinion). Complementary, not competitive. |

**Our moat:**
1. Proprietary opinion clustering models trained on real consensus data
2. Network effects — every participant makes the map more valuable
3. STS-informed design principles that competitors cannot easily replicate without the theoretical foundation
4. First-mover in commercial opinion mapping (Polis left the lane open)

---

## Vision

Polling was invented in the 1930s. It was a revolutionary idea: measure what people think, at scale, with statistical rigor. For 90 years, it was the best we had.

It is no longer the best we can do.

The future of understanding human opinion is not asking better questions. It is building better maps. Maps that show the full landscape of what people believe, who they align with, where consensus exists, and where genuine disagreement remains.

**Who Else?** replaces the poll with the opinion map. We make the fundamental social operation — finding who else sees the world the way you do — explicit, visual, and navigable.

In five years, every major product decision, every policy debate, every corporate strategy session will begin not with a survey but with a map. "Show me the opinion landscape." "Where are the clusters?" "Who else thinks this, and why?"

We are building the infrastructure for that future. The consensus engine. The tool that makes "who else?" the starting point for every decision that involves understanding people.

**Who Else?**
