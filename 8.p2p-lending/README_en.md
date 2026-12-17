> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🤝 P2P Lending dApp

A peer-to-peer lending dApp on the Cardano network (Preprod Testnet), built as an educational example of smart contracts and decentralized finance (DeFi). In this model, a capital provider (lender) funds a capital seeker (borrower), while the borrower locks assets as collateral to secure the loan. If repaid on time, the borrower returns both principal and interest to reclaim the collateral; if the loan becomes overdue, the lender can liquidate the collateral according to the smart contract's on-chain logic.

This project demonstrates how to build an on-chain lending platform where all loan terms, durations, interest rates, and liquidation rights are defined in smart contracts and enforced directly on the Cardano network.

## 🏗 Project Architecture

This project is a monorepo consisting of three core components:

- `onchain/`: Smart contracts written in Aiken. Defines the on-chain validation logic for loan creation, funding, collateral locking, repayment, and liquidation.
- `offchain/`: TypeScript library built with MeshJS to construct transactions and interact with Cardano.
- `frontend/`: Modern Next.js web interface enabling users to create loan requests, fund loans, track loan statuses, and execute repayments or liquidations.

## 💡 Project Objectives

This project illustrates the following foundational concepts:

- Smart contract design for a P2P lending protocol on Cardano
- Collateralization mechanisms to secure loans on-chain
- Interest calculation and loan maturity enforcement
- Repayment settlement and overdue collateral liquidation rights
- End-to-end integration of on-chain validators, off-chain transaction builders, and a Web3 frontend

## 🚀 Setup & Running the dApp

### 1. Prerequisites

- Node.js: Latest LTS version recommended
- Aiken: Installed following the official documentation
- A Cardano wallet configured for the Preprod Testnet
- Testnet tADA for submitting and testing transactions

### 2. Install Dependencies

From the project root directory, run:

```bash
npm install
```

If you need to install dependencies per module individually:

```bash
cd frontend
npm install

cd ../offchain
npm install
```

### 3. Compile the Smart Contract (On-chain)

Before running the application, compile the Aiken smart contracts to generate the Plutus blueprint:

```bash
cd onchain
aiken build
cd ..
```

To run the on-chain unit tests before deployment:

```bash
cd onchain
aiken check
```

### 4. Configure Environment Variables

Create `.env` files from `.env.example` in `frontend/` and `offchain/` if you need to connect to the Preprod network or a database.

Example `frontend/.env`:

```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
NEXT_PUBLIC_NETWORK="preprod"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your_secret_key"
```

Example `offchain/.env`:

```env
APP_NETWORK="preprod"
BLOCKFROST_API_KEY="your_blockfrost_preprod_key"
APP_MNEMONIC="word1 word2 ... word24"
KOIOS_TOKEN="your_koios_token"
```

> [!NOTE]
> In Next.js, environment variables exposed to the browser must be prefixed with `NEXT_PUBLIC_`.

### 5. Run the Frontend

Start the dApp web interface:

```bash
cd frontend
npm run dev
```

Open your browser and navigate to:

```text
http://localhost:3000
```

### 6. Run Off-chain / Test Scripts

To test the off-chain transaction builders or Cardano interactions:

```bash
cd offchain
npm test
```

## 🧩 P2P Lending Workflow

A peer-to-peer loan progresses through the following lifecycle:

1. Borrower creates a loan request
   - Specifies the requested loan amount (principal)
   - Specifies the proposed interest rate
   - Specifies the loan duration
   - Locks collateral into the smart contract

2. Lender reviews and funds the loan
   - The lender inspects the loan terms in the on-chain datum
   - If acceptable, the lender transfers the principal to the borrower through the contract
   - The contract updates the loan state from `Pending` to `Active`

3. Borrower repays the loan
   - On or before maturity, the borrower repays both principal and accrued interest
   - The lender receives the repayment
   - The borrower reclaims the locked collateral

4. Lender liquidates an overdue loan
   - If the borrower fails to repay before the due date, the lender can trigger liquidation
   - The contract allows the lender to claim the collateral in place of the unpaid debt

5. Borrower cancels an unfunded loan request
   - While the loan remains in the `Pending` state, the borrower may cancel the request and reclaim the locked collateral

## 🛠 Tech Stack

- `Aiken` for on-chain smart contract validation
- `MeshJS` for off-chain transaction building and wallet integration
- `Next.js` + `React` + `Tailwind CSS` for the frontend interface
- `Blockfrost` / `Koios` for blockchain data querying and transaction submission
- `TypeScript` for application logic and transaction handling

## 📁 Project Structure

```text
8.p2p-lending/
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
├── README.md
└── .gitignore
```

## 🧠 Core Smart Contract Logic

In Aiken, the validator enforces the following redeemer actions:

- `Fund`: The lender funds a pending loan request
- `Repay`: The borrower repays principal plus interest and reclaims collateral
- `Cancel`: The borrower cancels the loan request while still unfunded
- `Liquidate`: The lender liquidates the collateral after the loan passes maturity

Each action is guarded by strict on-chain constraints, including:

- verifying the required signatures from the lender or borrower
- validating state transitions (`Pending`, `Active`)
- checking loan maturity boundaries (`due_date`) against the transaction validity range
- ensuring collateral is properly locked and released only to the rightful party
- preventing input manipulation or unauthorized modifications to loan terms

## ✅ Conclusion

P2P Lending is a compelling demonstration of building a decentralized finance application on Cardano. It brings together:

- on-chain smart contracts enforcing loan terms and collateral custody
- off-chain transaction builders for constructing and signing UTxO transactions
- a frontend interface for seamless user interaction

Through this architecture, developers can gain a clear, end-to-end understanding of how core DeFi protocols operate from on-chain validation to user experience.

---

_This project was built as a demonstration for a Cardano development course. Please review and audit thoroughly before deploying to a production environment._

_Happy Coding! 🚀_
