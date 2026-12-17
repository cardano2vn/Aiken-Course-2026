> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./readme.md) | **English**

# ⏳ Vesting Project (v2) - Locking Assets on Cardano

This project implements a **Vesting** (time-locked asset) smart contract on Cardano. It allows a user (Owner) to lock a certain amount of assets for another party (Beneficiary) so that the beneficiary can claim them after a specified deadline.

## 🧩 How It Works (Validators)

The contract is guarded by two core conditions depending on the action:
1. **Lock deadline (`lock_until`)**: The beneficiary can only withdraw the funds after this timestamp has passed.
2. **Owner cancellation (`Owner cancel`)**: The original owner has the right to withdraw the funds at any time (before or after the lock deadline expires), providing flexibility for organizations.

### 📋 Data Structure (Datum)
```rust
pub type VestingDatum {
  lock_until: Int,   // POSIX time (ms), e.g., 1672843961000
  owner: ByteArray,  // Owner's KeyHash
  beneficiary: ByteArray, // Beneficiary's KeyHash
}
```

### ⚡ Actions (Redeemer)
* `Claim`: The beneficiary claims the funds (after `lock_until` has been reached).
* `Cancel`: The owner reclaims the funds (at any time).

---

## 🛠️ Technical Guide

### 1. Build the Contract (Aiken)
```bash
# Compile the contract
aiken build

# Run unit tests
aiken check
```

### 2. 🎨 User Interface (Frontend)
The `frontend_app` directory contains the web UI source code built with **MeshSDK** and **Next.js**.

**Configure API Key:**
Before running the application, you need to provide a Blockfrost API Key to connect to the network:
1. Copy `.env.example` to `.env`:
   ```bash
   cd frontend_app
   cp .env.example .env
   ```
2. Open `.env` and fill in your Blockfrost Project ID:
   `NEXT_PUBLIC_BLOCKFROST_KEY=your_key_here`

**Run the application:**
```bash
npm install
npm run dev
```

---

## 📂 Directory Structure
* `validators/vesting.ak`: Main contract logic.
* `frontend_app/`: Web application source code.
* `plutus.json`: Compiled contract artifact.
* `docs.md`: Project reference documentation.

---
*Part of the Aiken Course 2026 series. A secure and flexible Vesting solution for the Cardano ecosystem.*
