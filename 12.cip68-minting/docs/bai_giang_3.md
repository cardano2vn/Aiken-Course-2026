# Bài 3: Off-chain, frontend và vòng đời giao dịch

## Mục tiêu bài học

Sau bài này, bạn có thể:

1. Theo dõi dữ liệu từ form đến unsigned transaction và từ blockchain trở lại giao diện.
2. Giải thích vai trò của `MeshAdapter`, server action, transaction builder và browser wallet.
3. So sánh luồng Mint, Update và Burn/Remove.
4. Phân biệt kiểm tra của UI, builder và smart contract.
5. Đọc và chẩn đoán lỗi ở từng tầng.

Video: [Building with Aiken - Bài 12.3: Off-chain, Frontend & DApp Lifecycle](https://www.youtube.com/watch?v=3OBfrFphySU&t=862s).

## 1. Luồng tổng quát

Một hành động trong dApp đi qua ba tầng:

```text
Frontend  -> form, validation cơ bản, gọi server action
Off-chain -> builder tạo unsigned transaction
On-chain  -> ví ký, submit; ledger và validator xác thực
```

| Tầng | Công việc chính | Không phải trách nhiệm |
|---|---|---|
| Frontend | Thu thập metadata, hiển thị trạng thái, gọi action | Không quyết định giao dịch hợp lệ |
| Builder/off-chain | Query UTxO, parameterize script, encode datum, xây transaction | Không thay thế kiểm tra on-chain |
| Ví | Ký bằng private key, hiển thị transaction để người dùng xác nhận | Không giữ khóa ở server |
| Cardano ledger | Kiểm tra rule, cân bằng tài sản và chạy validator | Không cập nhật ngay giao diện |

Luồng điển hình:

```text
Form
  -> server action
  -> MeshAdapter khởi tạo policy/store
  -> MeshTxBuilder dựng transaction
  -> browser wallet ký
  -> browser wallet submit
  -> ledger xác nhận
  -> provider/indexer trả dữ liệu mới
  -> UI cập nhật
```

`complete()` chỉ tạo unsigned transaction. Chỉ sau `signTx()` và `submitTx()` transaction mới được gửi lên mạng.

## 2. Khởi tạo môi trường transaction

[`MeshAdapter`](../frontend/src/adapters/mesh.adapter.ts) gom cấu hình dùng chung cho builder:

1. Lấy change address và payment key hash của issuer.
2. Đọc compiled code của spend và minting script.
3. Parameterize script bằng platform fee, issuer và platform address.
4. Tính spend address và policy ID.
5. Tạo Mesh transaction builder, fetcher và evaluator.

```ts
const issuer = deserializeAddress(this.issuerAddress).pubKeyHash;
const platform = deserializeAddress(this.platformAddress);
const platformHash = platform.pubKeyHash;
const platformStakeHash = platform.stakeCredentialHash;

this.spendScriptCbor = applyParamsToScript(this.spendCompileCode, [
    this.platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);

this.spendAddress = serializePlutusScript(
    this.spendScript,
    undefined,
    APP_NETWORK_ID,
    false,
).address;

this.mintScriptCbor = applyParamsToScript(this.mintCompileCode, [
    this.platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);

this.policyId = resolveScriptHash(this.mintScriptCbor, "V3");
```

Issuer khác nhau tạo policy và store address khác nhau. Vì vậy mọi bước sau phải dùng cùng network, ví issuer và artifact đã compile.

### UTxO và collateral

`getWalletForTx()` lấy:

- wallet UTxO để cân bằng ADA và phí;
- change address;
- collateral cho transaction Plutus.

Collateral không đồng nghĩa với phí hoặc một UTxO thông thường. Với cấu hình hiện tại, wallet cần một UTxO chỉ chứa lovelace với tối thiểu 5 ADA:

```ts
utxos.find((utxo) => {
    const amount = utxo.output.amount;
    return amount.length === 1
        && amount[0].unit === "lovelace"
        && Number(amount[0].quantity) >= 5_000_000;
});
```

Nếu ví không có UTxO phù hợp, builder không thể hoàn tất transaction dù dữ liệu NFT hợp lệ.

## 3. Mint

Đầu tiên, builder kiểm tra asset name và tạo asset unit:

```ts
if (!assetName.trim()) {
    throw new Error("Asset name is required.");
}
if (assetNameByteLength(assetName) > 28) {
    throw new Error("Asset name must be 28 bytes or fewer.");
}

const assetNameHex = stringToHex(assetName);
const refAssetUnit = this.policyId + CIP68_100(assetNameHex);
```

Độ dài phải tính theo UTF-8 bytes, không phải `string.length`. Builder tìm reference UTxO tại store; nếu tên đã tồn tại trong policy/store hiện tại thì từ chối mint.

Transaction Mint tạo hai token:

| Token | Quantity | Đích |
|---|---:|---|
| Prefix `222` | `+1` | Ví người nhận |
| Prefix `100` | `+1` | Store address |

Reference token đi cùng inline datum chứa metadata và author:

```ts
unsignedTx
    .mintPlutusScriptV3()
    .mint("1", this.policyId, CIP68_222(assetNameHex))
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr0([]))
    .txOut(receiver ?? walletAddress, [
        { unit: this.policyId + CIP68_222(assetNameHex), quantity: "1" },
    ])
    .mintPlutusScriptV3()
    .mint("1", this.policyId, CIP68_100(assetNameHex))
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr0([]))
    .txOut(this.spendAddress, [
        { unit: this.policyId + CIP68_100(assetNameHex), quantity: "1" },
    ])
    .txOutInlineDatumValue(
        this.metadataToCip68(metadata, issuerHash),
        "JSON",
    );
```

Sau đó builder chọn UTxO, thêm fee, change address, required signer, collateral và network:

```ts
unsignedTx
    .txOut(this.platformAddress, [
        { unit: "lovelace", quantity: String(this.platformFee) },
    ])
    .selectUtxosFrom(utxos)
    .changeAddress(walletAddress)
    .requiredSignerHash(deserializeAddress(walletAddress).pubKeyHash)
    .txInCollateral(collateral.input.txHash, collateral.input.outputIndex)
    .setNetwork(APP_NETWORK);

return await unsignedTx.complete();
```

Builder thêm yêu cầu chữ ký; ví mới thực hiện ký; smart contract mới kiểm tra chữ ký đó khớp với issuer/author.

## 4. Update

Update không sửa UTxO hiện có. Transaction tiêu reference UTxO cũ rồi tạo reference UTxO mới tại cùng store address.

Builder tìm reference UTxO hiện hành:

```ts
const utxoRef = await this.getAddressUTXOAsset(
    this.spendAddress,
    this.policyId + CIP68_100(stringToHex(assetName)),
);
if (!utxoRef) {
    throw new Error("Reference token not found in the store.");
}
```

Phần transaction tương ứng:

```ts
spendingPlutusScriptV3()
    .txIn(utxoRef.input.txHash, utxoRef.input.outputIndex)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr0([]))
    .txInScript(this.spendScriptCbor)
    .txOut(this.spendAddress, [
        { unit: this.policyId + CIP68_100(assetNameHex), quantity: "1" },
    ])
    .txOutInlineDatumValue(updatedDatum, "JSON");
```

Redeemer `Update` yêu cầu datum mới vẫn giữ author. UI có thể chặn user không phải author để hiển thị trải nghiệm rõ ràng, nhưng smart contract mới là lớp bảo vệ cuối cùng.

### Stale UTxO

Reference UTxO có thể đã bị update/burn bởi transaction khác hoặc bởi một lần submit trước. Khi đó builder không được dùng lại UTxO cũ. Cách xử lý:

1. Query lại reference UTxO.
2. Hiển thị state mới cho người dùng.
3. Dựng lại transaction từ UTxO mới.

Không nên retry vô hạn bằng chính input đã stale.

## 5. Burn/Remove

Burn trong bài này là hành động kết thúc hoàn toàn cặp CIP-68:

- Burn reference token `100`.
- Burn user token `222`.
- Tiêu store UTxO bằng redeemer `Remove`.
- Không tạo store UTxO mới.

Builder xác định hai unit và kiểm tra ví đang giữ đúng một user token:

```ts
const refUnit = this.policyId + CIP68_100(assetNameHex);
const userUnit = this.policyId + CIP68_222(assetNameHex);

const utxoUser = await this.getAddressUTXOAssets(walletAddress, userUnit);
const amount = utxoUser.reduce((total, utxo) => {
    return total + utxo.output.amount.reduce((subtotal, asset) => {
        return asset.unit === userUnit
            ? subtotal + Number(asset.quantity)
            : subtotal;
    }, 0);
}, 0);

if (amount !== 1) {
    throw new Error(
        "Burning a CIP-68 asset requires holding its single user token.",
    );
}
```

Sau đó transaction vừa mint lượng `-1` cho cả hai token, vừa tiêu store input:

```ts
unsignedTx
    .mintPlutusScriptV3()
    .mint("-1", this.policyId, CIP68_222(assetNameHex))
    .mintRedeemerValue(mConStr1([]))
    .mintingScript(this.mintScriptCbor)
    .mintPlutusScriptV3()
    .mint("-1", this.policyId, CIP68_100(assetNameHex))
    .mintRedeemerValue(mConStr1([]))
    .mintingScript(this.mintScriptCbor)
    .spendingPlutusScriptV3()
    .txIn(utxoRef.input.txHash, utxoRef.input.outputIndex)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr1([]))
    .txInScript(this.spendScriptCbor);
```

Builder kiểm tra ví nắm user token để tránh dựng transaction sớm. Minting policy và spend validator vẫn là nguồn quyết định cuối cùng.

## 6. Server action, ký và submit

[`cip68.action.ts`](../frontend/src/actions/cip68.action.ts) nhận địa chỉ, asset name và metadata; sau đó tạo wallet/address và builder:

```ts
const meshWallet = new MeshWallet({
    accountIndex: 0,
    networkId: APP_NETWORK_ID,
    fetcher: blockfrostProvider,
    submitter: blockfrostProvider,
    key: { type: "address", address },
});

const meshTxBuilder = new MeshTxBuilder({ meshWallet });
await meshTxBuilder.initalize();
const unsignedTx = await meshTxBuilder.mint({ assetName, metadata });
```

Server không sở hữu mnemonic/private key và không ký thay người dùng:

```ts
const unsignedTx = await mint({ address, assetName, metadata });
const signedTx = await signTx(unsignedTx);
const hash = await submitTx(signedTx);
```

Ba kết quả cần phân biệt:

| Trạng thái | Ý nghĩa |
|---|---|
| `complete()` thành công | Transaction đã được dựng, chưa ký |
| Ví từ chối ký | Không có signed transaction |
| `submitTx()` trả hash | Transaction đã được gửi, chưa chắc đã xác nhận |

Sau submit, UI phải query chain/indexer để xác nhận state mong muốn. Transaction hash không đồng nghĩa metadata đã xuất hiện ngay trong giao diện.

## 7. Đọc và giải mã metadata

Luồng query:

```text
UI yêu cầu asset
  -> server action/provider query UTxO/store
  -> indexer trả CIP-68 metadata
  -> parser kiểm tra hình dạng dữ liệu
  -> UI render metadata
```

Response có thể là map hoặc list tùy provider. `parseCip68AssetDetails` kiểm tra cấu trúc cơ bản; `convertCip68Metadata` chuyển dữ liệu thành `Record<string, string>`.

Quy trình decode gồm:

1. Chọn metadata version CIP-68 được hỗ trợ.
2. Kiểm tra response là object hợp lệ.
3. Đọc bytes của key/value.
4. Chuyển bytes thành UTF-8 string.
5. Giữ author dưới dạng payment key hash.
6. Trả dữ liệu đã chuẩn hóa cho UI.

Datum dùng trong transaction không phải JSON tự do. Metadata và author phải encode theo schema mà validator/parser mong đợi.

## 8. Ba lớp validation

| Kiểm tra | Nơi thực hiện | Mục đích |
|---|---|---|
| Asset name không rỗng, ≤28 bytes | Form và builder | Phản hồi sớm, tránh dựng sai |
| Reference name đã tồn tại chưa | Builder/query | Tránh mint trùng trong policy/store |
| Ví có phải author không | UI | Chặn nhanh nhưng không bảo vệ hợp đồng |
| Ví có user token khi burn không | Builder | Tránh dựng transaction thiếu tài sản |
| Mint/burn pair, author, datum, fee | Aiken validator | Quy tắc tài sản cuối cùng |
| Funding, collateral, cân bằng, network | Builder và ledger | Transaction hợp lệ |

Một giao dịch có thể qua UI và builder nhưng vẫn bị ledger reject.

## 9. Lỗi thường gặp

### Asset name hoặc metadata sai

- Đếm asset name bằng UTF-8 bytes.
- Kiểm tra key/value metadata và version datum.
- Không gửi mnemonic/private key trong metadata hoặc log.

### Không tìm thấy reference UTxO

Kiểm tra network, payment key hash của issuer, policy ID, store address, asset name hex và trạng thái UTxO. Reference có thể đã stale.

### Author hoặc signer không khớp

Trong datum, author là payment key hash. Không so sánh trực tiếp với chuỗi address. Update và Remove yêu cầu transaction có chữ ký của author.

### Thiếu collateral hoặc funding

- Ví cần UTxO lovelace tối thiểu 5 ADA cho collateral.
- Builder cần ADA để trả fee và cân bằng transaction.
- Không dùng ví production khi thực hành.

### Transaction bị evaluation hoặc submit reject

Đối chiếu:

- redeemer `Mint`, `Update`, `Burn`/`Remove`;
- quantity của reference và user token;
- inline datum và author;
- platform fee;
- required signer;
- collateral và UTxO hiện hành;
- artifact contract trong `frontend/contract/plutus.json`.

Trước khi debug frontend, chạy:

```bash
cd onchain
aiken check

cd ../frontend
bun run test
```

## 10. Quy trình thực hành an toàn

1. Chạy `aiken check` và test frontend.
2. Build/sync contract vào frontend.
3. Chọn Preprod; kiểm tra platform address và ví test.
4. Mint asset thử nghiệm; lưu policy ID, asset name và transaction hash.
5. Query lại reference UTxO và metadata.
6. Update bằng ví author.
7. Burn chỉ khi chủ động kết thúc asset thử nghiệm.

Trên Preprod, chỉ dùng ví test chuyên dụng. Không commit mnemonic, API key hoặc private key.

## 11. Bài tập

1. Theo dõi `mint()` và chỉ ra:
   - asset name hex;
   - reference và user output;
   - inline datum;
   - platform fee;
   - required signer.
2. Giải thích vì sao Update tiêu UTxO cũ và tạo UTxO mới.
3. Mô tả luồng Burn từ reference UTxO đến mint lượng `-1`.
4. Lấy một lỗi stale UTxO hoặc thiếu collateral và trình bày cách chẩn đoán từng bước.

## Tổng kết

Frontend thu thập ý định người dùng, builder chuẩn bị transaction, ví ký và ledger kiểm tra hợp lệ.

- Mint tạo cặp `100/222` và store datum.
- Update tiêu record cũ và tạo record mới, giữ author và reference token.
- Burn tiêu store và burn cả hai token.
- Provider chỉ hỗ trợ query; smart contract và ledger mới quyết định transaction có hợp lệ.
