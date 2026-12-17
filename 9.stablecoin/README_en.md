> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./README.md) | **English**

# 🛡️ Cardano Stablecoin (VNDC)

The Cardano Stablecoin project, built on the Cardano Preprod Testnet, serves as a practical reference implementation of a real-world DeFi protocol. The system enables users to mint the **VNDC** stablecoin by locking **ADA** as collateral at a 150% collateralization ratio, backed by an on-chain price-feed **Oracle**.

> **Educational Objective:** Help developers master the techniques required to build a Collateralized Debt Position (CDP) system, integrate an on-chain Oracle, utilize Reference Inputs, and execute end-to-end on-chain testing with **Aiken** alongside fully local off-chain testing powered by **OfflineFetcher**, **TxTester**, **OfflineEvaluatorScalus**, and **fast-check**.

## 🏗 Project Architecture

The project is structured as a monorepo comprising three main components:

- **`onchain/`**: Smart contract source code (Aiken). Contains the `stablecoin.ak` validator, which serves as both the Minting Policy for VNDC and the Spending Validator for ADA collateral.
- **`offchain/`**: Blockchain interaction SDK library. Implements transaction-building logic, developer fee handling, and Oracle data integration.
- **`frontend/`**: Web3 user interface application (Next.js, Tailwind CSS v4) allowing users to open, monitor, and manage collateralized positions.

📚 *For detailed system design documentation, please refer to:*
- [System Architecture](./docs/architecture.md)
- [Smart Contract Architecture](./docs/smart-contract-architecture.md)

## 💡 Key Features

1. **Mint VNDC**: Lock ADA as collateral (minimum 10 ADA) to mint stablecoins. The protocol automatically calculates the maximum mintable VNDC based on the Oracle exchange rate and the 150% safety collateralization ratio.
2. **Burn VNDC**: Repay stablecoins to unlock and withdraw the underlying ADA collateral.
3. **Liquidate Position**: When a position's collateralization ratio drops below the safety threshold (Collateral Ratio < 150%), anyone can submit VNDC to liquidate that position. The submitted VNDC repays the position's debt, and the liquidator receives the corresponding amount of ADA plus a liquidation reward (up to 2% of the collateral value).
4. **Oracle Integration**: Uses Reference Inputs to read the ADA/VNDC exchange rate directly from the Oracle UTxO without consuming it.
5. **Dev Fee**: Automatically collects a 0.5% developer fee on the collateral value (with a minimum of 1 ADA to satisfy min-ADA UTxO requirements) for every `burn` and `liquidate` transaction.
6. **Owner Refund**: Upon liquidation, any remaining collateral after deducting the developer fee and liquidator reward is returned to the position owner.

---

## 🚀 Setup & Running Guide

### 1. Prerequisites
- **Node.js**: Version 18.x or higher.
- **Aiken**: Install [Aiken v1.1.17+](https://aiken-lang.org/installation-instructions).
- A Cardano Preprod wallet (e.g., Eternl, Lace) funded with test ADA (tADA).

### 2. Install Dependencies
From the root of the `stablecoin` project directory, run:
```bash
npm install
```

### 3. Test & Build

**A. On-chain (Aiken)**
Run unit tests for the validator:
```bash
cd onchain
aiken check
```
Compile the smart contract:
```bash
aiken build
```

**B. Off-chain (Vitest)**
The project leverages an off-chain testing suite built on `OfflineFetcher`, `TxTester`, `OfflineEvaluatorScalus`, and `fast-check` to verify transaction structures, mathematical invariants, and local Plutus V3 script execution (organized into `utils.test.ts`, `queries.test.ts`, `transactions-admin.test.ts`, `transactions-user.test.ts`, and `properties.test.ts`):
```bash
# Option 1: Run directly from the project root
npm test

# Run in watch mode
npm run test:watch

# Option 2: Or navigate into the offchain directory
cd offchain && npm test
```

### 4. Environment Variables
Create a `.env` file inside the `./frontend` directory:
```env
NEXT_PUBLIC_BLOCKFROST_API_KEY="preprod..."
NEXT_PUBLIC_DEV_ADDRESS="addr_test1..." # Wallet address receiving the developer fee (Dev Fee)
NEXT_PUBLIC_OPERATOR_ADDRESS="addr_test1..." # Administrator/Operator wallet address
```

### 5. Run the Frontend
```bash
npm run dev
```
Open your browser and navigate to: `http://localhost:3000`

### 6. Admin / Operator Workflow
Navigate to the **Oracle Admin** tab (or `http://localhost:3000/admin`) and connect the Operator wallet (matching `NEXT_PUBLIC_OPERATOR_ADDRESS`):

1. **Protocol Deployment (Deploy)**:
   - Enter the initial exchange rate in the **Initial Rate (VND/ADA)** field (e.g., `20,000`).
   - Click **Deploy** and sign the transaction in your wallet.
   - Click **Copy all** on the result panel to copy the three deployment parameters (`oracleNftPolicyId`, `oracleRefUtxo`, `stablecoinRefUtxo`) and paste them into `frontend/src/config/deployment.json`.
2. **Oracle Rate Update (Update)**:
   - Enter the new exchange rate in the **Enter New Rate (VND/ADA)** field (e.g., `15,000`).
   - Click **Update Rate** and sign the transaction in your wallet to record the new price on-chain.
3. **Permanent Protocol Shutdown (Delete Oracle / Protocol Sunset)**:
   - Click the red **Delete Oracle** button in the top-right corner of the Oracle card.
   - In the confirmation modal, click **Confirm Delete** and sign the transaction with the Admin wallet to close the Oracle UTxO and burn the Oracle NFT.
   - *(Note: Once executed, Mint and Liquidate operations are permanently disabled; users can only perform Burn transactions to repay debt and reclaim their collateral).*

---
*This project was built as an educational demo for a Cardano development course. Please conduct thorough security audits and careful evaluation before deploying to a production environment.*

*Happy Coding! 🚀*
