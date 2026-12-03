---
title: Welcome to Arch Prime
description: "Arch Prime is an onchain brokerage account with professional risk management for every user. Trade spot, perps and stocks, earn on every balance, borrow against your whole portfolio and multiply your yield, all from one account you control. You've done the hard work of building a portfolio across crypto; Arch Prime is where you grow it without selling it."
---

A brokerage account is how most people already grow their money: one place to trade, earn interest on cash and borrow against what they own. Arch Prime brings that account onchain and keeps it in your hands. On most brokerages and exchanges, a custodian holds your assets and each product sits in its own silo. In Arch Prime your wallet signs every move, and every balance works together: what earns also backs your borrowing and your trades.

## Why Arch Prime

**Trade everything.** Spot, perps and stocks from the same account, with no bridging and no transfers between platforms. Quotes are routed across venues, so you see one price and one fee.

<!-- TBC: Confirm which balances back which markets at launch; perps and BTC margin may be isolated at launch. -->

**Earn and borrow.** Every balance earns from the moment it lands and counts towards one borrowing limit. Borrow against your whole portfolio, not one position at a time, and use it to trade, reinvest or multiply your yield without selling.

**Multiply your yield.** [Boost](/prime/07-boost) levers the yield on structured products in one tap. A Boost position closes only if the strategy's value (NAV) falls, not on a wick in the market price.

<!-- TBC: Confirm Boost leverage ceiling (5.0x vs 10x). -->

**Protected by Iron Wall.** Arch's own lending pools, liquidator and trading desk run on one risk engine that sees your whole account. If a position has to close, Arch takes it onto its own book and unwinds it through its trading desk instead of selling it into a falling market.

<!-- TBC: Confirm Iron Wall as a public name. -->

**It stays yours.** There is no KYC and no minimum, your wallet signs every move, and you can check everything that happens to your money.

## What's in the account

| Service | What it does |
| --- | --- |
| [**Trade**](/prime/04-trade) | Spot, perps and stocks from the same account, routed across venues for one price and one fee |
| [**Earn**](/prime/05-earn) | Every balance earns from the moment it lands, including what backs your borrowing |
| [**Borrow**](/prime/06-borrow) | Cash against your whole portfolio, drawn and repaid any time, with nothing sold |
| [**Boost**](/prime/07-boost) | Multiply the yield on structured products in one tap |
| [**Structured products**](/prime/08-structured-products) | In-house strategies run by Velox, Arch's trading desk, that earn while they count as collateral |

## What you can borrow against

Arch Prime decides which assets and strategies can back borrowing, and sets the terms for each.

- **Your assets.** Bitcoin, dollars and other supported assets. See [Supported assets](/assets/04-supported-assets).
- **Structured products.** [Prime BTC and Prime Dollar](/assets/02-prime-btc-and-prime-dollar), run by Velox. At launch, these are the only strategies available.
- **Third-party strategies.** Vaults run by other asset managers on Arch, each whitelisted and given its own haircut.

<!-- TBC: Confirm launch collateral list and third-party strategy timing. -->

Anything you buy with borrowed funds stays in the account and also counts as collateral. Nothing is rehypothecated, and your borrowing capacity grows because the account holds more, not because one asset has been pledged twice.

## What Arch Prime does not do

- It does not extend uncollateralized credit. Every position is backed by collateral in the account.
- It does not underwrite you as a counterparty, and has no recourse to you beyond the account.
- It does not hold client funds on its own balance sheet or fund the loan book. Third-party liquidity providers do.

## What happens to your assets

When you post an asset as collateral, it leaves your wallet because it is securing a loan. It does not go to a counterparty, nobody gets to decide what happens to it, and it is never lent out or re-pledged. The same rules bind you and Arch Prime: Arch Prime can't spare a favoured account from liquidation, and it can't touch the collateral of a healthy one. For Bitcoin, posting commits the coin to spending conditions that programs enforce, and it shows in your account as [aBTC](/assets/03-abtc).

<!-- TBC: Confirm aBTC custody wording (native UTXO vs btc-wrapper); see /assets/03-abtc. -->

You can check where everything sits. The dollar reserves behind [archUSD](/assets/01-archusd) are held at BitGo and Copper, and Arch operates the validator set at launch; see [Custody and transparency](/prime/17-custody-and-transparency).

## Where to go next

- [Getting started](/prime/02-getting-started): wallet, waitlist and first deposit
- [Your account](/prime/03-your-account): Spendable, and how every balance counts
- [Trade](/prime/04-trade), [Earn](/prime/05-earn), [Borrow](/prime/06-borrow) and [Boost](/prime/07-boost): what you can do in the account
- [Risk overview](/prime/13-risk): what can go wrong, and who is exposed
