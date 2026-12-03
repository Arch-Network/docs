---
title: Structured products
description: "Arch Prime's structured products are strategies built in-house and managed by Velox, Arch's trading desk. Each one earns a return from market-neutral quantitative strategies, counts as collateral while it earns, and can be boosted with one-click looping."
---

<!-- TBC: Confirm final vault/token names (BTC Earn / Dollar Earn vs Prime BTC / Prime Dollar) and whether target APYs (6.0% and 13.5%) should be published. -->

| Vault | Token | Base exposure | Target APY |
| --- | --- | --- | --- |
| BTC Earn | [Prime BTC](/assets/02-prime-btc-and-prime-dollar) | Bitcoin, spot | To be confirmed |
| Dollar Earn | [Prime Dollar](/assets/02-prime-btc-and-prime-dollar) | US dollar | To be confirmed |

<!-- TBC: Site shows target APYs of 6.0% (BTC Earn) and 13.5% (Dollar Earn); confirm with legal/GTM whether to publish target rates with disclosure or omit until live. -->

Target rates are estimates, not guarantees. Rates are variable, and past performance does not predict future results.

## What you can do with them

- **Earn.** Deposit and the position earns from the strategy, marked at net asset value, with APY shown after fees.
- **Borrow against them.** They count towards Spendable while they earn, so you don't have to choose between earning and borrowing.
- **Boost them.** Multiply the yield in one signature. See [Boost](/prime/07-boost).
- **Leave instantly.** Exits run at NAV through the reserve first, then the PropAMM, then a queue at NAV if both are used up.

## What does not hold

- **Neither is principal-protected**, and neither carries a fixed or promised return.
- **Prime Dollar is not a stablecoin.** It can lose value.
- **"Instant" depends on inventory.** When the reserve and the PropAMM are used up, exits queue at NAV.
- **Strategies carry counterparty, smart-contract and liquidity risk.** See [Risk overview](/prime/13-risk).

## Related

- [Prime BTC and Prime Dollar](/assets/02-prime-btc-and-prime-dollar): how the tokens work
- [Earn](/prime/05-earn)
- [Boost](/prime/07-boost)
