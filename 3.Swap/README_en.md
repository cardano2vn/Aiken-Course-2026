> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./readme.md) | **English**

# 💱 Swap Project - Aiken Cardano

This project implements an **Atomic Swap** smart contract on Cardano. It enables a user (Initiator) to post an offer to exchange a given amount of one asset for a specific amount of another asset in a secure and trustless manner.

## 🧩 How It Works (Validators)

The contract enforces 2 core conditions when a swap takes place:
1. **Single script input**: Ensures multiple swaps cannot be executed together in the same transaction (preventing Double Satisfaction attacks).
2. **Full payment**: The Initiator must receive the exact requested asset amount (`to_receive`) in the transaction outputs.

### 📋 Data Structure (Datum)
```rust
pub type SwapDatum {
  initiator: Address,   // Initiator's address
  to_provide: MValue,   // Assets provided by the initiator (locked in the UTxO)
  to_receive: MValue,   // Assets requested in return
}
```

### ⚡ Actions (Redeemer)
* `Swap`: Anyone can execute the swap as long as they send the required assets to the Initiator.
* `Cancel`: Only the Initiator is allowed to cancel and reclaim their locked assets.

---

## 🛠️ Technical Guide

### 1. Build the Contract (Aiken)
```bash
# Compile the contract to Plutus Core (plutus.json)
aiken build

# Run unit tests
aiken check
```

### 2. 🎨 User Interface (Frontend)
The `frontend_app` directory contains the web UI source code built with **MeshSDK** and **Next.js**.

#### 🔑 Configure Environment Variables (.env)
Create a `.env` file inside `frontend_app/` so the application can load your Blockfrost API Key on startup:

```env
NEXT_PUBLIC_BLOCKFROST_KEY=preprodYOUR_BLOCKFROST_PROJECT_ID
```

> **Note:** You can register for an account and obtain a free Preprod Project ID at [Blockfrost.io](https://blockfrost.io).

#### 🚀 Start the Web Application
```bash
cd frontend_app
npm install
npm run dev
```

---

## 📂 Directory Structure
* `validators/swap.ak`: Main contract logic.
* `frontend_app/`: Web application source code.
* `plutus.json`: Compiled artifact generated after building.

---
*Part of the Aiken Course 2026 series.*
