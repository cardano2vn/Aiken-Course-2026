> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./readme.md) | **English**

# 🛒 Marketplace Project - Aiken Cardano

This project implements a **decentralized Marketplace** smart contract (NFT / Token exchange) on Cardano following the "Listing, Updating & Buying" model. It allows sellers to list assets, update listing prices, or cancel listings at any time before a purchase occurs.

## 🧩 Mechanism (Validators)

This Marketplace contract supports:
1. **Single script input**: Ensures multiple purchases cannot be executed in the same transaction (preventing Double Satisfaction attacks).
2. **Royalty & Platform Fees**: Automatically deducts the Platform Fee (`platform_fee_rate`) sent to the Admin address (`owner`) and the Royalty Fee (`royalty_rate`) sent to the Creator (`royalty_recipient`) upon a successful purchase.
3. **Price & Address Manipulation Protection**: Ensures that when a seller updates the price (`Update`), the new UTxO at the script can only modify `price` while preserving all other fields (`seller`, `nft`, `royalty`).

### 📋 Data Structure (Datum)
```rust
pub type MValue =
  Pairs<PolicyId, Pairs<AssetName, Int>>

pub type MarketplaceDatum {
  seller: Address,                    // NFT seller address (with full stake key)
  price: Int,                         // Sale price (in lovelace)
  nft: MValue,                        // Listed assets (NFT/Tokens) for sale
  royalty_recipient: Option<Address>, // Creator address receiving royalty fees (if any)
  royalty_rate: Int,                  // Royalty rate (Basis points: 500 = 5%)
}
```

### ⚡ Actions (Redeemer)
* `Buy`: The buyer pays the listing price (covering payment to the seller + platform fee + royalty fee) to receive the NFT.
* `Update`: The seller updates the listing price (requires the seller's signature).
* `Cancel`: The seller cancels the listing and withdraws the asset back to their personal wallet (requires the seller's signature).

---

## 🛠️ Technical Guide

### 1. Build the Contract (Aiken)
```bash
# Compile the contract to Plutus Core (plutus.json)
aiken build

# Run Unit Tests
aiken check
```

### 2. 🎨 User Interface (Frontend)
The `frontend_app` directory contains the web interface source code built with **MeshSDK** and **Next.js**.

#### 🔑 Environment Variables Configuration (.env)
Create a `.env` file inside `frontend_app/` (or copy from `.env.example`) so the application automatically detects your Blockfrost API Key on startup:

```bash
cd frontend_app
cp .env.example .env
```

`.env` contents:
```env
NEXT_PUBLIC_BLOCKFROST_KEY=preprodYOUR_BLOCKFROST_PROJECT_ID
```

> **Note:** You can register an account and obtain a free Preprod Project ID at [Blockfrost.io](https://blockfrost.io).

#### 🚀 Run the Web Application
```bash
cd frontend_app
npm install
npm run dev
```

---

## 📂 Directory Structure
* `validators/marketplace.ak`: Contains the main contract logic.
* `validators/tests/marketplace.ak`: Test suite (7 test cases).
* `frontend_app/`: Next.js + MeshSDK web application source code.
* `plutus.json`: Build artifact generated after compilation.

---
*This project is part of the Aiken 2026 Course series.*
