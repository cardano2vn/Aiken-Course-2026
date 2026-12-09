# Bài 3: Off-chain, frontend và vòng đời một giao dịch CIP-68

## Mục tiêu và phạm vi

Bài này theo sát luồng code của Module 12, đi từ lúc người dùng nhập metadata cho đến khi transaction được ký, submit và dữ liệu được hiển thị trở lại trên frontend.

Sau bài học, bạn có thể:

1. Mô tả vai trò và ranh giới giữa frontend, server action, transaction builder, ví, provider, smart contract và ledger.
2. Giải thích cách `MeshAdapter` lấy địa chỉ issuer, áp tham số vào validator và suy ra policy ID/store address.
3. Đọc từng nhóm lệnh trong các action `mint()`, `update()` và `burn()`.
4. Phân biệt unsigned transaction, signed transaction và transaction đã được xác nhận.
5. Hiểu vì sao UTxO, datum, redeemer, required signer, collateral, fee và network phải khớp với nhau.
6. Phân biệt dữ liệu state on-chain, dữ liệu được provider/indexer trả lại và dữ liệu đang hiển thị trên UI.
7. Chẩn đoán lỗi ở từng ranh giới thay vì chỉ nhìn thông báo "transaction failed".

Video đi kèm:

- [Building with Aiken - Bài 12.3: Off-chain, Frontend & DApp Lifecycle](https://www.youtube.com/watch?v=3OBfrFphySU&t=862s)

Tài liệu này bám theo implementation hiện tại trong repository. Khi tài liệu và mã nguồn có khác biệt, mã nguồn cùng test là chuẩn cuối cùng.

---

## 1. Kiến trúc tổng thể của dApp

Một dApp Cardano không được xem như một hàm chạy hết trong một tiến trình. Hành động của người dùng đi qua nhiều thành phần, mỗi thành phần có một loại trách nhiệm riêng.

```text
Người dùng
   |
   | nhập metadata, chọn Mint/Update/Burn
   v
Frontend React
   |
   | gọi server action kèm wallet address
   v
Server action
   |
   | tạo MeshWallet ở chế độ address
   v
MeshAdapter
   |
   | parameterize spend/mint script
   | tính store address và policy ID
   v
MeshTxBuilder
   |
   | query UTxO
   | xây inputs, outputs, datum, redeemer, signer, collateral
   v
Unsigned transaction
   |
   | gửi về browser
   v
Browser wallet
   |
   | người dùng xem xét và ký
   v
Signed transaction
   |
   | submit lên Cardano
   v
Ledger + smart contract
   |
   | xác nhận hoặc reject
   v
Provider/indexer
   |
   | trả dữ liệu mới
   v
Frontend cập nhật UI
```

Lưu ý rằng server action không đóng vai trò ký giao dịch. Private key vẫn nằm trong browser wallet. Server action chỉ chuẩn bị transaction chưa ký. Sau `complete()`, ứng dụng chỉ có một chuỗi transaction chưa có chữ ký của người dùng.

### Vai trò của từng thành phần

**Frontend** thu thập input, chuẩn hóa metadata, hiển thị asset và điều khiển trạng thái bấm nút. Frontend có thể phát hiện lỗi sớm như asset name rỗng, tên quá dài hoặc ví không phải author. Tuy nhiên frontend không tự biết smart contract cuối cùng sẽ chấp nhận transaction hay không.

**Server action** cung cấp ranh giới giữa Next.js và Mesh SDK. Trong Module 12, action nhận address từ client rồi tạo `MeshWallet` bằng address, khởi tạo builder và gọi `mint`, `update` hoặc `burn`.

Server action không:

- giữ private key;
- ký thay người dùng;
- biết transaction đã được submit hay chưa;
- quyết định transaction đã thành công trên chain;
- thay đổi ledger.

**MeshAdapter** cấu hình dữ liệu dùng chung. Nó đọc artifact đã compile, parameterize mint/spend validator, tạo script CBOR, store address và policy ID.

**Mesh transaction builder** query UTxO và thêm cấu trúc transaction theo SDK API. Nó có thể:

- mint hoặc burn token;
- tạo output đến wallet hoặc store;
- gắn inline datum;
- tiêu script UTxO;
- gắn redeemer;
- chọn funding UTxO;
- trả platform fee;
- khai báo required signer;
- gắn collateral;
- hoàn tất unsigned transaction.

Builder không biến một transaction sai thành hợp lệ. Nó chỉ gom dữ liệu theo cách phù hợp với protocol và API. Ledger mới xác thực điều kiện cuối cùng.

**Browser wallet** giữ private key, hiển thị transaction và yêu cầu người dùng ký. Wallet có thể ký hoặc từ chối. UI không được giả định rằng ký đã thành công nếu người dùng đóng popup hoặc từ chối.

**Provider hoặc indexer** hỗ trợ lấy UTxO, asset, collateral và thông tin transaction. Dữ liệu này có thể cũ hoặc chậm cập nhật. Provider không thay smart contract.

**Ledger và smart contract** kiểm tra transaction cuối cùng:

- transaction có cân bằng tài sản không;
- input nào đang bị tiêu;
- output nào được tạo;
- datum/redeemer có đúng không;
- signer có đủ không;
- mint quantity và spend rule có thỏa không;
- platform fee có được trả không.

### Bốn bước của một action

Không nên chỉ đọc code thành "người dùng bấm nút = transaction thành công". Cần tách luồng thành nhiều ranh giới:

| Bước | Kết quả | Ý nghĩa |
|---|---|---|
| Build | unsigned transaction | Cấu trúc transaction đã được chuẩn bị |
| Sign | signed transaction | Người dùng đã cho ví ký |
| Submit | transaction hash | Giao dịch đã được gửi cho mạng/provider |
| Confirm | transaction xác nhận | Ledger đã ghi nhận và validator đã chấp nhận |

Ba bước đầu có thể thành công trong môi trường frontend nhưng bước cuối vẫn thất bại. Ngược lại, transaction đã được submit nhưng UI có thể chưa query được state mới do indexer chậm.

---

## 2. Dữ liệu đi qua dApp như thế nào

Mỗi action xử lý nhiều loại dữ liệu khác nhau. Nếu nhầm loại dữ liệu, code dễ sinh ra bug dù mọi dòng lệnh đều chạy được.

### Asset name

Asset name ban đầu là chuỗi do người dùng nhập, ví dụ `Hydra Course 2026`.

Builder không dùng chuỗi này trực tiếp trong asset unit. Nó chuyển chuỗi thành UTF-8 hex:

```ts
const assetNameHex = stringToHex(assetName);
```

Sau đó SDK ghép policy ID và CIP-68 prefix:

```text
reference unit = policyId + 100-prefix + assetNameHex
user unit      = policyId + 222-prefix + assetNameHex
```

Ví dụ có thể hình dung:

```text
policy ID + 100 + hex("Hydra Course 2026")
policy ID + 222 + hex("Hydra Course 2026")
```

Hai asset unit là hai dạng tài sản khác nhau nhưng có cùng phần name hậu tố.

Đây là quy ước tên trong [CIP-0068](https://cips.cardano.org/cip/CIP-68): reference NFT là điểm để tìm datum metadata của user token. Metadata không nằm trong asset unit của user token, nên luồng query cần tìm reference token tại store address rồi đọc datum tương ứng.

Ví dụ với tên `Hydra NFT`, UTF-8 bytes của phần tên là `4879647261204e4654`. CIP-67 mã hóa label `100` bằng `000643b0` và label `222` bằng `000de140`, vì vậy hai phần asset name được hình dung như sau:

```text
reference asset name = 000643b0 + 4879647261204e4654
user asset name      = 000de140 + 4879647261204e4654
```

Policy ID được ghép trước asset name để tạo asset unit đầy đủ. Hai token thuộc cùng một cặp khi có cùng policy ID và cùng hậu tố, nhưng label cho biết token nào là reference và token nào là user token. Trong code, các helper `CIP68_100()` và `CIP68_222()` áp dụng label; không nên tự nối chuỗi `"100"` hay `"222"` vào asset unit vì label trên chain là byte encoding theo CIP-67.

Ràng buộc hiện tại giới hạn tên ở tối đa 28 bytes UTF-8:

```ts
if (!assetName.trim()) {
    throw new Error("Asset name is required.");
}

if (assetNameByteLength(assetName) > 28) {
    throw new Error("Asset name must be 28 bytes or fewer.");
}
```

Mặc dù JavaScript có thuộc tính `length`, nó không đo byte UTF-8 theo cách protocol mong muốn trong mọi trường hợp. Một ký tự tiếng Việt có dấu có thể chiếm nhiều hơn một byte. Vì vậy code dùng helper riêng `assetNameByteLength()`.

Ví dụ:

```text
"aaa"          -> 3 bytes
"ếếế"          -> 9 bytes
"Hydra NFT"    -> 9 bytes
```

### Metadata

Frontend giữ metadata dưới dạng object:

```ts
{
    name: "Hydra Course 2026",
    description: "NFT demo for CIP-68",
    image: "https://example.com/hydra.png",
}
```

Builder chuyển object thành map Plutus Data và tự thêm author:

```ts
protected metadataToCip68 = (
    metadata: Record<string, string>,
    author: string,
): PlutusDataJson => {
    const results = Object.entries(metadata)
        .filter(([key]) => key !== "author")
        .map(([key, value]) => ({
            k: { bytes: stringToHex(key) },
            v: { bytes: stringToHex(value) },
        }));

    results.push({
        k: { bytes: stringToHex("author") },
        v: { bytes: author },
    });

    return {
        constructor: 0,
        fields: [{ map: results }, { int: 1 }],
    };
};
```

Một số chi tiết quan trọng:

- Trường `author` trong metadata đầu vào bị loại bỏ.
- Builder lấy author từ payment key hash của ví đang dùng.
- Key và value của metadata được encode thành bytes.
- Datum có constructor `0`.
- Phần số `1` đại diện cho version trong schema module.

Ví dụ object ở form:

```ts
{
    name: "Hydra NFT",
    image: "ipfs://example/dragon.png",
}
```

sẽ được builder chuyển thành datum có cấu trúc khái niệm:

```text
Constr 0 [
  Map [
    Bytes("name")   -> Bytes("Hydra NFT"),
    Bytes("image")  -> Bytes("ipfs://example/dragon.png"),
    Bytes("author") -> Bytes(issuer payment key hash)
  ],
  Int(1)
]
```

Object JSON chỉ là dạng thuận tiện cho giao diện. Transaction không mang nguyên object đó như JSON text; builder encode key/value thành Plutus Data, thêm author và version, rồi ghi datum vào store output. Khi query lại, parser/provider phải giải mã đúng cấu trúc này để UI dựng lại metadata. Nếu frontend encode một kiểu nhưng validator hoặc parser kỳ vọng kiểu khác, transaction có thể bị từ chối hoặc asset không hiển thị đúng.

### Theo dấu dữ liệu từ form tới output

| Dữ liệu lúc bắt đầu | Builder biến đổi hoặc bổ sung | Nơi xuất hiện trong transaction | Khi query lại |
|---|---|---|---|
| Asset name do người dùng nhập | Kiểm tra byte length, encode UTF-8 sang hex, thêm CIP-68 label | Asset name của reference token và user token | Provider trả asset unit; frontend giải mã name để hiển thị |
| Metadata object | Encode key/value thành bytes, thêm author và version | Inline datum của store output | Parser đọc datum hoặc metadata đã được provider chuẩn hóa |
| Wallet address | Trích payment key hash | Required signer; author của datum khi Mint | So payment key hash trong datum với ví khi Update/Remove |
| Policy ID | Lấy từ mint script đã parameterize | Policy ID đứng trước asset name trong unit | Dùng để lọc đúng token và liên kết reference/user pair |
| Store address | Tính từ spending script | Địa chỉ giữ reference token và datum | Query UTxO tại store để lấy state hiện hành |

Các phép biến đổi có thứ tự: tên phải được encode trước khi thêm label; script phải được parameterize trước khi biết policy ID/store address; metadata phải được encode đúng schema trước khi được gắn làm inline datum. Nếu một bước dùng giá trị từ artifact hoặc network khác, builder có thể tạo transaction hợp lệ về cấu trúc nhưng trỏ tới policy/store không đúng với asset mong muốn.

Đây không phải identity system hoàn chỉnh. Đây là một quy tắc application-level: datum ghi một hash tác giả, rồi smart contract kiểm tra transaction dựa trên quy tắc đã parameterize.

Không nên cho phép người dùng nhập trường `author` tùy ý để nhận quyền. `metadataToCip68()` tự ghi hash từ wallet.

### Issuer và author

Issuer là ví được dùng để parameterize minting policy và spending validator.

Trong `initalize()`:

```ts
this.issuerAddress = await this.meshWallet.getChangeAddress();
const issuer = deserializeAddress(this.issuerAddress).pubKeyHash;
```

Giá trị `issuer` là payment key hash, không phải toàn bộ địa chỉ. Địa chỉ có thể chứa payment credential và stake credential. Contract quan tâm payment key hash khi kiểm tra signer/author.

Trong Mint, author của datum được lấy từ wallet:

```ts
const issuerHash = deserializeAddress(walletAddress).pubKeyHash;
```

Trong Update, code tạo datum mới nhưng lại dùng payment key hash của ví hiện tại:

```ts
this.metadataToCip68(metadata, issuerHash)
```

Vì validator yêu cầu author mới giữ nguyên author cũ, ví Update phải là đúng author và giữ payment key hash giống datum hiện tại.

### Payment key hash, address và policy

Ba giá trị này thường bị nhầm:

| Giá trị | Ý nghĩa |
|---|---|
| Wallet address | Địa chỉ do ví cung cấp để nhận tài sản hoặc làm funding/change |
| Payment key hash | Hash của payment credential, dùng làm issuer/signer/author |
| Policy ID | Hash của minting script sau khi parameterize |
| Store address | Địa chỉ của spend script giữ reference UTxO và datum |

`policyId` không phải address. Address không phải payment key hash. Asset name không phải policy ID.

Nếu ví thay đổi, issuer thay đổi, script parameter thay đổi, policy ID/store address cũng thay đổi.

---

## 3. Khởi tạo `MeshAdapter`

Server action tạo một `MeshWallet` ở chế độ address. Sau đó nó tạo `MeshTxBuilder`, kế thừa `MeshAdapter`, và gọi `initalize()`:

```ts
const meshTxBuilder = new MeshTxBuilder({
    meshWallet,
});

await meshTxBuilder.initalize();
```

Phải gọi `initalize()` trước `mint()`, `update()` hoặc `burn()`. Nếu không, các trường như `policyId`, `spendAddress`, `mintScriptCbor` hoặc `spendScriptCbor` chưa được chuẩn bị.

### Đọc và áp tham số script

Artifact được import từ `frontend/contract/plutus.json`:

```ts
import plutus from "../../contract/plutus.json";
```

Hai purpose của validator được đọc bằng title:

```ts
this.spendCompileCode = this.readValidator(plutus as Plutus, title.spend);
this.mintCompileCode = this.readValidator(plutus as Plutus, title.mint);
```

Sau đó spend và mint script đều được áp cùng ba tham số:

```ts
const platformFee = this.platformFee;
const issuer = deserializeAddress(this.issuerAddress).pubKeyHash;
const platform = deserializeAddress(this.platformAddress);
const platformHash = platform.pubKeyHash;
const platformStakeHash = platform.stakeCredentialHash;

if (!issuer || !platformHash || !platformStakeHash) {
    throw new Error(
        "Issuer and platform must be payment/stake key addresses.",
    );
}

this.spendScriptCbor = applyParamsToScript(this.spendCompileCode, [
    platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);

this.mintScriptCbor = applyParamsToScript(this.mintCompileCode, [
    platformFee,
    issuer,
    mPubKeyAddress(platformHash, platformStakeHash),
]);
```

Ba tham số tạo ra ba phần của logic:

| Tham số | Vai trò |
|---|---|
| `platformFee` | Ngưỡng lovelace tối thiểu cần trả cho platform |
| `issuer` | Xác nhận issuer ký Mint và author của datum |
| `platformAddress` | Address nhận platform fee |

Vì platform fee và issuer là tham số của minting policy, việc đổi tham số làm script CBOR thay đổi.

### Tính spend address

Spend script được chuyển thành script object rồi serialize thành address:

```ts
this.spendScript = {
    code: this.spendScriptCbor,
    version: "V3",
};

this.spendAddress = serializePlutusScript(
    this.spendScript,
    undefined,
    APP_NETWORK_ID,
    false,
).address;
```

Đây là nơi reference token và datum được lưu.

### Tính policy ID

Mint script được chuyển thành script hash:

```ts
this.mintScript = {
    code: this.mintScriptCbor,
    version: "V3",
};

this.policyId = resolveScriptHash(this.mintScriptCbor, "V3");
```

Policy ID là namespace của cả hai asset unit CIP-68.

### Tại sao cùng issuer nhưng có thể có nhiều store?

Trong implementation này, spend address được tính từ script đã parameterize, còn mint script cũng được parameterize cùng issuer/platform/fee.

Nếu frontend dùng artifact cũ:

- policy ID có thể không khớp;
- spend address có thể không khớp;
- author/fee/platform điều kiện có thể khác;
- transaction có thể được query ở nơi sai;
- giao dịch đã submit có thể bị reject.

Vì vậy quy trình thực hành nên build/sync contract sau khi thay đổi parameter hoặc validator.

### UTxO, collateral và funding

`getWalletForTx()` thu thập ba thứ:

```ts
const utxos = await this.meshWallet.getUtxos();
const collaterals =
    (await this.meshWallet.getCollateral()).length === 0
        ? [await this.getCollateral()]
        : await this.meshWallet.getCollateral();
const walletAddress =
    await this.meshWallet.getChangeAddress();
```

Các nhóm dữ liệu này có vai trò khác nhau:

- `utxos`: input khả dụng để trả phí và tối thiểu ADA.
- `collateral`: UTxO bảo đảm khi script evaluation thất bại.
- `walletAddress`: nơi nhận change và, trong Mint mặc định, nơi nhận user token.

Code chọn collateral phải chỉ chứa lovelace và có tối thiểu 5 ADA:

```ts
const utxos = await this.meshWallet.getUtxos();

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

Collateral không bị lấy ra như một khoản phí khi happy path thành công. Nó là UTxO đặc biệt dùng để bảo vệ việc thực thi script theo quy tắc Cardano. Nếu không có, builder có thể gọi `createCollateral()` nhưng action vẫn có thể chưa sẵn sàng nếu ví không thể tạo được collateral.

---

## 4. Mint: tạo cặp token và record

Hành động Mint của Module 12 tạo hai token trong cùng một transaction:

```text
User token 222  -> ví người nhận
Reference 100   -> store UTxO cùng inline datum
```

Lưu ý:

- Reference token không được sử dụng như NFT người dùng.
- User token là tài sản người dùng có thể giữ hoặc chuyển.
- Datum metadata đi cùng reference token, không đi cùng user token.
- Một record CIP-68 hợp lệ thường được nhận diện thông qua reference unit và store UTxO.

### Kiểm tra đầu vào

Builder kiểm tra tên rỗng và tên vượt 28 bytes:

```ts
if (!assetName.trim()) {
    throw new Error("Asset name is required.");
}

if (assetNameByteLength(assetName) > 28) {
    throw new Error("Asset name must be 28 bytes or fewer.");
}
```

Sau đó builder đổi tên sang hex:

```ts
const assetNameHex = stringToHex(assetName);
```

Reference unit được tạo:

```ts
const refAssetUnit =
    this.policyId + CIP68_100(assetNameHex);
```

Builder query store address để xem tên đã tồn tại hay chưa:

```ts
const existingReference =
    await this.getAddressUTXOAsset(
        this.spendAddress,
        refAssetUnit,
    );

if (existingReference) {
    throw new Error(
        "An asset with this name already exists under this policy.",
    );
}
```

Kiểm tra này chỉ có ý nghĩa trong namespace policy/store hiện tại. Nó không là registry toàn Cardano. Cùng một tên dưới hai policy hoặc hai issuer khác nhau có thể là hai asset unit hoàn toàn khác nhau.

### Tạo user token

Lệnh đầu tiên mint user token với quantity dương `1`:

```ts
.mintPlutusScriptV3()
.mint("1", this.policyId, CIP68_222(assetNameHex))
.mintingScript(this.mintScriptCbor)
.mintRedeemerValue(mConStr0([]))
```

`mConStr0([])` tương ứng redeemer `Mint` trong module.

User token được gửi tới receiver hoặc wallet hiện tại:

```ts
.txOut(receiver ? receiver : walletAddress, [
    {
        unit: this.policyId + CIP68_222(assetNameHex),
        quantity: "1",
    },
])
```

Trong UI hiện tại, server action không truyền receiver tùy chọn. Vì vậy màn Mint thực tế mặc định gửi user token tới ví issuer đang kết nối.

Nếu sau này server action hoặc UI cho phép truyền receiver:

- receiver chỉ ảnh hưởng user token output;
- reference token vẫn ở store;
- datum author vẫn là issuer payment key hash;
- người nhận user token không tự trở thành author.

### Tạo reference token và store datum

Builder mint reference token quantity `1`:

```ts
.mintPlutusScriptV3()
.mint("1", this.policyId, CIP68_100(assetNameHex))
.mintingScript(this.mintScriptCbor)
.mintRedeemerValue(mConStr0([]))
```

Reference token được gửi tới spend/store address:

```ts
.txOut(this.spendAddress, [
    {
        unit: this.policyId + CIP68_100(assetNameHex),
        quantity: "1",
    },
])
.txOutInlineDatumValue(
    this.metadataToCip68(metadata, issuerHash),
    "JSON",
);
```

Output này giữ nhiều vai trò:

- nó chứa reference token;
- nó nằm tại địa chỉ store;
- nó mang inline datum;
- datum chứa metadata version và author;
- provider có thể tìm record này để đọc metadata.

### Thêm fee và hoàn tất transaction

Sau hai mint output, builder tạo platform fee:

```ts
unsignedTx.txOut(this.platformAddress, [
    {
        unit: "lovelace",
        quantity: String(this.platformFee),
    },
]);
```

Đây không phải network fee. Network fee là phí Cardano được tính riêng trong transaction. Platform fee là khoản thanh toán theo logic của validator/application.

Sau đó builder thêm:

```ts
.selectUtxosFrom(utxos)
.changeAddress(walletAddress)
.requiredSignerHash(
    deserializeAddress(walletAddress).pubKeyHash,
)
.txInCollateral(
    collateral.input.txHash,
    collateral.input.outputIndex,
)
.setNetwork(APP_NETWORK);
```

Cuối cùng:

```ts
return await unsignedTx.complete();
```

Không nên đọc `complete()` như một hàm gửi transaction. Nó chỉ cân bằng và hoàn tất cấu trúc unsigned transaction bằng Mesh SDK.

### Checklist Mint

Một transaction Mint cần xem xét ít nhất các dữ liệu sau:

1. Asset name không rỗng.
2. Asset name không vượt 28 UTF-8 bytes.
3. Reference unit chưa tồn tại trong store/policy của issuer.
4. Có output nhận user token `222`.
5. Có output reference token `100` tại store address.
6. Store output có inline datum.
7. Datum có metadata và author hợp lệ.
8. Mint quantity của mỗi token đều bằng `1`.
9. Có platform fee đúng address và đủ lovelace.
10. Có funding UTxO và collateral.
11. Required signer là issuer payment key hash.
12. Network của builder, ví và provider giống nhau.

Transaction có thể fail nếu chỉ một trong các điều kiện cuối cùng không khớp.

---

## 5. Update: tiêu state cũ và tạo state mới

UTxO không được sửa trực tiếp. Khi metadata thay đổi, transaction cần:

1. Tìm UTxO reference hiện hành.
2. Tiêu UTxO đó làm spending script input.
3. Cung cấp datum/redeemer tương ứng.
4. Tạo store output mới.
5. Giữ reference token quantity `1`.
6. Gắn datum mới.
7. Trả fee và yêu cầu author ký.

Update không remint reference token hoặc user token. Nó tiêu một record UTxO rồi tạo một UTxO record mới.

### Tìm reference UTxO

Builder tạo asset name hex rồi query asset unit:

```ts
const utxoRef = await this.getAddressUTXOAsset(
    this.spendAddress,
    this.policyId +
        CIP68_100(stringToHex(assetName)),
);

if (!utxoRef) {
    throw new Error(
        "Reference token not found in the store.",
    );
}
```

Khác với Mint, Update không query xem tên tồn tại hay không để tạo mới. Update cần biết chính xác UTxO nào chứa reference token và hiện đang unspent.

`getAddressUTXOAsset()` lấy UTxO cuối cùng trong danh sách:

```ts
const utxos =
    await this.fetcher.fetchAddressUTxOs(address, unit);

return utxos[utxos.length - 1];
```

Trong state bình thường, đây là UTxO record hiện hành. Nhưng nếu provider đang trễ hoặc có nhiều UTxO phù hợp, state của app có thể chưa đồng bộ với ledger. Vì vậy stale UTxO luôn là khả năng cần xét.

### Khai báo spend input

Code builder tiêu đúng UTxO đã tìm:

```ts
unsignedTx
    .spendingPlutusScriptV3()
    .txIn(
        utxoRef.input.txHash,
        utxoRef.input.outputIndex,
    )
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr0([]))
    .txInScript(this.spendScriptCbor);
```

Đây là một chuỗi liên kết:

- `txIn()` chọn UTxO input;
- `txInInlineDatumPresent()` khai báo datum nằm inline trên input;
- `txInRedeemerValue(mConStr0([]))` cung cấp redeemer Update;
- `txInScript()` cung cấp spend script CBOR.

Nếu txIn chọn sai UTxO hoặc UTxO đã stale, transaction không thể dùng input đó.

### Tạo store output mới

Builder tạo continuation output:

```ts
.txOut(this.spendAddress, [
    {
        unit:
            this.policyId +
            CIP68_100(stringToHex(assetName)),
        quantity: "1",
    },
])
.txOutInlineDatumValue(
    this.metadataToCip68(metadata, issuerHash),
    "JSON",
);
```

Output mới:

- vẫn nằm tại store address;
- vẫn giữ reference token quantity `1`;
- có inline datum metadata mới;
- không có user token;
- phải giữ author cũ.

Đổi metadata không đồng nghĩa với việc đổi tác giả. Trong ứng dụng này, author được lấy từ wallet hiện tại khi serialize datum. Nếu wallet không phải author cũ, validator sẽ reject hoặc UI cần chặn sớm.

### Platform fee, signer và collateral

Update cũng cần:

- platform fee output;
- funding UTxO để cân bằng ADA;
- change address;
- required signer;
- collateral;
- network.

Update không khác Mint ở các thành phần protocol này. Sự khác biệt chính là state:

| Thành phần | Mint | Update |
|---|---|---|
| Reference UTxO | Tạo mới | Tiêu UTxO cũ và tạo UTxO mới |
| User token | Mint quantity `1` | Không thay đổi |
| Datum | Tạo lần đầu | Gắn datum mới |
| Redeemer | `Mint` | `Update` |
| Quyền | Issuer ký | Author ký |
| Store output | Có | Có continuation mới |

### Stale UTxO

Giả sử frontend query UTxO record lúc 10:00. Sau đó một transaction khác update hoặc burn record lúc 10:01. Khi frontend build một Update dựa trên UTxO 10:00 lúc 10:02, input đó đã không còn unspent.

Đây là stale UTxO.

Hành vi đúng:

1. Dừng transaction hiện tại.
2. Query lại store.
3. Cập nhật metadata hiện hành hoặc thông báo record đã bị thay đổi/burn.
4. Dựng lại transaction nếu record vẫn tồn tại.

Không nên giữ signed transaction cũ và submit lại nhiều lần. Một input đã tiêu không thể được tái sử dụng trong cùng một transaction chain.

### Checklist Update

- Asset name hex khớp asset cần update.
- Reference UTxO còn unspent.
- Input datum có thể được cung cấp và decode.
- Redeemer là `Update`.
- Store output mới giữ đúng reference unit.
- Author ở datum mới không bị thay đổi.
- Ví đang ký là author.
- Platform fee đúng address.
- Funding, collateral và network hợp lệ.
- Dữ liệu UI được query lại sau transaction xác nhận.

---

## 6. Burn/Remove: kết thúc toàn bộ cặp

Module này không burn một phần hoặc chỉ xóa metadata. Burn làm hai việc kết hợp:

```text
1. Burn user token 222
2. Burn reference token 100
3. Tiêu store UTxO bằng redeemer Remove
```

Sau Burn không còn store record và không còn cặp CIP-68 trong implementation này.

### Tìm reference và user unit

Builder tạo:

```ts
const assetNameHex = stringToHex(assetName);
const refUnit =
    this.policyId + CIP68_100(assetNameHex);
const userUnit =
    this.policyId + CIP68_222(assetNameHex);
```

Sau đó tìm reference UTxO tại store:

```ts
const utxoRef =
    await this.getAddressUTXOAsset(
        this.spendAddress,
        refUnit,
    );

if (!utxoRef) {
    throw new Error(
        "Reference token not found in the store.",
    );
}
```

Đồng thời builder tìm tất cả UTxO có user token trong ví:

```ts
const utxoUser =
    await this.getAddressUTXOAssets(
        walletAddress,
        userUnit,
    );
```

Code cộng quantity của đúng user unit:

```ts
const amount = utxoUser.reduce((total, utxo) => {
    return total + utxo.output.amount.reduce(
        (subtotal, asset) => {
            if (asset.unit === userUnit) {
                return subtotal + Number(asset.quantity);
            }

            return subtotal;
        },
        0,
    );
}, 0);
```

Nếu tổng không bằng `1`, builder từ chối:

```ts
if (amount !== 1) {
    throw new Error(
        "Burning a CIP-68 asset requires holding " +
        "its single user token.",
    );
}
```

Kiểm tra này là builder-side. Nó dựa trên lựa chọn UX: người dùng hiện tại phải nắm đúng một user token để burn asset.

Không được diễn giải quá rộng rằng Cardano ledger bắt buộc author cũng là người giữ user token. On-chain minting policy và spending validator kiểm tra các condition khác nhau. Builder là nơi áp dụng rule "ví hiện tại phải giữ đúng quantity 1".

### Mint lượng âm cho cả hai token

Builder dùng mint action với quantity `-1`:

```ts
unsignedTx
    .mintPlutusScriptV3()
    .mint("-1", this.policyId, CIP68_222(assetNameHex))
    .mintRedeemerValue(mConStr1([]))
    .mintingScript(this.mintScriptCbor)

    .mintPlutusScriptV3()
    .mint("-1", this.policyId, CIP68_100(assetNameHex))
    .mintRedeemerValue(mConStr1([]))
    .mintingScript(this.mintScriptCbor);
```

`mConStr1([])` tương ứng redeemer `Burn` ở minting purpose.

Mint lượng âm làm cho tổng cung của cả hai asset unit giảm đi 1.

### Tiêu store UTxO bằng Remove

Sau hai mint field âm, builder tiêu reference UTxO bằng redeemer `Remove`:

```ts
.spendingPlutusScriptV3()
.txIn(
    utxoRef.input.txHash,
    utxoRef.input.outputIndex,
)
.txInInlineDatumPresent()
.txInRedeemerValue(mConStr1([]))
.txInScript(this.spendScriptCbor);
```

`Remove` không tạo store output mới.

Transaction Burn hoàn chỉnh gồm:

- mint `-1` user token;
- mint `-1` reference token;
- tiêu reference UTxO;
- kiểm tra fee;
- kiểm tra author signer;
- có collateral và funding;
- không tạo output continuation.

### Checklist Burn

- Reference UTxO còn tại store.
- Ví nắm đúng một user token.
- User unit và reference unit dùng cùng policy và name suffix.
- Hai mint quantity đều bằng `-1`.
- Store UTxO được tiêu bằng redeemer `Remove`.
- Không tạo reference output mới.
- Author ký transaction.
- Platform fee được trả.
- Funding và collateral hợp lệ.
- Người dùng hiểu thao tác kết thúc toàn bộ asset.

Burn thường là action có impact cao nhất, nên UI nên hỏi xác nhận rõ ràng trước khi dựng và submit.

---

## 7. Server action, ký và submit

### Server action dựng unsigned transaction

Trong [`cip68.action.ts`](../frontend/src/actions/cip68.action.ts), Mint được triển khai như sau:

```ts
const meshWallet = new MeshWallet({
    accountIndex: 0,
    networkId: APP_NETWORK_ID,
    fetcher: blockfrostProvider,
    submitter: blockfrostProvider,
    key: {
        type: "address",
        address,
    },
});

const meshTxBuilder =
    new MeshTxBuilder({ meshWallet });

await meshTxBuilder.initalize();

return await meshTxBuilder.mint({
    assetName,
    metadata,
});
```

Update và Burn lặp lại cấu trúc tương tự và chỉ đổi method gọi.

Server action không nhận mnemonic hoặc private key.

`MeshWallet` ở đây được tạo bằng address. `MeshTxBuilder` dùng:

- provider để lấy UTxO;
- issuer address để parameterize script;
- wallet address để lấy change/funding;
- network ID để chọn cấu hình Cardano.

Hành động này có thể:

- throw lỗi validation;
- throw lỗi provider;
- trả unsigned transaction;
- trả lỗi không thể xây transaction.

Nếu server action trả chuỗi CBOR/unsigned transaction, chưa có nghĩa asset đã được mint.

### Browser wallet ký

Code phía client gọi wallet API:

```ts
const unsignedTx =
    await mint({ address, assetName, metadata });

const signedTx = await signTx(unsignedTx);
const hash = await submitTx(signedTx);
```

Wallet thực hiện ít nhất hai việc:

1. Giải mã transaction để người dùng xem transaction, asset và fee.
2. Chứng thực người dùng chấp thuận bằng cách ký bằng private key.

Wallet không tạo ra policy mới. Wallet không tự sửa datum hoặc redeemer. Wallet chỉ ký transaction mà builder đã dựng.

Nếu người dùng từ chối ký:

- không có signed transaction;
- không có submit;
- không có transaction hash;
- không có asset mới on-chain.

UI nên quay về trạng thái cho phép thử lại hoặc hiển thị thông báo người dùng đã hủy.

### Submit và xác nhận

Sau ký, browser submit signed transaction:

```ts
const hash = await submitTx(signedTx);
```

Kết quả `hash` chỉ chứng minh transaction đã được gửi tới node/provider. Nó không chứng minh:

- transaction đã được xác nhận;
- smart contract đã chạy thành công;
- reference UTxO đã xuất hiện;
- metadata đã được provider index;
- UI đã nhận state mới.

Quy trình xác nhận là:

```text
submitted
  -> mempool thấy transaction
  -> block producer đưa transaction vào block
  -> ledger xác thực transaction
  -> smart contract evaluator chạy
  -> UTxO mới được ghi nhận
  -> provider/indexer cập nhật dữ liệu
  -> frontend query lại
```

Provider có thể chậm hơn block hoặc không phản ánh record đúng ngay lập tức. UI nên phân biệt trạng thái `submitted` và `confirmed`.

### Trạng thái UI nên thể hiện

Một flow tốt nên có trạng thái rõ ràng:

| Trạng thái | Ý nghĩa |
|---|---|
| Đang nhập | Người dùng chưa submit |
| Đang dựng | Builder đang query và tạo unsigned transaction |
| Chờ ký | Wallet đang yêu cầu xác nhận |
| Người dùng từ chối | Không có signed/submitted transaction |
| Đang submit | Signed transaction đang được gửi |
| Đã submit | Có transaction hash, đang chờ xác nhận |
| Đã xác nhận | Ledger đã ghi nhận transaction |
| Đã index | Provider có thể cung cấp state mới |
| Lỗi | Một bước cụ thể đã thất bại |

Nút submit cần bị vô hiệu hóa hoặc guard trong lúc đang dựng/gửi để tránh double submit. Hai transaction cạnh tranh có thể cùng cố tiêu một UTxO. Chỉ một transaction được ledger chấp nhận.

---

## 8. Query và giải mã metadata

Sau khi state thay đổi, frontend cần đọc asset từ provider/indexer.

Trong `MeshTxBuilder`, có hai method:

```ts
assets = async ({ page, limit }) => ...
asset = async ({ policyId, assetName }) => ...
```

Danh sách asset được lấy theo store address:

```ts
const assets: AssetType[] =
    await koiosFetcher.fetchAssetsFromAddress(
        this.spendAddress,
    );
```

Sau đó frontend lọc đúng policy:

```ts
const filterAssets = assets.filter(
    (asset) => asset.policy_id === this.policyId,
);
```

Tìm từng asset detail:

```ts
const response =
    await koiosFetcher.fetchAssetsInfo(asset_list);
```

Response được parser kiểm tra:

```ts
const parseCip68AssetDetails =
    (value: unknown): Cip68AssetDetails => {
        const asset = asRecord(value);

        if (
            !asset ||
            typeof asset.policy_id !== "string" ||
            typeof asset.asset_name !== "string" ||
            typeof asset.total_supply !== "string"
        ) {
            throw new Error(
                "Koios returned invalid asset information.",
            );
        }

        const versionedMetadata =
            asRecord(
                asRecord(asset.cip68_metadata)?.["100"],
            );

        const metadata =
            convertCip68Metadata(versionedMetadata);

        return {
            policy_id: asset.policy_id,
            asset_name: asset.asset_name,
            quantity: asset.total_supply,
            total_supply: asset.total_supply,
            onchain_metadata: metadata,
        };
    };
```

### Từ provider đến object UI

Luồng decode thường là:

```text
Provider response
  -> kiểm tra asset object
  -> chọn nhánh metadata theo CIP-68 label "100" (reference NFT)
  -> đọc map/list
  -> decode bytes thành UTF-8
  -> giữ author hash
  -> trả object cho UI
```

`convertCip68Metadata()` hỗ trợ provider trả metadata dưới nhiều hình dạng cấu trúc. Nếu parser bỏ qua `100`, response có thể không có metadata dù datum thực sự tồn tại.

Nếu decode thất bại, UI nên hiển thị:

- dữ liệu không thể đọc;
- thay vì biểu diễn asset như metadata rỗng.

`metadata rỗng` và `không thể decode metadata` là hai trạng thái khác nhau.

### Chain state, indexer state và UI state

Cần phân biệt ba nguồn:

| State | Lưu ở đâu | Nguồn thẩm quyền |
|---|---|---|
| Chain state | UTxO và transaction trên Cardano | Ledger |
| Indexer state | View dữ liệu được provider tổ chức lại | Dịch vụ đọc |
| UI state | React/local state hoặc cache | Không phải nguồn thẩm quyền |

Indexer có thể lag. UI không nên ghi đè logic smart contract hoặc tự tạo lại record khi query chưa thấy asset.

Sau Mint, Update hoặc Burn, quy trình query lại cần kiểm tra đúng:

- policy ID;
- asset name;
- reference unit;
- store address;
- network;
- transaction hash;
- metadata version;
- author.

---

## 9. Các lớp validation và ranh giới tin cậy

### Validation của frontend

Frontend kiểm tra dữ liệu để:

- tránh gọi server khi input chắc chắn sai;
- hiển thị thông báo sớm;
- giảm request không cần thiết;
- ẩn action không phù hợp.

Frontend có thể kiểm tra:

- asset name rỗng;
- độ dài asset name;
- metadata bắt buộc;
- ví đã kết nối;
- ví có phải author;
- người dùng đã xác nhận Burn.

Frontend không nên được xem là nơi bảo vệ hợp đồng.

### Validation của builder

Builder kiểm tra dữ liệu gần transaction hơn:

- reference đã tồn tại;
- reference UTxO còn tồn tại;
- wallet có user token;
- có UTxO để funding;
- có collateral;
- có wallet address/payment key hash.

Builder có thể throw trước khi browser wallet mở. Đây là lỗi ở tầng ứng dụng/off-chain.

### Validation của smart contract

On-chain validator kiểm tra luật thực sự. Trong Module 12, minting purpose kiểm tra mint/burn pair. Spending purpose kiểm tra Update/Remove record.

Một giao dịch có thể:

- form hợp lệ;
- builder trả unsigned transaction;
- ví ký thành công;
- submit trả transaction hash;
- ledger vẫn reject.

Khi đó không nên kết luận ví đã mint tài sản. Phải đối chiếu transaction hash và lỗi evaluation/submission.

### Validation của ledger

Ledger kiểm tra thêm:

- transaction cân bằng;
- input tồn tại và chưa được tiêu;
- network fee đủ;
- minimum ADA ở output;
- collateral hợp lệ;
- script execution và datum/redeemer.

Builder có thể dùng evaluator/provider để dự đoán kết quả, nhưng kết quả cuối cùng luôn thuộc ledger.

---

## 10. Chẩn đoán lỗi theo từng tầng

Khi gặp lỗi, ghi lại ít nhất:

1. Action đang chạy: Mint, Update hay Burn.
2. Lỗi xuất hiện trước khi ví mở, lúc ký, lúc submit hay lúc query.
3. Có transaction hash không.
4. Network đang dùng.
5. Policy ID và store address đang dùng.
6. Reference UTxO còn unspent không.
7. Datum và author có decode đúng không.
8. Fee, funding và collateral có đủ không.
9. Artifact frontend có khớp contract vừa deploy không.

### Lỗi trước khi ví mở

Thường là:

- input trống hoặc quá dài;
- không lấy được wallet address;
- không tìm được UTxO;
- không có collateral;
- không tìm thấy reference UTxO;
- tên asset đã tồn tại;
- ví không giữ user token;
- provider throw timeout hoặc invalid response;
- compiled script không tìm thấy.

Vì ví chưa nhận transaction, đây chưa phải lỗi chữ ký.

### Ví từ chối hoặc không thể ký

Kiểm tra:

- ví đã kết nối;
- address thuộc đúng network;
- payment key hash khớp issuer/author;
- unsigned transaction chưa bị builder tạo sai;
- người dùng đã xem xét và xác nhận transaction.

Nếu người dùng chủ động từ chối, không cần retry builder. Hãy giữ trạng thái và cho phép người dùng thử lại.

### Submit trả lỗi

Kiểm tra:

- signed transaction thuộc đúng network;
- UTxO chưa stale;
- transaction fee hợp lệ;
- platform fee đủ;
- collateral hợp lệ;
- required signer đúng;
- datum/redeemer encode đúng;
- mint quantity đúng;
- script artifact khớp.

Nếu đã có transaction hash, tra transaction trước khi submit lại. Không submit transaction trùng hoặc hai transaction cố cùng một input.

### Đã submit nhưng UI chưa thấy asset

Phân biệt:

```text
Transaction chưa vào block
  -> đợi confirmation

Transaction đã vào block nhưng indexer lag
  -> đợi/requery

Frontend query sai network/policy/store
  -> sửa query

Parser không hiểu metadata
  -> kiểm tra parser/schema

Transaction bị reject
  -> xem transaction hash và lỗi validator
```

Không được kết luận contract sai chỉ dựa trên UI chưa refresh.

### Không tìm thấy reference UTxO

Kiểm tra:

- policy ID hiện tại;
- spend/store address;
- asset name hex;
- network;
- issuer/payment key hash;
- UTxO có bị Update hoặc Burn trước đó;
- provider có đang index state mới.

Một record bị stale hoặc đã bị remove sẽ không còn ở store.

### Author không khớp

Trong datum, `author` là payment key hash. Không nên so sánh chuỗi address hiển thị của ví với chuỗi hash.

Nếu Update bị reject:

1. Lấy author từ datum.
2. Lấy payment key hash của ví hiện tại.
3. So sánh hai hash.
4. Kiểm tra required signer.
5. Kiểm tra datum mới không ghi author khác.

### Không có collateral

Ví cần:

- ít nhất một UTxO lovelace-only đủ 5 ADA;
- collateral không chứa token;
- collateral chưa được khóa bởi giao dịch khác.

Trong môi trường thực tế, ví có thể cần người dùng tạo collateral trước bằng giao dịch nhỏ.

### Network không khớp

Kiểm tra:

- `APP_NETWORK`;
- `APP_NETWORK_ID`;
- Blockfrost network;
- ví đang mở Preprod hay Mainnet;
- platform address thuộc network mong đợi;
- address/UTxO lấy từ provider thuộc đúng network.

Không đưa transaction Mainnet đã ký tới endpoint Preprod hoặc ngược lại.

---

## 11. Walkthrough chi tiết: Mint một NFT

Giả sử Alice nhập:

```text
assetName = "Hydra Course 2026"
metadata  = {
    name: "Hydra Course 2026",
    description: "NFT demo",
    image: "https://example.com/hydra.png"
}
```

### Chặng 1: Form chuẩn hóa dữ liệu

Frontend thu thập asset name và metadata. Nếu metadata được giữ dạng danh sách `{ key, value }`, frontend phải loại key rỗng, trim key/value và chuyển thành object trước khi gọi server action.

Các quy tắc này là UX, không thay smart contract. Dù frontend loại author khỏi metadata input, builder vẫn nên tạo author theo wallet.

### Chặng 2: Client gọi server action

Client gửi:

- wallet address;
- asset name;
- metadata.

Client không gửi private key.

### Chặng 3: Adapter khởi tạo

Server:

1. tạo `MeshWallet`;
2. tạo `MeshTxBuilder`;
3. gọi `initalize()`;
4. đọc issuer address;
5. lấy payment key hash;
6. đọc platform address;
7. áp tham số;
8. tính spend address;
9. tính policy ID.

Sau chặng này, builder biết chính xác transaction thuộc policy/store nào.

### Chặng 4: Builder kiểm tra name

Builder:

1. trim và kiểm tra asset name;
2. tính UTF-8 bytes;
3. chuyển name sang hex;
4. tạo reference unit;
5. query reference UTxO;
6. throw nếu asset đã tồn tại.

Nếu asset đã có ở store nhưng provider lag, builder có thể query sai hoặc chưa thấy. Đây là lý do Mint cũng cần re-query ngay trước submit.

### Chặng 5: Builder tạo datum

Builder lấy issuerHash từ wallet address:

```ts
const issuerHash =
    deserializeAddress(walletAddress).pubKeyHash;
```

Metadata được encode thành map:

```text
name -> bytes
description -> bytes
image -> bytes
author -> issuer payment key hash
```

### Chặng 6: Builder tạo outputs

Transaction Mint sẽ có ít nhất:

```text
output user token:
  address = wallet address hoặc receiver
  asset = policyId + 222 + assetNameHex
  quantity = 1

output reference:
  address = spend/store address
  asset = policyId + 100 + assetNameHex
  quantity = 1
  datum = CIP-68 metadata

output platform fee:
  address = platformAddress
  lovelace = platformFee
```

Ngoài ra còn có wallet change và network fee.

### Chặng 7: Builder thêm protocol fields

Builder thêm:

- UTxO funding;
- required signer;
- collateral;
- change address;
- network.
- complete unsigned transaction.

### Chặng 8: Ví ký

Alice xem transaction ở ví. Ví hiển thị:

- address và asset liên quan;
- phí;
- network;
- signer.

Alice ký hoặc từ chối.

### Chặng 9: Submit và xác nhận

Sau khi submit:

1. lưu transaction hash;
2. hiển thị trạng thái submitted;
3. poll hoặc re-query transaction;
4. chờ ledger xác nhận;
5. query policy/store;
6. decode metadata;
7. render asset khi state mới đã xuất hiện.

### Chặng 10: Nếu transaction reject

Không xóa state ngay lập tức hoặc không gọi lại Mint. Hãy lưu action, asset name, policy ID, transaction hash (nếu có), timestamp và error phase để debug.

### Walkthrough Update: thay metadata nhưng giữ cặp token

Giả sử Alice đã Mint `Hydra Course 2026`. Store UTxO hiện hành chứa reference token và datum có author là payment key hash của Alice; user token đang ở ví Alice. Alice muốn đổi `image` nhưng giữ nguyên tên asset.

1. UI gửi asset name và metadata mới tới server action. Đây mới là input của ứng dụng, chưa phải thay đổi trên chain.
2. Builder dùng policy ID/store address đã parameterize để tìm UTxO chứa reference token `100`.
3. Builder lấy payment key hash của ví Alice, tạo datum mới và gắn author đó vào map metadata.
4. Transaction tiêu store UTxO cũ với redeemer `Update`; không mint lại token `100` hoặc `222`.
5. Output tiếp diễn ở store address giữ reference token quantity `1`, có inline datum mới và có output platform fee.
6. Wallet yêu cầu Alice ký. Validator so chữ ký với author trong datum cũ, kiểm tra reference token tiếp tục tồn tại, author của datum mới không đổi và fee đạt yêu cầu.
7. Sau submit, ứng dụng query lại store. Khi provider trả UTxO mới, parser giải mã datum rồi UI mới hiển thị hình ảnh mới.

State transition:

```text
Trước: store UTxO A#0 = ref 100 + datum(image cũ, author Alice)
Sau:   store UTxO B#0 = ref 100 + datum(image mới, author Alice)
       user token 222 không thay đổi
```

Validator không giới hạn Update chỉ được sửa trường `image`. Nếu transaction giữ đúng author/reference và thỏa các predicate khác, các trường metadata còn lại cũng có thể được thay đổi. Muốn bất biến như `name` phải giữ nguyên, validator cần so sánh field đó giữa datum cũ và datum mới.

### Walkthrough Burn: đóng record và thu hồi cặp token

Giả sử Alice vừa là author vừa đang giữ đúng một user token. Builder tìm reference UTxO tại store, kiểm tra balance user token trong ví, rồi tạo transaction tiêu store UTxO và mint lượng `-1` cho cả reference token lẫn user token.

Hai purpose xác minh hai phần khác nhau: `mint(Burn)` kiểm tra pair, lượng burn và store input; `spend(Remove)` kiểm tra datum cũ, chữ ký author và platform fee. Không tạo store continuation, nên sau khi ledger xác nhận, asset pair và record không còn trong state hiện hành.

Implementation hiện yêu cầu ví đang dựng Burn giữ đúng một user token, đồng thời transaction cần chữ ký của author. Vì vậy nếu Bob giữ user token còn Alice là author, việc Bob chỉ có token chưa đủ để hoàn tất Burn qua flow này; quyền holder và quyền author là hai điều kiện riêng. Hãy xác nhận rõ hậu quả trước khi ký vì action này không phải Update và không tạo lại state.

---

## 12. Thực hành và tự đánh giá

### Quy trình thực hành an toàn

```bash
cd onchain
aiken check

cd ../frontend
bun run test
```

Đối với Preprod:

1. Kiểm tra `APP_NETWORK=preprod`.
2. Kiểm tra ví test chuyên dụng.
3. Xác nhận platform address.
4. Đồng bộ artifact mới sang frontend.
5. Mint một asset thử nghiệm.
6. Lưu policy ID, asset name, unit và transaction hash.
7. Update bằng ví author.
8. Xác nhận state mới trên explorer/provider.
9. Burn chỉ khi đã hiểu tác động kết thúc asset.

Không commit mnemonic, private key, API key hoặc credential wallet.

### Câu hỏi tự kiểm tra

1. Policy ID và store address được suy ra từ đâu?
2. Author được lấy từ đâu và tại sao không lấy trực tiếp từ form?
3. Stale UTxO xuất hiện khi nào và vì sao `Update` có thể thất bại dù UI cho phép submit?

### Bài tập thực hành mở rộng

1. **Tích hợp `Freeze` lên Off-chain & UI**: Sau khi hoàn thành nâng cấp smart contract ở bài tập 2 của Bài 2, hãy đồng bộ `plutus.json` sang frontend, bổ sung phương thức `freeze()` trong `MeshTxBuilder` cùng server action và nút **Freeze Metadata** trên trang chi tiết NFT; khi metadata đã có trạng thái khóa (`"frozen": "true"`), hiển thị nhãn trạng thái đã đóng băng và vô hiệu hóa thao tác `Update Metadata`.

2. **Tích hợp `TransferAuthor` lên Off-chain & UI**: Sau khi hoàn thành nâng cấp smart contract ở bài tập 3 của Bài 2, hãy đồng bộ tính năng này sang frontend.

*Gợi ý triển khai phần nâng cao (ký 2 chữ ký — Partial Signing)*:
- **Khi dựng giao dịch (`MeshTxBuilder`)**: Khai báo đồng thời hai chữ ký bắt buộc bằng `.requiredSignerHash(oldAuthorPkh)` và `.requiredSignerHash(newAuthorPkh)` trước khi gọi `.complete()`.
- **`old_author` ký trước**: Gọi `const txSignedByOld = await walletOld.signTx(unsignedTx, true)` (tham số thứ 2 của `signTx` là `partialSign` cần truyền vào `true`, nếu để mặc định `false` ví sẽ từ chối vì không giữ khóa của `new_author`). Không submit lúc này; lưu hoặc chia sẻ chuỗi CBOR `txSignedByOld` (ví dụ qua API/DB trạng thái chờ ký hoặc copy-paste — chuỗi này an toàn vì không chứa private key và không thể bị sửa nội dung giao dịch).
- **Người 2 (`new_author`) ký nối tiếp & gửi lên mạng**: Gọi `const fullySignedTx = await walletNew.signTx(txSignedByOld, true)` — Mesh SDK sẽ tự động gộp (merge) witness của `new_author` vào witness set đã có của `old_author`, sau đó gọi `submitTx(fullySignedTx)`.
- **Lưu ý vận hành**: Trong thời gian chờ `new_author` ký, ví `old_author` không được tiêu mất UTxO funding/collateral đã đưa vào `txSignedByOld` và store UTxO phải chưa bị giao dịch khác chi tiêu, nếu không ledger sẽ từ chối vì input bị stale (`BadInputsUTxO`).

---

## Tổng kết

Off-chain không tạo ra thẩm quyền on-chain. Off-chain chỉ thu thập dữ liệu, query state, dựng transaction và chuyển unsigned transaction đến ví.

Luồng core của bài:

- **Mint** tạo user token `222`, reference token `100`, inline datum và platform fee output.
- **Update** tiêu store UTxO cũ, tạo store UTxO mới với datum mới và giữ author/reference token.
- **Burn** mint lượng âm cho cả hai token và tiêu store UTxO bằng Remove.
- **Ví** ký transaction.
- **Ledger và validator** quyết định transaction hợp lệ.
- **Provider/indexer** hỗ trợ đọc state và có thể bị lag.
- **Frontend** phân biệt trạng thái build, sign, submit và confirm.

Khi debug, hãy lần theo từng ranh giới thay vì đánh giá giao dịch chỉ bằng kết quả thành công/thất bại. Dữ liệu đúng ở frontend chưa chắc đúng ở datum. Datum đúng chưa chắc transaction cân bằng. Transaction cân bằng chưa chắc validator chấp nhận. Transaction được submit chưa chắc đã được xác nhận. Mỗi bước đều cần được kiểm tra riêng.
