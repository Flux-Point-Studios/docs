---
description: Materios Partner Chain — Overview
---

# Materios

Materios is a **Substrate-based partner chain** purpose-built for certified data anchoring and AI verification. It extends the Proof-of-Inference protocol with a dedicated execution layer optimized for high-throughput receipt storage, blob attestation, and multi-party threshold certification.

## Why a Partner Chain?

Cardano L1 provides strong finality guarantees, but anchoring every individual AI receipt on-chain is cost-prohibitive at scale. Materios solves this by:

- **Batching**: Thousands of PoI receipts are collected, Merkle-hashed, and the root is periodically anchored to Cardano L1.
- **Dedicated throughput**: 6-second block times with lightweight blocks optimized for receipt and blob data.
- **Threshold attestation**: A committee of independent attesters must reach quorum before any batch is considered certified.
- **Capacity-based fees**: fees are paid in MOTRA, a non-transferable capacity token with generation and decay, so using the chain never spends the network token. The network token, cMATRA, lives on Cardano and is planned to generate MOTRA ([FAQ Q49](cmatra-token-merger/faq.md#49-how-will-cmatra-generate-motra)).

## Architecture

```
Clients (SDK / API)
    |
    v
Blob Gateway  -->  Cert Daemon Committee (threshold attestation)
    |                       |
    v                       v
Materios Chain          Cardano L1
(Substrate)           (periodic anchors)
```

### Core Components

| Component | Role |
|-----------|------|
| **Materios Node** | Substrate validator/full node. Aura block production + Grandpa BFT finality. |
| **Cert Daemon** | Attestation agent. Signs receipts, participates in threshold certification. |
| **Blob Gateway** | HTTP API for submitting and retrieving certified data blobs. |
| **Anchor Worker** | Bridges Materios batch roots to Cardano L1 metadata transactions. |
| **Explorer** | Web dashboard showing blocks, attestations, committee health, and chain status. |

### Consensus

- **Block authoring**: Aura (authority round-robin, sr25519 keys)
- **Finality**: Grandpa (BFT, ed25519 keys). Tolerates up to `f` faults where `f = (n-1)/3` for `n` authorities.
- **Session keys**: Combined Aura + Grandpa keypair per validator.

### Token Model

| Token | Type | Purpose |
|-------|------|---------|
| **cMATRA** | Cardano native token (6 decimals) | The network token. Validator, delegator and attestor rewards are denominated in it; planned to generate MOTRA and to vote in Cardano governance contracts. |
| **MATRA** | Chain-native balance (6 decimals) | The chain's internal balance. On mainnet, a fixed amount under one MATRA, held by the chain's own accounts for deposits; nothing is minted after genesis and no signed call moves it. On preprod, test MATRA from the faucet. |
| **MOTRA** | Non-transferable (15 decimals) | Capacity/fee token. Generated per block from an account's MATRA balance today, planned from registered cMATRA; decays per block. Pays transaction fees. |

### On-Chain Pallets

| Pallet | Function |
|--------|----------|
| `OrinqReceipts` | PoI receipt storage, status tracking, content-based queries |
| `Motra` | MOTRA generation, decay, fee estimation, congestion pricing |
| `Balances` | MATRA balances, deposits, and (on preprod) transfers |
| `Grandpa` | BFT finality (standard Substrate) |
| `Aura` | Block authoring schedule (standard Substrate) |
| `Sudo` | Governance (2-of-3 multisig, transitioning to Cardano governance contracts) |
| `Multisig` | Multi-signature call dispatch for governance actions |
| `Utility` | Batch call execution through multisig |

## Current Network

### Mainnet (live)

- **Chain**: `materios_mainnet` (`Materios`)
- **Genesis hash**: `0x045fc1e5e730b19f25bdc6371eb6cf0821609456d67243fb6a11442b1d595836`
- **Runtime version**: spec **244**, transaction version **7**
- **Block 1**: `0xb4542fabf6ab8edd0a2582f7819bdf08e905c605cbd0547a81b20f996a284ddd`, 20 December 2026, 22:41:06 UTC
- **Validators**: 4 permissioned seats, D-parameter `(4, 0)`; 3 author blocks until the fourth seat moves to a new host
- **Governance**: 2-of-3 multisig sudo, 2-of-2 guardian
- **Details**: [Mainnet Genesis](mainnet-genesis.md). The public RPC, the bootnodes and the raw chain spec will be published together.

### Preprod (active)

> **🧪 Preprod is a public testnet.** Native token on this network is **tMATRA** — testnet tokens with no economic value. Operating a node here is for testing, demonstrating uptime, and previewing mainnet workflows; it is not a revenue stream. Mainnet has been live since 20 December 2026 ([Mainnet Genesis](mainnet-genesis.md)); rewards paid in cMATRA on Cardano are planned on the [Mainnet Roadmap](mainnet-roadmap.md).

- **Chain**: `materios_preprod_v6` (`system_chain` reports `Materios Preprod v6`)
- **Runtime version**: spec **243**, transaction version **7**
- **Token decimals**: MATRA 6, MOTRA 15
- **Validators**: 5-seat committee — 4 FPS permissioned cores + 1 SPO-registered seat
- **D-parameter**: `(15, 1)` — 15 permissioned seats, 1 registered seat
- **Block time**: 6 seconds
- **Finality**: GRANDPA (working)
- **Governance**: 2-of-3 multisig sudo (transferred from //Alice)
- **Cardano anchoring**: Mainnet, label `8746`
- **RPC**: `wss://materios.fluxpointstudios.com/preprod-rpc`
- **Gateway**: `https://materios.fluxpointstudios.com/preprod-blobs`
- **Explorer**: [fluxpointstudios.com/materios/explorer](https://fluxpointstudios.com/materios/explorer)
- **Genesis hash**: `0x0e46e33f639a56cc8780fd871d9a15e16d99af248526f907cb560cb40849f7bf`
- **Node bootstrap**: restore the current-room snapshot. A fresh node replaying preprod from genesis stalls at block 0; [Current-snapshot bootstrap](current-snapshot-bootstrap.md) has the recipe.

> **Integrating a wallet or SDK?** Materios has two deviations from a stock Substrate
> chain that will break a naive integration: a non-standard fee extension and an SS58
> prefix mismatch. Both are documented in [Wallet & SDK Integration](wallet-integration.md).
> Read that page before writing signing code.
- **Attestor install (permissionless)**: `curl -sSL https://raw.githubusercontent.com/Flux-Point-Studios/materios-operator-kit/main/install.sh | bash -s -- --mode attestor`
- **SPO Validator install**: see [SPO Onboarding](spo-onboarding.md).

### Preview (deprecated)

The original preview/staging network (`materios_staging`, runtime 115, 5 validators) is deprecated. All new operators should join the **preprod** chain. Preview will be sunset once all integrations have migrated.

## Next Steps

- [Mainnet Genesis](mainnet-genesis.md) — The mainnet genesis, its Cardano transactions and block 1
- [Mainnet Roadmap](mainnet-roadmap.md) — Current status and remaining milestones for mainnet
- [Cardano L1 Anchoring](cardano-anchoring.md) — Metadata format for Materios checkpoint transactions on Cardano mainnet
- [Operator Guide](operator-guide.md) — Become an attestation operator with a single command
- [Node Requirements](node-requirements.md) — Hardware, software, and configuration for running a full Materios node
