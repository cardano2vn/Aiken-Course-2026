# Kiến trúc Tổng quát Hệ thống (System Architecture)

Tài liệu này cung cấp cái nhìn tổng quan về kiến trúc của hệ thống Cardano Stablecoin (VNDC).

## 1. Sơ đồ Kiến trúc Mức cao (High-Level Architecture)

```mermaid
graph TD
    classDef frontend fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef offchain fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#000;
    classDef onchain fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#000;
    classDef user fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000;

    %% Người dùng
    subgraph User["Người dùng"]
        Browser["Ví CIP-30"]:::user
    end

    %% Frontend
    subgraph Frontend["Frontend (Next.js)"]
        WalletCtx["WalletContext / WalletConnect"]:::frontend
        UI["MintPanel, PositionList"]:::frontend
    end

    %% Offchain
    subgraph Offchain["Offchain (MeshJS)"]
        Tx["Transactions (Mint/Burn/Liquidate)"]:::offchain
        Queries["queries.ts (positions, rate)"]:::offchain
    end

    %% Onchain
    subgraph Onchain["On-chain: Stablecoin validator"]
        MintingHandler["Mint Handler"]:::onchain
        SpendHandler["Spend Handler"]:::onchain
    end

    %% Oracle Reference riêng
    subgraph Onchain2["On-chain: Oracle validator"]
        OracleRef["Oracle UTxO"]:::onchain
    end

    %% Kết nối
    Browser --> WalletCtx --> UI
    UI --> Tx
    Queries --> UI
    Queries --> Tx
    Tx --> MintingHandler
    Tx --> SpendHandler
    OracleRef --> Tx
```

## 2. Cấu trúc thư mục

Hệ thống được tổ chức thành monorepo bao gồm các thành phần chính sau:

```text
stablecoin/
├── onchain/                     # Hợp đồng thông minh (Aiken)
│   └── validators/
│       ├── stablecoin.ak        # Validator cốt lõi (Mint/Spend)
│       └── oracle.ak            # Validator quản lý Oracle UTxO (One-Shot NFT)
├── offchain/                    # SDK TypeScript (MeshJS)
│   ├── src/
│   │   ├── transactions-user.ts # Giao dịch người dùng (Mint/Burn/Liquidate)
│   │   ├── transactions-admin.ts# Giao dịch quản trị (Deploy/Update/Delete Oracle)
│   │   ├── queries.ts           # Truy vấn Oracle & Position qua PositionToken
│   │   ├── utils.ts             # Các hàm tính toán tài chính & parse định dạng
│   │   ├── types.ts             # Định nghĩa kiểu dữ liệu (Position, OracleInfo)
│   │   └── config.ts            # Cấu hình Policy ID, địa chỉ và tham số mạng
│   └── tests/                   # Bộ kiểm thử Vitest + MeshJS Offline + fast-check
│       ├── queries.test.ts
│       ├── transactions-user.test.ts
│       ├── transactions-admin.test.ts
│       ├── properties.test.ts
│       └── utils.test.ts
└── frontend/                    # Giao diện Web3 (Next.js)
```

## 3. Các thành phần chính

| Package | Công nghệ | Trách nhiệm |
|---|---|---|
| `onchain/` | Aiken (Plutus V3) | Thực thi luật thế chấp (150%), thu phí dev, xác thực tỉ giá Oracle. |
| `offchain/` | TypeScript, MeshJS | Xây dựng giao dịch, xử lý Reference Inputs từ Oracle, tính toán phí. |
| `frontend/` | Next.js, Tailwind CSS | Giao diện quản lý các vị thế thế chấp, theo dõi tỉ giá và trạng thái giao dịch. |

## 4. Quy trình Giao dịch Đặc thù

### 4.1 Giao dịch Mint (Mở vị thế thế chấp)
Giao dịch này thực hiện các hành động sau:
1.  **Mint VNDC & PositionToken**: Đúc lượng token VNDC mong muốn gửi về ví người dùng, đồng thời đúc đúng `1 PositionToken` để định danh vị thế on-chain.
2.  **Lock ADA**: Khóa số ADA thế chấp (tối thiểu 10 ADA) cùng `1 PositionToken` và `PositionDatum` vào địa chỉ **Franken Address (CIP-19)** của Script nhằm bảo toàn quyền Staking cho chủ vị thế.
3.  **Reference Input**: Đọc dữ liệu từ Oracle UTxO (qua CIP-31) để làm bằng chứng về tỉ giá tại thời điểm đúc.

*Giao dịch Mint không thu phí dev để khuyến khích người dùng mở vị thế.*

### 4.2 Giao dịch Burn (Giải chấp)
1.  **Burn VNDC & PositionToken**: Người dùng gửi đủ lượng VNDC đã nợ kèm `1 PositionToken` vào giao dịch để đốt bỏ.
2.  **Unlock ADA**: Validator cho phép rút ADA thế chấp từ Script về ví người dùng (yêu cầu chữ ký của chủ vị thế).
3.  **Dev Fee**: Hệ thống thu phí 0.5% giá trị tài sản thế chấp (tối thiểu 1 ADA để đảm bảo Min UTxO).

### 4.3 Giao dịch Liquidate (Thanh lý)
Khi giá ADA giảm mạnh khiến tỉ lệ thế chấp thấp hơn mức an toàn (`CR < 150%`), bất kỳ ai cũng có quyền thanh lý vị thế đó:
1.  **Burn VNDC & PositionToken**: Người thanh lý (Liquidator) dùng VNDC của mình để trả nợ thay cho vị thế và đốt bỏ `1 PositionToken`.
2.  **Unlock ADA**: Toàn bộ ADA thế chấp được giải phóng khỏi script và phân phối theo mô hình thác đổ (*Waterfall*): ưu tiên giá trị bù nợ (`debtLovelace`), trích phí **Dev Fee** (0.5%, tối thiểu 1 ADA nếu phần dư sau bù nợ đủ trả, ngược lại miễn phí dev), trả thưởng **Liquidator Reward** (tối đa 2% tài sản thế chấp).
3.  **Refund Owner**: Số dư còn lại sau các khoản trên sẽ được hoàn trả cho chủ vị thế cũ nếu đạt ngưỡng tối thiểu (`>= 1 ADA`); nếu nhỏ hơn 1 ADA, phần lẻ này được dồn cho Liquidator để tránh tạo UTxO rác.

### 4.4 Tối ưu chi phí với Reference Script
Để giảm thiểu tối đa chi phí giao dịch, cả hai hợp đồng (`stablecoin.ak` và `oracle.ak`) đều được triển khai on-chain dưới dạng **Reference Script**.
- Các giao dịch Mint, Burn, Liquidate và Update Oracle không cần phải đính kèm toàn bộ bytecode của hợp đồng vào thân giao dịch.
- Thay vào đó, giao dịch chỉ cần trỏ tới UTxO chứa Reference Script thông qua `.mintTxInReference()` và `.spendingTxInReference()`, giúp giảm đáng kể kích thước giao dịch (tx size) và phí thực thi (execution fee).

## 5. Vòng Đời Của Một Vị Thế Thế Chấp (Lifecycle)

Quy trình quản lý một vị thế thế chấp tuân theo một vòng đời khép kín:

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Mint VNDC (Khóa ADA)
    ACTIVE --> REDEEMED: Burn VNDC (Giải chấp)
    ACTIVE --> LIQUIDATED: ADA giảm giá (Bị thanh lý)
    LIQUIDATED --> CLOSED
    REDEEMED --> CLOSED
    CLOSED --> [*]
```

- **`ACTIVE`**: Vị thế được mở khi người dùng gửi ADA vào hợp đồng để đúc VNDC. Tài sản thế chấp bị khóa tại địa chỉ script.
- **`REDEEMED`**: Người dùng hoàn trả (đốt) số VNDC đã đúc để rút lại ADA thế chấp, kết thúc vị thế một cách chủ động.
- **`LIQUIDATED`**: Vị thế bị ép buộc đóng bởi bên thứ ba khi tài sản thế chấp không còn đủ an toàn, đảm bảo tính thanh khoản cho hệ thống.

## 6. Testing

Dự án sử dụng **`OfflineFetcher`**, **`TxTester`**, **`OfflineEvaluatorScalus`** và **`fast-check`** trong bộ test off-chain (`offchain/tests/`):
- **Xác thực cấu trúc & logic Local**: `OfflineFetcher` cung cấp `DEFAULT_PROTOCOL_PARAMETERS` và Mock UTxO trong RAM; `TxTester` khẳng định chữ ký, token mint/burn, output values; toàn bộ bytecode Aiken Plutus V3 được `OfflineEvaluatorScalus` thực thi cục bộ để đo `mem`/`steps`.
- **Phân tách Admin / User & Property-Based Testing**: Tách rõ `transactions-admin.test.ts`, `transactions-user.test.ts` cùng `utils.test.ts`, `queries.test.ts` và 7 tính chất bất biến `[P1]–[P7]` trong `properties.test.ts`.
- **Negative Testing**: Bao gồm các trường hợp cố tình vi phạm (over-mint vượt 150%, update Oracle sai ví Operator hoặc `newRate <= 0`, burn sai dev address, thanh lý khi `CR >= 150%`) để chứng minh Validator từ chối đúng quy tắc.

## 7. Vai trò của Oracle

Để phục vụ cho mục đích giảng dạy, hệ thống sử dụng Oracle giả lập, vận hành bằng tay. Tỷ giá ADA/VND được lưu trữ trong 1 reference UTxO trên blockchain, được quản lý bởi Oracle validator. 

### 7.1 Cách triển khai (Deploy)
Oracle được khởi tạo thông qua giao dịch `deployTx` (hợp đồng `oracle.ak`):
- Script này đúc ra một **OracleNFT** (One-Shot NFT) để định danh duy nhất cho Oracle.
- Đồng thời, script tạo ra một UTxO khóa `OracleNFT` lại, kèm theo **Inline Datum** (`OracleDatum`) chứa thông tin tỉ giá ADA/VND hiện tại. Việc cập nhật tỉ giá bản chất là việc tiêu thụ UTxO này và tạo ra UTxO mới mang `OracleNFT` với Datum mới.

### 7.2 Tích hợp vào Giao dịch
- Off-chain có nhiệm vụ tìm UTxO mang `OracleNFT` này và đưa vào giao dịch dưới dạng **Reference Input**. 
- On-chain sẽ đọc dữ liệu từ UTxO đó để tính toán số lượng VNDC tối đa được phép đúc hoặc xác định điều kiện thanh lý. Mọi giao dịch cố tình dùng UTxO giả mạo (không có `OracleNFT`) đều sẽ bị từ chối.
