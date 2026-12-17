> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🎲 Cardano Betting dApp

The Betting dApp project built on the Cardano testnet (Preprod Testnet) is Lesson 7 in **Cardano2VN**'s **Building with Aiken** course. The system simulates a simple Peer-to-Peer (P2P) betting platform where transparency and fund flows are governed by an **Aiken** Smart Contract.

> **Pedagogical Goal:** Help learners master multi-purpose Smart Contract development (Multi-purpose Validator), the UTxO State Threading pattern using a state token (Mint/Spend), and Multi-address wallet integration using the **MeshJS SDK**.

## 🏗 Project Architecture

The project is a complete Monorepo comprising 3 tightly integrated components:

- **`onchain/`**: Smart Contract source code (Aiken). Contains the `bet.ak` validator.
- **`offchain/`**: Blockchain interaction library written in TypeScript. Handles transaction building (MeshJS) as well as metadata storage and querying.
- **`frontend/`**: User-facing Web3 application built with **Next.js** and **Tailwind CSS V4**.

📚 *For system design details, please refer to:*
- [Overall Architecture](./docs/architecture.md)
- [Smart Contract & Off-chain Architecture](./docs/smart-contract-architecture.md)

---

## 🚀 Installation & Running Guide

### 1. System Requirements
- **Node.js**: Version 18.x or higher.
- **Aiken**: Install [Aiken v1.1.17+](https://aiken-lang.org/installation-instructions) (to test and build the contract).
- A Cardano wallet on the Preprod network (Eternl, Nami, Lace) funded with tADA from the Faucet.

### 2. Install Dependencies
At the root of the `betting` project directory, run the script to install all dependencies for Off-chain and Frontend:
```bash
npm install
```

### 3. Test & Build

**A. On-chain (Aiken)**
Run tests:

```bash
cd onchain
aiken check
```

Compile the contract into the Plutus Blueprint file `plutus.json`:
```bash
aiken build
```

**B. Off-chain (Vitest)**
The project uses Vitest to run transaction mock tests.

```bash
cd ../offchain
npm run test
```

### 4. Configure Environment Variables
The project uses Blockfrost to communicate with the Cardano network. Create a `.env` file (copy from `.env.example`) inside `./frontend` and add your Blockfrost Preprod API key:
```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="preprod..."
```

### 5. Run the Frontend
Start the Next.js Server-side Rendering server:
```bash
npm run dev
```

Open your browser and visit: `http://localhost:3000`

---
*This project is built as a demo for a Cardano programming course. Please evaluate carefully before using it in a production environment.*

*Happy Coding! 🚀*
