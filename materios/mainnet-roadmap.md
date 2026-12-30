---
description: Materios mainnet tracker — live since 20 December 2026, and the milestones after launch
---

# Mainnet Roadmap

Materios mainnet is live. Its genesis was fixed on 15 December 2026, and block 1 was authored on **20 December 2026 at 22:41:06 UTC** ([Mainnet Genesis](mainnet-genesis.md)). The **preprod network** (`materios_preprod_v6`, runtime spec 243) keeps running as the test network, with live data, real game integrations and mainnet Cardano anchoring. This page tracks what's done and what remains.

***

## Mainnet: Live

- **Cardano setup done** — governance initialised, D-parameter (4, 0) and the 4 launch validators registered on Cardano mainnet on 15 December 2026
- **Genesis lock** — 1 cMATRA locked on Cardano under a 2-of-3 treasury native script, its datum the genesis hash, backs the 0.941763 MATRA genesis issues
- **Reproducible** — the release node builds from source to the same sha256, and the chain spec was built four times on three machines with identical bytes
- **Signed off** — the launch manifest is signed by the launch key pinned in the materios repository, and every sudo and guardian key has proved possession
- **Block 1** — 20 December 2026, 22:41:06 UTC, in Cardano epoch 675; the launch preflight passed against the running validators at 22:45:31 UTC

Hashes, transactions and the launch record: [Mainnet Genesis](mainnet-genesis.md).

***

## Current Status: Preprod Network

The Materios preprod network (`materios_preprod_v6`) is fully operational with real workloads:

- **Live game integration** — Clay Monster Dash submits certified receipts through the full pipeline
- **Cardano mainnet anchoring** — Checkpoint transactions are submitted to Cardano L1 with label `8746` ([view format](cardano-anchoring.md))
- **Attestation by others** — External operators run attestors in the test network's committee, where Flux Point Labs grants the seats ([operator guide](operator-guide.md))
- **Permissionless SPO validators** — Cardano preprod SPOs can register via `smart-contracts register` and compete for the open registered committee seat (D = `(15, 1)`); see [SPO Onboarding](spo-onboarding.md)
- **~12-second certification** — Receipts go from submitted to certified in approximately 12 seconds
- **Runtime overrides** — IOG IDP-None fallback + Ariadne output dedup ship as `--wasm-runtime-overrides`; upstream fixes pending
- **GRANDPA finality** — Working with 4 permissioned validators

Preprod runs the same codebase, pallets and protocols as mainnet. The previous staging/preview network is deprecated.

***

## Completed Milestones

### Infrastructure & Pipeline

| Milestone | Status | Details |
|-----------|--------|---------|
| Substrate chain (Aura + GRANDPA) | Done | 3 validators (preprod), 6-second blocks, BFT finality |
| Receipt pipeline (submit → certify → anchor) | Done | End-to-end proven, ~12s certification |
| Cardano L1 anchoring | Done | Mainnet metadata TXs, label `8746`, v2 format |
| Blob gateway + locator registry | Done | Off-chain data storage with integrity verification |
| Content validation schemas | Done | Per-game plausibility checks (Clay Monster Dash v1 live) |
| Explorer dashboard | Done | [materios.network/explorer](https://materios.network/explorer) (Mainnet and Preprod) |

### Attestation Committee

| Milestone | Status | Details |
|-----------|--------|---------|
| Threshold attestation | Done | Multi-party certification with configurable quorum |
| Attestor onboarding | Done | One-command install on the test network, where Flux Point Labs grants the seat |
| Health watchdog for operators | Done | Discord/email alerting for daemon issues |
| External attestors on mainnet | Dropped | Mainnet will have no separate role for attestors ([what changed](cmatra-token-merger/README.md#change-of-december-28-2026)) |

### Governance

| Milestone | Status | Details |
|-----------|--------|---------|
| Multisig governance | Done | Runtime v114 — `pallet-multisig` + `pallet-utility`. Sudo requires 2-of-3 approval. |
| MOTRA projected balance | Done | Runtime v115 — `motra_getBalance` RPC returns projected balance for fresh accounts immediately. |
| Preprod chain launch | Done | Runtime spec 235 — clean genesis (`materios_preprod_v6`), 5-seat committee, GRANDPA finality working. Operators bootstrap from the current-room snapshot. |
| Validator key rotation | Done | Production keypairs (mnemonic-derived, April 12 2026). External validators joining. |
| Mainnet genesis | Done | 15 December 2026 — Cardano setup, genesis lock, chain spec built four times, launch key pinned ([details](mainnet-genesis.md)) |
| Mainnet block 1 | Done | 20 December 2026, 22:41:06 UTC; launch preflight passed at 22:45:31 UTC |
| Mainnet public RPC | Planned | Published with the bootnodes and the raw chain spec |
| Fourth validator seat | Planned | Moves to a new host through a Cardano governance update |
| Governance keys to an offline signing station | Planned | After launch: sudo and guardian keys on hardware cards, the Cardano governance authority to a multisig |
| Cardano governance contracts | Planned | On-chain voting by cMATRA holders via Cardano smart contracts |

### Token Economics

| Milestone | Status | Details |
|-----------|--------|---------|
| MOTRA fee token | Done | Non-transferable capacity token with generation and decay; generated from test MATRA on preprod |
| cMATRA token merger | Window closed | 7 legacy Cardano assets → cMATRA; public redemption ran May 28 – December 4, 2026 ([details](https://docs.fluxpointstudios.com/materios-partner-chain/cmatra-token-merger)) |
| cMATRA → MOTRA generation | Planned | Holders register a Cardano stake credential to a Materios account; cMATRA held there generates MOTRA. No bridge. |
| Validator rewards | Rule decided | At most 5 cMATRA per block for outside validators and our stake pool TALOS, within a yearly limit: half for the work, half by the ADA staked with their pool. Decided on 28 December 2026, and the first payout has no date yet ([FAQ Q39](cmatra-token-merger/faq.md#id-39.-how-are-validators-expected-to-be-rewarded)) |

***

## Remaining Milestones

### 1. cMATRA Token Merger

Seven legacy Cardano assets (AGENT, SHARDS, and 5 NFT collections) consolidated into **cMATRA**, a Cardano-native token, during the public redemption window. cMATRA stays on Cardano. The plan is for cMATRA held there to generate MOTRA on Materios directly, with no bridge ([FAQ Q49](cmatra-token-merger/faq.md#49-how-will-cmatra-generate-motra)).

- Maximum supply: 1 billion cMATRA
- **Public Redemption Pool:** 722.5M (72.25%) at genesis
- **Network Incentives Reserve:** 277.5M (27.75%) at genesis, 312.5M (31.25%) since 27 December 2026 ([what changed](cmatra-token-merger/README.md#change-of-december-27-2026)) — split into five purpose-built sub-buckets:
  - Validator Emissions — 115M (11.5%) at genesis, 150M (15%) since 27 December 2026, 215M (21.5%) since 28 December 2026
  - Attestor Emissions — 65M (6.5%) at genesis, 0 since 28 December 2026, when they went to Validator Emissions ([what changed](cmatra-token-merger/README.md#change-of-december-28-2026))
  - Ecosystem Treasury — 40M (4%)
  - Strategic Allocation — 30M (3%) — long-term on-chain vesting
  - Liquidity — 27.5M (2.75%) — POL, maker rebates, 5M unallocated until governance assigns it
- 6-month public redemption window (May 28 – December 4, 2026, now closed)

See the full merger specification: [cMATRA Token Merger](https://docs.fluxpointstudios.com/materios-partner-chain/cmatra-token-merger)

### 2. Validator Rewards

On 28 December 2026 Flux Point Labs decided the rule, because cMATRA holders can't vote on such things yet. Outside validators earn at most 5 cMATRA for each block they make on mainnet. Half is for the work, and the other half grows with the ADA staked with the validator's pool and is paid in full from 1 million ADA. The yearly limit is at most a tenth of what is left in the Validator Emissions reserve, so the rate can drop below 5, for example when more validators join. Three of the four seats that Flux Point Labs runs earn none of it. The fourth will belong to our stake pool TALOS once that link is public on Cardano. TALOS is then paid by the same rules as any other pool: its ADA delegators get 97.5 percent, and we keep the lowest fee, 2.5 percent. Its blocks count at the earliest from the five-day period in which the first seat of another pool opens. The rule is in [FAQ Q39](cmatra-token-merger/faq.md#id-39.-how-are-validators-expected-to-be-rewarded). Before the first payout, which has no date yet, the reserve moves to its own public address.

Earlier versions of this page planned to pay validators by stake alone and named a yearly target for each of them. The rule takes the place of both. Stake also decides how a pool's delegators share the rewards.

There will be no separate role for attestors, and no rewards for them ([what changed](cmatra-token-merger/README.md#change-of-december-28-2026)). Earlier versions of this page named a target of 1,000 validators and 3,000 attestors, with about 2,000 cMATRA a year for each attestor. These targets are dropped.

### 3. Cardano Governance

Long-term governance will be managed through Cardano smart contracts, enabling cMATRA holders to participate in on-chain governance proposals. This aligns with the Cardano Partner Chains vision where ADA holders benefit from partner chain participation.

### 4. Launch Liquidity

The earlier launch-liquidity plan is withdrawn. It named SaturnSwap as the main venue, with
secondary pools on Minswap and WingRiders and target depths for each. Those venues and depths no
longer apply, and the plan for finishing the SaturnSwap launch sale is under review too.

A revised plan is being prepared. No venue, pool size or date is set. It will be announced in the
[Flux Point Studios Discord](https://discord.gg/MfYUMnfrJM) and published here.

### 5. Strategic Fundraise

A **Strategic Allocation** of 30M cMATRA (3% of supply) is reserved for institutional partners who commit capital ahead of public launch. Allocations are subject to long-term on-chain vesting, with no liquidity ahead of schedule. Proceeds are intended to fund Protocol-Owned Liquidity seeding, security audits, and post-window team runway. Partner identities and commitment amounts will be disclosed on-chain at mint time.

***

## Network Parameters

| Parameter | Preprod | Mainnet (at block 1) |
|-----------|---------|----------------------|
| Runtime version | spec 243, tx version 7 (MATRA 6-dec, MOTRA 15-dec) | spec 244, tx version 7 (MATRA 6-dec, MOTRA 15-dec) |
| Chain ID | `materios_preprod_v6` | `materios_mainnet` |
| Block time | 6 seconds | 6 seconds per slot; about 8 seconds per block while 3 of 4 seats author |
| Finality | GRANDPA BFT | GRANDPA BFT |
| Validators | 4 permissioned cores + 1 SPO-registered (D = `(15, 1)`) | 4 permissioned seats (D = `(4, 0)`), 3 authoring until the fourth seat moves host; registered seats open by a D-parameter update |
| Attestation threshold | 2-of-N | 2-of-3 |
| Cardano anchoring | Mainnet, label `8746` | Same |
| Governance | 2-of-3 multisig | 2-of-3 sudo multisig and 2-of-2 guardian; Cardano governance contracts planned |
| WASM overrides | None needed | None |

***

## Timeline

| Date | Milestone |
|------|-----------|
| 4 December 2026 | cMATRA public redemption window closed |
| 15 December 2026 | Mainnet genesis fixed: Cardano setup and genesis lock on Cardano mainnet |
| 20 December 2026 | Block 1 at 22:41:06 UTC; the launch preflight passed against the running validators at 22:45:31 UTC, and the network went live |

The cMATRA token merger defines the initial cMATRA distribution, which validator rewards and Cardano governance build on. After launch the remaining work is token economics and decentralization: cMATRA → MOTRA generation, registered validator seats, the first validator payout and Cardano governance contracts.

### Long-term sustainability

Validator and delegator rewards come from the **Validator Emissions** in the Network Incentives Reserve (215M since 28 December 2026), in cMATRA on Cardano. Transaction fees themselves are paid in **MOTRA** — non-transferable, decaying if unused, consumed when spent, and planned to be generated from cMATRA ([FAQ Q49](cmatra-token-merger/faq.md#49-how-will-cmatra-generate-motra)) — so fee flow never burns, mints, or dilutes cMATRA. On mainnet, MATRA is a fixed amount under one MATRA, held by the chain's own accounts for deposits, and nothing is minted after genesis. For the test network only, the [Materios explorer](https://materios.network/explorer) shows live pot balances and vesting schedules.

The validators' reserve never runs dry under this rule, because at most a tenth of what is left is paid per year. From the full 215M, that is less than 21.5M cMATRA in the first year. If every year took a full tenth, the yearly amount would fall to about 8.3M in the tenth year, and about 35% of the reserve would be left after it.

MOTRA fees are burned when spent and never fund rewards. Unredeemed cMATRA in the public redemption pool is withdrawn to the project treasury after the window, for allocation decisions such as validator incentives or ecosystem development ([cMATRA Token Merger](cmatra-token-merger/README.md)). This page had said that governance would determine them. On 27 December 2026 Flux Point Labs itself assigned 35M of it to Validator Emissions, because cMATRA holders can't vote on such things yet. On 28 December 2026 it also gave Validator Emissions the 65M that were set aside for attestors ([what changed](cmatra-token-merger/README.md#change-of-december-28-2026)).

***

## Links

- [Explorer](https://materios.network/explorer) — Live network dashboard (Mainnet and Preprod)
- [Operator Guide](operator-guide.md) — Run a validator or an attestor on the test network
- [Cardano L1 Anchoring](cardano-anchoring.md) — Metadata format for anchor transactions
- [Game Integration](game-integration.md) — Add certified anti-cheat to your game
- [cMATRA Token Merger](https://docs.fluxpointstudios.com/materios-partner-chain/cmatra-token-merger) — Legacy asset consolidation
