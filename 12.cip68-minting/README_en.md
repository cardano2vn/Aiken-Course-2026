> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🏷️ CIP-68 Minting dApp

A CIP-68 compliant NFT minting dApp on Cardano (Preprod Testnet), built as an educational example of NFT metadata, reference tokens, and dynamic on-chain assets. CIP-68 separates the NFT asset from its on-chain metadata: an immutable user token and a mutable reference token / metadata datum, enabling applications to manage NFT data flexibly while preserving accuracy and optimizing on-chain data size.

This project demonstrates how to build a CIP-68 NFT minting system in which the smart contract validates minting, updating, removing, and burning token pairs according to the asset creator's authorization rules.

## 🏗 Project Architecture

This project is a monorepo consisting of two main components:

- `onchain/`: Contains the Aiken smart contracts defining minting logic, metadata storage, reference token validation, and author identity checks.
- `frontend/`: A Next.js interface and MeshJS transaction builder enabling users to mint NFTs, view metadata, and interact with the smart contract.

Each connected wallet acts as the issuer for its own policy: the payment key hash is parameterized into the validator, so different issuers derive distinct policy IDs and store addresses. This is an independent multi-issuer model rather than a single shared collection. Identical token names under two different policies represent distinct asset units; the app does not enforce a network-wide name namespace. Only the author recorded in the datum at mint time can update or burn that asset.

## 💡 Project Objectives

This project illustrates the following core concepts:

- The CIP-68 standard for NFTs and on-chain metadata
- Separating metadata from the user token for flexible management
- Validated NFT mint / update / burn mechanics
- Author signature verification and token ownership checks
- Combining smart contracts, transaction builders, and a frontend for Cardano NFTs

## 🚀 Setup & Running the dApp

### 1. Prerequisites

- Node.js: latest LTS version recommended
- Aiken: installed following the official installation guide
- A Cardano Preprod wallet funded with tADA
- Blockfrost or Koios API key for querying blockchain data

### 2. Install Dependencies

Inside the `frontend/` directory:

```bash
cd frontend
bun install
```

### 3. Compile Smart Contracts (On-chain)

Before running the application, build the Aiken contract:

```bash
cd onchain
aiken build
cd ..
```

To verify the contract logic:

```bash
cd onchain
aiken check
```

### 4. Configure Environment Variables

Create `frontend/.env.local` from `frontend/.env.example`.

Fill in the required variables in `frontend/.env.local`:

```env
APP_NETWORK="preprod"
BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
KOIOS_TOKEN="your_koios_token"
APP_WALLET_ADDRESS="addr_test1..."
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your_secret_key"
```

No server-side mnemonic is used; the user's browser wallet signs both transactions and login challenges.

### 5. Run the Frontend

```bash
cd frontend
bun run dev
```

Open your browser at:

```text
http://localhost:3000
```

### 6. Sync Contract Blueprint and Run Tests

```bash
cd frontend
bun run contract:sync
bun run test
```

## 🧩 CIP-68 Minting Workflow

A typical CIP-68 lifecycle operates through the following steps:

1. Mint a CIP-68 NFT
   - The issuer mints exactly one reference token and one user token
   - Metadata is stored in the datum attached to the reference UTxO
   - The contract validates the asset format and the author's signature

2. Store On-Chain Metadata
   - The `store` validator holds the metadata and authorizes valid updates or removals
   - The reference asset must be sent to the correct store address with a compliant datum structure

3. Update Metadata
   - The author can modify the NFT metadata as permitted by the contract logic
   - The contract ensures the author remains unchanged and the metadata structure stays valid

4. Burn the Token Pair
   - The author must sign and hold the sole user token; the transaction simultaneously burns both the user token and the reference token, then removes the store UTxO
   - Partial burning or keeping the reference token around to reference a remainder is not supported

## 🛠 Tech Stack

- `Aiken` for smart contract logic
- `MeshJS` for transaction building and wallet integration in the frontend
- `Next.js` + `React` + `Tailwind CSS` for the frontend
- `Blockfrost` / `Koios` for querying blockchain data
- `TypeScript` for metadata processing and UI

## 📁 Project Structure

```text
12.cip68-minting/
├── onchain/
│   ├── validators/
│   ├── lib/
│   ├── aiken.toml
│   └── plutus.json
├── frontend/
│   ├── src/
│   ├── package.json
│   └── .env.example
├── README.md
└── .gitignore
```

## 🧠 Core Smart Contract Logic

In Aiken, this contract centers around:

- `contract.ak`: validates minting, updating, removing, and burning CIP-68 token pairs

Key constraints include:

- Requiring the signature of the author or issuer
- Verifying CIP-68 compliant token prefixes (e.g., `100`, `222`)
- Ensuring the platform fee is sent to the designated address
- Preventing changes to the author field during metadata updates
- Permitting minting and burning only with valid asset formats

## ✅ Conclusion

CIP-68 Minting is an essential example for understanding how Cardano handles digital assets and metadata. It helps developers learn how to:

- decouple tokens from metadata
- mint standard-compliant NFTs on-chain
- update metadata without reissuing new tokens
- build NFT applications with stronger security and greater flexibility

---

_This project was built as a demo for a Cardano development course. Please evaluate carefully before deploying to a production environment._

_Happy Coding! 🚀_
