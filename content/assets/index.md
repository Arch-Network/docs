---
title: Assets
description: "An Arch Prime account works with a small set of assets, and each one does a different job. Some are what you bring in and borrow against, one is the dollar everything is borrowed and repaid in, and some are the structured products your money can earn in. Knowing which is which matters, because they carry different risks and behave differently when markets move."
---

| Asset | Its job in the account | Carries |
| --- | --- | --- |
| **[archUSD](/assets/01-archusd)** | The dollar you borrow, and the unit debt is owed and repaid in | Reserve risk on the USDC behind it, not a borrower's risk |
| **[aBTC](/assets/03-abtc)** | How Bitcoin you post shows in the account, so it can back borrowing | Bitcoin's price |
| **[Prime BTC](/assets/02-prime-btc-and-prime-dollar)** | The token behind BTC Earn: Bitcoin plus a strategy return | Bitcoin's price and the strategy |
| **[Prime Dollar](/assets/02-prime-btc-and-prime-dollar)** | The token behind Dollar Earn: dollars plus a strategy return | The strategy |
| **[Other supported assets](/assets/04-supported-assets)** | More collateral you can hold and borrow against, each at its own weight | The asset's price |
| **[ARCH](/assets/05-arch)** | The network token | Tokenomics to be confirmed |

<!-- TBC: Confirm final asset naming (archUSD vs aUSD; Prime BTC / Prime Dollar vs BTC Earn / Dollar Earn) and ARCH tokenomics. -->

Arch Prime started with Bitcoin, the collateral it is most certain it can enforce against, and adds other assets at larger haircuts. archUSD is the one asset in the account that is never collateral: it is what you borrow.
