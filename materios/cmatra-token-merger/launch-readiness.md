---
description: >-
  Launch date, security testing, rate-table reference, and wallet compatibility
  for the cMATRA Token Merger.
---

# Launch Readiness

***

## Launch Date

**May 28, 2026.** The redemption window opens on this date.

* The redemption window was **6 months** long. It closed on **December 4, 2026** at 23:59 UTC (originally November 28; extended by the 6 days the portal was paused). See [README → Window mechanics](README.md#window-mechanics) for the full window rules and [FAQ Q35](faq.md#35-what-happens-after-six-months) for what happens at expiry.
* The redemption portal was removed on December 27, 2026. Its disclosures and rates are at [Portal Disclosures](portal-disclosures.md). Surrenders are no longer possible.
* The redemption window has closed. Security was handled through **continuous adversarial testing** rather than a one-off audit. See [Attacked, with dates](#attacked-with-dates) and the [risk disclosures](legal-and-disclaimers.md#risk-disclosure).

***

## Announcements

### Validator rewards, decided on December 28, 2026

This is the rule for outside validators on Materios mainnet. Flux Point Labs decided it, because cMATRA holders can't vote on such things yet. On December 29 it decided that its own stake pool TALOS earns by the same rule.

* Outside validators earn at most 5 cMATRA for each block they make, from their first mainnet block. Three of the four seats that Flux Point Labs runs earn none of it. The fourth will belong to our stake pool TALOS once that link is public on Cardano. TALOS is then paid by the same rules as any other pool: its ADA delegators get 97.5 percent, and we keep the lowest fee, 2.5 percent. Its blocks count at the earliest from the five-day period in which the first seat of another pool opens.
* Half of that is for the work. The other half grows with the ADA staked with the validator's pool and is paid in full from 1 million ADA.
* There is a yearly limit: at most a tenth of what is left in the Validator Emissions reserve. So the rate can drop below 5, for example when more validators join. It is worked out after every five days, from the block slots that outside validators and TALOS had.
* Rewards will be paid in arrears on Cardano, at first monthly. The first payout has no date yet. Blocks made before it count, with the exceptions in [FAQ Q39](faq.md#id-39.-how-are-validators-expected-to-be-rewarded).
* Each pool sets its own public fee, at least 2.5 percent. The rest goes to its ADA delegators by stake. This replaces the fixed rate per ADA and the start and end dates that the FAQ had announced.
* Validator Emissions grow from 115,000,000 to 215,000,000 cMATRA. 35,000,000 of that were still unclaimed in the Public Redemption Pool when the window closed on December 4, 2026. The other 65,000,000 had been set aside for attestors. There will be no separate role and no rewards for attestors on mainnet, and nobody has earned anything as one there so far. The supply and the other sub-buckets stay the same. Before the first payout, the reserve moves to its own public address, so anyone can check it.
* No outside validator is running on mainnet yet. They are added one at a time, without fixed dates. Cardano stake pool operators can [apply here](https://materios.network/validators).
* The [legal page](legal-and-disclaimers.md#staking-rewards-are-network-rewards-not-revenue-share) no longer adds that these rewards are not funded by Flux Point Studios. They come from the fixed supply under a published rule, and they are still no share of any company's revenue.

The rule is in [FAQ Q39](faq.md#id-39.-how-are-validators-expected-to-be-rewarded), and the figures are in [README → Change of December 27, 2026](README.md#change-of-december-27-2026) and [Change of December 28, 2026](README.md#change-of-december-28-2026).

***

## Attacked, with dates

**Point-in-time audits are not enough for code that keeps changing, so we attack it continuously and date every result.**

* The merger contracts and off-chain signing services are open source at [github.com/Flux-Point-Studios/matra-token-merger](https://github.com/Flux-Point-Studios/matra-token-merger), so anyone can inspect them.
* An AI red team attacks the merger contracts and signing services. What it finds gets fixed and re-attacked before it ships. Each run's results are published, with its date, in the repository's `audit_pack/` folder.
* Safeguards in effect during the redemption window:
  * Every surrender is co-signed automatically by two independent signing services in the same transaction you sign. There is no manual approval step (see [FAQ Q35a](faq.md#35a-does-the-team-have-to-process-or-approve-my-surrender)).
  * Multisig-controlled administrator key with explicit pause and throttle authority (see [Legal § Force Majeure](legal-and-disclaimers.md#force-majeure-and-emergency-pause)).
  * Public testnet running the same code path that handles the merger on mainnet.
* Findings that materially affect users will be announced via [Discord](https://discord.gg/MfYUMnfrJM) and this page.
* Material status updates during incidents are posted in [Discord](https://discord.gg/MfYUMnfrJM). Support is best-effort during the redemption window; no service-level agreement is offered. Critical incidents (chain halt, contract exploit) are triaged immediately.
* Do **not** post seed phrases, raw private keys, or full wallet contents in any support channel. Materios staff will never ask for them.

***

## Rate Table

The reference rates published on the portal are at [Portal Disclosures](portal-disclosures.md#redemption-rates).

The rate table is locked for the full 6-month redemption window once published, except under the governance-approved correction clause in [README → Window mechanics](README.md#window-mechanics). Source code and historical rate-table revisions are public at [github.com/Flux-Point-Studios/matra-token-merger](https://github.com/Flux-Point-Studios/matra-token-merger).

***

## Window Length

* **6 months** from the launch date.
* Public surrenders are permanently disabled at the on-chain validator level once the deadline passes. Any unreleased cMATRA returns to the project treasury under [README → Deadline and After-Window Handling](README.md#deadline-and-after-window-handling).
* **The deadline was extended once, by 6 days (from November 28 to December 4, 2026), to give back the time the redemption portal was paused for maintenance (November 6–12).** There will be no further extension and no late-surrender mechanism.

***

## Where cMATRA Lands

* **Cardano-native at launch.** cMATRA is minted on Cardano under the merger policy; you receive it in the same Cardano wallet that signed the surrender transaction. It is the network token of the Materios blockchain — see [What You Are Redeeming For](README.md#what-you-are-redeeming-for).
* **No bridge.** cMATRA stays on Cardano. The plan is for it to generate MOTRA on Materios directly; see [FAQ Q49](faq.md#49-how-will-cmatra-generate-motra).

***

## Wallet Compatibility

The redemption frontend uses **CIP-30** for wallet connection. The following wallets are supported at launch:

| Wallet                | Support type   |
| --------------------- | -------------- |
| Eternl                | CIP-30         |
| Lace                  | CIP-30         |
| Nami                  | CIP-30         |
| Flint                 | CIP-30         |
| Begin                 | CIP-30         |
| Vespr                 | CIP-30         |
| Typhon                | CIP-30         |
| NuFi                  | CIP-30         |
| Yoroi                 | CIP-30         |
| GeroWallet            | CIP-30         |
| Ledger (hardware)     | via supporting CIP-30 wallet (e.g. Eternl, Lace) |
| Trezor (hardware)     | via supporting CIP-30 wallet (e.g. Eternl, Lace) |

* Hardware wallets are connected through a CIP-30 software wallet that supports the device.
* Other CIP-30-compliant wallets that are not on this list may still work at the protocol level, but Materios only QAs the redemption frontend against the wallets above.
* If you are unsure whether your wallet supports CIP-30, check the wallet's own documentation before the launch date.

***

## Pre-Launch Checklist for Holders

Before the redemption window opens:

1. **Self-custody.** Move eligible legacy assets (AGENT, SHARDS, eligible NFTs) into a CIP-30 wallet you control. Exchange and custodial balances are not directly redeemable; see [FAQ Q27](faq.md#27-what-if-my-assets-are-on-a-centralized-exchange-or-in-someone-elses-custody).
2. **Unfarm.** Remove AGENT/SHARDS from LP positions, lending protocols, and other script-controlled positions. LP tokens do not redeem — the underlying does. See [FAQ Q24](faq.md#24-what-if-my-agent-or-shards-are-in-an-lp-farm-on-minswap-wingriders-or-another-defi-platform).
3. **De-list NFTs.** Withdraw eligible NFTs from marketplaces and scripts. The eligible NFT itself (the user token for CIP-68) must be in your wallet at the time you surrender it. See [FAQ Q32](faq.md#32-what-if-my-nft-is-listed-on-a-marketplace-or-held-in-a-script).
4. **Read the legal page.** [Legal & Disclaimers](legal-and-disclaimers.md) — especially the **Jurisdiction Status** section.
5. **Read the FAQ.** [cMATRA FAQ](faq.md) covers the questions most holders ask before redeeming.

***

**Version:** 1.3 | **Launch:** May 28, 2026 | **Window closed:** December 4, 2026 | **Last updated:** December 29, 2026\
**Owner:** Flux Point Studios.
