---
description: Android phones that open web addresses and sign what they saw, on the Materios test network
---

# Materios Witness Network

A witness phone opens a web address itself, and a key inside its hardware signs the answer. Anyone who has the report can check that signature later.

This was built for the test network. It is not part of mainnet. No phone is reporting at the moment, no app is offered, and nobody is paid for running one. If that changes, [materios.network/witness](https://materios.network/witness) will say so.

## How a report is made

1. **The phone opens an address.** About every 15 minutes it loads the pages on the list below over its own internet connection.
2. **Its hardware signs the answer.** The phone has one P-256 key for all its reports. The key is made in the phone's protected hardware (Android KeyMint) and can't be copied out.
3. **The gateway checks it.** It takes a report only from a phone that is registered, and only when the signature fits.

A phone registers once. It sends the certificate chain of its key, and the gateway checks that every certificate is signed by the next one and that the last one is a hardware attestation root of Google.

## What a report holds

| Field | Meaning |
|---|---|
| `url` | The address that the phone opened |
| `evidence_type` | The kind of hardware that signed, always `arm_trustzone` |
| `status_code` | The HTTP status of the answer |
| `body_bytes` | The size of what came back |
| `body_sha256_hex` | The SHA-256 fingerprint of what came back |
| `completed_ms` | The phone's clock when the answer was complete |

## What a report shows

* One particular phone signed this answer.
* Nobody has changed the report since.
* Two phones got the same page if its fingerprint is in both reports.

## What it leaves open

* Whether the address worked for anybody else. One phone sees one connection.
* Whether the phone's clock was right.
* Where the phone was. The city in the explorer is a guess from the phone's internet address, which the gateway does not keep.

## What the phones watch

The list has two addresses, `cardano.org` and `fluxpointstudios.com`. Flux Point Labs keeps it, and nobody else can add an address at the moment.

| What | Where |
|---|---|
| The list | `GET https://materios.fluxpointstudios.com/preprod-blobs/witness/targets` |
| Phones that reported in the last day | `GET https://materios.fluxpointstudios.com/preprod-blobs/api/witness-network/topology` |
| The same on a map | [Witnesses in the explorer](https://materios.network/explorer?network=preprod#witnesses) |
