---
title: Trade
description: "Trade spot, perps and stocks from the same account you earn and borrow in. Your balances are already there, so there's no bridging, no deposit to an exchange and no separate margin wallet to top up."
---

<!-- TBC: Confirm which balances back which markets at launch, perps market count, how stocks are offered and where, and leverage limits. -->

## Spot

Arch Prime works like a trading desk rather than an exchange. When you buy or sell, it gets quotes from several venues and shows you one price and one fee. Trades run through Arch Network's concentrated-liquidity DEX and PropAMM.

<!-- TBC: Confirm launch spot pairs. -->

You can also buy spot on margin: borrow against everything you hold to buy more, at the leverage you choose. You own what you buy, and your collateral keeps earning while the position is open.

<!-- TBC: Confirm maximum spot margin leverage (v3 notes BTC up to 2.8x in an isolated account). -->

## Perps

Trade perpetual futures from the same account. Balances that are earning can count as margin, so the money working in [Earn](/prime/05-earn) also backs your positions.

<!-- TBC: Confirm number of perps markets at launch (TR-01 used 281) and whether perps share margin with the rest of the account or run isolated at launch. -->

If a perp position has to close, it closes through [Iron Wall](/prime/11-iron-wall): Arch takes possession in about 300 milliseconds, with finality in two blocks, instead of waiting for an outside liquidator.

## Stocks

Trade stocks from the same account as your crypto. Availability depends on regulatory approval where you live.

<!-- TBC: Confirm how stocks are offered, which markets are listed at launch, and in which countries. -->

## Which balances back which trades

| Product | What backs it | What can close it |
| --- | --- | --- |
| **Spot** | Paid in full from your balance | Nothing; you own the asset |
| **Spot on margin** | Collateral held in the account | The asset's price falling below the required level |
| **Perps** | Margin balances held in the account | The position's margin falling below maintenance |
| **Stocks** | To be confirmed | To be confirmed |

<!-- TBC: Confirm whether spot on margin and perps draw from the whole account or run isolated at launch, and fill in stocks backing/closeout rules. -->

Every signature shows a decoded preview of what you are approving, including the liquidation price for any margin or perp position.

## What does not hold

- **Leverage magnifies losses as well as gains.** Margin and perp positions can be closed out if their margin falls below the required level.
- **Perps carry funding costs** that can run for or against you while a position is open.
- **Stocks are not available everywhere.** Listings depend on regulatory approval where you live.

## Related

- [Your account](/prime/03-your-account)
- [Borrow](/prime/06-borrow)
- [Iron Wall: risk engine and closeouts](/prime/11-iron-wall)
- [Fees and how Arch Prime makes money](/prime/19-fees)
