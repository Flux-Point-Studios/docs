---
description: Developer SDK for Orynq anchoring and verification
---

# Orynq SDK

The Orynq SDK records what an AI agent did, turns the record into hashes, and helps you put those hashes on the Cardano blockchain with your own wallet. Anyone with the record can check it against the transaction later.

**Orynq** is the umbrella platform for AI verification and attestation services, with **process-trace anchoring** as its core capability. (Orynq supersedes the earlier Proof-of-Inference protocol — see the [Orynq overview](README.md).)

Managed anchoring is no longer offered. You anchor with your own wallet, as shown on this page.

## Features

- **Process traces** - Record an agent's steps as a hash chain with a Merkle tree
- **Self-hosted anchoring** - Send the hashes to Cardano from your own wallet and pay only the network fee
- **Verification** - Check an anchor with the transaction hash and the root hash of the record
- **TypeScript and Python** - Record in both languages; build and check anchors in TypeScript

## Installation

### TypeScript/JavaScript

```bash
npm install @fluxpointstudios/orynq-sdk-process-trace \
            @fluxpointstudios/orynq-sdk-anchors-cardano \
            @lucid-evolution/lucid
```

The third package, Lucid Evolution, builds and sends the Cardano transaction. You can use another wallet library or `cardano-cli` in its place.

### Python

```bash
pip install orynq-sdk
```

---

## Self-Hosted Anchoring

This example records a short run, builds the metadata and sends it on Cardano's preprod test network. Save it as `anchor.mjs`.

```javascript
import {
  addEvent,
  addSpan,
  closeSpan,
  createManifest,
  createTrace,
  finalizeTrace,
} from "@fluxpointstudios/orynq-sdk-process-trace";
import {
  buildAnchorMetadata,
  createAnchorEntryFromManifest,
  POI_METADATA_LABEL,
  serializeForCbor,
} from "@fluxpointstudios/orynq-sdk-anchors-cardano";
import { Koios, Lucid } from "@lucid-evolution/lucid";

// 1. Record what your agent did
const run = await createTrace({ agentId: "my-agent" });
const span = addSpan(run, { name: "code-review" });
await addEvent(run, span.id, {
  kind: "observation",
  content: "User requested code review",
});
await addEvent(run, span.id, {
  kind: "decision",
  content: "Check for security issues first",
});
await closeSpan(run, span.id);
const bundle = await finalizeTrace(run);

// 2. Build the Cardano metadata
const { manifest } = await createManifest(bundle);
const entry = createAnchorEntryFromManifest(manifest);
const metadata = serializeForCbor(buildAnchorMetadata(entry));

// 3. Send it from your own wallet
const lucid = await Lucid(new Koios("https://preprod.koios.rest/api/v1"), "Preprod");
lucid.selectWallet.fromSeed(process.env.WALLET_SEED);
const tx = await lucid
  .newTx()
  .attachMetadata(POI_METADATA_LABEL, metadata[POI_METADATA_LABEL])
  .complete();
const signed = await tx.sign.withWallet().complete();
const txHash = await signed.submit();
console.log("Transaction:", txHash);
console.log("Root hash:", bundle.rootHash);
```

Run it with the seed phrase of a test wallet in the environment:

```bash
WALLET_SEED="your test wallet's seed phrase" node anchor.mjs
```

Test ADA is free from the [Cardano faucet](https://docs.cardano.org/cardano-testnets/tools/faucet/). For mainnet, use `https://api.koios.rest/api/v1` and `"Mainnet"`.

Keep `bundle`: it is the full record. The chain gets its hashes, the number of events, the agent ID and the time. The SDK prints a warning when a run doesn't name the exact model it used. To name it, pass a model `manifest` to `createTrace`.

### Cost

You pay the Cardano transaction fee, about 0.2 ADA per anchor. There is no service fee.

### cardano-cli Alternative

To send the transaction with `cardano-cli`, write the metadata to a file in place of step 3:

```javascript
import { writeFileSync } from "node:fs";
import { serializeForCardanoCli } from "@fluxpointstudios/orynq-sdk-anchors-cardano";

writeFileSync("metadata.json", serializeForCardanoCli(buildAnchorMetadata(entry)));
```

```bash
cardano-cli latest transaction build \
  --testnet-magic 1 \
  --tx-in <UTXO> \
  --change-address <YOUR_ADDRESS> \
  --metadata-json-file metadata.json \
  --out-file tx.raw

cardano-cli latest transaction sign \
  --testnet-magic 1 \
  --tx-body-file tx.raw \
  --signing-key-file payment.skey \
  --out-file tx.signed

cardano-cli latest transaction submit --testnet-magic 1 --tx-file tx.signed
```

For mainnet, use `--mainnet` in place of `--testnet-magic 1`.

---

## Recording in Python

```python
from orynq_sdk.trace import add_event, add_span, close_span, create_trace, finalize_trace

run = create_trace(agent_id="my-agent")
span = add_span(run, name="code-review")
add_event(run, span.id, kind="observation", content="User requested code review")
add_event(run, span.id, kind="decision", content="Check for security issues first")
close_span(run, span.id)

bundle = finalize_trace(run)
print(bundle.root_hash)
```

The Python package records runs. It doesn't build Cardano transactions.

---

## Verification

### Verify with the SDK

You need the transaction hash and the root hash of the record:

```javascript
import {
  createKoiosProvider,
  verifyAnchor,
} from "@fluxpointstudios/orynq-sdk-anchors-cardano";

const [, , txHash, rootHash] = process.argv;
const provider = createKoiosProvider({ network: "mainnet" });
const result = await verifyAnchor(provider, txHash, rootHash);

console.log(result.valid, result.errors);
```

This anchor from February 2026 is a real one to try. Save the code as `verify.mjs` and run:

```bash
node verify.mjs \
  e237480812cc267593086ec1111c99900e832b27155f9469fbc1e4adb093eb2a \
  0b9b11de4682135aa64dbc5592b5a2d1c4ff142061e2afeee7674db2e27bbdb7
```

It prints `true []`. With any other root hash it prints `false` and the reason.

### Verify without the SDK

The metadata is public. Any Cardano explorer shows it, and so does a public API such as Koios:

```bash
curl -X POST https://api.koios.rest/api/v1/tx_metadata \
  -H "content-type: application/json" \
  -d '{"_tx_hashes":["e237480812cc267593086ec1111c99900e832b27155f9469fbc1e4adb093eb2a"]}'
```

Compare the `rootHash` under label `2222` with the root hash of the record you hold.

---

## On-Chain Data Format

Self-hosted anchors are stored under Cardano metadata **label 2222**:

```json
{
  "schema": "poi-anchor-v1",
  "anchors": [
    {
      "type": "process-trace",
      "version": "1.0",
      "rootHash": "0b9b11de4682135aa64dbc5592b5a2d1c4ff142061e2afeee7674db2e27bbdb7",
      "manifestHash": "7e33ed09938cd8877e25a4b9ee26be8647a050cfb46ae2f3ee8cb5769dbe3529",
      "merkleRoot": "31c7017476239f72fb613c1399bfdd6cd2e1dced000787bcc2005c8dd7e70194",
      "itemCount": 3,
      "timestamp": "2026-02-17T09:02:26.788Z",
      "agentId": "openclaw:unknown"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `schema` | string | Always `"poi-anchor-v1"` |
| `type` | string | Anchor type, for example `"process-trace"` |
| `version` | string | Version of the anchor format |
| `rootHash` | string | Root hash of the process trace |
| `manifestHash` | string | SHA-256 hash of the manifest |
| `merkleRoot` | string | Merkle root of the trace (optional) |
| `itemCount` | number | Number of recorded events (optional) |
| `timestamp` | string | ISO 8601 time at which the anchor was built |
| `agentId` | string | The agent ID you chose (optional) |

**Important**: Prompts, responses and other recorded content are never written to the blockchain. The agent ID is, so don't put private details in it.

---

## SDK Packages

| Package | Description |
|---------|-------------|
| `@fluxpointstudios/orynq-sdk-process-trace` | Process trace builder |
| `@fluxpointstudios/orynq-sdk-anchors-cardano` | Cardano anchor builder and verifier |
| `@fluxpointstudios/orynq-sdk-core` | Shared types and utilities |
| `orynq-sdk` (Python) | Process trace builder for Python |

**GitHub**: [github.com/Flux-Point-Studios/orynq-sdk](https://github.com/Flux-Point-Studios/orynq-sdk)

---

## Support

- **Discord**: [discord.gg/MfYUMnfrJM](https://discord.gg/MfYUMnfrJM)
- **Twitter**: [@fluxpointstudio](https://twitter.com/fluxpointstudio)
- **Email**: support@fluxpointstudios.com
