# Content Access Gate (Web3)

> **A premium, Web3-gated content platform. Built for the rapid development competition using Next.js and Google AI Studio.**

## Overview

The Content Access Gate is a decentralized application that allows creators to lock premium content behind a Web3 paywall. Users can unlock access by connecting their Stellar wallet and submitting a secure transaction.

### Screenshots
#### Home Screen / Paywall

<img width="1162" height="1123" alt="image" src="https://github.com/user-attachments/assets/0eb8a3ee-410d-49a4-b9fd-210fbfba8608" />


### Key Features
1. **Web3 Paywall:** Seamlessly lock articles, videos, or digital products.
2. **Secure Payments:** Connect via Stellar wallets to unlock premium content.
3. **Live Web3 Integration:** Fully integrated with the Stellar blockchain using `@creit.tech/stellar-wallets-kit`.
4. **Modern UI/UX:** Built with sleek glassmorphism, smooth animations, and Light/Dark modes.

## Tech Stack
- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS
- **Web3:** Stellar SDK & Stellar Wallets Kit

## Getting Started

First, install dependencies:
```bash
npm install
```

Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to interact with the dApp.

---

Made by BIBEK DAS



 

---
### Smart Contract Details
Deployed Contract Address: CBD3EJGUDXXLXE5FVD3ZI5PEFRZCN6UD5USWLUJLZUJKL25C2E4KD57Q
Transaction hash of a contract call: 5f06c1db39d9829fbf57bbdb6b37ea9e9f677f344be64592528d92ac6499f711
---

### Transaction Flow
The application successfully handles end-to-end user transactions. The frontend UI implements real-time ledger listening so the Transaction Status Visible to the user is always accurate via Loaders/Alerts.

### Contract Call (Frontend to Soroban)
The frontend successfully executes a Contract Call (Frontend to Soroban) to securely interact with the deployed smart contract on the blockchain.
