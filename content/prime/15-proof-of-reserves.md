---
title: Proof of reserves
description: "Every archUSD in circulation is backed one-for-one by USDC held at BitGo and Copper. Proof of reserves shows the reserve live, by source, against archUSD in circulation, and labels each figure by who vouches for it, so the backing can be checked directly."
---

## What is shown

- **Reserves** by custodian and asset.
- **archUSD in circulation.**
- **The ratio** between them.
- **Who vouches** for each figure.

<!-- TBC: Confirm update frequency and attestation provider (third party vs self-published). -->

<!--
Image placeholder · DG-13 Reserves by source
Placement: directly under the list above.
Purpose: show the archUSD backing.
Content and labels: stacked bar of reserves by custodian (BitGo, Copper) against archUSD in circulation, with the ratio.
Layout and format: live chart from the data feed, not a static image.
-->

## Collateral is not a reserve

Collateral you post is not part of the reserve. Each account's collateral is held at its own address and can be verified onchain.

<!-- TBC: Add link to the onchain collateral view once live. -->

## What does not hold

- **Backing is not a price floor.** See [archUSD](/assets/01-archusd) on backing and liquidity.
- **Proof of reserves does not cover custodian failure.** It shows what is held, not whether it can be reached on time.

## Related

- [archUSD](/assets/01-archusd)
- [Risk overview](/prime/13-risk)
