> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 💰 Crowdfund dApp

A crowdfunding dApp on Cardano (Preprod Testnet) built as an educational example of smart contracts and decentralized community finance. In this model, an organization or individual creates a fundraising campaign, users contribute ADA to the pool, and the smart contract enforces the entire lifecycle according to predefined conditions: funding goal, deadline, beneficiary address, and refund rights if the campaign fails to reach its goal.

This project demonstrates how to build an on-chain decentralized fundraising platform where payout rules, refund mechanisms, and time constraints are all governed by smart contracts on Cardano.

## 🏗 Project Architecture

This project consists of two main components:

- `onchain/`: Contains the Aiken smart contract defining the crowdfunding campaign logic: contributing, withdrawing funds when the goal is met, and reclaiming funds if the goal is not met before the deadline.
- `frontend/`: A Next.js web interface that also houses the MeshJS logic for querying blockchain data and building transactions.

## 💡 Project Objectives

This project aims to illustrate the following core concepts:

- Crowdfunding smart contracts on Cardano
- Creating and managing campaigns with a funding goal, deadline, and beneficiary
- On-chain enforced ADA contribution mechanics
- Refund rights for backers when a campaign does not succeed
- Combining on-chain logic, the MeshJS transaction builder, and a Web3 UI

## 🚀 Setup & Running the dApp

### 1. Prerequisites

- Node.js: latest LTS version recommended
- Bun: used to run the frontend test suite
- Aiken: installed following the official installation guide
- A Cardano Preprod wallet funded with tADA
- Internet connection to query blockchain data from Blockfrost or Koios

### 2. Install Dependencies

Inside the `frontend/` directory:

```bash
cd frontend
npm install
```

### 3. Compile Smart Contracts (On-chain)

Before running the application, build the Aiken contract:

```bash
cd onchain
aiken build
cd ..
```

To verify the contract logic before deployment:

```bash
cd onchain
aiken check
```

### 4. Configure Environment Variables

Create a `.env` file from `.env.example` if you need access to Preprod or a database.

Example in `frontend/.env`:

```env
APP_NETWORK="preprod"
BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
```

> [!NOTE]
> In Next.js, environment variables exposed to the client-side frontend must be prefixed with `NEXT_PUBLIC_`.

### 5. Run the Frontend

```bash
cd frontend
npm run dev
```

Open your browser at:

```text
http://localhost:3000
```

### 6. Run Tests

Inside the `frontend/` directory:

```bash
cd frontend
bun test
```

## 🧩 Crowdfund Workflow

A typical fundraising campaign follows these steps:

1. Create a Campaign
   - The campaign creator specifies the beneficiary, goal, and deadline
   - The campaign is stored in a script UTxO with a datum containing its core metadata

2. Donate
   - Users send ADA to the campaign
   - The smart contract verifies that the campaign has not expired, immutable datum fields remain unchanged, and the contribution amount is valid

3. Withdraw Funds When the Goal Is Met
   - Once total contributions reach or exceed the goal before the deadline, the beneficiary can withdraw the funds
   - The smart contract verifies the beneficiary's signature and accompanying conditions

4. Reclaim Funds If the Goal Is Not Met
   - If the deadline passes without the campaign reaching its goal, contributors can reclaim their donated ADA
   - The contract validates each contribution and distributes refunds accurately to each contributor

## 🛠 Tech Stack

- `Aiken` for smart contract logic
- `MeshJS` for off-chain transaction building and wallet integration
- The frontend retrieves all UTxOs and collateral directly from the browser wallet to support multi-address accounts; no seed phrase is stored or used on the server
- `Next.js` + `React` + `Tailwind CSS` for the frontend
- `Blockfrost` / `Koios` for querying blockchain data
- `TypeScript` for transaction logic and UI

## 📁 Project Structure

```text
10.crowdfund/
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

In Aiken, this contract centers around three main actions:

- `Donate`: users contribute ADA to the campaign
- `Withdraw`: the beneficiary withdraws funds once the goal is reached
- `Reclaim`: contributors reclaim their funds if the campaign fails to meet its goal after the deadline

Key constraints include:

- preventing modifications to `beneficiary`, `goal`, and `deadline` in the output datum
- enforcing time constraints via `validity_range`
- verifying that contributions are accurately accumulated per contributor
- ensuring only the beneficiary can withdraw funds when the goal is achieved
- ensuring only valid contributors can reclaim funds after expiration

## ✅ Conclusion

Crowdfund is a strong example of how to build a decentralized fundraising application on Cardano. It demonstrates how:

- smart contracts manage pooled public funds
- users contribute concurrently through on-chain transactions
- campaigns can succeed or fail according to deterministic, predefined rules
- a UI and transaction builder can operate on top of a trustless on-chain system

---

_This project was built as a demo for a Cardano development course. Please evaluate carefully before deploying to a production environment._

_Happy Coding! 🚀_
