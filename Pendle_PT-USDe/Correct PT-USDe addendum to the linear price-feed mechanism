# PT-USDe Relisting Risk Assessment Addendum

## Contents

- [Foreward](#foreward)
- [Executive Summary](#executive-summary)
- [The Collateral and Ethena's Rate Support](#the-collateral-and-ethenas-rate-support)
  - [Underlying Change: Plain USDe versus Staked USDe](#underlying-change-plain-usde-versus-staked-usde)
  - [Rate Support through Ethena Limit Orders](#rate-support-through-ethena-limit-orders)
- [Oracle Calibration and Collateral Pricing](#oracle-calibration-and-collateral-pricing)
  - [Oracle Discount Rate Considerations](#oracle-discount-rate-considerations)
  - [Collateral Pricing and Effective LTV](#collateral-pricing-and-effective-ltv)
- [Safeguards and Failure Modes](#safeguards-and-failure-modes)
  - [Counterparty Reliance and Collateral-Factor Selection](#counterparty-reliance-and-collateral-factor-selection)
  - [Price Feed and Feed Switch](#price-feed-and-feed-switch)
  - [Liquidation Path](#liquidation-path)
- [Market Timing and Launch Liquidity](#market-timing-and-launch-liquidity)
  - [Current Market State](#current-market-state)
  - [Liquidity Dynamics at Launch](#liquidity-dynamics-at-launch)
- [Parameter Recommendations](#parameter-recommendations)

---

## Foreward

This addendum evaluates relisting Pendle Principal Tokens on plain USDe across four 2027 maturities. The RWG's role here is evaluative: to identify the risks these markets carry and recommend the safeguard parameters that contain them, not to advocate for the listing. The recommendations that follow should be read with one assumption made explicit up front, because much of the assessment rests on it.

The support that makes these markets work is a trust arrangement with Ethena, not a set of smart-contract guarantees. Ethena rests the limit orders on Pendle that fix each maturity's entry rate, cap the exit yield at 10%, and supply the liquidation-side depth, and those orders are discretionary off-chain commitments that Ethena, through its operator Merkl, can change, resize, or withdraw at any time. Three load-bearing assumptions in particular are Ethena's to honor rather than the protocol's to enforce: that the entry rate holds, that the exit yield stays at or below the 10% the oracle is set to, and that the exit order is kept sized to the Principal Tokens in circulation as borrowing grows. Where the assessment concludes a market is solvent by construction, it is a construction that depends on Ethena maintaining these orders.

What is not a matter of trust is the floor beneath all of it. At maturity each Principal Token redeems for one USDe regardless of the secondary market in between, so par redemption bounds ultimate loss independently of anything Ethena does, and the oracle, FeedSwitch, and liquidation framework that sit on top are FiRM's own, carried forward from the earlier PT markets and observed through live stress. The parameters recommended here are set conservatively against the trust dependency rather than on the assumption it always holds, and the sections that follow set out where that dependency bites, how it is monitored, and what the markets fall back on if it lifts.

## Executive Summary

This addendum evaluates relisting Pendle Principal Tokens for plain USDe (PT-USDe) on FiRM across multiple maturities, building on the risk framework established in our [PT-sUSDe-31JUL25 risk assessment](https://docs.google.com/document/d/11zLDGM7x41j0XT8muL9VYxUaHQiDZ0K7TBVzxR0E9YM/edit?usp=sharing) and the parameter modeling first produced by [BA Labs for Aave DAO](https://docs.google.com/spreadsheets/d/1ZVApnqKIAOzMYUbxdnNOxzLiiIfweKk8l5WBrlWQjYk/edit?usp=sharing). The primary considerations and changes from this past work are the following:

1. A change in underlying from staked USDe to plain USDe and the collateral-safety improvement that follows.
2. The two-sided limit-order structure Ethena rests on Pendle for each maturity, a Principal Token sell order that fixes the entry rate and a yield-token sell order rested at a higher implied yield that defines the exit, and what the spread between the two implies for how the markets are sized and how many maturities to list.
3. The recalibration of the oracle discount rate, which is now set directly to the yield-token implied yield that governs the exit rather than to the Principal Token entry yield.
4. The liquidation path, which for plain USDe runs through selling a seized Principal Token, which Pendle automatically matches against Ethena's resting yield-token sell order and settles into USDe at par, and the dependency that creates on the implied yield at which Ethena rests those yield-token orders and on how that order is sized.
5. The launch posture appropriate to markets that begin with thin secondary liquidity.

The oracle, FeedSwitch, and liquidation framework are carried forward from the prior markets and were observed through live stress, so this addendum concentrates on what differs for the plain USDe underlying rather than restating settled work. The RWG recommends listing all four 2027 maturities at launch under a single cumulative supply ceiling of 100 million DOLA, 25 million per market, at a flat 92% collateral factor and a 4% liquidation incentive, with the oracle discount rate set to the yield-token implied yield Ethena rests, a maximum of 10% uniform across the four at launch. Because the collateral is valued at the price at which it can be exited rather than the price at which it is entered, solvency on liquidation is a structural consequence of the pricing rather than something preserved through a separate liquidator margin, and the discount the oracle carries is itself the safety margin.

This relisting also sits against a clear governance signal on USDe exposure. When the RWG brought forward the [sUSDe Market Consolidation and First Collateral Factor Reduction](https://forum.inverse.finance/t/susde-market-consolidation-and-first-collateral-factor-reduction/661) proposal in May 2026 to begin trimming DOLA's USDe exposure, the DAO declined to adopt it and elected to maintain that exposure rather than wind it down. That stance is the relevant backdrop to adding new USDe-family markets, and it is why these PT markets are assessed under a single cumulative USDe exposure ceiling alongside the existing sUSDe and DOLA-sUSDe LP markets rather than as isolated additions.

## The Collateral and Ethena's Rate Support

### Underlying Change: Plain USDe versus Staked USDe

The defining difference from prior FiRM-listed Principal Token markets is the underlying. Those markets sat on staked USDe, so a liquidator's ultimate path to the backing ran through the sUSDe staking cooldown and its unstaking queue. Plain USDe removes that layer. It redeems directly through Ethena's whitelisted KYC arbitrageurs, who mint and redeem at or near par against the backing basis, and it trades with deeper and more continuous CEX liquidity than sUSDe. A seized PT-USDe position therefore has two routes back to value, direct redemption of the underlying and exchange sale, in addition to the Principal Token's own hold-to-maturity redemption, where a seized PT-sUSDe position had a liquidity profile constrained by the staking mechanics. These properties make plain USDe a stronger collateral than its staked counterpart.

### Rate Support through Ethena Limit Orders

A second difference from the earlier Principal Token markets, and the one that most shapes how these markets should be sized, is that Ethena mints and holds the entire Principal Token and yield-token supply for each maturity and is the only party permissioned to mint it, so each market is a controlled environment rather than an open one. Ethena sells the Principal Token through a resting limit order at the agreed implied yield, which fixes the rate a buyer locks and the price they pay, and it rests a second limit order on the yield-token side at a higher implied yield, which sets the price at which a holder leaves the position before maturity, since Pendle matches a Principal Token sale against that resting yield-token order and pays the seller USDe directly. A position is therefore entered at a low rate and a high price and exited at a high rate and a low price, and the spread between the two is the cost of leaving before maturity. Early exits burn Principal and yield tokens that only Ethena can remint, which leaves a smaller and more predictable float as a maturity runs off.

The motivation is duration matching on Ethena's side. Ethena carries standing demand to lend at long durations against ETH and BTC collateral but has historically been unable to act on much of it, because its own funding is short-dated and variable and taking long-dated lending exposure against it would introduce a duration mismatch. Fixing a Principal Token yield for a defined maturity lets Ethena lock a fixed-term borrowing cost for a small and deliberately bounded part of its book, which matches the duration of that lending demand. For a FiRM borrower the same mechanism reads as a fixed yield to maturity on the collateral paired with FiRM's own fixed DBR borrowing cost, so the position is a clean fixed-against-fixed carry.

The arrangement is a strength for the oracle calibration and a defined watch item for the solvency path. On the calibration side, the yield-token order anchors the implied yield the discount rate is benchmarked against, so the exit rate the oracle prices to rests on a rate Ethena is actively holding in place rather than on a reading that can drift between proposal and deployment. On the solvency side, the exit liquidity is Ethena honoring its own limit orders rather than a protocol-enforced floor, so it can be withdrawn if Ethena's strategy changes, and the relevant questions for FiRM are whether the arrangement holds and whether the exit order stays sized to what is outstanding. That reliance is tempered by Ethena already owning the yield-token inventory the orders represent, by the orders being a small part of its book, and by the spread giving Ethena a standing reason to support the exit, and it is further tempered by the controlled nature of the supply, where the float shrinks and stays predictable as early exits burn tokens that only Ethena can remint. None of this reaches the maturity backstop, since at expiry the Principal Token redeems for USDe one-for-one regardless of what the secondary yield has done, so the arrangement affects entry and exit pricing and the review discipline, not the par-redemption floor that ultimately bounds loss.

## Oracle Calibration and Collateral Pricing

### Oracle Discount Rate Considerations

Ahead of this relisting the RWG completed a landscape review of how the industry prices Pendle Principal Tokens as lending collateral, updating the survey we last ran in early 2025. Its conclusion is that the Discount to NAV family we adopted then remains the industry baseline and requires no new invention, with the frontier having moved to risk-oracle-managed dynamic parameterization at venues such as Aave rather than to any replacement of deterministic pricing. The two large stress events since our last listing, the October 2025 liquidation cascade and the August 2026 PT-reUSD manipulation incident, produced a consistent lesson: deterministic pricing for solvency accounting, with market awareness delivered through parameters and concentration safeguards rather than through the price feed itself. That outcome grounds the feed design and the concentration guardrail set out below, and it reframes the live decision for this relisting as the discount rate rather than the oracle family.

Therefore, for PT-USDe we continue with the [Discount to NAV Oracle design](https://docs.google.com/document/d/1LHg3M8QORWmDPmueoIrUx88ySoARtvQeJz0mvdCQUjI/edit?usp=sharing) that proved successful in our PT-sUSDe-29MAY25 and PT-sUSDe-31JUL25 markets. The oracle systematically underprices the Principal Token relative to the price a borrower pays to enter, which creates a safety buffer that protects FiRM from overvaluing collateral during yield volatility, and it reads only the maturity date and the current block timestamp, so it has no liveness requirement and no manipulation surface. The valuation follows a linear discount, `PT Price = 1 - r * (T - t) / 365`, which lets us calculate effective loan-to-value under various yield scenarios.

The substantive change from the earlier markets is the rate itself, and the way it is now anchored. The 20% static rate used in 2024 and 2025 was calibrated to a period of far higher and far more variable yields, between roughly 15% and 30%. Against today's low-single-digit entry environment, a 20% rate would undervalue the collateral by a wide margin at a one-year horizon and leave FiRM's effective borrowing power uncompetitive. This addendum therefore sets the discount rate per maturity directly to the yield-token implied yield at which Ethena rests the exit order, not to the Principal Token entry yield. The collateral is valued at the price at which it can be exited rather than the price at which it is entered, because the realizable value of a seized position is the price a liquidator can actually recover it at, which is the exit price the yield-token order defines. Setting the oracle discount to the yield-token yield values the collateral at or just below the level at which a liquidator recovers USDe by selling the Principal Token, which is what makes the liquidation solvent by construction, and the discount itself is the safety margin, so no additional buffer is layered on top of it. On the 10% yield-token yield Ethena has set for all four maturities at launch, the oracle discount sits at roughly double the 5.25% to 6.00% entry rates, and the resulting oracle price stays below the realizable exit price across the whole term, so the discount is a pure buffer rather than a figure the liquidation margin has to absorb. Ethena has confirmed 10% as the ceiling the yield-token orders will never exceed, with any change only tightening the rate downward, so on the rate dimension the realizable exit price can only sit at or above the oracle price and the feed cannot overprice the collateral through a higher exit yield.

The review trigger is correspondingly concrete. Because the exit yield is capped at 10% and can only tighten, the trigger does not track the rate but watches whether Ethena keeps its yield-token orders in place and sized to the Principal Tokens in circulation, which is the dependency the [Counterparty Reliance](#counterparty-reliance-and-collateral-factor-selection) section sets out.

### Collateral Pricing and Effective LTV

To turn the discount rate into the figure that actually bounds borrower safety, the effective loan-to-value a borrower receives relative to what the position cost them, the RWG maintains a per-maturity pricing model in the lineage of the BA Labs parameterization work, available in the [RWG PT-USDe pricing model](https://docs.google.com/spreadsheets/d/18SiNq88Zv5c1Q08hJiCVAOzqjEHrA4oOC9p5OXsJx-Q/edit?usp=sharing). The model prices each Principal Token two ways over its remaining term, an entry price that discounts par redemption at the yield Ethena fixes on the Principal Token order and an oracle price that discounts at the higher yield-token yield that governs the exit, and the gap between them is the spread the discount rate carries. The effective LTV a borrower runs against their entry price is the collateral factor scaled by the ratio of those two prices, so it always sits below the nominal factor by the width of that spread.

**Table 1. Pricing and effective loan-to-value at a 92% collateral factor**

| Maturity | PT entry APY | PT entry price | YT implied yield (exit, max) | Oracle NAV price | Effective LTV at 92% CF |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 28 Feb 2027 | 5.25% | 0.98691 | 10.00% | 0.97507 | 90.90% |
| 31 May 2027 | 5.50% | 0.97242 | 10.00% | 0.94986 | 89.87% |
| 31 Aug 2027 | 5.75% | 0.95668 | 10.00% | 0.92466 | 88.92% |
| 30 Nov 2027 | 6.00% | 0.93984 | 10.00% | 0.89973 | 88.07% |

The spread widens with tenor because the entry-to-exit distance grows over a longer remaining term, so the effective LTV declines with duration and the November maturity hands a borrower meaningfully less borrowing power than the February maturity at an identical nominal collateral factor. The effective LTV stays below the 92% collateral factor across all four markets, with the most conservative pricing on the longest-dated. That is the quantitative basis for a single flat 92% factor rather than a per-maturity schedule, since the oracle discount already scales with the spread and places the larger buffer where the longest exposure sits, so duration risk is carried through the oracle rather than through the collateral factor and no separate step-up is needed.

## Safeguards and Failure Modes

### Counterparty Reliance and Collateral-Factor Selection

The exit liquidity the preceding sections rely on is Ethena's to maintain. Ethena rests each maturity's yield-token sell order at its indicated implied yield, a market-making commitment carried as off-chain signed limit orders that Ethena can cancel at any time, that carry an expiry, and that fill only while Ethena holds the yield-token inventory and the router allowance, rather than a contractual obligation. On the rate, Ethena has confirmed 10% as the ceiling these orders will never exceed and that any change can only be downward, so the exit yield cannot rise above the level the oracle is configured to, and the rate cannot drive the oracle to overprice the collateral. Par redemption at maturity bounds ultimate loss in any case, since the Principal Token is worth exactly one unit of USDe at expiry regardless of the secondary market in between.

The live counterparty exposure aside from rate is depth. Ethena does not rest the full per-market inventory as a standing exit order; it sizes the yield-token sell order to the Principal Tokens in circulation and increases it as circulation grows, and because that resizing is done manually it will not always track circulation one-for-one. A window can open in which outstanding Principal Tokens exceed the resting exit depth, during which a liquidation large enough to exhaust the order would fall back to the thin AMM or to holding the position to par. FiRM's own daily borrow limit and supply ceiling are the governors that keep this bounded, since they cap how fast FiRM's circulating Principal Tokens can grow between resizes, and the review trigger watches the resting yield-token depth against FiRM's outstanding Principal Tokens per market. An outright withdrawal or cancellation of the order remains the tail case the parameters must survive, backstopped by par redemption at maturity.

A second party, Pendle, sets the limit-order fee on these markets. It currently sits at a negligible level, and Pendle's router owner can change it up to 5% per year of maturity. At the current level the fee does not affect the economics, and only a large increase would begin to compress the liquidation margin on the longer maturities, so the fee level is a monitoring item alongside Ethena's orders rather than a present concern.

Because the yield-token order is set in yield terms rather than at a fixed price, the price a liquidator can recover at and the oracle price both rise toward par in step as a maturity approaches, so a held order does not drift away from the oracle or cause it to overprice as time passes. The live exposure is therefore the counterparty cases above, the sizing of the order or its withdrawal, rather than the lifecycle of a static order or a move in the rate.

The collateral-factor selection is sized against the room left for a liquidation incentive. The constraint is that the collateral factor plus the liquidation incentive cannot exceed 100%, which caps the liquidation incentive at 4% once the collateral factor is set to 92%. The table below holds the 10% exit yield fixed and shows how the effective LTV moves with the collateral factor across the four maturities, which is the basis for sizing the collateral factor against that room.

**Table 2. Effective loan-to-value by collateral factor at a 10% exit yield**

| Maturity | 87% CF | 90% CF | 92% CF | 93% CF |
| :---: | :---: | :---: | :---: | :---: |
| 28 Feb 2027 | 85.96% | 88.92% | 90.90% | 91.88% |
| 31 May 2027 | 84.98% | 87.91% | 89.87% | 90.84% |
| 31 Aug 2027 | 84.09% | 86.99% | 88.92% | 89.89% |
| 30 Nov 2027 | 83.29% | 86.16% | 88.07% | 89.03% |

At a 92% collateral factor every maturity holds effective LTV below the 96% ceiling that a 4% liquidation incentive leaves open, with the shorter maturities carrying the least headroom and the longer maturities the most, which is the duration conservatism the oracle discount produces.

### Price Feed and Feed Switch

The fallback stack is simpler for plain USDe than it was for the staked markets. The primary feed is the Discount to NAV Oracle during normal operation. The pre-maturity fallback is a plain USDe Chainlink feed with the NAV discount, which for this underlying needs none of the staked-to-unstaked exchange-rate normalization the sUSDe markets required. The post-maturity feed is the par USDe feed used once the Principal Token is redeemable one-for-one. The FeedSwitch is guarded by the RWG multisig and can operate under a timelock in future iterations. The guiding principle carried forward from the earlier markets is that a feed switch forces liquidations only when the underlying itself breaches defined safety thresholds, never in response to a transient discount in the Principal Token's own secondary market, which the deterministic primary feed is built to ignore. The price feed also carries an `updatedAt = 0` safeguard: when the USDe reference price deviates beyond 100 bps from peg, a threshold set by the RWG multisig, the feed returns a zero timestamp that the borrow controller reads as a halt on new borrows, while liquidations continue to proceed normally, so a depeg stops fresh exposure automatically without a manual market pause.

### Liquidation Path

Liquidation of a seized PT-USDe position runs through a Principal Token sale that Pendle settles against Ethena's resting yield-token order, not through any manual recombination by the liquidator. Because Pendle matches a sell-PT order against the resting sell-YT order, selling the seized Principal Token recombines the two legs into the standardized-yield wrapper and redeems them for USDe at par in a single step, with the Principal Token seller receiving the Principal Token's share of par and Ethena's resting order taking the yield-token share. Money markets transact this through the Pendle API, and yield-token trading is disabled in the Pendle front end so retail users do not buy a token that earns no underlying yield. The route does not depend on organic secondary depth, because the liquidation-side liquidity is Ethena's resting yield-token order rather than the pool. Ethena holds the full per-market yield-token inventory but rests the exit order sized to the Principal Tokens actually in circulation, not at the full inventory, and increases it as circulation grows, so the standing exit depth tracks outstanding Principal Tokens rather than the headline capacity. The price at which the liquidator recovers is set by the implied yield at which Ethena rests the yield-token order, so the only material cost of the exit is Ethena's spread, the gap between the entry price and the exit price. Pendle's fill fee on the route is negligible, on the order of a basis point of the notional, and does not factor into the economics.

Because the oracle already values the collateral at its exit price, that price is carried in the oracle rather than absorbed by a liquidator margin, and the exit clears by construction so long as the resting order covers the position being liquidated. The table below sets out the price decomposition at the 10% maximum exit yield. The yield-token share of the match is the complement of the oracle exit price, so the Principal Token sale proceeds and the yield-token share sum to par on every maturity, and the 4% liquidation incentive is margin on top.

**Table 3. Exit price decomposition at the 10% maximum exit yield**

| Maturity | PT sale proceeds (oracle exit price) | YT share of match | Par redemption | Liquidation incentive |
| :---: | :---: | :---: | :---: | :---: |
| 28 Feb 2027 | 0.97507 | 0.02493 | 1.00000 | 4% |
| 31 May 2027 | 0.94986 | 0.05014 | 1.00000 | 4% |
| 31 Aug 2027 | 0.92466 | 0.07534 | 1.00000 | 4% |
| 30 Nov 2027 | 0.89973 | 0.10027 | 1.00000 | 4% |

Two secondary routes remain available and are unchanged in role. The seized Principal Token can be sold directly into Pendle's AMM against the standardized-yield wrapper, where a negligible swap fee applies, but the AMM pools are thin at launch, so for any meaningful size the limit-order route above is the exit. The structural backstop is holding the position to maturity and redeeming at par, always available and bounding loss from thin depth to a timing cost rather than a recovery shortfall, provided USDe remains solvent. For plain USDe specifically, direct par redemption of the underlying and its deep exchange liquidity reinforce both, and both routes are what a liquidation falls back on in the window where the resting yield-token order has not yet been resized to match circulation.

## Market Timing and Launch Liquidity

### Current Market State

A newly listed maturity begins thin on Pendle's organic AMM, and these four are no exception, with pool liquidity on the order of tens of thousands of dollars each. What changes the picture is that Ethena has minted the full per-market supply and rests its Principal Token sell orders at the entry rate, so entry depth is live from the start rather than the empty book a new listing normally shows. The matching yield-token exit order is sized to the Principal Tokens in circulation and grows with them, so exit depth builds as the market is used rather than standing at full size on day one, and that resting order, not the organic pool, is the dependable exit for any real size.

### Liquidity Dynamics at Launch

Historical Principal Token behavior shows a predictable migration pattern, where liquidity begins moving to the next maturity roughly seven to ten days before an active market expires as users reposition into longer-dated tokens, which produces a liquidity influx for the succeeding maturity. This pattern is the reason capacity is designed to roll forward on expiry rather than lapse, since the freed ceiling follows the same demand that migrates between maturities. The launch liquidity that matters for liquidators is not a function of FiRM borrowing demand. Minting a Principal Token to post as collateral increases that maturity's outstanding PT supply but does not by itself add tradeable depth to its Pendle market, so borrowing cannot mechanically deepen the book it would need to be liquidated into. That depth is instead underwritten by Ethena, which mints each maturity's supply, sells the Principal Tokens, and holds the yield-token sell orders that both define the exit and supply the liquidation-side liquidity. It is that Ethena support, rather than organic order flow, that lets these markets launch without the empty-book caution that governed prior Principal Token integrations, and the residual exposure it leaves, a withdrawal of that support or an exit order that lags circulation, is assessed as a named risk vector in the [Counterparty Reliance](#counterparty-reliance-and-collateral-factor-selection) section above. A stressed period in which holders rush the exit could create an arbitrage that draws LP liquidity in to undercut Ethena's spread, which adds exit depth rather than removes it.

## Parameter Recommendations

The RWG recommends listing all four maturities at launch under a single cumulative supply ceiling of 100 million DOLA, 25 million DOLA per market, rather than opening one maturity and extending later. Listing the full set is the most direct way to see where borrower demand sits along the curve, which a single listing cannot reveal. The even split is a deliberately neutral starting point that pre-judges none of the maturities and lets realized demand rather than our forecast determine where capacity concentrates. The Principal Token entry yield, the yield-token implied yield the oracle discount is set to, the FiRM supply ceiling, and Ethena's own per-market capacity are shown per maturity below.

**Table 4. Per-maturity listing parameters**

| Maturity | PT entry APY | YT implied yield (exit, max) | Oracle discount rate | FiRM supply ceiling | Ethena per-market capacity |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 28 Feb 2027 | 5.25% | 10.00% | 10.00% | 25m DOLA | 50m USDe |
| 31 May 2027 | 5.50% | 10.00% | 10.00% | 25m DOLA | 50m USDe |
| 31 Aug 2027 | 5.75% | 10.00% | 10.00% | 25m DOLA | 50m USDe |
| 30 Nov 2027 | 6.00% | 10.00% | 10.00% | 25m DOLA | 50m USDe |

The 50 million per market is the Principal Token sell depth Ethena offers at entry and the yield-token inventory it holds, not a standing 50 million of exit depth. The yield-token sell order that backs liquidations is sized separately to the Principal Tokens in circulation and is resized upward as circulation grows, so exit depth at any moment reflects what is outstanding rather than the full inventory, which is the sizing dependency set out in the [Counterparty Reliance](#counterparty-reliance-and-collateral-factor-selection) section.

The on-chain components of each maturity are recorded below for the FeedSwitch configuration, the bug bounty scope, and the Contract Ledger.

| Maturity | SY | PT | YT | Market |
| :---: | :---: | :---: | :---: | :---: |
| 28 Feb 2027 | `0x31853542Da976400fb66278bE7A09636AAd332fC` | `0x65BC0A0Cf38eCDfc95E553DE01AF01a56DA225ce` | `0xE90fAAf3f95CdEf13b2Bd67Ed49ce4a1A83c49f4` | `0xF1F53912c156a8c06927746CB20ba11ECeC526CE` |
| 31 May 2027 | `0xA57854210b569AaBF55f8F99AD16705053e563B8` | `0x2757eea99C54dCb9E319aE00F08fE841e4574450` | `0x0f0815baeAA76a147B957FE061d76B49e93c065c` | `0x00B0d4645233b74FD84F39ea3dF52BD0202A1448` |
| 31 Aug 2027 | `0xC994861c0041D88AdDF99fd136fE94fdD9b634bf` | `0x9327c9743d06efce3F784049f1AeED3d63a05be6` | `0x078394B1acEb6a070d1FA1E1c85a92256f7A6c74` | `0x1aBE622FB6876B98F3Aa1cf2ED86a32Af954b3f9` |
| 30 Nov 2027 | `0x1593D2b64365BeD60Caf54EcB7448171214e33c1` | `0x247934A535E4A37b95C13feB7eFeF778E39DC7E5` | `0x4fe7edd2aaB0B82dAE6885d2a2612B84aa77B0DD` | `0x3F714e7623C33cd9bf1f30c6F1326a4eA933D45B` |

The full parameter stack follows. These values apply across the four markets. The oracle discount rate is set to each maturity's yield-token implied yield, a uniform 10% maximum across the four at launch, with the per-maturity mechanism retained so the rate can differ by maturity if Ethena later differentiates. The oracle discount rate and the flat 92% collateral factor are the outputs of the pricing and effective-LTV model in the [Collateral Pricing and Effective LTV](#collateral-pricing-and-effective-ltv) section, which shows every market sitting below the factor with headroom and prices the longer maturities more conservatively through the oracle.

| Parameter | Recommended Value | Change from prior PT-sUSDe markets | Rationale |
| :--- | :--- | :--- | :--- |
| Underlying | Plain PT-USDe | New | Direct par redeemability and deeper exchange liquidity than sUSDe, with the staking cooldown removed from the liquidator's path. sUSDe PTs out of scope. |
| Maturities | All four listed at launch: 28 Feb, 31 May, 31 Aug, 30 Nov 2027 | New | Listing the full set surfaces where borrower demand sits along the curve without raising aggregate risk, since all four share one cumulative ceiling. |
| Oracle Discount Rate | Yield-token implied yield, a maximum of 10.00% uniform across the four at launch | Reduced from 20% and re-anchored | Set directly to the exit yield Ethena rests on the yield-token order rather than to the Principal Token entry yield, which values the collateral at the price a liquidator can recover it at and makes the liquidation solvent by construction. The 10% is a confirmed Ethena-controlled ceiling (a handshake agreement, not contract-enforced), so the feed cannot overprice on the rate, and the review trigger watches that Ethena holds the orders and keeps them sized to circulation. |
| Price Feed Fallback | Plain USDe Chainlink pre-maturity with NAV discount, par USDe at maturity | Simplified | No staked-to-unstaked normalization required for the plain underlying. FeedSwitch guarded by the RWG multisig with an `updatedAt = 0` safeguard that halts new borrows when USDe deviates beyond an RWG-multisig-configured threshold, set to 100 bps at launch. |
| Collateral Factor | 92%, flat across the four markets | Broadly unchanged | The oracle discount scales with the entry-to-exit spread and prices the longer maturities more conservatively at the same nominal factor, so duration risk is carried through the oracle and no step-up schedule is layered on top. A factor can be raised but not lowered without risking borrowers. |
| Liquidation Factor | 100% | No change | Standard for Principal Token markets, accounting for liquidation gas costs. |
| Liquidation Incentive | 4% | Reduced from 5% | The maximum consistent with a 92% collateral factor under the constraint that the two sum to no more than 100%. Given that the collateral is valued at its exit price and is in substance USDe, a lower incentive is defensible and is benchmarked against where Aave and Morpho set theirs, with FiRM able to adjust upward since it moves first. A 90% collateral factor would allow a 5% incentive where more liquidation headroom is preferred over borrowing power. |
| Minimum Debt Amount | 3,000 DOLA | No change | Ensures liquidations remain economically viable, consistent with other FiRM markets. |
| Supply Ceiling | 100M DOLA cumulative, split 25M per market | New treatment | Set at half of each market's roughly 50m capacity, so even fully drawn FiRM holds at most half of any one market and the feed switch's speed lets it exit its share ahead of the other venues drawing on the same Ethena yield-token orders. The even split across the four is a neutral starting point, with room to raise toward 50m per market as Morpho and Aave risk parameters become public. |
| Rolling 24-hour Borrow Limit | 5M DOLA per market | Loosened | A looser cap than the prior 10%-of-ceiling figure. For fixed-duration collateral the binding single-day risk is DOLA peg pressure, which the protocol could not absorb anywhere near the full limit regardless, and the feed's automated halt on new borrows when USDe prints below 0.99 is the control the daily limit otherwise stands in for. Circulation growth against Ethena's manually resized exit order is tracked as a live monitoring item rather than hard-capped by this limit. |
| Capacity Rollover | Expired market ceiling redeployed to live markets by demand | New | On each expiry the freed ceiling is reallocated to the remaining maturities where demand best supports it, subject to a risk re-check; not mechanically to the next maturity. |

Two further mechanisms bound exposure across the four markets and work together rather than as point parameters. Growth is held in check by active brakes that sit outside the ceiling itself: the Fed Chair can throttle the DOLA made available to these markets, which limits a market's effective growth independently of its nominal ceiling, and the RWG multisig can pause new borrows in any individual market whose risk profile deteriorates, which halts growth immediately without waiting on a governance cycle.
