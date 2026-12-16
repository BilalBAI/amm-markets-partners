# AMM Markets — Organizational Structure

**Status:** Agreed organizational design  
**Date:** 16 December 2026

## Purpose and operating principles

AMM Markets brings together liquidity providers, trading flow, adaptive pool policies, and reliable on-chain execution. The organization consists of five functional departments, supported by shared risk, security, and change-control responsibilities.

These are ownership areas, not immediate hiring requirements. In the early team, one person may cover more than one role, but each responsibility and production service should have a named owner.

- **LP autonomy:** LPs determine their position size, entry and exit timing, liquidity range, and any external hedging. AMM Markets manages pool policies rather than each LP's overall investment portfolio.
- **Clear optimization objectives:** Canonical pool research focuses on LP fee outcomes and quote quality within explicit risk constraints. Customized strategies may have different, agreed objectives. LP fees must not be presented as an investor's complete net return.
- **Balanced growth:** Liquidity, real user trading flow, quote quality, and operational reliability must develop together. TVL, volume, or headline fee rates alone are insufficient measures of success.
- **Evidence before deployment:** Research and AI proposals must be validated before they affect live policies or user-facing functionality.
- **Human accountability:** Automation supports decisions; named people remain accountable for strategy, risk limits, and production changes.

## Organizational chart

```mermaid
flowchart TB
    L["Project Lead / Core Partners<br/>Strategy, priorities, resources, major decisions"]

    L --> BD["Business Development<br/>& Partnerships"]
    L --> TR["Trading Research<br/>& Pool Strategy"]
    L --> AI["AI Engineering<br/>& Applied Research"]
    L --> PP["Product &<br/>Platform Engineering"]
    L --> IP["Infrastructure &<br/>Protocol Engineering"]

    BD <-->|"LP needs, flow partnerships,<br/>commercial feedback"| TR
    TR <-->|"Objectives, models,<br/>validation and monitoring"| AI
    BD <-->|"Onboarding and<br/>integration requirements"| PP
    TR <-->|"Strategy tools and<br/>policy visibility"| PP
    AI <-->|"Research tools and<br/>model interfaces"| PP
    IP -->|"Data and controlled execution"| TR
    IP -->|"Data pipelines and compute"| AI
    IP -->|"APIs, nodes and deployment"| PP

    L --- R["Shared governance across all departments<br/>Risk management • Security • Change control • Incident response"]
```

The chart describes functional accountability and collaboration. It does not determine equity ownership or assign individuals to roles.

## 1. Business Development & Partnerships

### Objective

Build durable relationships that attract and retain suitable liquidity and bring real user trading flow to AMM Markets pools.

### Responsibilities

- Communicate the product, operating model, and risks clearly to LPs; support onboarding and ongoing relationships.
- Develop relationships with DEX aggregators, wallets, and other trading entry points; coordinate integration opportunities.
- Understand why LPs join, stay, or leave, and translate feedback into actionable internal requirements.
- Identify institutional and customized-pool opportunities, including portfolio rebalancing and asset accumulation needs.
- Prepare external materials using validated capabilities and performance evidence.
- Coordinate commercial discussions and maintain ownership of partner relationships through implementation and follow-up.

### Deliverables and success measures

Qualified partnership pipelines, completed integrations, LP retention, sustained liquidity, and attributable real user trading flow. Evaluate the quality and persistence of relationships rather than contact counts or short-term TVL alone.

### Boundaries and collaboration

BD supplies market feedback and commercial priorities to Trading Research, and onboarding and integration requirements to Product Engineering. It does not independently commit to policy changes, unvalidated AI capabilities, or investment returns. Technical commitments require confirmation from the responsible engineering owner.

## 2. Trading Research & Pool Strategy

### Objective

Develop and operate evidence-based pool policies that improve LP fee outcomes and maintain competitive quotes within defined risk constraints.

### Responsibilities

- Select and evaluate trading pairs and pool configurations.
- Research baseline fees, directional fees, price bounds, and adaptive policy behavior across market regimes.
- Define strategy objectives, benchmarks, risk constraints, and acceptance criteria before testing.
- Analyze market-wide liquidity, trading flow quality, adverse selection, price behavior, and inventory implications.
- Manage the strategy lifecycle: research, backtesting, simulation, controlled rollout, monitoring, and retirement.
- Evaluate fee outcomes against comparable LP positions and pool alternatives, distinguishing fee performance from total investor P&L.
- Define the investment objectives and constraints of customized pools in collaboration with BD and the client.
- Own strategy decisions and review AI-generated recommendations before live use.

### Deliverables and success measures

Reproducible research, documented policies, benchmark comparisons, strategy monitoring, and risk reviews. Assess LP fee outcomes alongside quote competitiveness, execution availability, adverse selection, and policy-limit behavior.

### Boundaries and collaboration

Trading Research defines the financial problem and judges whether a strategy is suitable. AI Engineering develops and evaluates models against those requirements. Infrastructure Engineering provides reliable data and execution; Product Engineering provides the tools to inspect and manage strategies. Pool strategy management does not imply discretionary management of individual LP portfolios.

## 3. AI Engineering & Applied Research

### Objective

Build proprietary AI capabilities that improve research productivity, support algorithm management, and enable validated customization of pool strategies.

### Responsibilities

- Develop data features, training datasets, models, evaluation methods, and inference workflows.
- Support market-regime recognition, liquidity and trading-flow analysis, and investigation of strategy performance changes.
- Build research assistants and analytical tools that help test hypotheses and interpret results.
- Develop anomaly detection, model-drift monitoring, and policy-adjustment recommendations.
- Compare models with existing rules and simpler statistical baselines; establish measurable incremental value.
- Maintain model and dataset versioning, reproducibility, out-of-sample evaluation, and controls against data leakage.
- Support customized algorithmic pools by modeling agreed client objectives and constraints.
- Define model-specific monitoring, fallback behavior, and retirement criteria with the relevant strategy and infrastructure owners.

### Phased scope

1. **Research assistance:** Analyze data, identify patterns, and help validate hypotheses.
2. **Algorithm-management assistance:** Monitor live behavior and propose adjustments supported by testing.
3. **Customized pool support:** Help design and evaluate algorithms for specific investor objectives.

These phases describe the development direction, not a claim that all capabilities are already live.

### Deliverables and success measures

Versioned models, reproducible evaluations, analytical tools, and model-health reporting. Measure improvements over existing methods, research time saved, robustness, inference cost, and operational reliability—not model complexity alone.

### Boundaries and collaboration

Trading Research owns strategy objectives and risk acceptance; AI Engineering owns model quality and reliability. Initially, AI analyzes, recommends, and validates rather than independently changing live policies. Any later automated adjustment must remain within approved limits, with monitoring, pause controls, and rollback or fallback procedures. Infrastructure owns production hosting and execution safeguards; Product owns user-facing model interfaces.

## 4. Product & Platform Engineering

### Objective

Make AMM Markets capabilities understandable, accessible, and reliable for LPs, internal operators, and integration partners.

### Responsibilities

- Build and maintain the AMM Markets frontend and application backend.
- Own Portfolio / Liquidity Workstation experiences, market visibility, historical reporting, and research interfaces.
- Maintain wallet connectivity and transaction workflows, including increase, decrease, collect fees, and move range.
- Build Router quote interfaces and integration experiences in coordination with Protocol Engineering.
- Provide clear data freshness, transaction status, and error messaging.
- Turn research and AI capabilities into usable tools without exposing unnecessary implementation complexity.
- Maintain developer-facing application documentation and onboarding flows with BD and Protocol Engineering.
- Protect existing functionality through appropriate regression testing and controlled releases.

### Deliverables and success measures

Reliable user workflows, usable research and management tools, integration documentation, and tested releases. Track transaction-workflow correctness, data freshness, application latency, usability, and support issues.

### Boundaries and collaboration

Product Engineering owns the application experience and application-level APIs. Infrastructure owns shared data services, nodes, hosting, and production deployment controls. Protocol Engineering owns contract behavior and execution guarantees. Strategy calculations and AI outputs require sign-off from their respective owners before being represented as authoritative product features.

## 5. Infrastructure & Protocol Engineering

### Objective

Provide secure, reliable, and cost-effective data, compute, and execution foundations for the platform and its strategies.

### Responsibilities

**Infrastructure and data**

- Operate Ethereum and other supported-chain nodes, market-data connections, indexers, databases, and historical-data services.
- Maintain data pipelines, shared API services, servers, AI compute environments, backups, and recovery procedures.
- Monitor availability, data gaps, latency, resource consumption, and operating costs.

**Protocol and execution**

- Develop and maintain Hook and Router contracts, SDK execution components, and on-chain integrations.
- Operate policy execution services with approved permissions, parameter limits, and monitoring.
- Maintain transaction submission, gas-budget management, and execution-failure handling.
- Coordinate contract review, testing, deployment, and incident-response procedures.

**Security and operations**

- Manage access controls, secret and key handling, deployment permissions, service isolation, and audit logs.
- Maintain production change controls, service runbooks, incident escalation, and safe recovery or fallback paths.

### Deliverables and success measures

Reliable data and execution services, tested deployments, documented access controls, and recovery plans. Track uptime, data completeness and freshness, execution reliability, incident recovery, and infrastructure costs.

### Boundaries and collaboration

Infrastructure and Protocol Engineering implements approved policies and safeguards; it does not independently choose trading objectives. The department supports every other function. Infrastructure and protocol responsibilities may be held by different people as the team grows, even while remaining one functional department.

## Cross-functional ownership

Every cross-functional initiative should have one coordinating owner, with explicit contributions and approval responsibilities.

| Initiative | Coordinating owner | Main collaborators | Decision boundary |
|---|---|---|---|
| LP acquisition and retention | BD & Partnerships | Product; Trading Research | External claims must match validated product and strategy capabilities. |
| DEX aggregator or wallet integration | BD & Partnerships | Protocol; Product; Trading Research | Engineering confirms readiness; BD owns the relationship and follow-through. |
| New trading pair or pool policy | Trading Research & Pool Strategy | BD; AI; Protocol; Product | Strategy and risk criteria must be approved before deployment. |
| Proprietary model development | AI Engineering & Applied Research | Trading Research; Infrastructure | Model acceptance and live-strategy acceptance are separate decisions. |
| Customized algorithmic pool | Trading Research & Pool Strategy | BD; AI; Protocol; Product | Agree objectives, constraints, responsibilities, and feasibility before a launch commitment. |
| Platform feature or wallet workflow | Product & Platform Engineering | Protocol; Trading Research; BD | Preserve existing core operations and verify transaction correctness. |
| Production infrastructure or contract change | Infrastructure & Protocol Engineering | Affected functional owners | Technical validation and relevant functional approval are required. |
| Production incident | Designated incident lead | Affected owners; BD for external communication | Contain the issue, communicate facts, recover safely, and review causes. |

## Collaboration workflow

```mermaid
flowchart LR
    A["LP / partner feedback<br/>and operating data"] --> B["Define objective,<br/>owner and constraints"]
    B --> C["Research and<br/>AI evaluation"]
    C --> D["Engineering and<br/>integration testing"]
    D --> E["Approval and<br/>controlled rollout"]
    E --> F["Monitor outcomes,<br/>risk and reliability"]
    F --> A
```

### Weekly operating review

Review liquidity and LP retention, integration progress and real user flow, policy and model performance, and technical or security issues. Close with named owners and next actions.

### Research and release reviews

Record the objective, evidence, limitations, approval, and rollback or fallback plan for material changes. Separate proposal, review, and deployment responsibilities where practical, especially for contract permissions, capital-sensitive behavior, and major policy changes. Use an independent reviewer when the small team cannot provide sufficient separation internally.

### Quarterly planning

Review priorities, capacity, research progress, partner contributions, and infrastructure requirements. Adjust responsibilities as the team grows. Compensation and equity arrangements remain separate from this organizational document.

## Shared risk and security responsibilities

Risk and security are cross-functional responsibilities with named owners, not an unassigned extra task.

- **Strategy risk:** Trading Research owns policy constraints, benchmarks, and strategy acceptance.
- **Model risk:** AI Engineering owns model validation, drift detection, and documented limitations.
- **Application correctness:** Product Engineering owns user workflows, clear state presentation, and regression protection.
- **Protocol and operational security:** Infrastructure & Protocol Engineering owns permissions, execution controls, deployment safety, and recovery.
- **External communication:** BD owns accurate expectations and timely partner communication, supported by technical owners.
- **Escalation:** The Project Lead / Core Partners resolve cross-functional priorities and major exceptions, with input from the responsible risk and technical owners.

The initial structure is designed to remain lean while making accountability explicit. Departments collaborate closely, but commercial pressure, model output, or engineering convenience must not bypass agreed strategy and production controls.
