# AMM Markets — Organizational Structure

We operate as a flat team. Five functions work together to grow liquidity, attract real user flow, and improve pool performance. Early team members may cover multiple functions, with a clear owner for each.

## Structure

Connections show collaboration, not reporting lines. Blue rectangles represent internal functions; amber rounded boxes represent external partners.

```mermaid
flowchart TB
    LP(["LPs / Liquidity Providers"])
    DEX(["DEX Aggregators"])
    BD["Business Development & Market Intelligence"]
    TR["Trading Research & Pool Strategy"]
    AI["AI Engineering & Applied Research"]
    PP["Product & Platform Engineering"]
    IP["Infrastructure & Protocol Engineering"]
    LP <-->|"Product communication, liquidity and feedback"| BD
    DEX <-->|"Partnerships, integrations and real user flow"| BD
    BD <-->|"Client needs and market feedback"| TR
    TR <-->|"Research, models and validation"| AI
    BD <-->|"Onboarding and integrations"| PP
    IP -->|"Data, compute and execution"| TR
    IP -->|"Data and compute"| AI
    IP -->|"APIs and deployment"| PP

    classDef internal fill:#EAF2F8,stroke:#245A81,color:#16354B
    classDef external fill:#FFF3D6,stroke:#B7791F,color:#6B430E,stroke-width:2px,stroke-dasharray:5 3
    class BD,TR,AI,PP,IP internal
    class LP,DEX external
```

## 1. Business Development & Market Intelligence

**Goal:** Attract and retain LP liquidity, and bring real user trading flow to our pools.

- Explain the product to LPs and build lasting relationships.
- Work with DEX aggregators, wallets, and trading platforms on integrations.
- Identify customized-pool opportunities and bring client feedback to research and engineering.
- Conduct quantitative and qualitative analysis of trading research and platform capabilities against market needs, and provide actionable recommendations to both teams.

**Success:** Retained liquidity, completed integrations, and sustained real user flow.

## 2. Trading Research & Pool Strategy

**Goal:** Improve LP fee outcomes and quote competitiveness within defined risk limits.

- Select trading pairs and design baseline fees, directional fees, price bounds, and adaptive algorithms.
- Analyze market-wide liquidity, trading flow quality, adverse selection, and policy performance.
- Own strategy testing, monitoring, and customized pool design.

**Success:** Validated fee improvements, competitive quotes, and controlled strategy risk.

LPs retain control of position size, timing, range, and hedging. Pool fee performance is distinct from their overall investment return.

## 3. AI Engineering & Applied Research

**Goal:** Build proprietary models that strengthen research, algorithm management, and future customized pools.

- Train and evaluate models for market analysis, pattern recognition, and trading-flow assessment.
- Support algorithm monitoring, anomaly detection, and policy recommendations.
- Work with Trading Research to design algorithms for specific client objectives.

**Success:** Measurable improvement over existing methods, faster research, and reliable models.

Trading Research owns strategy objectives and risk limits; AI Engineering owns model quality. Start with decision support, with human approval for live changes.

## 4. Product & Platform Engineering

**Goal:** Make the platform reliable and easy to use for LPs and integration partners.

- Own the AMM Markets frontend, application backend, and Liquidity Workstation.
- Maintain wallet connections and core position operations.
- Build Router interfaces, research tools, reporting, and developer onboarding.

**Success:** Correct transactions, timely data, smooth onboarding, and no regressions in core functionality.

## 5. Infrastructure & Protocol Engineering

**Goal:** Provide secure, reliable data, compute, and on-chain execution.

- Operate nodes, market-data feeds, indexers, databases, servers, and AI compute.
- Maintain Hook and Router contracts, execution services, and protocol integrations.
- Own deployment, monitoring, access controls, key security, backups, and recovery.

**Success:** Service availability, data quality, execution reliability, and controlled costs.

## How We Work Together

- **BD → Research & Product:** Turn LP and partner needs into actionable requirements.
- **Research ↔ AI:** Define objectives, develop models, and validate strategy improvements.
- **Research & AI → Product:** Turn validated capabilities into useful tools and interfaces.
- **Infrastructure → All teams:** Supply dependable data, compute, APIs, and execution.
- **Feedback loop:** Client needs → research → implementation → testing → rollout → performance review.

Priorities and resource allocation are agreed collaboratively by the team. Each initiative has one owner; teams review progress and risks weekly. Material production changes require testing, responsible-owner approval, and a recovery plan. Commercial commitments must reflect validated capabilities.
