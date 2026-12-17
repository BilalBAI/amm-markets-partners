# AMM Markets — Partner Brief / 合作伙伴提要

**Blockchain, the future of finance, and the opportunity for AMM Markets**  
**区块链、金融基础设施的未来，以及 AMM Markets 的机会**

For prospective partners without a blockchain background. / 面向非区块链背景的潜在合作伙伴。

[中文版](#中文) · [English version](#english) · [Sources / 参考资料](#sources)

<a id="中文"></a>
## 中文

### 1. 为什么金融基础设施值得重新构建？

现代金融的许多流程，继承了纸质凭证、人工确认和机构间逐层交接的历史。交易界面虽然已经高度电子化，底层仍经常是不同机构分别记账，再通过消息、对账和清算保持一致。

**“交易成交”不一定等于“资产完成交割”。** 例如，美国大多数证券交易在 2024 年从 T+2 缩短至 T+1，即成交后一个工作日完成结算。[1]

问题不是传统金融没有先进技术，而是系统之间仍有很多摩擦：

- **系统割裂：** 银行、券商、交易所和托管机构各有账本与接口。
- **接入成本高：** 新产品需要逐个协调机构、数据和结算关系。
- **跨境协作复杂：** 时区、营业时间、不同标准和多层中介增加成本。
- **创新受底层约束：** 前端更新很快，资金与资产的流转方式却难以同步改变。

净额结算和信用安排也有价值，因此升级不意味着所有交易都必须立即逐笔结算。机会在于减少不必要的摩擦，并提供更多执行方式。

### 2. 区块链改变了什么？

公共区块链可以理解为：**多个参与者能够共同验证、直接调用的资产账本和执行环境。**

| 特性 | 对金融的意义 |
|---|---|
| 开放接入 | 围绕共同标准开发产品，减少逐个机构接入的依赖 |
| 可编程 | 将交易条件、资产交换与执行规则写入智能合约 |
| 可组合 | 交易、借贷、支付和资产管理工具可以相互连接 |
| 全天候运行 | 支持跨时区、持续运行的全球市场 |
| 公开可验证 | 核验链上资产和交易记录，减少信息不对称 |
| 去中心化与抗审查能力 | 降低对单一运营方的依赖，提高网络韧性 |

例如，同一链上的资产交换可以设计成：**双方资产一起交割，否则整笔交易不成立。** 智能合约让这种条件执行成为基础能力。[2]

“无国界”指技术网络的全球可达性，并不消除监管、发行方限制或法律责任。不同网络的去中心化程度也不同。

### 3. 为什么 AI 时代更需要可编程金融？

AI 可以快速分析信息、提出决策，但要参与经济活动，还需要可操作的金融基础设施。

如果每项任务都需要跨越不兼容的系统、等待人工确认或营业时间，决策与执行之间就会出现瓶颈。

可编程资产网络提供了更统一的接口，让 AI 在授权范围内：

- 读取市场和资产状态；
- 执行交易及资金分配；
- 按预设条件控制操作；
- 留下可审计的执行记录。

**我们的判断是，AI 与可编程金融会相互促进。** AI 并非必须使用区块链，但区块链可能降低跨机构、跨应用执行的摩擦。权限、资金限额和人类监督仍然必要。

### 4. 这不只是加密行业内部的设想

国际清算银行已把代币化货币、存款、证券和共同可编程平台，作为下一代金融体系的重要研究方向。[3]

这不代表所有金融活动都会迁移到以太坊。更现实的前景是，公共链、机构网络和传统系统长期共存。

**随着更多资产进入可编程网络，它们需要可靠的流动性、定价和交易机制。**

### 5. 从资产上链，到形成市场：AMM 的作用

把资产放到区块链上，只解决了记录和转移的问题。要让这些资产真正成为可交易的市场，还需要回答：**谁来提供流动性？价格如何形成？交易如何完成？**

传统市场通常通过订单簿汇集买卖报价，由做市商和其他参与者提供流动性。在可编程的链上环境里，还可以采用另一种方式：**让投资者提供资产，由公开的数学规则组织流动性并执行兑换。** 这就是 AMM（Automated Market Maker，自动化做市商）。

其中有两类参与者：

- **LP（Liquidity Provider，流动性提供者）：** 提供资产供交易使用，并收取手续费。
- **Swapper（交易者）：** 与池子交换资产，并支付交易费用。

AMM 用数学曲线组织流动性，买卖沿着曲线推动价格变化。不同投资者提供的资金，可以共同形成一个持续运行的市场。

典型的固定费率 AMM 允许 LP 决定投入多少、在哪个价格区间提供流动性，但报价机制对市场变化的适应能力有限。**市场环境不断变化，固定收费方式未必始终适合。**

### 6. AMM Markets 在做什么？

我们基于 Uniswap v4，开发由 **ADPP（Adaptive Pool Policy Hook，自适应池子政策 Hook）** 管理的定制池子。Uniswap v4 的 hooks 和动态费率机制为这类扩展提供了基础。[4]

> 让流动性池根据市场环境调整交易条件，同时保留 LP 对自身投资决策的控制。

- **链下研究与决策：** 观察不同交易场所、其他池子和更广泛的市场数据，分析交易流与风险，制定政策。
- **链上规则执行：** 通过费率和 price bounds（价格边界），规定池子愿意以什么条件参与交易。

市场平静时，保持有竞争力的 baseline policy（基准政策）；市场显著变化时，由费率和价格边界共同约束交易条件。价格边界提供政策调整空间，也意味着部分交易可能无法执行，需要与报价竞争力一起权衡。

**我们主要优化 LP 手续费表现。** LP 自己决定仓位大小、入场时机、区间和对冲方式，表达各自的投资目标；团队改善这些资本参与交易时的政策。手续费表现与投资者整体净收益是不同的评价维度。

LP 控制自己的仓位，投入的流动性由协议合约持有，而不是由平台代为托管。

### 7. 长期机会

| 方向 | 我们希望建立的能力 |
|---|---|
| 更智能的流动性池 | 通过数据、研究和自适应政策改善报价与 LP 手续费表现 |
| 更广泛的交易接入 | 通过 Router、SDK、钱包与 DEX 聚合器合作，引入真实用户交易流 |
| 面向投资目标的定制池子 | 围绕资产累积、分阶段卖出、组合再平衡等目标，设计专门的算法与政策 |

我们已经围绕 ADPP 池子、平台和 Router 开展建设；自有 AI 模型和更广泛的客户定制能力属于进一步发展方向，并非全部已经上线。未来由 AI 辅助分析与算法设计，并由专业人员监督。

竞争力需要来自**可验证的研究、数据质量、执行可靠性，以及 LP 和交易渠道关系的持续积累**。更多流动性不会自动产生更多收入，关键是连接资金、合适的报价和真实交易需求。

### 8. 非区块链背景的伙伴如何参与？

- **AI 与数据：** 模型训练、市场分析、异常检测和算法评估。
- **工程与基础设施：** 数据管道、实时服务、可靠系统和安全。
- **商业合作：** 理解 LP 需求、建立渠道、推动集成并形成反馈。

区块链提供了新的执行环境，研究、工程、风险管理和商业合作的基本功依然重要。发展过程也必须解决合约安全、交易流获取、执行成本与合规等现实问题。

> 我们看好金融资产变得开放、可编程之后，对新一代市场基础设施的需求。AMM Markets 从流动性和交易机制切入，把研究、算法和工程结合起来。我们希望找到愿意一起验证这个机会，并把它做成可靠产品的伙伴。

---

<a id="english"></a>
## English

### 1. Why rethink financial infrastructure?

Many financial workflows evolved from paper certificates, manual confirmations, and sequential handoffs between institutions. Trading interfaces are now highly electronic, but the underlying system often still consists of separate institutional ledgers connected through messages, reconciliation, and clearing.

**A completed trade is not necessarily a settled transfer of assets.** In 2024, most US securities transactions moved from T+2 to T+1 settlement: one business day after the trade.[1]

The issue is not a lack of sophisticated technology. It is the friction between systems:

- **Fragmentation:** Banks, brokers, exchanges, and custodians maintain separate ledgers and interfaces.
- **Expensive integration:** New products require coordination across institutions, data providers, and settlement arrangements.
- **Cross-border complexity:** Time zones, operating hours, differing standards, and multiple intermediaries add cost.
- **Constraints on innovation:** Interfaces evolve quickly; the underlying movement of money and assets is harder to change.

Netting and credit arrangements also provide value. Modernization does not require every transaction to settle immediately and individually. The opportunity is to remove unnecessary friction and offer more execution choices.

### 2. What does blockchain change?

A public blockchain can be understood as **a shared asset ledger and execution environment that multiple participants can independently verify and directly access.**

| Property | Financial relevance |
|---|---|
| Open access | Build around common standards with less dependence on separate institutional integrations |
| Programmability | Encode transaction conditions, asset exchanges, and execution rules in smart contracts |
| Composability | Connect trading, lending, payments, and asset-management tools |
| Continuous operation | Support global markets across time zones |
| Public verifiability | Verify on-chain assets and transactions, reducing information asymmetry |
| Decentralization and censorship resistance | Reduce dependence on a single operator and improve network resilience |

For example, an exchange of assets on the same chain can be structured so that **both sides settle together, or the entire transaction fails.** Smart contracts make this conditional execution a basic building block.[2]

“Borderless” describes technical reach, not exemption from regulation, issuer restrictions, or legal obligations. The degree of decentralization varies across networks.

### 3. Why does this matter in the AI era?

AI can analyze information and propose decisions quickly. To participate in economic activity, it also needs financial infrastructure it can operate.

Incompatible systems, manual approvals, and operating-hour restrictions can create a bottleneck between decision-making and execution.

Programmable asset networks offer more consistent interfaces through which AI can, within authorized limits:

- Read market and asset states;
- Execute transactions and allocate funds;
- Apply predefined operating conditions;
- Leave auditable execution records.

**Our thesis is that AI and programmable finance can reinforce each other.** AI does not require blockchain, but blockchain may reduce friction in execution across institutions and applications. Permissions, capital limits, and human oversight remain essential.

### 4. This extends beyond the crypto industry

The Bank for International Settlements has identified tokenized money, deposits, securities, and shared programmable platforms as important directions for the next-generation financial system.[3]

This does not mean all financial activity will move to Ethereum. Public blockchains, institutional networks, and traditional systems are more likely to coexist.

**As more assets enter programmable networks, they need reliable liquidity, pricing, and trading mechanisms.**

### 5. From On-Chain Assets to Functioning Markets: The Role of AMMs

Putting assets on a blockchain addresses how they are recorded and transferred. To create functioning markets for those assets, we still need to answer: **Who provides liquidity? How are prices formed? How are trades executed?**

Traditional markets typically use order books to bring together buy and sell quotes, with market makers and other participants supplying liquidity. In a programmable on-chain environment, another approach is possible: **investors supply assets, while transparent mathematical rules organize liquidity and execute exchanges.** This is an Automated Market Maker (AMM).

There are two main types of participants:

- **Liquidity providers (LPs)** supply assets for trading and earn fees.
- **Swappers** exchange assets with the pool and pay transaction fees.

An AMM organizes liquidity along a mathematical curve. Trades move the price along that curve, allowing capital from different investors to form a continuously operating market.

In a typical fixed-fee AMM, LPs choose how much capital to provide and the price range in which it is available. However, the quoting mechanism has limited ability to adapt to changing conditions. **A fixed fee is not necessarily suitable for every market environment.**

### 6. What is AMM Markets building?

We build customized pools on Uniswap v4 using **ADPP — the Adaptive Pool Policy Hook**. Uniswap v4's hooks and dynamic-fee mechanisms provide the foundation for these extensions.[4]

> Let liquidity pools adapt their trading conditions to the market while preserving LP control over their own investment decisions.

- **Off-chain research and decisions:** Analyze multiple trading venues, other pools, and broader market data to understand trading flow and risk and determine policies.
- **On-chain enforcement:** Use fees and price bounds to define the conditions under which the pool is willing to trade.

In calmer markets, the aim is to maintain a competitive baseline policy. During significant moves, fees and price bounds jointly constrain trading conditions. Bounds create room for policy adjustment, but may also prevent some trades from executing—a trade-off to assess alongside quote competitiveness.

**Our primary optimization focus is LP fee performance.** LPs choose their position size, entry timing, range, and hedging to express their own objectives; we improve the policies under which that capital participates in trading. Fee performance and an investor's overall net return are distinct measures.

LPs retain control of their positions. Deposited liquidity is held in protocol contracts rather than in platform custody.

### 7. The longer-term opportunity

| Direction | Capability we aim to build |
|---|---|
| More intelligent liquidity pools | Improve quoting and LP fee outcomes through data, research, and adaptive policies |
| Broader trading access | Connect real user flow through the Router, SDK, wallets, and DEX aggregator partnerships |
| Objective-specific pools | Design algorithms and policies for asset accumulation, staged selling, portfolio rebalancing, and other investor objectives |

Work is already underway around ADPP pools, the platform, and the Router. Proprietary AI models and broader client customization are development directions, not capabilities we claim are all live today. The aim is to use AI-assisted analysis and algorithm design under professional supervision.

Our competitive advantage must come from **validated research, data quality, reliable execution, and sustained relationships with LPs and trading channels**. More liquidity does not automatically create more income. The challenge is to connect capital, suitable quotes, and real trading demand.

### 8. How can partners without blockchain backgrounds contribute?

- **AI and data:** Model training, market analysis, anomaly detection, and algorithm evaluation.
- **Engineering and infrastructure:** Data pipelines, real-time services, reliable systems, and security.
- **Business development:** Understanding LP needs, building channels, coordinating integrations, and bringing feedback into the team.

Blockchain provides a new execution environment. The fundamentals of research, engineering, risk management, and commercial relationships remain important. Contract security, access to trading flow, execution costs, and compliance are practical challenges that must be addressed.

> We see an opportunity in the demand for new market infrastructure as financial assets become more open and programmable. AMM Markets starts with liquidity and trading mechanisms, combining research, algorithms, and engineering. We are looking for partners who want to validate that opportunity with us and turn it into a reliable product.

---

<a id="sources"></a>
## Sources / 参考资料

1. [SEC — Shortening the Securities Transaction Settlement Cycle](https://www.sec.gov/exams/educationhelpguidesfaqs/t1-faq)
2. [Ethereum — Introduction to Smart Contracts](https://ethereum.org/smart-contracts/)
3. [BIS — The Next-Generation Monetary and Financial System](https://www.bis.org/publications/aer-2025/next-generation-monetary-financial-system)
4. [Uniswap — v4 Protocol Overview](https://developers.uniswap.org/docs/protocols/v4/overview)

## Explore / 进一步了解

- [AMM Markets](https://amm.markets)
- [Learning resources / 系列课程](https://amm.markets/learn)
- [Our organizational structure / 组织架构](AMM-Markets-Organizational-Structure.md)
