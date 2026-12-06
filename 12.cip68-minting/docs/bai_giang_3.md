# Bài 3: Off-chain, frontend và vòng đời dApp

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Theo dõi metadata từ form đến datum và từ provider trở lại giao diện.
2. Giải thích cách `MeshAdapter` parameterize validator và lấy wallet UTxO/collateral.
3. Phân tích transaction builder cho Mint, Update và Burn.
4. Phân biệt server action tạo unsigned transaction với wallet ký và submit.
5. Hiểu vai trò của asset name hex, CIP-68 prefix, inline datum, required signer và collateral.
6. Nhận diện các lỗi thường gặp: sai mạng, sai author, thiếu UTxO/collateral, stale reference, fee hoặc metadata không đúng dạng.
7. Biết kiểm tra unit test nào phù hợp trước khi thử transaction trên Preprod.

Video đi kèm: [Building with Aiken - Bài 12.3: Off-chain, Frontend & DApp Lifecycle](https://www.youtube.com/watch?v=3OBfrFphySU&t=862s).

## 1. Ba lớp của một thao tác

Một nút Mint/Update/Burn không trực tiếp “chạy contract”. Luồng trong ứng dụng được chia thành ba phần:

```text
Frontend
  ├─ thu thập dữ liệu và kiểm tra input cơ bản
  ├─ gọi server action để dựng unsigned transaction
  └─ yêu cầu browser wallet ký rồi submit

Off-chain / Mesh
  ├─ khởi tạo script theo issuer và cấu hình
  ├─ query UTxO/token cần thiết
  ├─ encode datum, redeemer, fee, signer, collateral
  └─ cân bằng/hoàn tất transaction

On-chain / Ledger
  ├─ xác minh minting policy và/hoặc spending validator
  ├─ áp dụng các điều kiện trong contract
  └─ chấp nhận hoặc reject transaction
```

Provider trả dữ liệu hoặc hỗ trợ đánh giá/gửi transaction; provider không được quyền sửa luật validator. Builder tạo giao dịch có cấu trúc, nhưng transaction chỉ thành công nếu chữ ký, cân bằng tài sản và validator đều hợp lệ.

## 2. Khởi tạo `MeshAdapter`

[`MeshAdapter`](../frontend/src/adapters/mesh.adapter.ts) gom các phần cần dùng chung cho builder:

1. Lấy địa chỉ issuer từ Mesh wallet.
2. Lấy payment key hash của issuer và platform address.
3. Đọc compiled code từ `frontend/contract/plutus.json`.
4. Parameterize script với platform fee, issuer và platform address.
5. Tính địa chỉ store script và policy ID.
6. Tạo Mesh transaction builder với fetcher/evaluator.

Lược đồ khởi tạo:

```ts
const issuer = deserializeAddress(this.issuerAddress).pubKeyHash;
const platform = deserializeAddress(this.platformAddress);
const platformHash = platform.pubKeyHash;
const platformStakeHash = platform.stakeCredentialHash;

if (!issuer || !platformHash || !platformStakeHash) {
    throw new Error("Issuer and platform must be payment/stake key addresses.");
}

this.spendScriptCbor = applyParamsToScript(this.spendCompileCode, [
    this.platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);
this.spendAddress = serializePlutusScript(this.spendScript, undefined, APP_NETWORK_ID, false).address;

this.mintScriptCbor = applyParamsToScript(this.mintCompileCode, [
    this.platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);
this.policyId = resolveScriptHash(this.mintScriptCbor, "V3");
```

Điều này giải thích tại sao người dùng phải kết nối đúng ví và mạng: payment key hash ảnh hưởng trực tiếp đến script đã parameterize. Nếu builder khởi tạo bằng issuer khác, nó sẽ query/build với policy ID/store address khác.

### Lấy wallet UTxO và collateral

`getWalletForTx()` lấy UTxO của ví, change address và collateral. Nếu ví chưa cung cấp collateral, adapter tìm một UTxO chỉ có lovelace với tối thiểu 5 ADA:

```ts
return utxos.filter((utxo) => {
    const amount = utxo.output.amount;
    return (
        Array.isArray(amount) &&
        amount.length === 1 &&
        amount[0].unit === "lovelace" &&
        typeof amount[0].quantity === "string" &&
        Number(amount[0].quantity) >= 5_000_000
    );
})[0];
```

Collateral là input đặc biệt của transaction dùng Plutus. Nó không đồng nghĩa với input thường bị tiêu trong happy path; nó là cơ chế bảo đảm phí nếu script evaluation thất bại theo quy tắc ledger. Builder hiện yêu cầu collateral, vì vậy một ví chỉ có token nhưng không có UTxO lovelace phù hợp có thể không dựng được transaction.

## 3. Mint: từ asset name đến unsigned transaction

### 3.1. Kiểm tra đầu vào phía builder

`MeshTxBuilder.mint()`:

```ts
if (!assetName.trim()) {
    throw new Error("Asset name is required.");
}
if (assetNameByteLength(assetName) > 28) {
    throw new Error("Asset name must be 28 bytes or fewer.");
}

const assetNameHex = stringToHex(assetName);
const refAssetUnit = this.policyId + CIP68_100(assetNameHex);
const existingReference = await this.getAddressUTXOAsset(this.spendAddress, refAssetUnit);
if (existingReference) {
    throw new Error("An asset with this name already exists under this policy.");
}
```

Asset name được đổi từ text sang UTF-8 hex; độ dài được đo theo **bytes**, không theo số ký tự nhìn thấy. Tiếng Việt có dấu có thể tốn nhiều byte cho một ký tự, nên điều kiện phải tính bằng `TextEncoder`.

Truy vấn existing reference chỉ kiểm tra tên trong store address/policy hiện tại. Nó không tạo namespace toàn cầu.

### 3.2. Tạo hai token và store datum

Phần chính của builder:

```ts
unsignedTx
    .mintPlutusScriptV3()
    .mint("1", this.policyId, CIP68_222(assetNameHex))
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr0([]))
    .txOut(receiver ? receiver : walletAddress, [
        {
            unit: this.policyId + CIP68_222(assetNameHex),
            quantity: "1",
        },
    ])
    .mintPlutusScriptV3()
    .mint("1", this.policyId, CIP68_100(assetNameHex))
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr0([]))
    .txOut(this.spendAddress, [
        {
            unit: this.policyId + CIP68_100(assetNameHex),
            quantity: "1",
        },
    ])
    .txOutInlineDatumValue(this.metadataToCip68(metadata, issuerHash), "JSON");
```

Đọc theo thứ tự:

1. Mint user token `222` quantity `1`, rồi tạo output gửi tới receiver hoặc ví hiện tại.
2. Mint reference token `100` quantity `1`, rồi tạo output tại store address.
3. Gắn inline datum CIP-68 vào store output. Datum được tạo từ metadata form và issuer hash.
4. Thêm platform fee, chọn UTxO để cân bằng transaction, thiết lập change address, required signer, collateral và network.
5. Gọi `complete()` để nhận transaction chưa ký.

Phần thiết lập cuối:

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

`requiredSignerHash` yêu cầu chữ ký issuer trong transaction. Validator vẫn tự xác minh signer; builder chỉ đưa yêu cầu đó vào unsigned transaction.

## 4. Update: query state hiện tại, tạo continuation mới

`update()` tìm reference UTxO theo store address và asset unit `policyId + CIP68_100(assetName)`. Nếu không tìm thấy, builder trả lỗi thay vì tạo transaction rỗng.

```ts
const utxoRef = await this.getAddressUTXOAsset(
    this.spendAddress,
    this.policyId + CIP68_100(stringToHex(assetName)),
);
if (!utxoRef) {
    throw new Error("Reference token not found in the store.");
}
```

Sau đó builder:

1. Đưa store UTxO vào làm script input.
2. Khai báo input có inline datum.
3. Đặt redeemer `Update`.
4. Gắn spending script.
5. Tạo output store mới giữ reference token quantity `1`.
6. Gắn metadata mới dưới dạng inline datum.
7. Trả platform fee, chọn wallet UTxO/change, khai báo required signer/collateral/network.

Validator kiểm tra author của input ký transaction và author ở output mới bằng nhau. UI update page còn kiểm tra author trước khi gọi server action; kiểm tra này giúp hiển thị lỗi sớm nhưng validator mới là lớp bảo vệ cuối cùng.

### Stale UTxO

Giữa lúc frontend query reference UTxO và lúc transaction được submit, người khác có thể đã update/burn record, hoặc một transaction trước đó của chính người dùng đã tiêu UTxO. Khi đó reference cũ không còn unspent và transaction sẽ không hợp lệ. Cách xử lý đúng là query state mới, báo lỗi rõ ràng và dựng lại transaction từ UTxO hiện hành; không nên “retry” vô hạn cùng một input cũ.

## 5. Burn: kiểm tra holdings và burn cả cặp

Builder xác định hai asset unit:

```ts
const refUnit = this.policyId + CIP68_100(assetNameHex);
const userUnit = this.policyId + CIP68_222(assetNameHex);
```

Nó tìm reference UTxO ở store, query UTxO chứa user token trong ví, rồi cộng quantity của đúng unit. Nếu tổng không bằng `1`, builder từ chối:

```ts
if (amount !== 1) {
    throw new Error("Burning a CIP-68 asset requires holding its single user token.");
}
```

Tiếp đó builder mint với lượng âm cho cả hai unit và tiêu store input bằng redeemer `Remove`:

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

Method có bước builder-side kiểm tra user token, trong khi on-chain contract xác minh cặp burn và yêu cầu author ký ở Remove. Cả hai lớp đều quan trọng nhưng có vai trò khác nhau:

- Builder kiểm tra trước để tránh dựng giao dịch khi ví hiện tại không có token.
- Ledger/validator quyết định transaction cuối có đủ token, chữ ký, datum, store input và fee hay không.

## 6. Server action không giữ khóa để ký thay người dùng

Server action trong [`cip68.action.ts`](../frontend/src/actions/cip68.action.ts) nhận địa chỉ, khởi tạo `MeshWallet` dùng địa chỉ và cấu hình provider, tạo builder, gọi `initalize()`, rồi trả unsigned transaction:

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
return await meshTxBuilder.mint({ assetName, metadata });
```

Ở client, trang Mint thực hiện các bước:

```ts
const unsignedTx = await mint({ address, assetName, metadata });
const signedTx = await signTx(unsignedTx);
const hash = await submitTx(signedTx);
```

Private key vẫn nằm trong browser wallet. Server action dựng transaction; browser wallet hiển thị yêu cầu ký và trả signed transaction. Sau submit, ứng dụng có transaction hash để theo dõi. Không gửi mnemonic hoặc private key lên server để ký hộ.

## 7. Query và giải mã metadata khi hiển thị asset

Luồng hiển thị ở mức khái niệm:

```text
Frontend yêu cầu danh sách/chi tiết asset
  -> server action gọi MeshTxBuilder.assets/asset
  -> builder query asset/store qua provider
  -> Koios trả CIP68 metadata (dữ liệu có thể có dạng map/list)
  -> parseCip68AssetDetails chọn metadata version "100"
  -> convertCip68Metadata chuyển bytes/map thành Record<string, string>
  -> UI render name, image, description, author...
```

`parseCip68AssetDetails` chủ động kiểm tra response là object có các field cần thiết; dữ liệu sai dạng tạo lỗi có thông điệp rõ ràng. `convertCip68Metadata` hỗ trợ dạng map hoặc list mà Koios có thể trả. Vì provider/indexer không phải validator, cần coi dữ liệu query là dữ liệu bên ngoài và validate trước khi dùng.

## 8. Những lớp validation khác nhau

| Kiểm tra | Nơi kiểm tra | Mục đích |
|---|---|---|
| Asset name không rỗng, không quá 28 UTF-8 bytes | Form và builder | Báo lỗi sớm, tránh asset name sai |
| Tên reference đã có ở store chưa | Builder/provider query | Tránh tạo trùng trong policy của issuer |
| Author hiện tại là ví đang kết nối | UI update/burn | Ẩn hoặc chặn action không phù hợp |
| Có đủ user token để burn | Burn builder | Không dựng giao dịch khi ví không nắm đúng quantity |
| Mint/burn pair, author signer, datum, fee | Aiken validator | Bảo vệ giao dịch theo luật on-chain |
| Đủ lovelace/collateral, cân bằng input/output | Builder + ledger | Làm transaction hợp lệ theo quy tắc protocol |

Một giao dịch có thể qua kiểm tra UI nhưng vẫn bị reject on-chain: ví dụ UTxO stale, thiếu fee, datum encode sai, thiếu collateral hoặc network/script artifact không khớp.

## 9. Lỗi thường gặp và cách chẩn đoán

### Asset name vượt giới hạn

Đếm bytes UTF-8 thay vì số ký tự. Test hiện có kiểm tra `ế` lặp nhiều lần vượt 28 bytes. Đừng chỉ dựa vào độ dài JavaScript string.

### Reference token không được tìm thấy

Kiểm tra đúng network, issuer/payment key hash, policy ID, store address và asset name hex. Nếu record vừa bị update/burn, query lại UTxO mới.

### `author` không hợp lệ hoặc chữ ký thiếu

So sánh payment key hash trong datum với ví đang dùng. Địa chỉ hiển thị và payment key hash là hai dạng khác nhau; đừng so sánh chuỗi address với hash. Khi update, output datum phải giữ author cũ.

### Lỗi evaluation/transaction rejected

Đối chiếu redeemer với hành động (`Mint`, `Burn`, `Update`, `Remove`), quantity của cả hai token, inline datum, platform fee, required signer và script artifact trong `frontend/contract/plutus.json`. Chạy `aiken check` trước khi điều tra UI.

### Không có collateral hoặc UTxO

Builder cần wallet UTxO để cân bằng phí và collateral hợp lệ cho Plutus. Nạp tADA vào ví Preprod và dùng UTxO lovelace phù hợp; tránh dùng ví production khi thực hành.

## 10. Kiểm thử và thực nghiệm an toàn

Chạy unit test frontend:

```bash
cd frontend
bun run test
```

Các test cục bộ kiểm tra asset name rỗng/quá dài, thiếu reference token, và serialize/deserialize CIP-68 metadata. Test on-chain:

```bash
cd onchain
aiken check
```

Các integration test Preprod có thể ký, submit và burn tài sản thật trên testnet. Chỉ bật chúng khi cấu hình đúng `APP_NETWORK=preprod`, Blockfrost, platform address và một ví test chuyên dụng. Không đưa mnemonic ví thật vào log, source code hoặc tài liệu; test tích hợp phải dùng secret cục bộ phù hợp và không commit.

Quy trình thử đề xuất:

1. Chạy unit test và `aiken check`.
2. Build contract, đồng bộ artifact sang frontend bằng `bun run contract:sync`.
3. Kiểm tra mạng được chọn là Preprod và địa chỉ issuer/platform đúng.
4. Mint một asset có tên thử nghiệm, lưu policy ID, asset name và transaction hash.
5. Query lại metadata qua giao diện/indexer.
6. Update bằng author, xác nhận metadata mới và reference UTxO mới.
7. Burn chỉ khi chủ động muốn kết thúc asset test; xác nhận builder đốt cả cặp.

## 11. Walkthrough ngắn: Mint từ form đến chain

Giả sử Alice nhập:

```text
assetName = "Hydra Course 2026"
metadata  = {
  name: "Hydra Course 2026",
  description: "NFT demo for CIP-68",
  image: "https://example.com/hydra.png"
}
```

1. Form kiểm tra tên không rỗng và số UTF-8 bytes không vượt 28.
2. Trang gọi server action `mint(address, assetName, metadata)`.
3. `MeshAdapter.initalize()` dựng policy/store cho payment key hash của Alice.
4. Builder encode asset name và datum, query trùng tên, lấy wallet UTxO/collateral.
5. Builder dựng mint `+1` cho `222` và `100`, output store + inline datum, user output và fee output.
6. `complete()` trả unsigned transaction.
7. Ví Alice yêu cầu xác nhận và ký.
8. Browser wallet submit signed transaction, trả transaction hash.
9. Ledger thực thi minting policy; nếu hợp lệ, outputs trở thành UTxO mới.
10. Frontend/provider query dữ liệu để hiển thị asset.

Từ góc nhìn debug, hãy lưu câu hỏi theo từng bước: builder đã chọn policy nào? datum author là hash nào? transaction có hai asset name nào? output nào giữ ref token? ví có collateral không? signature có đúng issuer không? fee tới đúng address chưa?

## 12. Bài tập

1. Dùng test builder để kiểm tra tên asset rỗng và một tên tiếng Việt có byte length vượt 28.
2. Tìm chỗ metadata `author` được chèn. Thử truyền `author` trong metadata form và giải thích vì sao nó không ghi đè hash từ ví.
3. So sánh `requiredSignerHash` của Mint/Update với thao tác `signTx` phía client.
4. Xác định chính xác chỗ tạo user output và store output trong `mint()`.
5. Tìm nơi UI kiểm tra author trước Burn và nơi on-chain `Remove` kiểm tra chữ ký.
6. Mô tả cách phục hồi khi reference UTxO bị stale giữa query và submit.

## 13. Tổng kết

Off-chain có nhiệm vụ biến ý định người dùng thành transaction hợp lệ về cấu trúc; wallet giữ quyền ký; validator kiểm tra các invariant quan trọng. Luồng Mint tạo cặp token cùng datum, Update thay store state nhưng giữ author/reference token, còn Burn kiểm tra và đốt toàn bộ cặp rồi xóa store UTxO. Luôn phân biệt kiểm tra tiện ích phía UI với quy tắc thực sự được bảo vệ on-chain.

## 14. Theo dấu một yêu cầu Mint qua từng tầng

Phần này đi chậm qua toàn bộ hành trình của một thao tác để có thể tự lần theo code khi gặp lỗi. Hãy xem Mint như một yêu cầu đi qua nhiều ranh giới, không phải một hàm duy nhất:

```text
Form React
  -> server action
    -> MeshAdapter.initalize()
      -> MeshTxBuilder.mint()
        -> Mesh SDK hoàn tất unsigned transaction
          -> browser wallet ký
            -> browser wallet submit
              -> Cardano ledger đánh giá
                -> provider/indexer đọc lại kết quả
                  -> React cập nhật giao diện
```

### Chặng 1: Form giữ input ở dạng dễ thao tác

Trang mint giữ asset name và danh sách metadata trong state phía client. Khi người dùng thêm/sửa/xóa một trường metadata, giao diện thay đổi state để có thể render form và preview.

Mô hình form có thể hiểu như sau:

```ts
type MetadataField = {
    key: string;
    value: string;
};

type FormData = {
    assetName: string;
    metadata: MetadataField[];
};
```

Lý do metadata ban đầu được giữ dưới dạng danh sách `{ key, value }` thay vì object là vì giao diện cần biểu diễn dòng trống, cho phép thêm/xóa field và cho phép người dùng sửa key. Trước khi gửi lên server, danh sách ấy được chuẩn hóa thành một object:

```ts
metadata.reduce((result, item) => {
    const key = item.key.trim();
    if (!key) return result;
    result[key] = item.value.trim();
    return result;
}, {} as Record<string, string>);
```

Chuyển đổi này có một số hệ quả thực tế:

- Key rỗng bị bỏ qua.
- Khoảng trắng ở đầu/cuối key và value bị loại bỏ.
- Nếu hai dòng có cùng key, dòng xuất hiện sau sẽ ghi đè giá trị trước trong object.
- Dữ liệu rời khỏi form đã được đổi từ “các dòng người dùng đang chỉnh sửa” thành “bản đồ metadata cần ghi”.

Đây là bước chuẩn hóa UX, không phải nơi validator chứng minh dữ liệu nào là đúng. Nếu một thuộc tính quan trọng cần bắt buộc có mặt, form nên kiểm tra để hướng dẫn người dùng; hợp đồng vẫn cần kiểm tra invariant nào thực sự quan trọng đối với tài sản.

### Chặng 2: Form kiểm tra trước để phản hồi nhanh

Form kiểm tra tên không rỗng và hiển thị độ dài theo UTF-8 bytes. Ví dụ, chuỗi tiếng Việt có dấu có thể chiếm nhiều byte hơn số ký tự nhìn thấy. Chuỗi `ế` có thể được biểu diễn bằng ba byte UTF-8, vì vậy mười ký tự `ế` vượt giới hạn 28 byte dù JavaScript báo độ dài chuỗi là mười.

Việc kiểm tra ở form giúp người dùng sửa lỗi trước khi gọi server. Builder vẫn lặp lại kiểm tra này vì:

1. Server action có thể được gọi từ một client khác, không chỉ từ form hiện tại.
2. UI validation có thể bị bỏ qua hoặc lỗi.
3. Ràng buộc asset name cần được bảo vệ ở ranh giới gần transaction builder.

Nguyên tắc tổng quát: validation ở UI dành cho trải nghiệm; validation ở builder bảo vệ quy trình dựng transaction; validator on-chain bảo vệ quy tắc tài sản khi transaction được chạy trên ledger.

### Chặng 3: Client gọi server action

Phía client gửi địa chỉ đang kết nối, asset name và metadata tới server action. Server action đóng vai trò giao diện giữa UI và builder: nhận input, tạo các đối tượng cần thiết, rồi trả unsigned transaction.

Server action không trả về “NFT đã được mint”. Nó chỉ trả về nội dung transaction chưa có chữ ký. Nếu transaction chưa được ký và submit, state on-chain chưa đổi.

### Chặng 4: Adapter tạo đúng môi trường transaction

`MeshAdapter.initalize()` xác định issuer đang được builder sử dụng, đọc artifact đã compile, áp tham số và tạo các giá trị như policy ID/store address. Đây là lý do phải gọi khởi tạo trước khi gọi `mint`, `update` hoặc `burn`.

Hãy phân biệt ba loại địa chỉ/định danh:

| Giá trị | Ý nghĩa |
|---|---|
| Địa chỉ ví issuer | Địa chỉ của ví đang tạo hoặc quản lý record |
| Payment key hash | Định danh payment credential được dùng làm signer/issuer |
| Store address | Địa chỉ script giữ reference UTxO và datum |

Địa chỉ ví không phải policy ID. Payment key hash cũng không phải asset name. Store address không phải địa chỉ người nhận user token. Nhầm một trong các giá trị này thường khiến builder query sai nơi hoặc transaction bị validator từ chối.

### Chặng 5: Builder đổi input của người dùng thành tài sản on-chain

Builder tạo asset name ở dạng byte, thêm CIP-68 label tương ứng để xác định reference/user token, tạo datum, chọn output destinations và yêu cầu platform fee.

Đối với user token, builder gửi output tới receiver nếu có receiver được truyền vào; nếu không, code hiện tại dùng địa chỉ ví issuer. Trong giao diện hiện tại server action không chuyển receiver tùy chọn xuống builder, nên hành vi thực tế của màn mint là gửi user token cho ví hiện tại.

Đối với reference token, builder tạo store output. Inline datum được gắn với output đó, tạo liên kết giữa asset record và metadata. Reference token chính là điểm nhận dạng record mà ứng dụng sẽ query lại.

### Chặng 6: SDK hoàn tất transaction nhưng chưa ký

Lời gọi `complete()` yêu cầu Mesh SDK hoàn thiện transaction theo dữ liệu builder đã cung cấp. Các bước hoàn tất có thể bao gồm cân bằng inputs/outputs, chọn UTxO, tính phí và đánh giá script tùy cấu hình SDK/provider.

Kết quả vẫn là unsigned transaction. Cần phân biệt:

1. **Build/complete:** cấu trúc transaction được chuẩn bị.
2. **Sign:** chủ khóa chấp thuận và ký.
3. **Submit:** gửi transaction đã ký tới mạng.
4. **Confirm/index:** ledger đưa transaction vào chain và dịch vụ query có thể cập nhật kết quả.

Chỉ vì `complete()` thành công không có nghĩa ledger chắc chắn chấp nhận. Provider có thể đánh giá sơ bộ, nhưng trạng thái cuối cùng phụ thuộc transaction hợp lệ và được đưa vào chain.

### Chặng 7: Ví ký transaction

Client gọi `signTx(unsignedTx)`. Browser wallet hiển thị giao dịch để người dùng xem xét và quyết định ký. Ví không nên bị xem như một nút “OK” tự động: đây là nơi người dùng phải kiểm tra network, nội dung, phí và hành động họ đang cho phép.

Ví có thể từ chối ký. Từ chối đó là kết quả hợp lệ của luồng; UI nên giữ thông báo lỗi phù hợp, không được giả vờ rằng giao dịch đã hoàn tất.

### Chặng 8: Submit và theo dõi

Sau khi ký, client gọi `submitTx(signedTx)` và nhận transaction hash. Hash xác định transaction đã gửi; nó không phải bằng chứng rằng transaction chắc chắn đã được xác nhận hoặc đã tạo đúng asset.

Để xác nhận kết quả, ứng dụng cần query lại dữ liệu có liên quan, chẳng hạn:

- asset có xuất hiện dưới policy ID mong đợi không;
- reference UTxO có nằm ở store address không;
- inline datum có metadata và author như dự kiến không;
- transaction hash có được provider/indexer nhận diện không.

Indexer có độ trễ. Nếu kết quả chưa xuất hiện ngay, UI nên phân biệt trạng thái “đã submit, đang chờ cập nhật” với trạng thái “transaction thất bại”.

## 15. Phân tích dữ liệu CIP-68 đi và về

### 15.1. Từ object metadata đến Plutus Data

Ở frontend, metadata thường là object dễ thao tác:

```ts
{
    name: "Hydra Course 2026",
    description: "NFT demo for CIP-68",
    image: "https://example.com/hydra.png"
}
```

Trước khi đưa vào datum, mỗi key/value văn bản cần được mã hóa thành bytes theo định dạng mà SDK mong đợi. `author` không nên được lấy từ input tự do của form; builder gắn payment key hash từ issuer hiện tại.

Lý do author được thêm từ địa chỉ ví:

- Người dùng không thể chỉ nhập hash của người khác vào form để nhận quyền author.
- Contract có thể đối chiếu author đã ghi với issuer ký lúc Mint.
- Các thao tác quản trị về sau có một giá trị on-chain để kiểm tra.

Điều này không có nghĩa là metadata là một identity system hoàn chỉnh. Nó chỉ là quy tắc của ứng dụng: datum ghi một hash, và transaction cần đáp ứng các điều kiện được contract quy định.

### 15.2. Từ dữ liệu provider về object UI

Khi query metadata, dữ liệu có thể được trả dưới nhiều hình dạng cấu trúc như map hoặc list. Bộ chuyển đổi cần xử lý dạng dữ liệu thực tế thay vì giả định luôn là JSON object đã đọc được.

Quá trình decode có thể mô tả thành các bước:

1. Nhận response từ provider/indexer.
2. Kiểm tra response có đúng kiểu dữ liệu cơ bản.
3. Chọn metadata theo version CIP-68 mà ứng dụng hỗ trợ.
4. Đọc bytes của key và value, đổi bytes văn bản thành UTF-8.
5. Giữ author dưới dạng hash, không chuyển thành văn bản thông thường.
6. Trả object đã chuẩn hóa cho component giao diện.

Nếu decode thất bại, nên báo lỗi hoặc thể hiện trạng thái dữ liệu không đọc được. Không nên biến datum lỗi thành metadata rỗng rồi để người dùng tưởng asset không có metadata; cách hiển thị cần giữ được sự khác biệt giữa “metadata thật sự rỗng” và “không đọc/giải mã được metadata”.

### 15.3. Vì sao version metadata quan trọng?

Cấu trúc CIP-68 có version. Version giúp ứng dụng biết cách diễn giải record. Nếu sau này schema thay đổi, parser cần có quy tắc tương ứng thay vì giả định mọi datum đều cùng một phiên bản.

Trong ứng dụng thực tế, trước khi mở rộng schema hãy xác định:

- version nào được chấp nhận;
- version nào được hiển thị chỉ đọc;
- version nào có thể update;
- dữ liệu không biết version sẽ được xử lý thế nào;
- UI có hiển thị cảnh báo khi metadata chưa được hỗ trợ không.

## 16. Ba transaction dưới góc nhìn builder

| Thuộc tính | Mint | Update | Burn/Remove |
|---|---|---|---|
| Tìm dữ liệu đầu vào | UTxO ví và kiểm tra reference name hiện tồn tại | Reference UTxO trong store | Reference UTxO trong store và user token trong ví |
| Script action | Minting policy | Spending validator | Minting policy và spending validator |
| Token thay đổi | Tạo 100 và 222 | Giữ lại 100; không remint 222 | Burn 100 và 222 |
| Datum | Tạo datum đầu tiên | Tạo datum mới, giữ author | Không tạo store continuation |
| Người ký quan trọng | Issuer/author ban đầu | Author của record | Author của record |
| Platform fee | Có | Có | Có |
| Output store sau transaction | Có, chứa reference token và datum | Có, chứa reference token và datum mới | Không |
| Khả năng thất bại thường gặp | Tên quá dài, tên đã tồn tại, datum/fee/signature sai | Store UTxO không còn unspent, không phải author, output continuation sai | Không có đủ user token, reference UTxO đã stale, thiếu author signature hoặc burn thiếu một token |

Bảng này giúp không trộn lẫn “builder đã query được token” với “contract đã xác nhận hành động”. Query là thông tin đầu vào off-chain; validator đánh giá transaction hoàn chỉnh.

### Mint gồm những nhóm dữ liệu nào?

Để dựng Mint, builder phải chuẩn bị ít nhất:

1. **Danh tính asset:** policy ID và asset name đã mã hóa.
2. **Mint field:** quantity dương cho từng asset trong cặp.
3. **Outputs:** user token tới ví nhận; reference token tới store.
4. **Datum:** metadata version cùng author.
5. **Fee:** output lovelace tới platform address.
6. **Signer:** issuer được yêu cầu ký.
7. **Funding:** UTxO thường để cân bằng ADA, phí và minimum UTxO.
8. **Collateral:** UTxO phù hợp cho transaction Plutus.
9. **Network:** cấu hình phải khớp địa chỉ và provider được dùng.

Thiếu một nhóm dữ liệu có thể khiến transaction không hoàn tất hoặc bị reject. Khi debug, hãy lần từng nhóm thay vì đổi nhiều thành phần cùng lúc.

### Update gồm những nhóm dữ liệu nào?

Update bắt đầu bằng đúng reference UTxO. Builder cần cung cấp input script, datum/redeemer, continuation output, datum mới, fee, funding inputs, signer, collateral và network. Nếu một transaction trước đó đã tiêu reference UTxO thì builder cần query lại, không thể tái sử dụng UTxO đã spent.

Điểm cần xác minh ở output mới:

- output vẫn tới store address tương ứng;
- reference token vẫn còn đúng quantity;
- datum được serialize đúng;
- author không bị thay đổi;
- output đủ lovelace theo yêu cầu ledger;
- platform fee được trả riêng theo thiết kế.

### Burn gồm những nhóm dữ liệu nào?

Burn phải ghép thông tin từ hai nơi: reference UTxO ở store và user token trong ví. Builder cần tìm được cả hai, sau đó tạo mint field âm cho đúng pair, tiêu store UTxO bằng redeemer Remove, trả fee, chọn funding inputs và đặt signer/collateral.

Nếu user token đã chuyển sang ví khác, người đang dùng UI có thể không dựng được giao dịch theo flow này. Đây là lựa chọn UX/logic hiện tại của project; muốn hỗ trợ cơ chế khác cần thiết kế lại quyền sở hữu và kiểm tra tương ứng, không chỉ bỏ một dòng kiểm tra phía giao diện.

## 17. Các khái niệm transaction cần nắm vững

### Input và output

- **Input** là UTxO đang bị tiêu bởi transaction.
- **Output** là UTxO mới được tạo ra nếu transaction hợp lệ.
- Với Update, script input cũ bị tiêu và store output mới được tạo.
- Với Mint, các wallet inputs thường cấp ADA cho phí và output; token mới xuất hiện trong outputs.
- Với Burn, token bị giảm khỏi tổng cung thông qua mint field âm và store input bị tiêu.

Không nên nghĩ transaction như câu lệnh sửa một hàng trong database. Mô hình EUTxO tạo state mới bằng cách tiêu state cũ và tạo output mới.

### Datum và redeemer

- **Datum** là dữ liệu gắn với script output, ví dụ metadata của record.
- **Redeemer** là lựa chọn/hướng dẫn cho validator biết người dùng đang muốn thực hiện nhánh hành động nào.

Trong builder, datum của input script thường được lấy từ UTxO đã query; transaction cung cấp redeemer tương ứng. Nếu chọn nhầm redeemer hoặc input không có datum hợp lệ, script không thể xử lý theo dự kiến.

### Required signer và chữ ký thực tế

`requiredSignerHash` đưa payment key hash vào danh sách signer bắt buộc của transaction. Wallet ký transaction bằng khóa tương ứng. Đây là hai bước khác nhau:

- Builder nói transaction cần signer nào.
- Ví thực sự ký hoặc từ chối ký.
- Validator kiểm tra danh sách signer có đáp ứng điều kiện của contract hay không.

Khai báo signer không tự tạo chữ ký. Tương tự, có chữ ký của một ví không có nghĩa mọi điều kiện khác trong validator đều đúng.

### Fee và lovelace

Cardano biểu diễn ADA trong transaction bằng lovelace. Một ADA tương đương một triệu lovelace. Builder tạo platform output theo fee cấu hình; ngoài khoản này, transaction còn có network fee và có thể cần ADA tối thiểu trong outputs. Hai loại phí này không nên bị nhầm:

- **Platform fee:** khoản trả cho platform theo logic ứng dụng.
- **Network fee:** phí giao dịch của mạng Cardano.
- **Minimum ADA:** lượng ADA cần để output đáp ứng các quy tắc ledger.

Một transaction có thể trả đúng platform fee nhưng vẫn thiếu ADA để cân bằng hoặc trả network fee.

## 18. UI và wallet: trạng thái nên thể hiện rõ

Giao dịch có nhiều trạng thái hơn “thành công/thất bại”. Một trải nghiệm dễ hiểu nên phân biệt:

| Trạng thái | Ý nghĩa với người dùng |
|---|---|
| Đang nhập | Chưa tạo transaction |
| Đang dựng | Ứng dụng query dữ liệu và tạo unsigned transaction |
| Chờ ký | Ví đang yêu cầu người dùng xem xét |
| Người dùng từ chối | Không có transaction được ký/submit |
| Đang submit | Signed transaction đang được gửi lên provider/network |
| Đã submit, chờ xác nhận | Có transaction hash, nhưng cần chờ ledger/indexer |
| Đã xác nhận | Ứng dụng query được trạng thái chain mong đợi |
| Lỗi | Một bước thất bại; cần nêu bước và nguyên nhân nếu có |

Khi dùng state React, cần tránh để nút submit có thể bị bấm liên tục trong lúc transaction đang được dựng hoặc gửi. Nếu double-submit xảy ra, giao diện có thể tạo các transaction cạnh tranh cho cùng một UTxO; ledger chỉ có thể tiêu một UTxO một lần.

Khi người dùng từ chối ký, không nên hiển thị transaction hash giả hoặc đưa giao diện sang bước “Complete”. Khi provider trả hash, có thể báo “đã gửi” và tiếp tục theo dõi xác nhận thay vì khẳng định metadata đã được index tức thời.

## 19. Đọc lỗi theo tầng, tránh đoán mò

Khi transaction lỗi, hãy ghi nhận:

1. Action nào đang chạy: Mint, Update hay Burn?
2. Lỗi xuất hiện trước khi ví bật lên, trong lúc ký, lúc submit hay lúc chờ query?
3. Có transaction hash không?
4. Ví đang ở đúng network không?
5. Builder dùng policy ID/store address nào?
6. Reference UTxO còn unspent không?
7. Datum và author có được decode như mong muốn không?
8. Fee, input funding, change và collateral có đủ không?
9. Artifact contract đã compile có khớp phiên bản frontend đang dùng không?

### Lỗi trước khi mở ví

Thường xảy ra khi input không hợp lệ, provider không query được, adapter chưa khởi tạo, reference token không tìm thấy hoặc builder không đủ UTxO/collateral. Vì ví chưa nhận transaction, lỗi thuộc UI/server/builder/provider nhiều hơn là chữ ký người dùng.

### Ví từ chối hoặc không thể ký

Kiểm tra ví đã kết nối chưa, địa chỉ có khớp session không, network đúng chưa và signer có đúng payment key hash được yêu cầu không. Nếu người dùng chủ động từ chối thì UI nên cho phép thử lại sau khi họ chọn lại hành động.

### Submit trả lỗi

Kiểm tra signed transaction có đúng network, UTxO còn khả dụng, fee/collateral hợp lệ, và transaction có vượt qua đánh giá script không. Nếu đã có transaction hash, tra cứu transaction trước khi submit lại để tránh tạo giao dịch trùng.

### Transaction submit được nhưng UI chưa thấy asset

Kiểm tra transaction trên explorer/provider trước; sau đó phân biệt:

- transaction chưa được xác nhận;
- transaction đã xác nhận nhưng indexer chưa cập nhật;
- frontend query nhầm policy ID hoặc asset unit;
- parser không hiểu hình dạng metadata;
- query đang dùng network khác.

Không nên kết luận contract sai chỉ từ việc danh sách UI chưa refresh.

## 20. Checklist chẩn đoán theo action

### Mint

- Form có asset name không rỗng không?
- Asset name đo theo UTF-8 bytes có vượt giới hạn không?
- Tên reference đã có ở store của policy hiện tại chưa?
- Issuer hash có lấy từ đúng ví đang kết nối không?
- Datum có author do builder thêm vào không?
- Có đúng reference/user output không?
- Reference output có inline datum không?
- Có platform output đủ fee không?
- Có funding UTxO, collateral và network đúng không?
- Sau submit, có kiểm tra transaction hash và query asset lại không?

### Update

- Có query đúng reference UTxO theo issuer/policy/name không?
- UTxO có còn unspent khi submit không?
- Ví hiện tại có phải author đã ghi trong datum không?
- Builder có tiêu đúng script input với datum/redeemer tương ứng không?
- Output mới có giữ reference token và author không?
- Datum mới có được parse lại đúng sau khi query không?
- Platform fee và collateral có sẵn không?

### Burn

- Reference UTxO còn ở store không?
- Ví đang dùng có user token đúng asset unit với quantity mong đợi không?
- Builder có burn cả reference token và user token không?
- Giao dịch có tiêu store input với Remove không?
- Author có ký không?
- Fee, funding UTxO và collateral có hợp lệ không?
- Người dùng đã xác nhận họ muốn kết thúc hoàn toàn asset chưa?

## 21. Thực hành từng bước trên môi trường học tập

### Giai đoạn A: kiểm tra offline/local

1. Đọc contract và test để biết những điều kiện on-chain.
2. Chạy unit test frontend để xác nhận các thao tác encode/decode cơ bản.
3. Chạy `aiken check` để kiểm tra hành vi validator.
4. Nếu contract thay đổi, build và đồng bộ artifact để frontend sử dụng đúng script.
5. Kiểm tra test frontend đã dùng artifact tương ứng, không dùng một bản Plutus JSON cũ.

### Giai đoạn B: chuẩn bị Preprod

1. Chọn network Preprod rõ ràng ở cấu hình.
2. Dùng ví test chuyên dụng, có tADA và collateral phù hợp.
3. Kiểm tra provider API key được đặt trong môi trường cục bộ.
4. Xác nhận platform address là địa chỉ test phù hợp và script được parameterize với đúng fee.
5. Không dùng mnemonic production; không ghi mnemonic vào source, log hoặc tài liệu.

### Giai đoạn C: chạy Mint

1. Chọn tên thử nghiệm chưa dùng dưới policy của issuer.
2. Điền metadata nhỏ, dễ nhận biết; tránh dữ liệu riêng tư.
3. Kiểm tra preview trước khi gọi builder.
4. Khi ví bật lên, xác nhận đây là thao tác mint và đúng mạng.
5. Lưu transaction hash, policy ID và asset name để điều tra nếu cần.
6. Chờ transaction được xác nhận rồi mới kết luận giao diện query đang lỗi.

### Giai đoạn D: chạy Update

1. Dùng đúng ví author đã mint record.
2. Ghi lại metadata trước khi update để so sánh.
3. Submit update và ghi transaction hash mới.
4. Query store lại, xác nhận reference token còn tồn tại ở UTxO mới.
5. So sánh datum cũ/mới: trường được sửa đổi, author phải giữ nguyên.

### Giai đoạn E: chạy Burn có chủ đích

Burn là hành động kết thúc toàn bộ cặp; không dùng như một thao tác dọn dẹp vô tình trên asset cần giữ. Trước khi ký, xác nhận đúng asset name/policy và chắc rằng đó là ví test. Sau khi xác nhận, kiểm tra reference UTxO biến mất và user/reference token đã bị burn theo transaction.

## 22. Bài tập có gợi ý cách suy luận

### Bài tập 1: Vì sao form và builder cùng kiểm tra asset name?

**Gợi ý:** Form giúp báo lỗi ngay khi người dùng nhập. Builder là ranh giới độc lập với UI và có thể được gọi từ nhiều client. Kiểm tra UI không đảm bảo server action chỉ nhận input hợp lệ.

### Bài tập 2: Vì sao `complete()` không đồng nghĩa với “đã mint”?

**Gợi ý:** `complete()` chỉ trả unsigned transaction đã dựng. Cần ví ký, submit, ledger chấp nhận và transaction được xác nhận. Indexer sau đó mới có thể đưa dữ liệu vào kết quả query.

### Bài tập 3: Vì sao update không sửa trực tiếp reference UTxO?

**Gợi ý:** UTxO là output bất biến. Transaction tiêu output cũ và tạo output mới. Reference token tiếp tục ở output mới để đại diện cho state metadata sau update.

### Bài tập 4: Tại sao phải có cả required signer và ví ký?

**Gợi ý:** Builder khai báo ai cần ký; chỉ ví giữ khóa tương ứng mới tạo chữ ký. Validator kiểm tra yêu cầu signer khi transaction được đánh giá.

### Bài tập 5: Metadata query trả về rỗng, cần kiểm tra gì?

**Gợi ý:** Kiểm tra transaction đã xác nhận chưa, indexer có cập nhật chưa, policy/name query có đúng không, datum có được trả về ở dạng map/list được parser hỗ trợ không, và version metadata có được app đọc không.

### Bài tập 6: Ví không có collateral nhưng có user token, điều gì có thể xảy ra?

**Gợi ý:** Builder có thể không dựng được transaction Plutus. Token là tài sản cần thao tác, nhưng không thay thế UTxO ADA dùng làm funding và collateral.

### Bài tập 7: Một người dùng bấm Mint hai lần nhanh liên tiếp

**Gợi ý:** UI nên khóa nút khi đang xử lý. Dù lần đầu có thể chưa xác nhận, builder/provider có thể thấy trạng thái khác nhau theo thời điểm. Hãy kiểm tra transaction hash và state hiện hành trước khi gửi lại.

## 23. Từ điển thuật ngữ cho Bài 3

| Thuật ngữ | Cách hiểu ngắn |
|---|---|
| Off-chain | Logic chạy ngoài validator, ví dụ UI, query dữ liệu và dựng transaction |
| Frontend | Phần giao diện người dùng chạy trong trình duyệt |
| Server action | Hàm server được frontend gọi để chuẩn bị dữ liệu/transaction |
| Transaction builder | Công cụ ghép các phần input, output, mint, datum, signer và fee |
| Unsigned transaction | Transaction đã dựng nhưng chưa được ví ký |
| Signed transaction | Transaction đã có chữ ký cần thiết, sẵn sàng submit |
| UTxO | Output chưa bị tiêu; có thể được dùng làm input của transaction sau |
| Inline datum | Datum được đặt trực tiếp trong output để consumer có thể đọc |
| Redeemer | Dữ liệu lựa chọn action khi gọi validator |
| Collateral | UTxO đặc biệt cho transaction Plutus theo quy tắc ledger |
| Provider | Dịch vụ giúp truy vấn/đánh giá/submit blockchain theo tích hợp |
| Indexer | Dịch vụ lập chỉ mục để ứng dụng query asset và transaction thuận tiện |
| Stale UTxO | UTxO đã thay đổi hoặc bị tiêu sau lần query trước |
| Policy ID | Định danh policy kiểm soát việc mint/burn một nhóm native asset |
| Asset unit | Cách định danh asset bằng policy ID ghép với asset name |

## 24. Cách đọc code transaction builder mà không bị rối

Khi mở một method dài như `mint`, không đọc từng method-chain như một chuỗi API rời rạc. Hãy nhóm nó thành các pha:

1. **Input:** method nhận tham số gì và lấy wallet data nào?
2. **Guard:** điều kiện nào làm method dừng sớm?
3. **Lookup:** method query UTxO/asset nào?
4. **Script context:** script nào được dùng, redeemer nào được gắn?
5. **Value:** token nào được mint/burn và số lượng bao nhiêu?
6. **Outputs:** tiền/token/datum được gửi đến đâu?
7. **Signer:** hash nào được yêu cầu ký?
8. **Funding:** wallet inputs, change, network fee và collateral được chọn ra sao?
9. **Completion:** method trả unsigned transaction ở thời điểm nào?

Áp dụng cùng cách đọc cho Update và Burn sẽ giúp nhìn ra khác biệt:

- Mint bắt đầu từ input của ví và tạo state mới.
- Update cần một state store đã tồn tại để tiêu rồi tiếp diễn.
- Burn cần cả state store và user token; sau đó đóng state thay vì tiếp diễn.

Nếu một đoạn method chưa rõ, hãy theo biến từ lúc nó được tạo đến lúc được dùng. Ví dụ, `assetNameHex` được tạo từ tên người dùng; sau đó nó được đưa vào CIP-68 label để tạo asset unit; asset unit được dùng để query hoặc làm mint/output. Không cần hiểu toàn bộ SDK ngay lập tức để hiểu data flow của ứng dụng.

## 25. Mẫu ghi chú khi thực hành

Trong lúc thử transaction, có thể ghi lại các trường sau vào ghi chú cá nhân không chứa bí mật:

| Trường | Mục đích |
|---|---|
| Network | Tránh nhầm Preprod/Mainnet |
| Action | Biết đang kiểm thử Mint, Update hay Burn |
| Asset name | Đối chiếu tên người dùng nhập với asset unit |
| Policy ID | Xác nhận issuer/script đang dùng |
| Store address | Xác định nơi query reference UTxO |
| Transaction hash | Tra cứu kết quả submit |
| Tình trạng query | Chưa thấy, đang index hay đã thấy output |
| Thông báo lỗi | Phân loại UI, builder, ví, provider hay ledger |

Không ghi mnemonic, private key, seed phrase, API key hoặc dữ liệu cá nhân vào các ghi chú này. Khi chia sẻ lỗi với người khác, xóa thông tin nhạy cảm trước.

## 26. Tự đánh giá sau bài học

Hãy thử giải thích bằng lời, không nhìn code:

1. Người dùng bấm Mint thì hàm nào dựng transaction, thành phần nào ký?
2. Khi nào ứng dụng có thể nói “đã submit”, và khi nào mới nên nói “đã xác nhận”?
3. Vì sao cùng một asset name nhưng policy ID khác thì cần query bằng asset unit khác?
4. Vì sao builder phải tìm reference UTxO trước Update?
5. Tại sao Burn cần dữ liệu từ cả store address và wallet UTxO?
6. Provider/indexer có thể làm transaction hợp lệ dù validator reject không?
7. Nếu query cũ nhưng người khác vừa tiêu UTxO, bước nào trong quy trình cần làm lại?
8. Collateral khác platform fee và network fee như thế nào?

Nếu trả lời được các câu hỏi này, bạn đã nắm được đường đi của dữ liệu và transaction qua frontend/off-chain. Chuyển sang Bài 2 để kiểm tra chính xác những điều kiện nào được enforce bởi validator; dùng Bài 1 để ôn lại kiến trúc tổng thể khi cần.

## 27. Những tình huống thực tế cần phân tích

Các tình huống dưới đây nối kiến thức builder, ví và provider với hành vi mà người dùng nhìn thấy. Mục tiêu là tập điều tra theo bằng chứng, không đoán nguyên nhân.

### Tình huống A: Mint báo tên đã tồn tại nhưng dashboard không thấy asset

Đây có thể là hai góc nhìn query khác nhau:

- Builder tìm reference unit trong store address/policy của issuer hiện tại.
- Dashboard có thể dùng danh sách asset và parser metadata qua một provider khác.

Hãy kiểm tra theo thứ tự:

1. Network đang dùng ở cả builder và dashboard.
2. Policy ID được suy ra từ issuer/payment key hash.
3. Reference asset unit có đúng asset name encoding không.
4. Reference UTxO thực sự còn unspent không.
5. Dashboard query store address hay lấy danh sách asset từ indexer.
6. Parser metadata nhận cấu trúc nào và có báo lỗi không.

Kết luận không nên là “asset không tồn tại” chỉ vì một endpoint không hiển thị nó. Query mismatch hoặc indexer delay có thể tạo hai kết quả tạm thời khác nhau.

### Tình huống B: Update dựng được nhưng bị reject

Các khả năng cần phân biệt:

- Builder query được UTxO nhưng UTxO bị tiêu trước khi submit.
- Ví không phải author của datum cũ.
- Datum mới ghi author khác.
- Script/reference UTxO không cùng policy/store mà builder mong đợi.
- Redeemer không đúng action.
- Transaction thiếu platform fee, collateral hoặc funding ADA.
- Compiled artifact mà frontend dùng không khớp logic validator dự kiến.

Phân loại lỗi theo giai đoạn: nếu thất bại trước khi ví bật lên thì đọc guard/query/builder; nếu ví ký được nhưng ledger reject thì đọc transaction context, UTxO hiện tại và validator predicate.

### Tình huống C: Burn báo không giữ đúng một user token

Builder cộng quantity token trong các UTxO mà nó query cho wallet address hiện tại. Hãy hỏi:

1. User token đã được chuyển sang địa chỉ khác chưa?
2. Ví đang kết nối có cùng payment address với ví sở hữu token không?
3. Policy ID và asset name hex có đúng không?
4. Provider đã index UTxO vừa nhận token chưa?
5. Có nhiều UTxO hoặc quantity dữ liệu không đúng như dự kiến không?

Không nên sửa transaction bằng cách bỏ kiểm tra đó mà chưa xác định rõ quyền sở hữu và yêu cầu sản phẩm. Burn là action không thể đảo ngược theo cách đơn giản; cần xác nhận người dùng đang đốt đúng asset.

### Tình huống D: Submit thành công nhưng asset chưa hiện

Transaction hash cho biết submit có phản hồi, nhưng UI cần query lại. Theo dõi các trạng thái riêng:

1. Transaction đã được provider nhận chưa?
2. Transaction đã được đưa vào block chưa?
3. Outputs có đúng asset unit không?
4. Reference output có đúng store address không?
5. Indexer đã cập nhật record chưa?
6. Client có đang cache query cũ không?
7. Datum parser có chuyển đổi được response không?

Khi làm UI, tránh dùng một boolean `success` để đại diện đồng thời cho “builder xong”, “ký xong”, “submit xong”, “đã confirm” và “đã index”.

## 28. Ranh giới dữ liệu và trách nhiệm của server action

Server action nhận thông tin từ client để dựng transaction. Những input đến từ client vẫn cần được xem là input, không phải bằng chứng rằng người gửi sở hữu địa chỉ hoặc có quyền ký.

Trong flow hiện tại, server action có địa chỉ wallet và builder dùng nó để lấy thông tin dựng transaction. Quyền thực sự được chứng minh khi ví ký transaction và validator kiểm tra signer khi transaction được đưa lên chain. Việc nhận một chuỗi địa chỉ ở server không làm server có private key tương ứng.

Khi thiết kế server action, cần tự hỏi:

- Dữ liệu nào do client gửi?
- Dữ liệu nào server tự lấy từ cấu hình đáng tin cậy?
- Server đang dựng transaction hay đang ký?
- Có bí mật nào bị gửi qua request không?
- Lỗi provider có được truyền thành lỗi rõ ràng không?
- Có thể tạo transaction giả mạo từ địa chỉ tùy ý không, và validator/wallet sẽ ngăn ở đâu?

Phần bài học này mô tả flow hiện tại và cách suy luận; không nên đưa mnemonic hoặc private key vào action để “làm cho tiện”.

## 29. Query dữ liệu: chain, indexer, cache và parser

Giao diện thường không truy vấn trực tiếp toàn bộ lịch sử ledger mỗi lần render. Nó dùng provider/indexer hoặc cache. Vì thế “dữ liệu UI” có thể có nhiều lớp:

| Lớp | Ví dụ | Điều cần lưu ý |
|---|---|---|
| Chain state | UTxO chưa bị tiêu | Nguồn xác thực cuối cùng |
| Provider response | Kết quả query UTxO/asset | Có thể lỗi, rate limit hoặc trễ |
| Parser output | Object metadata đã decode | Có thể mất field nếu format không được hỗ trợ |
| Client cache | Dữ liệu query đã lưu tạm | Có thể cũ sau transaction |
| Component state | Modal/loading/form | Chỉ phản ánh trạng thái giao diện |

Khi hiển thị asset, nên giữ được trạng thái phân biệt:

- đang tải;
- query thành công và metadata có giá trị;
- query thành công nhưng metadata rỗng;
- query/provider lỗi;
- metadata tồn tại nhưng parser không hỗ trợ.

Trong code hiện tại, `convertDatum` bắt lỗi decode, ghi log và trả object rỗng. Đây là hành vi cụ thể cần nhớ khi debug: UI có thể nhận metadata rỗng dù nguyên nhân là lỗi parse. Nếu muốn UI phân biệt rõ “rỗng” với “decode thất bại”, cần thiết kế kiểu kết quả/error flow rõ hơn thay vì giả định object rỗng đồng nghĩa datum rỗng.

### Provider trả về dữ liệu không hợp lệ

Response từ provider là dữ liệu ngoài ranh giới ứng dụng. Trước khi dùng, cần xác nhận:

1. Giá trị cấp cao nhất có phải object/array mong đợi?
2. Policy ID và asset name có phải string không?
3. Metadata version có tồn tại không?
4. Danh sách entry có đúng shape?
5. Bytes có thể decode thành UTF-8 không?
6. Field author có được giữ dưới dạng hash không?

Việc kiểm tra shape giúp lỗi rõ hơn và tránh đưa `undefined` vào component, nhưng không biến provider thành nguồn luật on-chain.

## 30. Browser wallet và phản hồi của người dùng

Browser wallet là ranh giới giữa dApp và khóa người dùng. Ứng dụng đề nghị một hành động; wallet có thể:

- cấp địa chỉ và UTxO theo quyền đã kết nối;
- yêu cầu chữ ký transaction;
- từ chối ký;
- submit transaction thông qua tích hợp CIP-30.

Frontend không nên giả định wallet luôn có sẵn. Các trạng thái cần tính tới:

- chưa kết nối;
- kết nối bị ngắt;
- wallet đổi account/address;
- network wallet không khớp app;
- wallet không trả UTxO hoặc collateral;
- người dùng hủy dialog ký;
- ký thành công nhưng submit thất bại.

Khi account đổi, dữ liệu được query theo address cũ không nên tiếp tục được dùng như thể thuộc address mới. Query key/state UI cần gắn với địa chỉ phù hợp và tải lại khi wallet context thay đổi.

## 31. Walkthrough có checkpoint: Alice Mint một NFT

Ví dụ Alice tạo asset “Hydra Course 2026”. Ở mỗi checkpoint, ghi lại điều gì đã được khẳng định và điều gì vẫn chưa được khẳng định.

| Checkpoint | Sự kiện | Có thể khẳng định | Chưa thể khẳng định |
|---|---|---|---|
| 1 | Alice điền form | Form đang giữ input text | Chain chưa có asset |
| 2 | Form validation pass | Tên/field đáp ứng kiểm tra UI | Validator chưa chạy |
| 3 | Server action trả unsigned tx | Builder tạo được transaction body | Chưa có chữ ký, chưa submit |
| 4 | Wallet ký | Wallet đã ký transaction được yêu cầu | Chưa biết ledger đã nhận |
| 5 | Submit trả hash | Có mã tra cứu transaction | Chưa chắc đã confirm/index |
| 6 | Ledger xác nhận | Transaction được ghi nhận theo chain | Indexer/UI có thể vẫn trễ |
| 7 | Query trả datum và asset | App đã đọc được dữ liệu hiện tại | Cần vẫn phân biệt metadata from chain và cache |

Checkpoint này hữu ích khi viết UI: thông báo nên phản ánh đúng mức độ chắc chắn, không nhảy từ checkpoint 3 sang “NFT đã tạo”.

## 32. Walkthrough có checkpoint: Alice Update metadata

1. Dashboard query asset theo issuer/policy và hiển thị metadata hiện tại.
2. Trang xác định author có khớp ví hiện tại trước khi cho bắt đầu Update.
3. Người dùng thay đổi description và review dữ liệu mới.
4. Server action khởi tạo adapter cho địa chỉ ví hiện tại.
5. Builder query reference UTxO còn unspent.
6. Builder tạo transaction tiêu UTxO cũ và tạo output store tiếp diễn.
7. Wallet ký; nếu từ chối, state on-chain không đổi.
8. Sau submit, ứng dụng lưu hash và chờ xác nhận.
9. Sau xác nhận, query reference UTxO mới và decode metadata.
10. UI hiển thị metadata mới, nhưng không được đổi author chỉ vì form update.

Nếu bước 5 tìm ra UTxO nhưng bước 8 bị stale, cần dựng transaction mới dựa trên state mới; không dùng lại transaction body cũ.

## 33. Walkthrough có checkpoint: Burn toàn phần

1. UI query record và xác định asset name/policy.
2. UI kiểm tra author trước khi mở luồng Burn.
3. Builder query reference UTxO ở store.
4. Builder query user token ở wallet address và tính tổng quantity.
5. Nếu quantity không đúng một, builder dừng sớm.
6. Builder dựng mint field âm cho cả pair và tiêu store UTxO bằng Remove.
7. Wallet hiển thị giao dịch để người dùng xác nhận hành động không thể phục hồi dễ dàng.
8. Author ký và transaction được submit.
9. Ledger thực thi cả minting policy lẫn spending validator liên quan.
10. Sau xác nhận, ứng dụng query lại để xác minh store record không còn và history có transaction Burn.

Trước khi người dùng ký Burn, nên hiển thị asset name, policy ID rút gọn/đầy đủ theo UX, cảnh báo burn cả cặp và yêu cầu xác nhận rõ ràng.

## 34. Bản đồ nguyên nhân và bước kiểm tra đầu tiên

| Triệu chứng | Bước đầu tiên nên kiểm tra |
|---|---|
| Form không cho đi tiếp | Giá trị input, byte length và state form |
| Server action báo không có reference | Network, issuer, policy ID, store query |
| Builder báo không có collateral | UTxO ADA thuần và cấu hình ví |
| Wallet không hiện dialog | Browser wallet đang kết nối, network và API call |
| Wallet báo không ký được | Required signer, address/payment key hash và account đang chọn |
| Provider reject submit | Response, network fee, UTxO stale và collateral |
| Ledger reject script | Redeemer, datum, outputs, signer, fee và artifact |
| Dashboard không cập nhật | Transaction confirmation, provider indexer, query key/cache và parser |

Đây là thứ tự ưu tiên để bắt đầu điều tra, không phải danh sách nguyên nhân chắc chắn. Mỗi kết luận cần đối chiếu bằng log hoặc query tương ứng.

## 35. Đánh giá chất lượng một flow frontend

Một flow tốt nên trả lời được các câu hỏi sau:

1. Người dùng có biết mình đang tạo, sửa hay burn tài sản không?
2. Form có cho preview metadata trước khi transaction được dựng không?
3. Lỗi validation có chỉ rõ field cần sửa không?
4. Trong lúc chờ, nút có bị vô hiệu hóa để tránh double-submit không?
5. Người dùng có thấy network/địa chỉ tài khoản đang thao tác không?
6. Trước khi ký, người dùng có cơ hội review transaction không?
7. UI có phân biệt từ chối ký với submit lỗi không?
8. Sau submit, UI có hiển thị hash và trạng thái chờ xác nhận không?
9. Sau khi xác nhận, dữ liệu có query lại thay vì chỉ tin state cục bộ không?
10. Lỗi parser/provider có bị trình bày nhầm thành metadata rỗng không?

Những câu hỏi này không thay việc review smart contract, nhưng giúp dApp không khiến người dùng hiểu sai trạng thái tài sản.

## 36. Bài tập cuối bài

Các bài tập cuối bài tập trung vào off-chain/frontend. Với phần cần submit transaction, chỉ dùng Preprod và ví test chuyên dụng; không chạy trên Mainnet.

### Bài tập 1: Vẽ data flow của Mint

Vẽ luồng dữ liệu từ lúc người dùng nhập asset name đến khi giao diện hiển thị metadata sau khi query lại. Trên sơ đồ, ghi rõ:

1. Dữ liệu còn là text ở bước nào?
2. Khi nào asset name chuyển thành bytes/hex?
3. Khi nào metadata được chuyển thành datum?
4. Thành phần nào trả unsigned transaction?
5. Thành phần nào ký?
6. Thành phần nào submit?
7. Thành phần nào query/index metadata?

**Tiêu chí đạt:** phân biệt rõ build, sign, submit và confirm; không ghi server action là nơi ký thay người dùng.

### Bài tập 2: Tính byte length của asset name

Chọn ba tên asset:

- một tên chỉ có ký tự ASCII;
- một tên tiếng Việt có dấu;
- một tên có emoji hoặc ký tự ngoài ASCII.

Với mỗi tên:

1. Ghi số ký tự nhìn thấy.
2. Tính UTF-8 byte length bằng `TextEncoder`.
3. So sánh với giới hạn 28 bytes.
4. Giải thích vì sao `string.length` không phải lúc nào cũng là phép đo đúng cho byte length.

Chưa cần gửi transaction; chỉ kiểm thử hàm/logic validation.

### Bài tập 3: Theo dấu `metadataToCip68`

Chọn metadata có `name`, `description`, `image`, và thử truyền thêm một trường `author` do form nhập. Đọc builder và trả lời:

1. Các key/value thông thường được mã hóa như thế nào?
2. `author` cuối cùng lấy từ đâu?
3. Vì sao trường `author` người dùng nhập bị loại?
4. Datum có version ở đâu?
5. Vì sao author hash cần được decode khác với metadata value dạng văn bản?

### Bài tập 4: Đọc Mint builder theo pha

Trong `MeshTxBuilder.mint`, tìm và ghi lại:

| Pha | Vị trí/biến cần xác định |
|---|---|
| Lấy ví | UTxO, change address, collateral |
| Guard | Tên rỗng, byte length, tên đã có |
| Định danh | `assetNameHex`, reference unit, user unit |
| Mint | Hai lượng token được tạo |
| Outputs | Địa chỉ user và store |
| Datum | Metadata cùng author |
| Fee | Địa chỉ và quantity lovelace |
| Signer | Payment key hash được yêu cầu |
| Hoàn tất | Lời gọi trả unsigned transaction |

Với mỗi pha, viết một câu mô tả nếu bước đó thất bại thì người dùng có thể thấy lỗi ở thời điểm nào.

### Bài tập 5: So sánh Update trước/sau

Lập bảng trước/sau một Update:

| Thành phần | Trước | Sau |
|---|---|---|
| Reference UTxO |  |  |
| Reference token |  |  |
| Inline datum |  |  |
| Author |  |  |
| User token |  |  |
| Transaction hash |  |  |

Sau đó mô tả cách builder tìm đúng reference UTxO và vì sao giao dịch cần được dựng lại nếu UTxO đó đã stale.

### Bài tập 6: Xử lý Burn theo checklist

Giả sử người dùng nhấn Burn nhưng builder báo không tìm thấy reference token. Lập trình tự chẩn đoán theo thứ tự:

1. Kiểm tra network.
2. Kiểm tra issuer/payment key hash và policy ID.
3. Kiểm tra asset name và encoding.
4. Query store address và reference UTxO.
5. Kiểm tra user token trong ví.
6. Kiểm tra author, fee, funding UTxO và collateral.

Với từng bước, nêu dữ liệu nào cần xem và kết luận nào chưa thể đưa ra chỉ dựa trên lỗi đó.

### Bài tập 7: Phân biệt ba loại phí/ADA

Tạo bảng phân biệt:

- platform fee;
- network transaction fee;
- minimum ADA trong outputs;
- collateral.

Cho mỗi loại, trả lời:

1. Ai nhận hoặc giữ giá trị đó?
2. Nó xuất hiện ở đâu trong transaction?
3. Nó có phải là cùng một khoản với ba loại còn lại không?
4. Thiếu nó có thể gây lỗi ở bước nào?

### Bài tập 8: Thiết kế trạng thái giao diện

Thiết kế state machine UI cho Mint với ít nhất các trạng thái:

- nhập dữ liệu;
- đang build;
- chờ ký;
- người dùng từ chối;
- đang submit;
- đã submit/chờ xác nhận;
- đã xác nhận;
- lỗi.

Vẽ chuyển trạng thái và ghi rõ sự kiện nào làm chuyển state. Nêu cách UI ngăn double-click trong lúc build/submit và cách hiển thị lỗi mà không báo thành công giả.

### Bài tập 9: Điều tra tình huống “đã submit nhưng chưa thấy”

Bạn nhận được transaction hash nhưng asset chưa hiện trong dashboard. Viết checklist có thứ tự để phân biệt:

- transaction chưa được xác nhận;
- indexer đang trễ;
- frontend dùng sai policy ID;
- asset unit bị tạo từ asset name encode khác;
- parser không đọc được response metadata;
- query đang gửi tới sai network.

Mỗi mục cần có một nguồn dữ liệu để kiểm chứng, không kết luận dựa vào phỏng đoán.

### Bài tập 10: Đọc test frontend

Trong `src/tests/mesh.test.ts`, tìm các test liên quan tới:

- tên asset rỗng;
- tên UTF-8 vượt 28 bytes;
- thiếu reference token;
- encode/decode datum;
- test tích hợp Preprod.

Với mỗi nhóm, ghi rõ test nào chạy mặc định và test nào bị skip nếu chưa bật biến môi trường. Không chạy test tích hợp nếu chưa có ví Preprod chuyên dụng và cấu hình đúng.

### Bài tập 11: Thực hành Mint trên Preprod

Chỉ thực hiện nếu đã chuẩn bị ví test:

1. Chọn asset name dành riêng cho lần thử.
2. Kiểm tra metadata không chứa thông tin riêng tư.
3. Xác nhận đúng Preprod và địa chỉ ví issuer.
4. Mint và lưu transaction hash, policy ID, asset name.
5. Đợi xác nhận, sau đó query metadata.
6. So sánh datum hiển thị với metadata đã nhập.

Nếu không có môi trường test, thay phần thực hành bằng mô phỏng bằng unit test; không dùng ví Mainnet để hoàn thành bài.

### Bài tập 12: Thực hành Update và Burn có kiểm soát

Trên asset test do chính ví của bạn tạo:

1. Update một trường metadata.
2. Xác nhận author không thay đổi.
3. Query lại reference UTxO mới.
4. Chỉ khi sẵn sàng kết thúc asset, kiểm tra kỹ cặp token và thực hiện Burn toàn phần.
5. Xác nhận reference UTxO không còn và transaction history có giao dịch tương ứng.

Nếu bỏ qua bước Burn để giữ asset test, hãy ghi rõ trong báo cáo rằng phần Burn được phân tích qua code/test thay vì gửi transaction.

### Bài tập 13: Mô tả lỗi mà không lộ bí mật

Soạn một báo cáo lỗi giả định gồm:

- action và bước xảy ra lỗi;
- network;
- loại lỗi/thông báo;
- policy ID hoặc transaction hash nếu phù hợp;
- kết quả query;
- các bước đã thử.

Không đưa mnemonic, private key, seed phrase, API key hoặc dữ liệu cá nhân vào báo cáo. Ghi rõ những gì bạn chưa xác minh thay vì khẳng định nguyên nhân chưa có bằng chứng.

### Sản phẩm cần hoàn thành

Nộp sơ đồ data flow, bảng so sánh Mint/Update/Burn và một checklist chẩn đoán. Nếu có Preprod, đính kèm transaction hash và ảnh chụp metadata đã query; nếu không, đính kèm kết quả unit test cùng phần phân tích code. Không bao giờ đưa secret vào bài nộp.
