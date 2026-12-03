---
title: Borrow
description: "Borrow archUSD against everything in your account without selling what you hold. Use it to buy the next position, reinvest, trade or boost your yield, and repay on your own schedule. Your collateral keeps earning while the loan is open."
---

<!-- TBC: Align wording with legal review (avoid "credit line" and "loan approval"; reconcile with site copy). -->

## How it works

- **One borrowing limit.** Every balance counts towards Spendable at its own weight, including yield positions and the spare value in a Boost position.
- **Draw and repay at any time.** Repay from the account, from your wallet or from collateral.
- **Interest moves with utilization.** It accrues on what you owe. New borrowing pauses when a pool reaches 90% utilization.
- **Nothing is sold.** You keep the asset and its upside.

<!-- TBC: Confirm whether borrowed archUSD can be withdrawn to an outside address, and confirm published borrow rates. -->

Every borrow lowers Spendable and moves the account closer to its closeout threshold.

## If the account falls below maintenance

Positions close in a fixed order: deployed strategies first and Bitcoin last. Collateral is never rehypothecated. See [Iron Wall: risk engine and closeouts](/prime/11-iron-wall).

## What does not hold

- **Spendable** can fall on its own. It is recomputed from marks and weights continuously, so a falling price can reduce it without you doing anything.
- **No tax claims.** Borrowing instead of selling may or may not change your tax position; Arch Prime does not advise on it.

## Related

- [Your account](/prime/03-your-account)
- [How it works](/prime/10-how-it-works): the borrow mechanics in detail
- [Fees and how Arch Prime makes money](/prime/19-fees)
