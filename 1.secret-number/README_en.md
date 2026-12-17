> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🎯 Secret Number dApp

A simple educational game dApp on the Cardano network (Preprod Testnet). Players guess a secret number between `1` and `999,999`. If they guess correctly, they win an ADA reward from the Smart Contract's Treasury!

## 🏗 Project Architecture

This project is a monorepo consisting of 4 main components:

- `onchain/`: Contains the Smart Contract source code written in **[Aiken](https://aiken-lang.org/)**. The script verifies whether the player guessed the right number and limits the withdrawal amount.
- `offchain/`: TypeScript transaction library built with **[MeshJS](https://meshjs.dev/)**, responsible for building transactions and querying data on the Cardano network.
- `frontend/`: Modern Web3 user interface built with **Next.js**, **Tailwind CSS**, and **Framer Motion**.
- `scripts/`: Contains the deployment script (`deploy.ts`) to initialize the initial Game UTxO on-chain.

## 🚀 Setup & Running the dApp

### 1. Prerequisites
- **Node.js**: Recommended `node >= 24.16.0` (or the latest LTS versions of Node 20 / 22) to avoid native binary compilation issues (such as `lightningcss`).
- **Aiken**: [Install Aiken](https://aiken-lang.org/installation-instructions) (to compile the Smart Contract).
- A Cardano Preprod wallet funded with tADA.

### 2. Install Dependencies
At the project root directory, run:
```bash
npm install
```

### 3. Compile the Smart Contract (On-chain)
Before running the project, compile the Aiken source code into `plutus.json`:
```bash
cd onchain
aiken build
cd ..
```

### 4. Deploy the Game Treasury (*for Admin only*)
To start the game, an initial reward treasury is required. The deploy command uses your Admin wallet to lock tADA into the Smart Contract address along with the first secret number.

First, rename `.env_example` to `.env` inside `./scripts` and update the following values:
```env
# Blockfrost API Key for the Preprod network
BLOCKFROST_API_KEY="preprod..."

# 15- or 24-word mnemonic of the Admin wallet (used to initialize the game)
MNEMONIC="word1 word2 ... word24"

# Game initialization config
INITIAL_SECRET=100
INITIAL_TREASURY_ADA=5000
```

After updating `.env`, run the following command from the project root to deploy:
```bash
npm run deploy
```

### 5. Configure Environment Variables
Rename `.env_example` to `.env` inside `./frontend` and enter your Blockfrost API key:
```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="your Blockfrost Preprod API key"
```

> [!NOTE]
> Next.js requires the `NEXT_PUBLIC_` prefix for the API Key variable so that it can be exposed to the browser.

### 6. Run the Front-end
Start the Next.js development server to play the game:
```bash
npm run dev
```
Open your browser and navigate to: `http://localhost:3000`

---
*This project was built as a demo for the Cardano programming course. Please review carefully before using in a production environment.*

*Happy Coding! 🚀*
