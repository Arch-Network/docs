---
title: Network overview
description: "Arch Network is a Layer 1 whose design is organized around one event: the moment a credit position has to be closed out. This page covers how that works and what runs on it."
---

## The network

Most chains are general-purpose. Every transaction competes for the same block space on the same terms, which is a reasonable trade for most applications and a fatal one for credit, where the value of the system is decided entirely in the few minutes a year when everything moves at once.

Arch narrows the mandate. Five design decisions follow from it.

**Liquidations are a protocol-level transaction type.** Clearing is not an application running on Arch; it is something the chain knows about. Liquidation transactions have a reserved lane in every block. They are not best-effort, they do not bid for inclusion, and they cannot be crowded out by unrelated flow.

**Close-out is a single state transition.** Pricing, seizure and settlement happen together, in one operation, or not at all. There is no oracle hop where the price can drift between mark and execution, no mempool where the transaction can be observed and front-run, and no external keeper who has to be incentivized to act.

**The network issues its own unit of account.** Credit on Arch is denominated and settled in **[archUSD](/assets/01-archusd)**, backed 1:1 by USDC. Debt, collateral marks and liquidation proceeds all resolve in the same unit, held in the same reserve, so a close-out is a movement of entries in a system that holds both sides, not a scramble to source dollars on the day dollars are scarce.

**Every account is segregated.** Each account sits at its own address, verifiable on any explorer, and collateral is held per account, never pooled with anyone else's.

**Settlement is native Bitcoin.** Execution output is real Bitcoin transactions on the base layer. No bridge, no wrapper, no custodial receipt standing in for the asset.

<!-- TBC: Reconcile "No bridge, no wrapper" with the final aBTC custody architecture answer. -->

## What that runs on

- A **decentralized validator network** running stake-weighted dPoS consensus with 300ms block finality
- A **UTXO-aware execution environment (ArchVM)** based on eBPF, with custom syscalls that orchestrate UTXOs directly on Bitcoin's base layer
- **Threshold signatures (FROST + ROAST):** no transaction is published without majority validator consensus
- **Native Bitcoin settlement:** execution output is Bitcoin transactions, settled on the base layer

The mandate is narrow on purpose. The network itself is neutral: anyone extending credit can clear through it. Arch Prime is the first business to do so at scale; see [Welcome to Arch Prime](/prime/01-welcome).

## Execution: the propAMM

A liquidation is one-directional flow. Everyone holding the same collateral is being closed out at the same moment, which means the open market is at its worst precisely when the close-out has to happen.

Arch does not send liquidations into that market. They clear against the **propAMM**, a proprietary quoting engine that acts as counterparty of first resort. When a position breaches, the propAMM quotes it and takes it onto its own book inside the same atomic state transition that seizes the collateral and settles the debt.

What happens to the inventory afterward is a separate problem on a separate clock. The liquidation has a deadline nobody chose; the unwind does not. The propAMM absorbs that timing mismatch.

That work is done by **Velox, Arch's trading desk**, integrated with **60+ venues** and running proprietary risk and execution systems. Market fragmentation, which is a liability for a forced seller, becomes an asset once you are no longer forced: inventory is distributed across venues and time rather than dumped into one book at the worst moment.

One-directional flow is normally toxic to an automated market maker. It is underwritable here for three reasons:

- **The flow is known, not anonymous.** The propAMM is quoting against a credit book Arch underwrites, and can see position concentration, collateral composition and breach thresholds before a liquidation happens.
- **It is compensated.** The liquidation spread is the propAMM's consideration for providing immediacy.
- **It is hedgeable.** A desk across 60+ venues can lay off directional exposure while the unwind runs.

## How a position closes out

See [Iron Wall: risk engine and closeouts](/prime/11-iron-wall) for the six steps, from breach to repayment in under three seconds.

## Access

Users reach Arch from the wallets they already use. Bitcoin holders connect Xverse, Unisat or Ledger through Taproot address integration, with no bridging and no new wallets.

<!-- TBC: Confirm wallets for other supported assets. -->

## Specifications

| Spec | Value |
| --- | --- |
| Block finality | ~300ms |
| Throughput | ~1,500 TPS |
| Liquidation path | Under 3 seconds end to end |
| Bitcoin compatibility | Taproot-native |

<!-- TBC: Reconcile ~300ms finality vs 180ms blocks shown on arch.network/chain. -->

## Related

- [Introduction](/arch-network/introduction)
- [Why a purpose-built chain](/arch-network/why-a-purpose-built-chain)
- [Welcome to Arch Prime](/prime/01-welcome)
