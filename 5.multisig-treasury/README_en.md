> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🏛 Multisig Treasury dApp

A shared treasury management dApp on Cardano (Preprod Testnet), built as an educational example of a multisignature smart contract. Instead of a single account controlling all funds, the treasury is shared among multiple signers and funds can only be withdrawn when a minimum approval threshold (M-of-N) is met.

This platform enables multiple parties to jointly manage a treasury, create proposals, sign approvals, and execute payout transactions according to on-chain rules. This model is well-suited for DAOs, community funds, collective asset management, or escrow arrangements.

## 🏗 Project Architecture

This project is a monorepo consisting of 3 main components:

- `onchain/`: Contains the smart contracts written in Aiken. The contract defines the multisig treasury logic: list of signers, approval threshold, signing permissions, and transaction execution conditions.
- `offchain/`: TypeScript library using MeshJS to build transactions, sign transactions, and interact with the Cardano network.
- `frontend/`: Modern web interface built with Next.js to manage the treasury, view fund status, create proposals, and display signature approval details.

## 💡 Project Objectives

This project aims to illustrate the following core concepts:

- Multisignature wallets on Cardano
- Minimum approval thresholds (threshold signatures)
- On-chain asset management governed by binding rules
- Creating, signing, and executing transactions in a collaborative environment
- Building a full-stack dApp combining frontend UI, smart contracts, and off-chain logic following real-world patterns

## 🚀 Installation & Running the dApp

### 1. Prerequisites

- Node.js: `node >= 20` or the latest LTS version recommended
- Aiken: install following the official Aiken Docs
- A Cardano wallet supporting the Preprod testnet (e.g., Eternl, Lace, Nami, Flint)
- Some testnet tADA for testing transactions

### 2. Install Dependencies

In the `frontend/` directory:

```bash
cd frontend
npm install
```

In the `offchain/` directory:

```bash
cd offchain
npm install
```

### 3. Compile the Smart Contract (On-chain)

Before running the application, build the Aiken contract to generate `plutus.json` or update the required artifacts for off-chain and frontend layers:

```bash
cd onchain
aiken build
cd ..
```

To test the contract logic before deployment:

```bash
cd onchain
aiken check
```

### 4. Configure Environment Variables

Create a `.env` file based on `.env.example` in `frontend/` and `offchain/` if access to the Preprod network or a database is needed.

Example for `frontend/.env`:

```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
NEXT_PUBLIC_NETWORK="preprod"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your_secret_key"
```

Example for `offchain/.env`:

```env
APP_NETWORK="preprod"
BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
APP_MNEMONIC="word1 word2 ... word24"
KOIOS_TOKEN="your_koios_token"
```

> [!NOTE]
> With Next.js, variables used in the browser must be prefixed with `NEXT_PUBLIC_` to be accessible from the frontend.

### 5. Run the Frontend

Start the web interface:

```bash
cd frontend
npm run dev
```

Open your browser and navigate to:

```text
http://localhost:3000
```

### 6. Run Off-chain / Test Scripts

If you want to test transaction logic or blockchain interactions with TypeScript:

```bash
cd offchain
npm test
```

## 🧩 Multisig Treasury Workflow

A multisig treasury typically operates through the following steps:

1. Initialize the treasury
   - Define the list of `owners/signers`
   - Set the `threshold` (e.g., 2-of-3, 3-of-5)
   - The treasury holds ADA or tokens at a script address

2. Deposit funds into the treasury
   - Users send ADA/tokens to the treasury address
   - The treasury datum or state is updated according to the contract logic

3. Create a proposal
   - A signer proposes a payout transaction to a receiver
   - The proposal contains the amount, recipient address, and the list of collected signatures

4. Sign and approve
   - Other signers sign the proposal via their wallets
   - On-chain validation only accepts the transaction once the required signature threshold is reached

5. Execute the transaction
   - Once the threshold is met, the treasury permits withdrawing funds or transferring assets
   - If the threshold is not met, the transaction is rejected by the contract

## 🛠 Tech Stack

- `Aiken` for smart contract logic
- `MeshJS` for off-chain transaction building
- `Next.js` + `React` + `Tailwind CSS` for the frontend
- `Blockfrost` / `Koios` for querying blockchain data
- `TypeScript` for application logic and data processing

## 📁 Project Structure

```text
5.multisig-treasury/
├── onchain/
│   ├── validators/
│   ├── lib/
│   ├── aiken.toml
│   └── plutus.json
├── offchain/
│   ├── src/
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   ├── package.json
│   └── .env.example
├── docs/
├── README.md
└── .gitignore
```

## ✅ Conclusion

Multisig Treasury is a practical example for learning how to build a Web3 application on Cardano combining smart contracts, off-chain logic, and a user interface. This project helps you better understand how to:

- control asset ownership across multiple parties
- require signatures from multiple wallets simultaneously
- implement an on-chain asset approval mechanism
- build a secure, transparent, and extensible dApp

---

_This project is built as a demo for a Cardano programming course. Please evaluate carefully before deploying to a production environment._

_Happy Coding! 🚀_
