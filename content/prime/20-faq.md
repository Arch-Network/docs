---
title: FAQ
description: "Short answers, each pointing to the page that covers it in full."
---

**Is Arch Prime a broker or a bank?** Neither. Arch Prime is non-custodial software that works like a brokerage account: one place to trade, earn and borrow, with your wallet signing every move. It is not a registered broker-dealer or a bank. Balances are not bank deposits and are not covered by SIPC or any government insurance scheme.

<!-- TBC: Confirm final disclaimer wording with legal counsel. -->

**Who holds my assets?** You stay in control of them: your wallet signs every move, and collateral is held per account at its own address. The dollar reserves behind [archUSD](/assets/01-archusd) sit at BitGo and Copper, and Arch operates the validator set at launch. See [Custody and transparency](/prime/17-custody-and-transparency).

**Which assets can I use?** You can hold and borrow against Bitcoin, dollars and other supported assets, and trade spot, perps and stocks. Stocks depend on regulatory approval where you live. See [Supported assets](/assets/04-supported-assets) and [Trade](/prime/04-trade).

<!-- TBC: Confirm launch asset lists for collateral and for each market. -->

**Do I need to verify my identity?** No. There is no identity check, no credit check and no minimum account size. Arch Prime prices the collateral, not the person.

**Where does the yield come from?** Idle balances earn from lending. Structured products earn from market-neutral strategies run by Velox, Arch's trading desk. Neither has a fixed or promised return.

**Can I trade from my account?** Yes. Trade spot, perps and stocks from the same account, at the best route across venues, or buy spot on margin against what you hold. See [Trade](/prime/04-trade).

**Can I lose money?** Yes. See [Risk overview](/prime/13-risk).

**What is Iron Wall?** Arch Prime's risk engine. It sees the whole account, and if a position has to close, Arch runs the closeout itself instead of dumping the collateral into a falling market. See [Iron Wall: risk engine and closeouts](/prime/11-iron-wall).

**What happens if my account is closed out?** Positions close in a fixed order, strategies first and Bitcoin last. Collateral is sold across roughly 60 venues, and lenders are repaid in archUSD in under three seconds. What remains after the debt and the closeout fee stays with you.

**What backs archUSD?** USDC, one-for-one, held at BitGo and Copper. See [archUSD](/assets/01-archusd) and [Proof of reserves](/prime/15-proof-of-reserves).

**Is Prime Dollar a stablecoin?** No. It earns a strategy return and can lose value.

**Who is Velox?** Arch's trading desk. It runs the strategies behind the structured products and executes closeouts.

**Who runs the network?** Arch operates the validator set at launch. See [Custody and transparency](/prime/17-custody-and-transparency).

**What does it cost?** Interest on what you borrow. Structured products and trades carry their own fees. See [Fees and how Arch Prime makes money](/prime/19-fees).

**How do I get out?** Sell, redeem, or repay and withdraw. You can close everything in one action and withdraw to any address. See [Your account](/prime/03-your-account).

**Which wallets work?** For Bitcoin, Xverse, Unisat, Ledger and other Taproot-compatible wallets.

<!-- TBC: Confirm full wallet list, including wallets for other supported assets. -->
