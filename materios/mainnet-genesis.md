---
description: Materios mainnet genesis — what is fixed, how it was built, the Cardano transactions behind it, and block 1
---

# Mainnet Genesis

Materios mainnet's genesis was fixed on **15 December 2026**. **Block 1 was authored on 20 December 2026 at 22:41:06 UTC**, in Cardano epoch 675. That is the first epoch whose committee data includes the validators registered on Cardano on 15 December. A partner chain reads its committee from the Cardano ledger two epochs back. The launch preflight passed against the running validators at 22:45:31 UTC, and the network is live.

***

## Chain identity

| | |
|---|---|
| Chain | `materios_mainnet` (`Materios`), token `MATRA`, 6 decimals, SS58 prefix 42 |
| **Genesis hash** | **`0x045fc1e5e730b19f25bdc6371eb6cf0821609456d67243fb6a11442b1d595836`** |
| Raw chain spec, sha256 | `a15daf1d87d8668e06381c3635502c43d7d7cc122d4bb8a79ad1c2ee5bb4cac2` (1,803,281 bytes) |
| **Block 1** | **`0xb4542fabf6ab8edd0a2582f7819bdf08e905c605cbd0547a81b20f996a284ddd`**, 20 December 2026, 22:41:06 UTC |
| Runtime | `materios` spec 244, transaction version 7 |
| Runtime code hash (blake2-256 of `:code`) | `0x69b70928a946b5a11386e820bde2c9890cfbb39be9957b9db5e095a9e56828b7` |
| Node release | `materios-node` built from commit [`18c2c4ac`](https://github.com/Flux-Point-Labs/materios/commit/18c2c4ac3aa467840e7f30e2e3bd612aac6c4113), sha256 `0x35a8405b13c1db77b64a478628a0540af79f7f775a13fbdd664bf1f77297d744` |

The raw chain spec and the bootnode list will be published together with the public RPC endpoint. The spec's sha256 must match the one above, and the bootnode list sits outside the spec file.

***

## How it was built

**The node** builds reproducibly from source. On any machine with Docker and git (a Linux host that is not x86-64 also needs amd64 emulation, which Docker Desktop includes):

```
git clone https://github.com/Flux-Point-Labs/materios && cd materios
git checkout 4a89b167040885acd091d31c279bc9bc8188f220
tools/runtime-build/build.sh --node 18c2c4ac3aa467840e7f30e2e3bd612aac6c4113 <out-dir>
sha256sum <out-dir>/materios-node    # 35a8405b13c1db77b64a478628a0540af79f7f775a13fbdd664bf1f77297d744
```

The script pins the Rust image by digest and builds for x86-64 Linux, which is what the validators run, on any host architecture.

**The chain spec** was built from the launch manifest four times on three machines, and all four builds are byte-identical:

- twice on the Flux Point Studios build host (x86-64 Linux);
- once on a validator, with the release node it runs;
- once on a separate Apple-silicon Mac. That machine compiled the node from source for x86-64, built the spec with it under emulation and with no network access, and reported its hashes before seeing ours.

The launch manifest is checked by the launch preflight in [`tools/launch-preflight`](https://github.com/Flux-Point-Labs/materios/tree/4a89b167040885acd091d31c279bc9bc8188f220/tools/launch-preflight), which refuses a genesis that breaks any of its rules. The manifest is signed by the launch key pinned in [`launch_keys.json`](https://github.com/Flux-Point-Labs/materios/blob/4a89b167040885acd091d31c279bc9bc8188f220/tools/launch-preflight/launch_keys.json) at commit `4a89b167`.

***

## On Cardano

The partner-chain setup and the genesis lock are Cardano mainnet transactions:

| Step | Transaction |
|---|---|
| Governance initialised (spends the genesis UTXO `5fe4a47c9a10ec735ae07dd17eaa9ae993b0316275611f6adb7276c7e44b0af6#0`) | [`d48286c4…`](https://cexplorer.io/tx/d48286c4e434cdb50c3dce572633d67de034c75bc94f616c769c7c12941eaa75) |
| D-parameter: 4 permissioned seats, 0 registered seats | [`f4d37b1a…`](https://cexplorer.io/tx/f4d37b1aee14f5f418ca1f83cfb6c00d19f696dad1ce0121af4022acbee01fcd) |
| Permissioned candidates: the 4 launch validators | [`473704ac…`](https://cexplorer.io/tx/473704aca7a8f155fd78165b8516d197847c7753195f1eede99a743301d4e6bb) |
| Genesis lock | [`6003b326…#0`](https://cexplorer.io/tx/6003b32698840ba872533c2574d82413dfce543fd1e3736547efc83db6b65d7e) |

| Partner-chain parameter | Value |
|---|---|
| Genesis UTXO | `5fe4a47c9a10ec735ae07dd17eaa9ae993b0316275611f6adb7276c7e44b0af6#0` |
| D-parameter policy id | `0x62d64997320a8d0baeeb26b6d68d6996215fd147c40fd01d83140b9d` |
| Permissioned candidates policy id | `0xea246fd11418641ad91f36eb9754896b3c069b480f64d75b33f02454` |
| Committee candidate address | `addr1wxqmweu4tg03clm9nsc7zczamhe3d6hc5ef93qwqets4m5c2xkn4j` |

### The genesis lock

Genesis issues **941,763 MATRA base units (0.941763 MATRA)**. That is the whole supply of the chain-native balance, held by the chain's own accounts for their deposits and the MOTRA their calls cost. The runtime mints nothing after genesis. Only a sudo call, which waits in a public timelock the guardian can veto, can change the issuance.

It is backed by **1 cMATRA** (1,000,000 base units) locked on Cardano at [`addr1w9cvjxfr37fd5rnglfutm287rrs98zgg7zr9lekd5awh3hck0p4cm`](https://cexplorer.io/address/addr1w9cvjxfr37fd5rnglfutm287rrs98zgg7zr9lekd5awh3hck0p4cm). That address is a native script that needs 2 of 3 treasury keyholders to spend. The lock output carries the genesis hash as its inline datum, so it backs this chain and no other.

The preflight refuses a genesis if its lock:

- is missing or already spent;
- holds less cMATRA than genesis issues;
- can be spent by fewer than two key holders;
- carries another genesis hash.

***

## Launch configuration

| | At block 1 |
|---|---|
| Validators | 4 permissioned seats held by Flux Point Studios. D-parameter (4, 0): registered (SPO) seats are 0 at launch, and the Cardano governance authority can open them by updating the D-parameter. Three validators author blocks from block 1. The fourth seat moves to a new host through a Cardano governance update, and its slots stay empty until that update takes effect two Cardano epochs later. |
| Block time / finality | 6-second slots / GRANDPA |
| Attestation committee | 3 attestors, threshold 2 |
| Sudo | 2-of-3 multisig |
| Guardian | 2-of-2 multisig that can veto a timelocked sudo call during its delay |
| Proofs of possession | Each sudo and guardian member key signed a challenge bound to this genesis; the signatures are in the signed manifest |
| Cardano governance authority | One key at launch (its policy is readable on chain) |

After launch:

- the governance keys move to hardware cards on an offline signing station;
- the Cardano governance authority moves to a multisig;
- the launch key is replaced by one held offline.

***

## Launch

1. Each validator received the raw chain spec, checked its sha256 against the one above, and staged its node without starting it.
2. Cardano epoch 675 began at 21:44:51 UTC on 20 December 2026. The genesis-stage preflight passed against a Cardano mainnet index at 22:01 UTC.
3. The validators started at 22:01 UTC, and block 1 came at 22:41:06 UTC.
4. The launch preflight passed for the three running validators at 22:45:31 UTC, on the launch manifest signed by the pinned launch key. The fourth seat's node checks run when it starts.
5. Next come the public RPC with the bootnodes and the raw chain spec, then the blob gateway, the attestation daemons and Cardano anchoring. Each is announced when it runs.

The [Mainnet Roadmap](mainnet-roadmap.md) tracks the milestones after launch.
