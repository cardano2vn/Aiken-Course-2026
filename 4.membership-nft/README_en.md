> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🎯 Membership NFT dApp

A Membership NFT system built on Cardano (Preprod Testnet) for the **Building with Aiken** course. The project enables minting membership NFT cards with unique, sequentially incrementing numbers, managed through an Oracle Smart Contract to ensure transparency and security.

## 🏗 Project Architecture

This project is a monorepo consisting of 4 main components:

- `onchain/`: Contains the Smart Contract source code written in **[Aiken](https://aiken-lang.org/)**. Scripts include an Oracle providing the NFT Index data and an NFT minting policy.
- `offchain/`: TypeScript off-chain library built with **[MeshJS](https://meshjs.dev/)**, responsible for constructing transactions interacting with the Oracle and NFT Minting contracts, as well as querying blockchain data.
- `frontend/`: Modern Web3 user interface built with **Next.js**, **Tailwind CSS**, and **Framer Motion**.
- `scripts/`: Contains admin scripts (`setup-oracle.ts`, `stop-oracle.ts`) to initialize or decommission the Oracle Contract on-chain.

## 📚 Documentation & Lecture Materials

Full lecture materials are authored in [`docs/lessons/`](./docs/lessons/):

- **[Comprehensive Lecture Notes (lecture.md)](./docs/lessons/lecture.md)**: Combined Markdown version of all 3 lectures.

Detailed HTML lessons:
- **[Lesson 1: Membership NFT Architecture & Core Patterns](./docs/lessons/lesson_01.html)**
- **[Lesson 2: On-chain Code & Multi-Validator Mechanism](./docs/lessons/lesson_02.html)**
- **[Lesson 3: Off-Chain, Frontend & DApp Lifecycle](./docs/lessons/lesson_03.html)**

## 🚀 Setup & Running the dApp

### 1. Prerequisites
- **Node.js**: Version 18.x or higher.
- **Aiken**: [Install Aiken](https://aiken-lang.org/installation-instructions) (to compile the Smart Contract).
- A Cardano Preprod wallet funded with tADA for transactions.

### 2. Install Dependencies
At the project root directory, run:
```bash
npm install
```

### 3. Compile the Smart Contract (On-chain)
Compile the Aiken source code into `plutus.json` for off-chain usage:
```bash
cd onchain
aiken build
cd ..
```

### 4. Set Up the Oracle (*for Admin only*)
Before the NFT collection can operate, an Oracle Contract must be initialized.

First, rename `.env.example` to `.env` inside `./scripts` and configure it:
```env
BLOCKFROST_API_KEY="preprod..."
MNEMONIC="word1 word2 ... word24"
```

Then run the setup command to obtain the **Oracle Policy ID**:
```bash
npm run setup
```
Once the command succeeds, you will receive the following output:
```
NEXT_PUBLIC_ORACLE_POLICY_ID=<policy_id>
```

### 5. Configure Environment Variables (Frontend)
Rename `.env.example` to `.env` inside `./frontend` and enter the following values:
```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="your-api-key"
NEXT_PUBLIC_ORACLE_POLICY_ID="policy id obtained from step 4"
```

> [!TIP]
> Always update `NEXT_PUBLIC_ORACLE_POLICY_ID` whenever you initialize a new collection using the setup script.

### 6. Run the Front-end
Start the development server to begin minting NFTs:
```bash
npm run dev
```

Open your browser and navigate to: `http://localhost:3000`

---
> [!WARNING]
> This is an educational version intended for practicing Cardano and Aiken, containing certain intentional limitations and vulnerabilities for learning purposes. Please read the security analysis section in the lecture materials before using this design in a real-world application.

*Happy Coding! 🚀*
