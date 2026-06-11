# Venture Opportunity Long-List — June 2026

Working document behind `tech-venture-opportunities.html`. 28 candidates generated from research
(market timing, pain-point mining, funding landscape/graveyard analysis), scored 1–10 on six
dimensions, weighted total = (Σ score×weight)/(Σ weights)×10 → 0–100 scale.

**Weights:** Market size ×1.5, Moat strength ×1.5, Differentiation ×1, Feasibility (12–24 mo,
$2–10M, 5–15 eng) ×1, Timing ×1, Founder-independence ×1.

**Hard rules applied:** "better UX"/"first mover" as sole moat caps Moat at 3. Thin LLM-wrapper
concepts penalized on Differentiation. Every finalist must survive: (a) "what happens when the
foundation model gets 10× better," (b) "why can't the incumbent ship this in a quarter,"
(c) a graveyard check against comparable failures.

## Finalists (top 10)

| # | Idea | Category | Mkt | Moat | Diff | Feas | Time | Fndr | Total |
|---|------|----------|-----|------|------|------|------|------|-------|
| 1 | AI-native customs brokerage | Trade & Logistics | 8 | 8 | 9 | 8 | 10 | 8 | 84.3 |
| 2 | Grid interconnection & large-load study automation | Energy & Infrastructure | 9 | 8 | 8 | 7 | 10 | 7 | 82.1 |
| 3 | Autonomous pharmacovigilance case processing | Life Sciences | 8 | 9 | 8 | 7 | 8 | 6 | 77.9 |
| 4 | Aerospace & defense supplier-quality network | Advanced Manufacturing | 7 | 9 | 8 | 7 | 9 | 6 | 77.1 |
| 5 | Stablecoin treasury & settlement orchestration for regulated institutions | Fintech | 9 | 7 | 7 | 7 | 9 | 7 | 77.1 |
| 6 | CUI enclave + CMMC compliance platform for the defense industrial base | Defense & Security | 7 | 8 | 7 | 8 | 9 | 7 | 76.4 |
| 7 | Contingency-fee subrogation recovery AI | Insurance | 7 | 8 | 8 | 8 | 7 | 8 | 76.4 |
| 8 | AI tax provision & compliance platform for the mid-market | Professional Services | 8 | 6 | 7 | 8 | 9 | 8 | 75.7 |
| 9 | Prior-authorization clearinghouse on CMS-0057 FHIR rails | Healthcare | 9 | 7 | 6 | 7 | 9 | 6 | 74.3 |
| 10 | Regulatory submission authoring & dossier automation for biotech | Life Sciences | 7 | 8 | 8 | 7 | 8 | 6 | 73.6 |

## Near-misses (cut, with reasons)

| Idea | Score-killer | Notes |
|------|-------------|-------|
| 11. Agent identity & access governance (NHI security) | Crowded | Top 10 players raised ~$3.6B; Oasis $120M B, Saviynt $700M; Okta/SailPoint moving in. Moat story real but the lane is taken. |
| 12. Industrial tribal-knowledge capture (retiring-workforce maintenance brain) | Moat contested | 2.7M boomer retirements by 2030 is a real driver, but Augmentir/Aquant/Siemens occupy adjacent ground and per-site data doesn't generalize into a cross-customer flywheel easily. |
| 13. Fund-administration OS for private capital | Leader emerging | Maybern raised $76M (Series B led by Battery, Nov 2025), 4.6× YoY growth. Great market, late entry. |
| 14. Construction permitting automation | Crowded + slow GTM | PermitFlow/GreenLite funded; municipal sales cycles poison 12–24 mo feasibility. |
| 15. AI SDR / sales agents | Saturated | Do-not-enter per landscape scan. |
| 16. AI coding assistants/agents | Saturated + platform risk | Foundation-model vendors own the lane. |
| 17. Horizontal AI agent platforms | Platform squeeze | OpenAI/Anthropic/hyperscalers compress this layer. |
| 18. AI medical scribes / clinical documentation | Saturated | Abridge/Ambience at multi-billion valuations. |
| 19. Legal contract AI | Saturated | Harvey, Ironclad, EvenUp et al. |
| 20. EU AI Act compliance platform | Timing slipped | Enforcement/omnibus uncertainty; willingness-to-pay not yet proven; Credo/Holistic funded. |
| 21. Carbon accounting / CSRD reporting | Regulatory rug-pull | CSRD omnibus rollback gutted the mandate-driven demand thesis. |
| 22. Humanoid robot fleet operations layer | Too early | Deployments are pilots; TAM real but 3–5 years out for a software layer. |
| 23. Government/defense proposal automation | Crowding + services drag | GovDash et al.; outputs commoditize. |
| 24. KYC/AML alert triage agents | Crowded | Greenlite, Sardine, Hummingbird and bank-internal builds. |
| 25. Clinical-trial site operations automation | GTM structure | Sponsors route through CROs; startup sells to the squeezed party. |
| 26. VPP / distributed energy orchestration | Consolidating | EnergyHub/Uplight/AutoGrid(Schneider) hold utility relationships. |
| 27. NERC compliance automation | TAM ceiling | Real pain, but better as an expansion module of finalist #2 than a company. |
| 28. Freight document & appointment automation | Crowded | HappyRobot/Vooma/Loop well funded in a brutal-margin industry. |

## Graveyard lessons applied

- **Olive AI** (raised $902M, $4B peak valuation, dead Oct 2023): RPA dressed as AI, broad
  promises, no outcome verification → finalists 3/7/9 are scoped to single workflows with
  measurable outcomes and human-in-the-loop QA, priced on outcomes where possible.
- **Convoy / freight marketplaces**: thin-margin industries punish asset-light marketplaces →
  finalist #1 takes the brokerage margin itself (licensed, full-stack) instead of selling
  software to brokers.
- **EvolutionIQ** ($730M exit to CCC, Jan 2025): proof that claims-workflow AI with outcome
  data compounds into strategic value → template for finalist #7.

## Sourcing rule

Every quantitative claim in the HTML report carries a numbered source link; analytical numbers
are tagged "est." inline. Research conducted June 11, 2026 via web search in this session.
