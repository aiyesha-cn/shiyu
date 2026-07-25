# SCRIPTA
SCRIPTA is a decentralized platform that provides immutable proof of authorship and automates royalty distribution for creative works using Soroban smart contracts.

## Problem
The digital publishing ecosystem still depends on fragmented, centralized systems that separate proof of authorship from royalty management, leaving creators to navigate slow, opaque, and trust-dependent processes. Independent authors, translators, illustrators, and other collaborators often lack an immutable way to prove ownership of their work, making plagiarism and copyright disputes difficult to resolve. At the same time, royalty payments are typically managed by publishers or platforms through manual reconciliation, resulting in delayed payouts, limited transparency, and disagreements over contributor shares. These challenges become even greater for cross-border creative teams, where payment friction and currency volatility further reduce creators' earnings. As creative collaboration becomes increasingly global, there is a growing need for a transparent, decentralized system that securely records ownership and automatically distributes royalties without relying on intermediaries.

## How It Works
[description]

## How It Uses Stellar
[description]

## Track
[description]

## Tech Stack
- Framework: Next.js 16 (App Router) / React 19 / TypeScript 5
- Stellar SDK: @stellar/stellar-sdk v16.0.1
- HD Wallet: stellar-hd-wallet (mnemonic/keypair derivation)
- Network: Testnet
- Wallet: @stellar/freighter-api v6.0.1
- Database/ORM: Prisma 7.8.0 with @prisma/adapter-neon, on Neon serverless Postgres (@neondatabase/serverless v1.1.0)
- Auth: jsonwebtoken v9.0.3 (JWT-based session auth)
- Styling: Tailwind CSS v4 (@tailwindcss/postcss)
- Icons: lucide-react v1.23.0
- QR: qrcode v1.5.4 (generate) / jsqr v1.4.0 (scan)

## Setup & Run

### Prerequisites
- Node.js 20+
- A Neon Postgres database (or any Postgres instance Prisma can reach)
- [Freighter wallet](https://www.freighter.app/) browser extension, for connecting a Stellar account in dev
- A deployed Soroban savings/vault contract (or access to one) if you're testing on-chain features

### 1. Install dependencies
```bash
npm install
```
`postinstall` runs `prisma generate` automatically.

## Network Details
- Network: testnet
- 
## Team
Aiyesha Threa S. Caña — @aiyesha-cn 

## License
MIT License
