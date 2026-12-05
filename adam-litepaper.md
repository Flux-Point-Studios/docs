---
description: Updated December 2026 — Version 2.0 (ADAM v2, in development)
---

# ADAM Litepaper

<figure><img src=".gitbook/assets/ADAM.png" alt="" width="563"><figcaption><p>ADAM — non-custodial AI trading toolkit</p></figcaption></figure>

{% hint style="info" %}
**Status (December 2026).** ADAM v2 is in development and has not launched publicly. Its optional autonomous mode runs on Cardano's test network only. The original ADAM ("AI-Driven Adaptive Market Making") was retired at the start of 2026; its history is kept at the end of this page for the record.
{% endhint %}

***

### Abstract

ADAM is a non-custodial AI trading toolkit for Cardano. It combines market analysis from [**T**](https://x.com/agentic_t), Flux Point Studios' agentic intelligence, with tools for trading from wallets the user controls. Flux Point Studios does not hold user funds or user keys.

***

### How ADAM works

**Keys stay with the user.** Wallets and signing keys are generated and stored on the user's own device. Users can run ADAM on their own machine and bring their own AI agent; they decide what gets signed.

**Analysis.** T scores tokens on price momentum and liquidity, on-chain health, and social sentiment, and returns a directional bias, a confidence level and the reasons behind it. These are analysis signals, not instructions, and T never holds funds.

**Optional autonomous mode (testnet only).** A user who wants hands-off execution can deploy and fund an on-chain **spending guard**: a Cardano validator with per-transaction and rolling daily caps that the ledger itself enforces. ADAM's backend then holds only a session key bounded by that guard and can execute the user's chosen strategy within those caps.

* The user signs exactly one transaction to set this up: the guard deployment.
* Anything outside the guard's limits fails on-chain, whoever signs it.
* The user can sweep the guard's funds and revoke the session key at any time with nothing but their own signature. No cooperation from Flux Point Studios is needed.

```
User device (keys, consent)        ADAM backend                 Cardano ledger
─────────────────────────────  ─────────────────────────  ───────────────────────────
signs guard deployment  ─────────────────────────────────▶  spending guard (caps)
                                session key (guard-bounded) ─▶  trades within caps only
sweep / revoke (owner key) ──────────────────────────────────▶  always available
```

***

### Security model

* **Non-custodial.** Flux Point Studios never holds user funds or keys.
* **Ledger-enforced limits.** In autonomous mode, per-transaction and daily caps are enforced by the guard validator, not by our software.
* **Unilateral exit.** The owner's key alone can withdraw funds and revoke automation at any time.
* **Bound to bytes.** Transactions are verified against the exact body bytes before signing, so a signing request cannot be swapped for a different transaction.

***

### Access and pricing

ADAM v2 has not launched publicly. At launch it requires no pass and no subscription; usage is billed per transaction.

T1/T2 ADAM Launch Pass holders are covered by the [cMATRA Token Merger](materios/cmatra-token-merger/faq.md#33a-i-hold-a-t1-or-t2-adam-launch-pass-will-i-lose-access-to-adam-if-i-surrender-it) (the redemption window closed on December 4, 2026). Surrendering a pass did not cost ADAM access.

***

### Original ADAM (retired, early 2026)

The original ADAM ran from 2025 to early 2026 as a portfolio-rebalancing service with tiered early access through T1/T2 Launch Passes and a planned $USDM subscription. It has been retired and is not part of ADAM v2. Launch-pass history: T1 (Phase 1, 43 passes honoured after a mint issue) and T2 (Phase 2) both sold out; the Phase 3 subscription was superseded by ADAM v2's per-transaction pricing.

***

### Team

[Flux Point Studios, Inc.](https://fluxpointstudios.com/)

***

### Legal Disclaimer

_This document is for informational purposes only and does not constitute investment advice or an offer to sell any security. ADAM v2 is in development and its features may change before launch. Digital asset markets are volatile and carry risk. Always perform your own due diligence._

***

_© 2026 Flux Point Studios, Inc. All rights reserved._
