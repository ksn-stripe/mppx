---
'mppx': patch
---

Added optional `currency` to the Stripe-backed Tempo charge and session helpers. Omitting it still selects USDC.e in live mode or pathUSD in test mode.
