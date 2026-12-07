---
'mppx': minor
---

Changed Stripe `defaultMethods()` and `.additional({ tempo: { session } })` to offer OUSD before USDC.e (pathUSD on testnet). The returned method tuple now has one extra Tempo entry per method.

Standalone `tempo.charge()` and `tempo.session()` accept an optional `currency` (default USDC.e).
