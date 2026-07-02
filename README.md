
# NBX Tokenized MMF Demo

A mobile-first demo of NAV-based buy/sell trading for tokenized Money Market Fund (MMF) units, with stablecoin settlement on the Hedera network. Built to showcase core trading UX ahead of a broader NBX Group collaboration.

> **Scope note:** This repo covers the core demo (tokenized MMF units, NAV pricing, stablecoin settlement) and a stretch feature (a call-auction screen for an SME note). It does not represent a production trading system.

## Demo Scope

**Core**
- Tokenized MMF units — buy/sell at NAV
- Stablecoin settlement
- Mobile-first UX, email-based wallet onboarding (no seed phrases)

**Stretch**
- Call-auction screen for an SME note, showcasing the Lambdaplex core matching engine

## Wallet Onboarding

Wallet connection uses [Magic SDK](https://magic.link/) with email-based (passwordless) login:

1. User enters an email address
2. Magic sends a one-time login link / OTP
3. On confirmation, Magic provisions a non-custodial wallet keypair client-side
4. The app associates the wallet with relevant Hedera tokens and reads balances via the mirror node API

No private keys or seed phrases are ever shown to or handled by the user directly.

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | NextJS / ReactNative |
| State | Zustand |
| Wallet auth | Magic SDK |
| Ledger | Hedera (testnet), `@hashgraph/sdk` |
| Balance/account data | Hedera testnet mirror node API |
| Settlement asset | Stablecoin (HTS token) |

## Legal / IP

See `LEGAL.md` (private, not yet included in this repo) for background-IP terms governing third-party components used in this demo.
