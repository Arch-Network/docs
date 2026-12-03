---
title: Risk overview
description: "An Arch Prime account combines programs on Arch Network with off-chain custody, trading venues, Velox (Arch's trading desk), and the chains your collateral lives on. No single control removes those dependencies, and losses are possible."
---

> Your collateral can be liquidated. A deployed strategy can lose money. A closeout can leave a shortfall. archUSD can trade below a dollar. Do not treat an Arch Prime account as a deposit, an insured product, or a guaranteed return.

## Where the risk sits

The most important point: **in a levered account, the deployed strategy usually reaches your equity before your collateral's price does.** At 5.0× leverage, a 20% fall in the strategy wipes out your equity even if Bitcoin hasn't moved. A 100% Bitcoin drawdown with the strategy intact still leaves the debt covered. The risk to watch is often the strategy, not the price.

## Principal risks

**Market and strategy:** where the position itself loses money.

| Risk | What can happen | Who is exposed |
| --- | --- | --- |
| **Strategy impairment** | A market-neutral book can lose money; spreads widen, hedges are imperfect, related exposures diverge | Your equity, first and fastest |
| **Leverage** | Leverage shortens the distance between a move and a liquidation, symmetrically | Your equity |
| **Collateral price** | Bitcoin and other collateral can fall far and fast, reducing collateral value | Account health |
| **Concentration** | One whitelisted strategy means 100% concentration by construction | Every deployed account, together |
| **NAV marks** | Health is computed from a NAV produced outside Arch Network; a stale or wrong mark produces a wrong health factor in either direction | Account health, in both directions |

**Liquidity and exit:** where you cannot get out at the price or on the timeline you expect.

| Risk | What can happen | Who is exposed |
| --- | --- | --- |
| **Unwind route** | Redemption is slow but contractual; sale is fast but conditional and withdraws under stress | Anyone closing a position under stress |
| **Closeout price** | A sale realizes market price, not NAV, and the two diverge most in a cascade | Your equity, then the lenders |
| **Shortfall** | Closing out is not a promise that debt is repaid in full from proceeds | Third-party liquidity providers |
| **archUSD discount** | Debt is denominated in archUSD; a discount or premium changes the real value of what is owed and what lenders receive | Borrowers and lenders, in opposite directions |

**Counterparty and custody:** where someone else holds or honours something.

| Risk | What can happen | Who is exposed |
| --- | --- | --- |
| **Strategy manager** | Velox, Arch's trading desk, supplies the strategies, execution and the risk desk. Operational failure or a change there affects the strategy behind both instruments | Deployed positions |
| **Reserve custodian** | The archUSD reserve sits at BitGo and Copper. Failure, freeze or operational interruption interrupts any path back to the reserve | archUSD holders |
| **Reserve asset** | USDC can break its peg or become illiquid; 1:1 accounting passes that through | archUSD holders |
| **Venue** | Roughly 60 venues carry execution and hedging. Outages, halts, rule changes and settlement failures are venue events, and neutrality does not address them | Strategy performance and closeout execution |
| **Lender withdrawal** | Capacity depends on committed lending dollars; those commitments can be reduced | Borrowing availability |

**Protocol and settlement:** where the system itself can fail.

| Risk | What can happen | Who is exposed |
| --- | --- | --- |
| **Validator set** | Enforcement runs through a threshold of validators. **The validator set is operated by Arch at launch**, a configuration chosen for reliability while the network is young. Participants controlling more than the signing threshold could, colluding, authorize transactions the rules do not permit | All collateral under enforcement |
| **Upgrade authority** | Spending conditions are enforced by programs. Whoever can change those programs is a party you are exposed to | All collateral under enforcement |
| **Implementation** | A newer chain has less adversarial operating history than a mature one | Everything running on it |
| **Settlement** | A pre-confirmation is not finality. A transaction can leave the mempool, and a reorganization can alter recently confirmed state | Anyone relying on an unconfirmed transfer |
| **Oracle and price inputs** | Health is only as good as the prices it is computed from | Account health, in both directions |

<!-- TBC: Verify "upgrades timelocked behind a multisig" on arch.network and add timelock and multisig details to the Upgrade authority row once confirmed. -->

## Risks compound

These risks are linked. A venue failure can leave a strategy unhedged, widen the discount on its receipt, push accounts past the liquidation threshold and weaken the execution a closeout relies on, all at once.

## What the design does not protect you from

- **Price.** Enforcement determines that closeout begins, on time and without anyone's cooperation. It does not determine the price at which closeout completes.
- **Your own sizing.** Each position adds to your requirement on its own, so a hedge in one leg does not reduce the requirement in another. Nothing interposes a waiting period between a breach and the closeout.
- **Loss of the deployed leg at the worst moment.** Deployed positions are unwound before Bitcoin by design, because that is where the levered risk is.
- **Every point of trust.** Arch Prime removes a counterparty that could do what it liked with your assets. It does not remove the validator set, the upgrade authority, the custodians behind archUSD or the strategy manager. Each of these is listed on the [Risk page](/prime/14-risk-page).

## What is left after every control

Controls constrain specific failures. They do not guarantee the value of off-chain assets, correct execution, continuous liquidity, or a return. Arch Prime does not operate a reserve fund, and there is no second line behind the archUSD reserve.

## Related

- [Iron Wall: risk engine and closeouts](/prime/11-iron-wall)
- [Risk page](/prime/14-risk-page), [Proof of reserves](/prime/15-proof-of-reserves) and [Statements](/prime/16-statements)
- [Custody and transparency](/prime/17-custody-and-transparency)
- [archUSD](/assets/01-archusd)
