# A Virtual LP Portfolio Benchmark for Adaptive Pool Policy

We propose a **virtual benchmark portfolio** that answers a practical question: what fee income would the same hypothetical $10,000 LP position have earned in each pool? We place it on paper in an ADPP pool and a conventional fixed-fee pool over the same dates and ±5% price range. We then replay **each pool’s actual on-chain price path, swap by swap, using the trade sizes and directional LP fee rates observed at execution**. No capital is deployed.

The price path tells us when and where the virtual position was active. The volume traded and the LP fee charged on each in-range segment determine the fees available to share. The competing liquidity at that price determines how much fee income we attribute to the virtual position. Summing those amounts produces a simulated fee-income history for each pool. This first comparison treats the position as a marginal LP and scales the result to $10,000, an important assumption for shallow pools.

## Why use a virtual portfolio benchmark?

**HODL is a poor benchmark for evaluating ADPP because it changes two things at once.** Suppose an ETH/cbBTC LP buys ETH as it falls against cbBTC. A conventional fixed-fee LP in the same range would also buy ETH on the way down. A holder would buy none. If the ADPP position finishes behind HODL, how much of the shortfall came from the decision to make a market, and how much came from the pool policy? That comparison cannot tell us.

The comparison we want is the one an LP could actually use: **given the exposure I’ve chosen, what would ADPP have done for me compared with a fixed-fee pool?** We give both positions the same starting capital, range, entry and exit times, and liquidity-management decisions. During the sell-off, we can then see how much ETH each accumulated, at what prices, and for how much fee income. That matters whether the LP wants to build an ETH position, rebalance, or hedge elsewhere. HODL remains useful for the earlier decision of whether to provide liquidity at all.

**The sell-off is a useful test case.** Lower volume could mean the policy avoided trades whose fees barely compensated the LP for buying into a continuing decline. It could also mean the pool missed trades that would have paid attractive fees. A more informative chart would align both virtual positions on the same sell-off timeline and show cumulative LP fees, execution prices against a common external reference at the trade and at a fixed interval afterward, and the resulting ETH and cbBTC balances. This gives us evidence for interpreting the drop in volume while keeping the LP’s own strategy fixed.

**A pool-wide APR averages over other LPs’ range choices.** Suppose a pool holds $1 million throughout a day, $900,000 stays out of range, and the remaining $100,000 earns all $100 of that day’s LP swap fees. Dividing fees by total pool capital gives **1 basis point** for the day. The active capital earned **10 basis points** in aggregate. Both figures are valid, but neither tells us what our particular ±5% position earned. Its share depends on where trades occurred and how much competing liquidity was active at those prices.

Consider two pools with the same token pair, fee tier, and $1 million of capital. In one, LPs cluster around spot in a **±1% range**. In the other, they spread their capital across **±20%**. While price stays near the center, the narrow pool offers more depth per dollar there and may attract more routed volume. If price falls 3% and stays there, the original narrow positions stop earning fees while the wide positions can continue trading. A difference in the APRs displayed on Uniswap could therefore arise even with identical pool policies. It reflects, in part, the risk and range choices made by each pool’s LPs. Our ±5% virtual position holds the investor’s choice constant while preserving the actual competing liquidity it would have faced in each pool.

**Timing matters, too.** Uniswap describes the APR shown in its Token Details pool list as a one-day annualized figure. One busy day can dominate that number even if our position spent most of the week out of range. Uniswap Explore also lists rewards APR separately, so we keep incentives separate from swap fees. The virtual portfolio puts both pools on the same clock and counts only the fees attributable to our chosen range over that window. [Uniswap Token Details](https://support.uniswap.org/hc/en-us/articles/9818052307341-What-is-the-Token-Details-page) · [Uniswap Explore](https://support.uniswap.org/hc/en-us/articles/9818094509453-How-to-use-the-Uniswap-Explore-page)

## Defining the virtual portfolio

Take two ETH/cbBTC pools as an example. One uses ADPP, which can adjust directional fees and tradable price bounds as the market moves. The other charges a fixed swap fee. We choose the comparison pool and its fee tier before looking at the results, ideally on the same chain with the same tokens.

At entry, we take one external market price and give both positions the same **±5% LP range** around it. If ETH trades at 0.030 cbBTC, both positions cover approximately 0.0285–0.0315 cbBTC per ETH. We round outward to each pool’s permitted ticks and record the exact boundaries. Using the same external price matters if one pool is already trading away from the market at entry.

Both positions enter and exit together. In the first version, neither adds capital, rebalances, or reinvests fees. Each pool’s entry price determines the token amounts needed to supply its position, and we value both at the same external prices. We record any difference in starting token mix. The LP’s ±5% range stays fixed even when ADPP changes the narrower bounds within which its pool permits trading.

## Two ways to read the result

| Measure | Calculation | Question it answers |
|---|---|---|
| **Full-period LP fee return** | Dollar value of swap fees earned by the position ÷ initial $10,000 | How much fee income did my original capital earn over the entire holding period? |
| **LP fees per $10,000 of active capital per day** | Dollar fees ÷ active dollar-days × $10,000 | When my liquidity was in range, how productive was it? |
| **Time in range** | Time the position was active at the pool tick ÷ total holding time | How often did my position have the opportunity to earn fees? |

An *active dollar-day* means one dollar of LP principal in range for one day. For each interval, we value the position’s two token balances at common external prices, exclude accrued fees, and multiply by the time in days. A $10,000 position in range for 12 hours contributes roughly 5,000 active dollar-days. Time in range with no trades still counts, including time when an ADPP policy bound prevents further trading. A position that never enters range earns zero fees and has no meaningful per-active-day rate.

For example, suppose both positions hold roughly $10,000 of principal over a week. The ADPP position earns $40 across two active days. The fixed-fee position earns $70 across seven. ADPP earns **$20 versus $10 per $10,000 active-day**, yet the fixed-fee position delivers the higher full-period fee return, **70 versus 40 basis points**. I’d put full-period return first and use active-capital efficiency and time in range to explain it.

## How different liquidity distributions enter the calculation

We replay each pool’s own swaps, fee changes, and liquidity additions or removals in chain order. For each swap, we use the fee actually charged in that direction and the amount attributable to LPs. If the trade crosses a tick boundary, we split it into segments. Our virtual position participates only along the portion inside its range, and its fee allocation depends on how much other liquidity was active along that portion.

This captures a difference that pool-wide volume and TVL can hide. Two pools could generate identical total fees, yet pay a position very differently if competing liquidity is concentrated where most trades occur in one pool and spread over a wide range in the other. We accumulate fees in the tokens earned and convert them at a common external price when earned. Hook fees, protocol fees, donations, and incentives are excluded from LP swap income. Ending inventory, net position value, and gas can be reported separately to explain the LP’s broader outcome. The underlying fee-allocation mechanics are described in the [Uniswap v3 whitepaper](https://app.uniswap.org/whitepaper-v3.pdf) and the [Uniswap v4 position accounting implementation](https://github.com/Uniswap/v4-core/blob/main/src/libraries/Position.sol).

## What a historical replay can establish

The first result is a **marginal estimate**. We calculate what a very small position in the chosen range would have earned on the observed trades, then express that fee income at the standard $10,000 size. Alongside it, we show the share of active liquidity a real $10,000 position would have represented, especially at the prices where fees were earned.

This distinction matters most in shallow pools. If $10,000 would double the depth at the current price, adding it could change slippage, attract different routes, and alter the size of arbitrage trades. Scaling historical fees, or simply diluting them across the larger pool, cannot establish what that deposit would actually have earned. A second-stage simulation would add the full position and allow each pool to generate its own trades and price path. Similarly, comparisons across Ethereum and Base are useful for an LP choosing a venue, but chain-specific demand and execution costs limit how much of the difference we can attribute to ADPP.

## What would count as success?

For each matched window, I’d show **ADPP’s full-period LP fee return minus the fixed-fee pool’s return**, in basis points, alongside both pools’ active-capital efficiency and time in range. I’d also measure how long each pool takes to return within a pre-agreed tolerance of the external market after the same price move. Observation windows, tolerance, and recovery deadlines should be chosen in advance. Windows with incomplete data should be marked as such.

If the fixed-fee pool converges and ADPP remains pinned at a policy bound beyond that deadline, I’d record a convergence failure even if an earlier trade earned a high fee. The outcome worth demonstrating is **timely convergence and higher fee income for the same LP strategy**, repeated across a range of market conditions.
