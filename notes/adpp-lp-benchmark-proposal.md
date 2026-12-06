# A Virtual LP Portfolio Benchmark for Comparing Uniswap Pools

We propose a **virtual benchmark portfolio** that answers a practical question: what fee income would the same hypothetical $10,000 LP position have earned in each pool? We place it on paper in an ADPP pool and a conventional fixed-fee pool over the same dates and a fixed ±10% LP range. We then replay **each pool’s actual on-chain price path, swap by swap, using the trade sizes and directional LP fee rates observed at execution**. No capital is deployed.

The price path tells us when and where the virtual position was active. The volume traded and the LP fee charged on each in-range segment determine the fees available to share. The competing liquidity at that price determines how much fee income we attribute to the virtual position. Summing those amounts produces a simulated fee-income history for each pool. This first comparison treats the position as a marginal LP and scales the result to $10,000, an important assumption for shallow pools.

## Why use a virtual portfolio benchmark?

**The right benchmark depends on what the LP set out to do.** Consider an LP who holds ETH and has already decided to sell it gradually for USDC as the price rises through a chosen range. If ETH rallies another 20% after the sale, holding ETH may leave them wealthier. Even a ladder of limit orders filled at exactly the intended prices would have given up that upside. HODL measures the opportunity cost of the decision to sell. It tells the LP little about how well the pool executed that decision.

To evaluate the LP strategy, compare it with another way to carry out the same plan, such as those staged limit orders. To evaluate **what ADPP adds**, compare the same LP position in a conventional fixed-fee pool. Match the starting capital, range, timing, and rules for managing or withdrawing the position. Then ask: how much of the intended sale did each pool complete, at what average price, and how much did the LP receive after fees earned and costs paid? A higher fee per trade is of limited value if much of the intended sale never happens. Net P&L and performance versus holding are still worth reporting separately.

**A pool-wide APR averages over other LPs’ range choices.** Suppose a pool holds $1 million throughout a day, $900,000 stays out of range, and the remaining $100,000 earns all $100 of that day’s LP swap fees. Dividing fees by total pool capital gives **1 basis point** for the day. The active capital earned **10 basis points** in aggregate. Across pools, the same fee-return calculation can rank one pool above another simply because more of its LP capital happened to be in range where trades took place. To compare pools on equal terms, we give the virtual LP the same range in each pool and measure its fee income over the same period.

Consider two pools with the same token pair, fee tier, and $1 million of LP capital each. LPs in one pool choose a **±20% range** around the opening price, and LPs in the other choose **±10%**. Over the week, prices fluctuate within 5% of that opening price in either direction, so both sets of positions stay in range throughout. The ±10% pool concentrates the same capital into a narrower band and offers more depth at the prices where trading occurs. A trade of a given size therefore moves its price less, which may lead routers to send it more volume. If that pool earns more fees and shows a higher APR, the difference can arise from the ranges its LPs chose even though the two pools use identical fee policies. A virtual LP with the same capital and range in both pools gives us a common basis for comparison.

**Timing matters, too.** Uniswap describes the APR shown in its Token Details pool list as a one-day annualized figure. One busy day can dominate that number even if our position spent most of the week out of range. Uniswap Explore also lists rewards APR separately, so we keep incentives separate from swap fees. The virtual portfolio puts both pools on the same clock and counts only the fees attributable to our chosen range over that window. [Uniswap Token Details](https://support.uniswap.org/hc/en-us/articles/9818052307341-What-is-the-Token-Details-page) · [Uniswap Explore](https://support.uniswap.org/hc/en-us/articles/9818094509453-How-to-use-the-Uniswap-Explore-page)

## Defining the virtual portfolio

Take two ETH/cbBTC pools as an example. One uses ADPP, which can adjust directional fees and tradable price bounds as the market moves. The other charges a fixed swap fee. We choose the comparison pool and its fee tier before looking at the results, ideally on the same chain with the same tokens.

At entry, we take one external market price and give both positions the same **±10% LP range** around it. If ETH trades at 0.030 cbBTC, both positions cover approximately 0.027–0.033 cbBTC per ETH. We round outward to each pool’s permitted ticks and record the exact boundaries. Using the same external price matters if one pool is already trading away from the market at entry.

Both positions enter and exit together. In the first version, neither adds capital, rebalances, or reinvests fees. Each pool’s entry price determines the token amounts needed to supply its position, and we value both at the same external prices. We record any difference in starting token mix. The LP’s ±10% range is fixed until the scheduled exit. ADPP can update the pool’s permitted trading bounds during that time.

### When the pool price leaves the LP range and returns

Follow each pool’s on-chain swaps through the original ticks. For illustration, take 0.033 cbBTC per ETH as the upper tick price after rounding.

| On-chain price path | Fees credited to the virtual LP |
|---|---|
| A swap moves the price from 0.0328 to 0.0332. | Credit the position’s share of LP fees on the swap input consumed from 0.0328 up to 0.033. The remaining leg earns the position zero. Above the upper bound its principal is entirely cbBTC. |
| The pool trades above 0.033 for two days. | Carry forward all fees already earned. Trades wholly outside the range add zero fees. Both days remain in the full holding period and contribute zero active dollar-days. |
| A swap takes the price from 0.0332 back to 0.0329. | Credit fees again on the part from 0.033 down to 0.0329. The same position resumes earning automatically, with its original ticks, liquidity, and cumulative fee balance. |

The same rule applies at the lower boundary, below which principal is entirely ETH. Crossing either boundary never triggers a withdrawal, a new deposit, or recentering. The full-period return uses the original $10,000 and runs through the scheduled exit, even if the position never re-enters.

**An ADPP policy bound can bind while the LP is still in range.** Suppose the pool is pinned at a policy ceiling of 0.032, inside the LP’s 0.027–0.033 range, while the external reference rises to 0.034. The on-chain tick still makes the LP active. If no swaps execute for an hour, that hour adds active dollar-time and earns zero fees. Track the gap to the external reference and its duration separately to assess convergence. An external price crossing alone neither takes the LP out of range nor credits a fee.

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
