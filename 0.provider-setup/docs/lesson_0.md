> **🌐 Language / Ngôn ngữ:** [**Tiếng Việt**](./bai_giang_0.md) | **English**

# Appendix (Module 0): Setting Up a Blockchain Provider — Migrating From Blockfrost to Demeter

> **Why does this appendix exist?**
> All projects in this course use Blockfrost as the Blockchain Provider. This API provider will sunset its service on **December 30, 2026** (for the Cardano Preprod Testnet). This appendix guides you through migrating to **Demeter (Cardano Blockfrost Port)** as a drop-in replacement so your learning experience continues uninterrupted.

---

## 1. What Is a Blockchain Provider?

When building a Web3 application on Cardano, your web browser cannot communicate directly with the blockchain network on its own. Instead, it needs an **"intermediary gateway"** called a **Blockchain Provider** (which enables the application to read on-chain data and submit transactions).

For a long time, **Blockfrost** (`blockfrost.io`) has been the most popular API gateway for off-chain applications to query UTxO data, evaluate Plutus script execution budgets, and submit transactions to the Cardano network. All off-chain and frontend source code across the 12 modules of this course is built around the `BlockfrostProvider` class from `@meshsdk/core`.

However, the Blockfrost team has officially announced a phased shutdown schedule for their centralized API infrastructure:
- **December 15, 2026:** Sunset of API access for **Preview Testnet**.
- **December 30, 2026:** Sunset of API access for **Preprod Testnet** and **IPFS** storage services.
- **January 31, 2027:** Sunset of API access for **Cardano Mainnet**.

### Why Choose Demeter as Our Primary Migration Solution?

The Blockfrost team itself recommends that developers migrate to **Demeter (`demeter.run`)** — a Cardano Web3 infrastructure platform developed by **TxPipe** (the team behind many core tools in the Aiken/Cardano ecosystem). Demeter offers the **Cardano Blockfrost Port** service, which is 100% REST API–compatible with the original Blockfrost service.

Specifically, the `BlockfrostProvider` class in **MeshJS** natively supports two initialization modes:
1. Passing a traditional Blockfrost `projectId` (starting with `preprod...` or `mainnet...`).
2. Passing a **`baseUrl`** directly (starting with `https://...`) pointing to a Blockfrost-compatible endpoint.

Thanks to this mechanism, you only need to spin up a Preprod port on Demeter and paste the Endpoint URL into your project's `.env` file **without modifying a single line of source code**.

---

## 2. Create a Free Connection Port on Demeter (3 Steps)

### Step 1: Create an Account on Demeter Console

1. Visit [https://console.demeter.run](https://console.demeter.run) and sign in with **GitHub**, **Google**, or Email.
2. On your first sign-in, follow the on-screen instructions to create a new **Project** (you can name it whatever you like, e.g., `Aiken-Course`).

### Step 2: Create a Blockfrost Port for `cardano-preprod`

1. In the left sidebar of your Project, select **`Ports`** → click the button to create a new Port and choose the **Blockfrost** service.
2. Select the **`cardano-preprod`** network and click `DEPLOY`. The **`FREE`** tier provides up to **430,000 requests/day** for free, which is more than enough for the entire course.
3. Wait a few seconds for the status to turn green (**`Running`**). The screen will display an info panel with two fields: **`ENDPOINT`** and **`API KEY`** (starting with `blockfro...`):

![Blockfrost port interface on Demeter Console](./resources/demeter-blockfrost-port.png)

### Step 3: Assemble the Connection URL & Quick Test

1. Click the **`COPY`** button on the **`API KEY`** row to copy your key.
2. Prepend the copied key to **`ENDPOINT`** right after `https://` (separated by a dot `.`), then append `/api/v0` at the end of **`ENDPOINT`** *(note: do **not** include a trailing `/`)*:

  ```text
  https://<YOUR_API_KEY>.cardano-preprod.blockfrost-m1.dmtr.host/api/v0
  ```

  *Example of a complete URL:*

  ```text
  https://blockfro1a2b3c4d5e6fcdr7.cardano-preprod.blockfrost-m1.dmtr.host/api/v0
  ```

3. **Quick browser verification:** Open a new browser tab, paste the assembled URL with `/blocks/latest` appended at the end, and press Enter:
  ```text
  https://<YOUR_API_KEY>.cardano-preprod.blockfrost-m1.dmtr.host/api/v0/blocks/latest
  ```
  If the browser renders a JSON payload containing the latest block information (such as `"height"`, `"hash"`, `"slot"`, etc.), congratulations — your connection port is working properly! Make sure to **save the URL from step 2** in your personal notes for all upcoming lessons.

---

## 3. How to Use This URL in the Lessons

You only need to remember **one rule** across Module 01 through Module 12:

> **Replacement rule:** Whenever a project's `.env` file asks for a **Blockfrost API Key** (whether the variable name is `BLOCKFROST_API_KEY`, `NEXT_PUBLIC_BLOCKFROST_API_KEY`, or `NEXT_PUBLIC_BLOCKFROST_KEY`), simply paste your full Demeter URL from Step 3 into that value and the application will run normally **without changing a single line of source code**.

*Example in a `.env` configuration file:*

- **Before (using legacy Blockfrost):**
  ```env
  NEXT_PUBLIC_BLOCKFROST_API_KEY="preprodxxxxxxxxxxxxxxxxxxxxxxxx"
  ```
- **Now (using your Demeter URL):**
  ```env
  NEXT_PUBLIC_BLOCKFROST_API_KEY="https://blockfro1a2b3c4d5e6fcdr7.cardano-preprod.blockfrost-m1.dmtr.host/api/v0"
  ```

---

Your Cardano Preprod network connection setup is now complete! You are ready to jump into **Module 01: Secret Number** and start your journey building dApps with Aiken.
