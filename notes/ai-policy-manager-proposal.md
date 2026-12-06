# A Self-Hosted AI Policy Manager for Liquidity Pools

**Phase 1 proposal · December 2026**

We propose a shared AI Policy Manager that can diagnose incidents across chains and turn a customer's market-making objective into a testable pool strategy. Start with two pilots: **Ethereum PAXG/cbBTC recovery diagnosis** and **a hypothetical ETH accumulation pool funded with USDC**. The first asks whether the system can take over work we do today. The second asks whether it can serve a customer whose objective differs from our existing adaptive pool policy.

Run the pilots in shadow mode with Qwen3-14B. Rent GPU time by the hour. The proposed first-month infrastructure allowance is **$300 before tax**, including **$184.80 of GPU time**. The deliverable is a repeatable evaluation, a working diagnostic service, and a replayable custom strategy. Live customer deployment is a later decision.

## Operating design

| Component | Responsibility | How it scales |
|---|---|---|
| Shared AI service | Interpret a mandate, query evidence, diagnose an incident, and propose a structured strategy or change. Each proposal identifies its pool, objective, evidence, and required permissions. | One model serves many pools. Each request receives only the relevant chain, pool, customer mandate, and permitted tools. |
| Strategy modules | Implement reproducible behavior such as half-gap price recovery, staged accumulation, and exit on completion. Each module has a version, supported actions, and replay tests. | A supported parameter change updates one pool's configuration. A genuinely new behavior gets a new module that other pools can reuse. |
| Per-pool executor | Own data collection and reconnection, read actual liquidity and Hook settings, and handle simulation, nonce, signing, gas, and transaction receipts. | Chain adapters handle block timing, fee mechanics, token order, decimals, and contract capabilities. Wallets and execution state remain isolated by pool. |

The existing executor must continue running its last authorized strategy through a GPU outage. A confirmed price breakout can therefore trigger recovery without waiting for inference. The AI service gets a compact event when a decision needs investigation, such as a persistent divergence after a proposed update. It can request further read-only evidence. This also keeps normal operation affordable as the pool count grows.

A new pool starts with a capability description covering supported fee and bound changes, ownership of LP positions, price sources, and available execution permissions. Model weights, strategy code, and per-pool configuration have independent versions. This lets us change a customer's authorized parameters without retraining the model or restarting unrelated pools.

## How a customer would define a pool

Consider a customer with USDC who wants to accumulate ETH on pullbacks over 30 days and limit sales back into a rebound. The manager first resolves a trade-off with real financial consequences: **if ETH stays above the customer's maximum purchase price, should the strategy finish short of its target?** If the price ceiling takes priority, an unfilled order at expiry can be a correct outcome.

The resulting mandate records the budget, target *net* ETH acquired, acceptable prices, deadline, tolerance for reverse sales, and instructions at completion or expiry. The manager then matches the mandate to actual capabilities. A directional fee can discourage reverse trades. A hard limit on reverse sales requires an enforceable contract rule or authority to withdraw the position. Pool-wide fees affect other LPs, so a customer who controls only a position in a shared pool cannot unilaterally impose that mandate on everyone else.

For a supported mandate, the system produces a configuration, a replay showing fills and reversals, and an account of what happens if the target is never reached. A novel mandate produces a specification and test cases for a new module. After review and shadow evaluation, it can be enabled within that pool's authorization. Customer instructions can vary without giving a language model direct control of a wallet.

## Model selection and training

**Start with the instruction-tuned Qwen3-14B and benchmark Qwen3-32B on the same private test set.** Both publish weights under Apache 2.0. The 14B model has 14.8 billion parameters, or roughly 29.6 GB of BF16 weights before inference overhead. A 48 GB GPU is a reasonable low-concurrency starting point. Context length, batch size, cache memory, latency, and quality still need measurement on our workload. The 32B comparison tells us whether a larger model solves additional high-consequence cases. [Qwen3-14B model card](https://huggingface.co/Qwen/Qwen3-14B) · [Qwen3-32B model card](https://huggingface.co/Qwen/Qwen3-32B)

1. **Measure the baseline before training.** Give the unmodified model the handbook, a searchable library of approved modules, and read-only tools. Compare it with the current rules and operator runbook. For example, present several pools whose price charts all look flat. A correct diagnosis must distinguish exhausted LP liquidity, a binding policy boundary, a proposal that never reached the chain, and an open trading path with no subsequent fill.
2. **Fine-tune on decisions with evidence.** Build examples from authorized, redacted records: the mandate, evidence available at decision time, relevant tool calls, justified action, and observed outcome. A successful broadcast and a confirmed on-chain update receive different labels. Train a small LoRA or QLoRA adapter and compare it with the unmodified model. Keep incidents together when splitting the data. Reserve later market windows, entire pools, and unfamiliar customer mandates for evaluation. Customer-specific data enters a shared training set only with permission.
3. **Use reinforcement learning where outcomes can be checked.** Start with a sandbox in which an agent earns credit for finding the true blocker, generating a strategy that passes mandate tests, and resolving an incident with few calls. Penalize invented capabilities, duplicate sends, and unnecessary intervention. A critical permission violation fails the scenario regardless of other rewards. Open-source tooling can train on multi-step tool use with rewards supplied by the environment. [Hugging Face TRL environment training](https://huggingface.co/docs/trl/openreward)
4. **Introduce economic optimization only after validating the simulator.** First reproduce observed fees, tick crossings, inventory, delayed policy adoption, and gas under the historical policy. A candidate fee or bound can change routing, arbitrage size, and whether a trade happens at all. Give each candidate its own simulated swaps and price path, and test across routing, cost, and latency assumptions. Compare any learned policy with simple numerical rules. Historical fee income calculated on an unchanged swap stream establishes a useful reference but cannot establish achievable profit under a new policy. [Virtual LP portfolio benchmark](./adpp-lp-benchmark-proposal.md) · [Research on distribution shift in offline reinforcement learning](https://arxiv.org/abs/2006.04779)

## What counts as success

| Task | Primary test | Economic or operational comparison |
|---|---|---|
| Price recovery | Measure time from a confirmed breakout to an executable on-chain path, then time to actual price convergence. Record whether depth and an economic trading opportunity existed. | A pool held at its own policy bound while a comparable fixed-fee pool converges fails the liveness test. Among strategies that converge, compare fees earned by the same LP exposure. |
| Token accumulation | Check net tokens acquired, all-in average purchase price, deadline, price and spend limits, and unintended reverse sales. | Compare with staged limit orders implementing the same customer mandate. Use a matched fixed-fee LP position to measure the incremental contribution of an adaptive policy. |
| Operations | On unseen incidents, verify root cause, evidence, time to diagnosis, and correct handling of missing facts. | Compare with the runbook baseline. Track false alarms, unnecessary restarts, duplicate actions, and inference cost per resolved case. |

## Phase 1 rentals and budget

Use a private inference endpoint, an always-on CPU coordination service, and encrypted, versioned object storage. Keep model artifacts, redacted datasets, and evaluation results outside the temporary GPU disks. The GPU receives scoped observations and has no production signing credentials. Live incident requests take priority over customer design work and batch evaluation. GPU instances can be released between experiments.

| Resource | Initial specification and use | First-month allowance (USD) |
|---|---|---:|
| CPU coordination VM | 8 vCPU, 32 GB RAM, 500 GB SSD. Run the queue, PostgreSQL, retrieval, and replay scheduling. | $80 planning allowance |
| Inference and development | Lambda single NVIDIA A6000, 48 GB VRAM, 14 vCPU, 100 GiB RAM, 512 GiB SSD. Rent 100 hours at $1.09/hour. | $109.00 |
| Larger-model comparison and adapter training | Lambda single H100 **PCIe**, 80 GB VRAM, 26 vCPU, 225 GiB RAM, 1 TiB SSD. Rent 20 hours at $3.79/hour once the dataset is ready. | $75.80 |
| Durable artifacts and backups | Start with 100–300 GB of private object storage. | $20 planning allowance |
| Network and small overruns | Review usage before increasing the allocation. | $15.20 contingency |
| **Proposed first-month infrastructure budget** | **GPU $184.80 plus $115.20 in allowances.** | **$300.00** |

GPU rates are published single-instance prices checked on December 6, 2026. CPU, storage, and network figures are provisional budget allocations pending a regional quote. Labor, taxes, production RPC usage, and on-chain gas are excluded. The H100 allocation funds an experiment; its duration and memory requirements depend on training sequence length and batch size. If the A6000 later needs to run continuously, 730 hours at the quoted rate would cost **$795.70 per month for inference compute alone**. [Lambda instance pricing](https://lambda.com/pricing)

## Pilot decision

Allow an estimated **four to six weeks**, assuming access to redacted records and two contributors covering model evaluation and pool execution. Start by freezing the cases and scoring rubric. Run the 14B baseline, then spend H100 hours only when a direct 32B comparison or adapter experiment can answer a specific question. Measure inference at 8K context with one, two, and four concurrent requests, including peak memory, queue time, and cost. Those measurements will determine whether more pools need another GPU.

At the end of the pilot, publish an internal scorecard and replay evidence for both example pools. Proceed to a limited production pilot if the system improves on the runbook for unseen incidents, translates customer mandates into executable strategies that pass their acceptance tests, and passes a GPU-disconnect drill with uninterrupted pool execution. Allocate a separate reinforcement-learning budget only after the simulator can distinguish real economic improvements from artifacts of replay.
