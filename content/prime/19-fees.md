---
title: Fees and how Arch Prime makes money
description: "Arch Prime does not fund client financing. Third-party liquidity providers do. Arch Prime earns a spread on flow it does not finance."
---

That is the whole revenue model. The dollars a client borrows come from lenders who supply that credit. Arch Prime operates the account, sets the risk parameters, and lists the strategies the borrowed dollars are deployed into; the closeout it relies on runs as programs on Arch Network. It takes a share of the financing rate for doing so. It does not take the credit exposure underneath.

Revenue scales with borrowed balances rather than with committed capital. An account that posts collateral and borrows nothing generates nothing.

## Why third-party capital funds the book

Lenders are relying on enforcement, not on the borrower. They aren't taking a view on an asset's price or lending to someone they've vetted. What they rely on is that, if an account breaches, their claim is enforced on time, in a known order, without Arch Prime or the borrower having to cooperate.

What supports that is enforcement without possession by a counterparty. Collateral is held per account under predefined spending conditions and is never rehypothecated. The seizure rights against it are capped, programmatic, and do not depend on anyone's cooperation.

One limit always applies: enforcement determines that closeout begins and in what order, not the price at which it completes. Any shortfall is a credit loss to the liquidity providers who chose to take that exposure, sized by rules published in advance.

## What this changes about the business

**Growth is not rationed by Arch Prime's balance sheet.** Because Arch Prime is not underwriting each client off its own book, the marginal client costs nothing to onboard. That is why there is no minimum account size, and why an account too small for a traditional lender to bother with can be served here.

**There is no concentrated counterparty book to lose.** A balance-sheet lender's revenue compensates it for warehousing counterparty exposure; when a large client fails, the loss lands on the lender. Arch Prime's revenue compensates it for operating the account against an enforcement path that runs as code.

## What caps the book

Because the book is funded by committed lending dollars, its size depends on how much lending is committed:

```text
supportable user collateral = (committed depth × utilization) / (leverage − 1)
```

A user seeking leverage λ consumes (λ − 1) dollars of borrow per dollar of collateral. At 2× that is one dollar borrowed per dollar posted; at 4× it is three. The same book serves three times fewer dollars of collateral when its users move from 2× to 4×.

**Target utilization is 90%.** Utilization is the share of committed depth actually lent out, and whatever is not lent out is the only thing a lender withdrawing or an account unwinding can draw on. The higher utilization runs, the thinner that is.

Arch Prime rations across accounts with a per-account borrow cap expressed as a share of available depth rather than a fixed dollar amount, so no single account can consume the cohort's capacity. The cap limits how much of the book any one account can take. It does not set a floor under how small an account can be.

## Fees

A Prime account is charged on borrowed balances, for as long as they are outstanding. Structured products carry their own economics, which sit with the strategy rather than with Arch Prime. Trades carry one fee, shown before you sign. The full schedule is in the fee schedule.

<!-- TBC: Add link to the published fee schedule and add live rates when published. -->

## Limits

- **Spendable is not a credit line.** It is recomputed from marks and haircuts continuously, and can fall without you doing anything.
- **Capacity can move against you.** Available depth is a function of committed lending, and both the per-account cap and the depth behind it can change.
- **Someone still carries the credit risk.** Arch Prime doesn't, but the liquidity providers do, and a shortfall is a real loss to them.
- **A closeout is not a costless event for Arch Prime either.** The sweep puts Arch Prime's own capital in front of the position for the seconds between possession and repayment.

## Related

- [How it works](/prime/10-how-it-works)
- [Risk overview](/prime/13-risk)
