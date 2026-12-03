---
title: "The capital dilemma: DeFi 2.0"
description: "DeFi proved that lending can be open. It has not yet proved that open lending can carry real size, because the way it is built keeps credit safe only by keeping it small. Arch is built for the next step: lending strong enough to scale, with the risk managed across the whole account."
---

## Why lending matters

Lending is how capital compounds. People who build lasting wealth rarely sell their best assets to fund the next move. They borrow against what they already own, put that capital to work, and keep the original asset and its upside, then do it again as the portfolio grows. Each round adds to what the next round can borrow against, so wealth builds on itself instead of starting over with every sale.

That makes lending the engine underneath every other service. Earning, trading and leverage all draw on it, and how much credit a system can safely extend sets how far its users' capital can compound. If onchain lending cannot scale, onchain wealth cannot either.

## What DeFi got right

DeFi built every piece of a lending system in the open: lending markets, stablecoins, exchanges, price feeds, bridges and liquidators. Anyone, anywhere, can lend and borrow without asking permission. Everything here stands on that.

## Where it stops

| Measure | Figure |
| --- | --- |
| DeFi lending, Q3 2025 (all-time high) | $41 billion |
| DeFi lending, Q2 2026 | $20.43 billion |
| All crypto-collateralized lending, Q2 2026 | $56.16 billion, 40% below its peak |
| Loans and leases held by US commercial banks | About $13.3 trillion |

Onchain credit rises in bull markets and falls back in every downturn, instead of compounding. All crypto lending is about 0.4% of what US banks lend. The recent decline was an orderly deleveraging, not a crisis; what it shows is a ceiling. Sources: [Galaxy Research](https://www.galaxy.com/insights/research/crypto-leverage-report-q2-2026-defi-lending-decline-futures-open-interest), [Federal Reserve H.8 via FRED](https://fred.stlouisfed.org/series/TOTLL).

## Why: it is built in pieces

| Cause | What happens |
| --- | --- |
| **Every protocol sees a position, not an account** | Borrowers get less credit than their assets are worth, and a position can be closed even when the rest of the portfolio could have covered it |
| **Liquidations must happen in one block** | The collateral is sold straight into onchain depth, with no time to hedge |
| **Every forced sale feeds the next** | Selling into thin books pushes prices down, which pushes the next account over its limit |
| **Prices come from feeds that do not know who is exposed** | One lagging or manipulated feed, or one broken bridge, can hit everyone built on it |
| **Everyone carries risk, but no one manages it** | Nobody is responsible for the whole, and the system works until it doesn't |

That is the dilemma. Lending stays safe only by staying small and heavily overcollateralized, and the moment it grows, the same structure that kept it safe turns a dip into a cascade. On 10 October 2025, about $19 billion was liquidated across 1.6 million accounts in 24 hours ([CNBC](https://www.cnbc.com/2025/10/22/the-biggest-crypto-wipeout-was-led-not-by-bitcoin-but-much-smaller-tokens-heres-what-happened.html)). The markets that held up did so because their credit was small.

## What lending at scale needs, and where it lives on Arch

| A system that scales lending must | On Arch |
| --- | --- |
| See every asset in one account | One account and one credit layer ([Arch Prime](/prime/01-welcome)) |
| Act first when risk appears | Priority lanes for closeouts ([Arch Network](/arch-network/introduction)) |
| Price from the whole market | The PropAMM, routing across 60+ venues |
| Repay lenders in its own dollar | [archUSD](/assets/01-archusd), backed 1:1 by USDC |
| Take risk on and unwind it carefully | Velox, Arch's trading desk |

Together these make up [Iron Wall](/prime/11-iron-wall), Arch Prime's risk engine. Arch built the chain, the credit layer, archUSD and the PropAMM, and acquired Velox and the Carrot vault team, so that every piece of the risk sits in one system.

## Still open, still verifiable

Open access, self-custody, the same rules for every account, and everything checkable onchain all stay. What changes is that the risk is managed by a professional desk that is explicit, accountable and integrated, rather than spread across parameters, curators and keepers that no one coordinates.

## Related

- [The Arch Thesis](/learn/the-arch-thesis)
- [Iron Wall: risk engine and closeouts](/prime/11-iron-wall)
- [Why a purpose-built chain](/arch-network/why-a-purpose-built-chain)
