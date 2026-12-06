# Bài 3: Off-chain, frontend và vòng đời dApp

> Video: [Building with Aiken - Bài 10.3: Off-chain, Frontend và vòng đời dApp](https://www.youtube.com/watch?v=mwDCVm0FRd4)

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Theo dõi dữ liệu campaign từ provider tới object mà UI sử dụng.
2. Phân biệt server action, adapter, transaction builder, ví và validator.
3. Đọc code MeshJS cho `Create`, `Donate`, `Reclaim` và `Withdraw`.
4. Hiểu cách chọn campaign UTxO, wallet funding UTxO và collateral.
5. Mô tả vòng đời unsigned transaction → ký → submit → refresh.
6. Chẩn đoán lỗi stale state, thiếu collateral, thiếu seed hoặc chưa đủ điều kiện campaign.

## 1. Bản đồ ứng dụng

Frontend Next.js chịu trách nhiệm hiển thị và gọi action; Aiken validator chịu trách nhiệm xác thực luật. Các file chính:

| Thành phần | File | Công việc |
|---|---|---|
| Server actions | [crowdfund.action.ts](../frontend/src/actions/crowdfund.action.ts) | Khởi tạo builder rồi gọi API create/donate/reclaim/withdraw |
| Adapter Mesh | [mesh.adapter.ts](../frontend/src/adapters/mesh.adapter.ts) | Đọc script, tính policy/address, khởi tạo provider, lấy wallet UTxO/collateral |
| Transaction builder | [mesh.txbuilder.ts](../frontend/src/txbuilders/mesh.txbuilder.ts) | Query campaign và dựng transaction |
| Giải mã datum | [utils.ts](../frontend/src/lib/utils.ts) | Plutus Data → object TypeScript cho UI |
| Wallet context | [wallet.ts](../frontend/src/lib/wallet.ts) | Đọc change address, UTxO, collateral từ ví CIP-30 |
| UI điều phối | [page.tsx](../frontend/src/app/page.tsx) | Chọn tab, campaign và component tương ứng |
| Validator | [crowdfund.ak](../onchain/validators/crowdfund.ak) | Kiểm tra transaction thực tế trên chain |

```mermaid
sequenceDiagram
  participant U as Người dùng
  participant UI as Next.js UI
  participant A as Server Action
  participant B as MeshTxBuilder
  participant P as Blockfrost
  participant W as Ví CIP-30
  participant C as Cardano / Validator

  U->>UI: Nhập dữ liệu và chọn action
  UI->>W: Đọc wallet context (địa chỉ, UTxO, collateral)
  W-->>UI: Trả wallet context
  UI->>A: Gửi context và tham số giao dịch
  A->>B: Khởi tạo MeshTxBuilder
  B->>P: Query campaign UTxO / đánh giá transaction
  B-->>UI: Trả unsigned transaction
  UI->>W: Yêu cầu người dùng ký
  W-->>UI: Trả signed transaction
  UI->>W: Submit signed transaction
  W->>C: Gửi transaction tới mạng
  C-->>UI: Transaction hash / kết quả submit
  UI->>P: Query campaign list lại
```

Server action không ký transaction thay người dùng. Wallet được gọi ở phía client để ký và submit. Builder chuẩn bị body giao dịch; validator vẫn là nơi kiểm tra cuối cùng.

## 2. Bước 1: đọc wallet context

Hàm thực tế trong [wallet.ts](../frontend/src/lib/wallet.ts):

```ts
export const getWalletContext = async (
    wallet: Pick<BrowserWallet, "getChangeAddress" | "getUtxos" | "getCollateral">,
): Promise<WalletContext> => {
    const [changeAddress, utxos, collaterals] = await Promise.all([
        wallet.getChangeAddress(),
        wallet.getUtxos(),
        wallet.getCollateral(),
    ]);

    return {
        changeAddress,
        utxos,
        collaterals,
    };
};
```

Giải thích:

1. `getChangeAddress()` lấy địa chỉ mặc định nhận tiền thừa.
2. `getUtxos()` lấy các UTxO mà wallet cho phép dùng trong transaction.
3. `getCollateral()` lấy danh sách ứng viên collateral.
4. `Promise.all` gọi ba API độc lập cùng lúc.
5. Object trả về không chứa private key hoặc seed phrase.

Đây là dữ liệu builder cần để chọn input và dựng change. Ví vẫn giữ quyền ký cuối cùng.

## 3. Bước 2: khởi tạo MeshAdapter và script address

`MeshTxBuilder` kế thừa từ `MeshAdapter`. Adapter đọc validator đã compile trong `plutus.json`, áp dụng tham số (dự án hiện truyền danh sách tham số rỗng), tính policy ID và script address. Sau đó builder được khởi tạo với provider Blockfrost làm fetcher/evaluator.

Luồng khái quát:

```text
plutus.json
  ├─ crowdfund spending script
  └─ crowdfund mint script
       ↓
applyParamsToScript
       ↓
resolveScriptHash → policy ID
serializePlutusScript → script address
       ↓
MeshTxBuilder(fetcher, evaluator)
```

Các phương thức khởi tạo được gọi từ server action:

```ts
const meshTxBuilder = new MeshTxBuilder({ walletContext });
await meshTxBuilder.initalize();

return await meshTxBuilder.createCampaign({
    beneficiary,
    deadline,
    goal,
    campaignDeposit,
});
```

Tên method trong source là `initalize` (cách viết đang có trong repository). Phương thức này tạo `MeshTxBuilder` với fetcher và evaluator. Builder không giữ state giao dịch lâu dài; mỗi action tạo một instance rồi query dữ liệu cần thiết.

## 4. Bước 3: query campaign UTxO và giải mã datum

### 4.1 Tìm campaign

`getCampaigns()` query các UTxO ở script address, lọc UTxO có asset thuộc policy ID, kiểm tra identity token và giải mã inline datum:

```ts
getCampaigns = async () => {
    const utxos = await this.fetcher.fetchAddressUTxOs(this.spendAddress);
    const campaignUtxos = utxos.filter((utxo) =>
        utxo.output.amount.some(
            (asset) =>
                asset.unit.startsWith(this.policyId) &&
                asset.unit.length > this.policyId.length,
        ),
    );

    return campaignUtxos.map((utxo) => {
        if (!utxo.output.plutusData) {
            throw new Error("Campaign UTxO is missing its inline datum.");
        }

        this.getCampaignIdentity(utxo);
        return {
            utxo,
            datum: this.convertDatum({
                plutusData: utxo.output.plutusData,
            }),
        };
    });
};
```

`getCampaignIdentity()` xác nhận có đúng một asset thuộc policy, quantity bằng `"1"` và asset name có dạng hash 64 ký tự hex. Nếu thiếu inline datum hoặc token sai dạng, builder báo lỗi thay vì hiển thị campaign không đầy đủ.

### 4.2 Campaign reference

Một campaign UTxO được xác định bằng:

```ts
type CampaignRef = {
    txHash: string;
    outputIndex: number;
};
```

UI giữ reference của campaign được chọn. Trước khi dựng action, `findCampaign()` query script address lần nữa và tìm input có đúng `txHash` + `outputIndex`. Nếu input đã bị người khác tiêu hoặc bị provider loại khỏi kết quả, builder throw lỗi “selected campaign UTxO was not found” để yêu cầu refresh.

### 4.3 Decode Plutus datum

Hàm trong [utils.ts](../frontend/src/lib/utils.ts) chuyển inline datum thành object UI:

```ts
const datum = deserializeDatum(plutusData) as PlutusDataNode;

const contributionsDatum = datum.fields?.[0];
const beneficiaryDatum = datum.fields?.[1];
const beneficiary = parseAddress(beneficiaryDatum);
const goal = Number(datum.fields?.[2]?.int);
const deadline = Number(datum.fields?.[3]?.int);

const contributions = [];
for (const item of contributionsDatum?.map ?? []) {
    const paymentKeyHash = item.k?.bytes;
    const quantity = Number(item.v?.int);

    contributions.push({
        address: buildAddress(paymentKeyHash),
        paymentKeyHash,
        quantity,
    });
}
```

Mapping từ Aiken sang TypeScript:

```text
Datum.contributions → fields[0].map
Datum.beneficiary   → fields[1]
Datum.goal          → fields[2].int
Datum.deadline      → fields[3].int
```

Hàm đầy đủ kiểm tra payment/stake credential dài 56 ký tự hex, goal dương, deadline hợp lệ và từng contribution có payment key hash cùng số nguyên hợp lệ. Nếu decode lỗi, exception được trả về với thông tin `Invalid Plutus datum`, không giả lập dữ liệu mặc định.

## 5. Bước 4: tạo campaign

### 5.1 Kiểm tra đầu vào và chọn UTxO

Trong `createCampaign()`:

```ts
if (!Number.isSafeInteger(goal) || goal <= 0) {
    throw new Error("Campaign goal must be a positive safe integer in lovelace.");
}
if (!Number.isSafeInteger(campaignDeposit) || campaignDeposit < 2_000_000) {
    throw new Error("Campaign deposit must be at least 2 ADA.");
}
if (!Number.isSafeInteger(deadline) || deadline <= Date.now()) {
    throw new Error("Campaign deadline must be in the future.");
}

const { utxos, walletAddress, collateral } = await this.getWalletForTx();
const collateralRef = collateral.input;
const seed = utxos.find(
    ({ input }) =>
        input.txHash !== collateralRef.txHash ||
        input.outputIndex !== collateralRef.outputIndex,
);
if (!seed) {
    throw new Error(
        "A wallet UTxO separate from collateral is required to seed the campaign identity token.",
    );
}
```

Builder cần:

- Goal là số nguyên dương an toàn, đơn vị lovelace.
- Deposit ít nhất 2 ADA.
- Deadline vẫn ở tương lai.
- Collateral hợp lệ.
- Một seed UTxO riêng biệt với collateral.
- UTxO khác để funding phí và phần value còn thiếu.

Adapter chọn collateral là UTxO chỉ chứa ADA và có ít nhất 5 ADA. Nếu ví chỉ có đúng một UTxO phù hợp và UTxO đó đang làm collateral, builder không thể dùng nó làm seed; cần thêm UTxO khác.

### 5.2 Tạo seed và datum

```ts
const seedRef = mOutputReference(seed.input.txHash, seed.input.outputIndex);
const serializedSeed = serializeData(seedRef);
const assetName = blake2b.hash(
    serializedSeed as Parameters<typeof blake2b.hash>[0],
    32,
);
const fundingUtxos = utxos.filter(
    ({ input }) =>
        (input.txHash !== seed.input.txHash ||
            input.outputIndex !== seed.input.outputIndex) &&
        (input.txHash !== collateralRef.txHash ||
            input.outputIndex !== collateralRef.outputIndex),
);

const beneficiaryAddress = deserializeAddress(beneficiary);
if (!beneficiaryAddress.pubKeyHash) {
    throw new Error("Beneficiary must be a public-key address.");
}
if (
    beneficiaryAddress.pubKeyHash !==
    deserializeAddress(walletAddress).pubKeyHash
) {
    throw new Error(
        "The connected wallet must be the campaign beneficiary to create this campaign.",
    );
}
```

Seed reference được serialize rồi hash để tạo asset name. Tiếp đó builder xác nhận beneficiary là public-key address và thuộc payment key hash của ví đang tạo campaign.

### 5.3 Dựng transaction

```ts
return await this.meshTxBuilder
    .txIn(seed.input.txHash, seed.input.outputIndex)
    .mintPlutusScriptV3()
    .mint("1", this.policyId, assetName)
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr0([seedRef]))
    .txOut(this.spendAddress, [
        { unit: "lovelace", quantity: String(campaignDeposit) },
        { unit: `${this.policyId}${assetName}`, quantity: "1" },
    ])
    .txOutInlineDatumValue(
        mConStr0([
            new Map(),
            mPubKeyAddress(
                beneficiaryAddress.pubKeyHash,
                beneficiaryAddress.stakeCredentialHash,
            ),
            BigInt(goal),
            BigInt(deadline),
        ]),
    )
    .invalidHereafter(Number(resolveSlotNo(APP_NETWORK, deadline)))
    .selectUtxosFrom(fundingUtxos)
    .changeAddress(walletAddress)
    .requiredSignerHash(beneficiaryAddress.pubKeyHash)
    .txInCollateral(collateral.input.txHash, collateral.input.outputIndex)
    .setNetwork(APP_NETWORK)
    .complete();
```

Kết quả `.complete()` là unsigned transaction CBOR/hex để UI đưa cho ví ký. Đây chưa phải transaction đã có chữ ký, chưa submit và chưa xác nhận.

## 6. Bước 5: donate và cập nhật contribution

### 6.1 Validate và tìm campaign state

```ts
if (!Number.isSafeInteger(quantity) || quantity <= 0) {
    throw new Error("Donation must be a positive safe integer in lovelace.");
}

const { utxos, walletAddress, collateral } = await this.getWalletForTx();
const { utxo, datum } = await this.findCampaign(campaignRef);
const totalContributions = datum.contributions.reduce(
    (sum, contribution) => sum + contribution.quantity,
    0,
);

if (Date.now() >= datum.deadline || totalContributions >= datum.goal) {
    throw new Error("Campaign is expired or has already reached its goal.");
}
```

Đây là kiểm tra off-chain để báo lỗi sớm. Dù builder kiểm tra client-side, validator vẫn cần tự xác nhận điều kiện của nó khi transaction được submit.

### 6.2 Cộng dồn contribution

```ts
const walletPaymentKeyHash = deserializeAddress(walletAddress).pubKeyHash;
const existingContribution = datum.contributions.find(
    (contribution) =>
        contribution.paymentKeyHash === walletPaymentKeyHash,
);

const contributions = datum.contributions.map((contribution) =>
    contribution.paymentKeyHash === walletPaymentKeyHash
        ? {
              ...contribution,
              quantity: contribution.quantity + quantity,
          }
        : contribution,
);

if (!existingContribution) {
    contributions.push({
        address: walletAddress,
        paymentKeyHash: walletPaymentKeyHash,
        quantity,
    });
}
```

Đi từng dòng:

1. Lấy payment key hash từ địa chỉ wallet.
2. Tìm xem key đã có trong datum chưa.
3. Nếu có, tạo entry mới với amount cũ cộng `quantity`.
4. Nếu chưa, append entry mới với amount ban đầu bằng `quantity`.
5. Không sửa entry của contributor khác.

`map` tạo list mới thay vì sửa datum cũ trong place. Đây là cách rõ ràng để builder giữ nguyên các entry không liên quan.

### 6.3 Tăng ADA script và dựng validity range

```ts
const campaignAssets = utxo.output.amount.map((asset) =>
    asset.unit === "lovelace"
        ? {
              ...asset,
              quantity: String(Number(asset.quantity) + quantity),
          }
        : asset,
);
if (!campaignAssets.some((asset) => asset.unit === "lovelace")) {
    throw new Error("Campaign UTxO does not contain lovelace.");
}

const plutusContributions = new Map<string, number>();
contributions.forEach(({ paymentKeyHash, quantity: contribution }) => {
    plutusContributions.set(paymentKeyHash, contribution);
});

return await this.meshTxBuilder
    .spendingPlutusScriptV3()
    .txIn(utxo.input.txHash, utxo.input.outputIndex)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr0([]))
    .txInScript(this.spendScriptCbor)
    .txOut(this.spendAddress, campaignAssets)
    .txOutInlineDatumValue(
        mConStr0([
            plutusContributions,
            mPubKeyAddress(
                deserializeAddress(datum.beneficiary).pubKeyHash,
                deserializeAddress(datum.beneficiary).stakeCredentialHash,
            ),
            BigInt(datum.goal),
            BigInt(datum.deadline),
        ]),
    )
    .invalidBefore(Number(resolveSlotNo(APP_NETWORK, Date.now() - 60_000)))
    .invalidHereafter(
        Number(
            resolveSlotNo(
                APP_NETWORK,
                Math.min(Date.now() + 300_000, datum.deadline),
            ),
        ),
    )
    .selectUtxosFrom(utxos)
    .changeAddress(walletAddress)
    .requiredSignerHash(walletPaymentKeyHash)
    .txInCollateral(collateral.input.txHash, collateral.input.outputIndex)
    .setNetwork(APP_NETWORK)
    .complete();
```

Code rút gọn ở trên giữ lại các phần quan trọng; source dựng Map Plutus từ `contributions` và serialize beneficiary cùng credential. Luồng:

- Tiêu campaign UTxO cũ.
- Đặt redeemer `Donate`.
- Tạo campaign output mới với ADA tăng bằng quantity.
- Ghi datum mới.
- Chọn validity range từ xấp xỉ hiện tại đến tối đa 5 phút sau hoặc deadline, lấy mốc sớm hơn.
- Yêu cầu contributor ký.
- Khai báo collateral, network và hoàn thành transaction.

Validator tính delta của ADA script và xác nhận nó bằng lượng contribution tăng. Nếu datum mới và value mới không khớp, transaction fail.

## 7. Bước 6: reclaim sau deadline

### 7.1 Chọn entry của ví và kiểm tra điều kiện

```ts
const walletPaymentKeyHash = deserializeAddress(walletAddress).pubKeyHash;
const totalContributions = datum.contributions.reduce(
    (sum, contribution) => sum + contribution.quantity,
    0,
);
const ownContribution = datum.contributions.find(
    (contribution) =>
        contribution.paymentKeyHash === walletPaymentKeyHash,
);

if (
    Date.now() <= datum.deadline ||
    totalContributions >= datum.goal ||
    !ownContribution
) {
    throw new Error(
        "Cannot reclaim: the deadline has not passed, the goal has been reached, or this wallet did not contribute.",
    );
}
```

Ba điều kiện cùng phải đúng để đi tiếp:

1. Thời điểm hiện tại đã sau deadline.
2. Campaign chưa đạt goal.
3. Datum có contribution của ví đang kết nối.

### 7.2 Xóa đúng contributor

```ts
const remainingContributions = datum.contributions.filter(
    (contribution) =>
        contribution.paymentKeyHash !== walletPaymentKeyHash,
);
```

Sau đó builder tạo spending transaction với `Reclaim`, đặt lower bound sau deadline và thêm payout:

```ts
const unsignedTx = this.meshTxBuilder
    .spendingPlutusScriptV3()
    .txIn(utxo.input.txHash, utxo.input.outputIndex)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr1([]))
    .txInScript(this.spendScriptCbor)
    .invalidBefore(
        Number(resolveSlotNo(APP_NETWORK, datum.deadline)) + 1,
    )
    .txOut(walletAddress, [
        {
            unit: "lovelace",
            quantity: String(ownContribution.quantity),
        },
    ]);
```

### 7.3 Hai nhánh: còn donor hay donor cuối

```ts
if (remainingContributions.length > 0) {
    const plutusContributions = new Map<string, number>();
    remainingContributions.forEach(({ paymentKeyHash, quantity }) => {
        plutusContributions.set(paymentKeyHash, quantity);
    });

    const campaignAssets = utxo.output.amount.map((asset) =>
        asset.unit === "lovelace"
            ? {
                  ...asset,
                  quantity: String(
                      Number(asset.quantity) - ownContribution.quantity,
                  ),
              }
            : asset,
    );

    unsignedTx
        .txOut(this.spendAddress, campaignAssets)
        .txOutInlineDatumValue(
            mConStr0([
                plutusContributions,
                mPubKeyAddress(
                    deserializeAddress(datum.beneficiary).pubKeyHash,
                    deserializeAddress(datum.beneficiary).stakeCredentialHash,
                ),
                BigInt(datum.goal),
                BigInt(datum.deadline),
            ]),
        );
} else {
    unsignedTx
        .mintPlutusScriptV3()
        .mint("-1", this.policyId, identity.assetName)
        .mintingScript(this.mintScriptCbor)
        .mintRedeemerValue(mConStr1([]));
}
```

Đoạn trên bám sát nhánh có thật trong builder. Ở nhánh còn donor, `campaignAssets` là value cũ nhưng ADA giảm `ownContribution.quantity`; datum mới chỉ chứa `remainingContributions`. Ở nhánh cuối, campaign đóng: không còn datum tiếp diễn, identity bị burn.

Ở lần reclaim cuối, output payout được builder tạo rõ ràng chỉ bằng amount contribution. Phần ADA campaign còn dư (thường là deposit, trừ phí transaction) đi vào change vì `changeAddress(walletAddress)` ở cuối builder. Validator không có trường `campaignDeposit` riêng và cũng không trực tiếp ra lệnh trả deposit cho donor cuối; đây là kết quả cân bằng transaction của builder hiện tại.

Vì mỗi transaction tiêu UTxO state trước đó, hai contributor không thể đồng thời reclaim dựa trên cùng một UTxO. Người thứ hai phải sử dụng continuing UTxO mới, với datum đã xóa contributor thứ nhất.

## 8. Bước 7: withdraw khi đạt goal

### 8.1 Điều kiện trước khi build

```ts
const totalContributions = datum.contributions.reduce(
    (sum, contribution) => sum + contribution.quantity,
    0,
);

if (totalContributions < datum.goal) {
    throw new Error("Campaign goal has not been reached.");
}

const beneficiaryPaymentKeyHash =
    deserializeAddress(datum.beneficiary).pubKeyHash;

if (
    !beneficiaryPaymentKeyHash ||
    beneficiaryPaymentKeyHash !==
        deserializeAddress(walletAddress).pubKeyHash
) {
    throw new Error(
        "The connected wallet must match the campaign beneficiary to withdraw.",
    );
}
```

Builder cũng chọn một wallet UTxO khác collateral, có tối thiểu 2 ADA, để funding phí withdraw. Nếu không có UTxO riêng, nó báo lỗi rõ ràng thay vì dùng nhầm collateral làm fee input.

### 8.2 Dựng withdrawal transaction

```ts
return await this.meshTxBuilder
    .spendingPlutusScriptV3()
    .txIn(utxo.input.txHash, utxo.input.outputIndex)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mConStr2([]), undefined, {
        mem: 5_000_000,
        steps: 1_000_000_000,
    })
    .txInScript(this.spendScriptCbor)
    .mintPlutusScriptV3()
    .mint("-1", this.policyId, identity.assetName)
    .mintingScript(this.mintScriptCbor)
    .mintRedeemerValue(mConStr1([]), undefined, {
        mem: 1_000_000,
        steps: 500_000_000,
    })
    .txIn(fundingRef.txHash, fundingRef.outputIndex)
    .selectUtxosFrom(remainingUtxos)
    .changeAddress(datum.beneficiary)
    .requiredSignerHash(beneficiaryPaymentKeyHash)
    .txInCollateral(collateral.input.txHash, collateral.input.outputIndex)
    .setNetwork(APP_NETWORK)
    .complete();
```

Trong transaction:

- Campaign UTxO bị tiêu với redeemer `Withdraw`.
- Identity token bị burn.
- Một wallet UTxO funding phí được thêm làm input.
- Change address là beneficiary; ADA từ campaign có thể đi tới beneficiary như change.
- Beneficiary phải ký; collateral được khai báo riêng.

Validator kiểm tra có đúng một payout output tới địa chỉ beneficiary, lượng ADA payout tối thiểu bằng ADA campaign input và không có script output tiếp diễn. Số ADA campaign input gồm cả deposit ban đầu và contributions; `goal` chỉ dùng để quyết định đủ điều kiện withdraw, không giới hạn payout ở đúng số goal.

## 9. Bước 8: UI gọi builder, ký và submit

Một luồng UI sau khi nhận unsigned transaction có dạng:

```ts
const unsignedTx = await donate({
    walletContext: await getWalletContext(wallet),
    quantity: donationLovelace,
    campaignRef: campaignUtxo.input,
});

const signedTx = await wallet.signTx(unsignedTx);
const txHash = await wallet.submitTx(signedTx);

setTxHash(txHash);
onSuccess(txHash);
```

Các bước này khác nhau:

1. `donate(...)`: server action/builder trả transaction chưa ký.
2. `wallet.signTx(...)`: ví hiển thị yêu cầu và ký bằng khóa người dùng.
3. `wallet.submitTx(...)`: gửi transaction đã ký tới mạng.
4. `txHash`: định danh giao dịch được submit; chưa phải bằng chứng mọi provider đã index state mới.
5. `onSuccess(...)`: UI tăng `refreshTrigger` để query list lại.

Trong `page.tsx`, `handleTxSuccess()` kích hoạt refresh và sau một khoảng ngắn chuyển về tab campaign. Không nên hiểu việc hiện transaction hash là giao dịch đã được xác nhận đầy đủ; trạng thái phải được kiểm tra trên explorer/provider.

## 10. Stale state, cạnh tranh UTxO và xử lý lỗi

Giả sử Alice và Bob cùng nhìn thấy campaign UTxO `T#0`:

```text
Alice build Donate dùng T#0
Bob   build Donate dùng T#0

Alice submit trước → tiêu T#0, tạo UTxO mới A#0
Bob submit sau    → transaction của Bob tham chiếu UTxO đã tiêu
                    nên cần bị từ chối / không thể hoàn tất
```

Cách xử lý:

1. Query campaign list lại.
2. Chọn UTxO state mới.
3. Đọc datum mới để tính contribution.
4. Build transaction mới.
5. Ký và submit lại.

Không nên chỉ lặp lại submit cùng unsigned transaction cũ vì input UTxO vẫn stale. `findCampaign()` trong adapter báo lỗi nếu selected campaign reference không còn trong danh sách.

### Các lỗi thường gặp

| Lỗi | Nguyên nhân thường gặp | Hướng xử lý |
|---|---|---|
| Không có collateral | Ví không có UTxO ADA-only tối thiểu 5 ADA | Chuẩn bị UTxO ADA thuần phù hợp |
| Không có seed riêng | Chỉ có UTxO đang làm collateral | Thêm UTxO wallet riêng làm seed |
| Goal/deposit không hợp lệ | Goal không dương hoặc deposit dưới 2 ADA | Nhập đúng đơn vị, xác nhận chuyển ADA → lovelace |
| Campaign UTxO không tìm thấy | State cũ đã bị tiêu hoặc provider chưa cập nhật | Refresh và chọn campaign state mới |
| Thiếu inline datum | UTxO không đúng dạng campaign của ứng dụng | Không dùng UTxO đó; kiểm tra script address/provider |
| Goal chưa đạt | Total contribution nhỏ hơn goal | Chỉ withdraw sau khi đạt mục tiêu |
| Không thể reclaim | Chưa qua deadline, goal đã đạt hoặc ví không có entry | Kiểm tra deadline, total và contributor key hash |
| Thiếu UTxO funding phí withdraw | Không có UTxO khác collateral với ít nhất 2 ADA | Nạp/tạo UTxO funding riêng |
| Validator từ chối | Datum, signer, value, token hoặc interval không khớp | Đọc redeemer/UTxO trên explorer và so với invariant Bài 2 |

## 11. Thực hành end-to-end có bước kiểm tra

### Chuẩn bị

1. Dùng Cardano Preprod và ví có tADA.
2. Đảm bảo có collateral ADA-only theo yêu cầu adapter.
3. Đảm bảo có thêm UTxO để seed/funding khi tạo campaign.
4. Cấu hình Blockfrost trong môi trường frontend theo [SETUP.md](./SETUP.md).

### Thực hành Create

1. Mở tab Create.
2. Nhập địa chỉ beneficiary tương ứng ví đang kết nối.
3. Nhập goal theo ADA; nhập deposit tối thiểu 2 ADA; đặt deadline trong tương lai.
4. Quan sát thông tin ví yêu cầu ký.
5. Sau submit, lấy transaction hash và mở explorer.
6. Tìm output script: kiểm tra inline datum, ADA deposit và identity token.
7. Xác nhận `contributions` ban đầu rỗng.

### Thực hành Donate

1. Chọn campaign.
2. Donate từ contributor Alice; ghi lại tx hash và script UTxO mới.
3. Kiểm tra datum có payment key hash Alice và quantity đúng lovelace.
4. Donate lần hai từ Alice; xác nhận cùng entry được cộng dồn.
5. Kết nối Bob và donate; xác nhận có entry mới, Alice không đổi.

### Thực hành thất bại và Reclaim

1. Dùng campaign có total thấp hơn goal.
2. Chờ sau deadline.
3. Reclaim từ Alice; kiểm tra refund và continuing UTxO.
4. Kiểm tra datum mới không còn Alice nhưng vẫn có Bob.
5. Bob query state mới rồi reclaim.
6. Nếu Bob là contributor cuối, kiểm tra identity token bị burn và không còn campaign UTxO.

### Thực hành thành công và Withdraw

1. Tạo campaign khác, donate để total bằng hoặc lớn hơn goal.
2. Thử withdraw bằng contributor không phải beneficiary; UI/builder phải từ chối.
3. Kết nối beneficiary và withdraw.
4. Kiểm tra token burn, script UTxO bị đóng, payout tới beneficiary.

## 12. Câu hỏi ôn tập

1. Vì sao wallet context được đọc ở client nhưng validator không cần biết ví nào đã mở UI?
2. Phân biệt `campaignRef`, seed reference và identity token.
3. Tại sao builder cần một wallet UTxO funding riêng khi withdraw?
4. Đâu là sự khác nhau giữa `complete()`, `signTx()` và `submitTx()`?
5. Vì sao reclaim tuần tự cần query state sau mỗi contributor?
6. Nếu UI đã disable Donate nhưng ai đó tạo transaction thủ công, validator kiểm tra được những gì?

## Tóm tắt

Off-chain code điều phối dữ liệu và tạo transaction phù hợp với state hiện tại; wallet giữ quyền ký; provider cung cấp dữ liệu/evaluation; chain thực thi validator. Khi học một action, hãy luôn trace theo thứ tự:

```text
query UTxO
→ decode datum
→ validate input phía builder
→ dựng inputs / outputs / datum / redeemer / validity range
→ wallet ký
→ submit
→ query lại state mới
```

Nếu một bước trong luồng này bị nhầm, transaction có thể bị từ chối hoặc UI có thể hiển thị state cũ. Hãy xem transaction trên explorer và đối chiếu trực tiếp với invariant on-chain, thay vì chỉ dựa vào thông báo “success” trên giao diện.

## 13. Bài tập cuối bài

Các bài tập tập trung vào off-chain, MeshJS, wallet và frontend. Bài thực hành gửi transaction chỉ được làm trên Preprod bằng ví test có tADA; không dùng ví Mainnet.

### Bài tập 1: Vẽ flow của một action

Vẽ flow đầy đủ cho Donate từ lúc người dùng bấm nút đến lúc danh sách campaign được làm mới:

1. Component nào nhận thao tác?
2. UI lấy campaign reference ở đâu?
3. Builder query UTxO và datum thế nào?
4. Builder tạo unsigned transaction gồm những thành phần gì?
5. Ví ký ở bước nào?
6. Submit trả về dữ liệu gì?
7. Frontend query lại state mới bằng cách nào?

Đánh dấu rõ các bước có thể lỗi và thành phần chịu trách nhiệm chính.

### Bài tập 2: Chuyển đổi dữ liệu datum

Đọc parser datum frontend và vẽ ánh xạ từ cấu trúc Plutus Data sang object TypeScript:

| Vị trí trong datum | Ý nghĩa | Dạng object frontend |
|---|---|---|
| Contributions map |  |  |
| Beneficiary |  |  |
| Goal |  |  |
| Deadline |  |  |

Sau đó giải thích vì sao contribution key là payment key hash, còn UI có thể dựng thêm address để hiển thị.

### Bài tập 3: Đổi đơn vị ở form Create

Giả sử người dùng nhập goal 80 ADA, campaign deposit 2 ADA và deadline ngày mai:

1. Goal cần đổi sang bao nhiêu lovelace trước khi vào builder?
2. Deposit có được cộng vào goal hay total contributions không?
3. Deadline do browser nhập ở đơn vị nào?
4. Builder cần chuyển deadline sang đơn vị nào để thiết lập validity range?
5. Campaign cần UTxO nào làm seed, funding và collateral?

### Bài tập 4: Mô phỏng Create

Viết checklist transaction Create theo thứ tự:

- kiểm tra goal, deposit, deadline;
- xác nhận beneficiary là public-key address;
- xác nhận ví hiện tại là beneficiary theo flow builder;
- chọn seed khác collateral;
- mint một identity token;
- tạo script output cùng datum rỗng;
- giới hạn validity range theo deadline;
- required signer, funding, collateral và network;
- trả unsigned transaction.

Giải thích mỗi bước nhằm tránh lỗi nào. Không cần gửi giao dịch để hoàn thành bài.

### Bài tập 5: Mô phỏng Donate lần đầu và lần tiếp theo

Campaign có Alice chưa từng góp. Alice donate 10 ADA, sau đó donate thêm 5 ADA:

1. Lần đầu builder cần thêm entry nào vào datum?
2. Lần hai builder cần cập nhật entry nào?
3. Script UTxO tăng bao nhiêu sau từng giao dịch?
4. Identity token có thay đổi không?
5. Vì sao lần hai phải query state sau giao dịch đầu?
6. Nếu Alice và Bob cùng dựng Donate trên cùng campaign reference, điều gì có thể xảy ra?

### Bài tập 6: Mô phỏng Reclaim khi còn contributor

Datum có Alice 10 ADA, Bob 20 ADA và Carol 15 ADA. Bob reclaim sau deadline:

1. Builder tìm contribution của ai?
2. Ví nào cần ký?
3. Output refund tối thiểu là bao nhiêu?
4. Campaign script output mới giữ lại bao nhiêu contribution?
5. Datum mới có những entry nào?
6. Identity token còn không?
7. Reference nào phải dùng cho lượt Reclaim tiếp theo?

### Bài tập 7: Mô phỏng Reclaim cuối cùng

Giả sử Bob là contributor cuối:

1. Builder có tạo continuing campaign output không?
2. Identity token được xử lý thế nào?
3. Ai nhận refund và cần chữ ký nào?
4. Phần campaign deposit chưa được dùng xử lý ra sao trong transaction builder/change flow hiện tại?
5. Vì sao không nên gọi phần deposit đó là contribution của Bob?

Đối chiếu mô tả với builder và validator; phân biệt thứ được enforce on-chain với cách transaction balancing tạo change.

### Bài tập 8: Mô phỏng Withdraw

Campaign đã đạt goal. Hãy trace:

1. Builder tính total từ trường nào?
2. Làm thế nào xác nhận ví kết nối là beneficiary?
3. Vì sao cần một UTxO funding riêng ngoài collateral?
4. Payout được so với lượng ADA nào?
5. Campaign UTxO và identity token kết thúc như thế nào?
6. Nếu builder từ chối trước khi ví bật lên, lỗi đó khác gì validator reject sau khi submit?

### Bài tập 9: Đọc code theo nhóm dữ liệu

Chọn một method trong transaction builder và lập bảng:

| Nhóm | Câu hỏi |
|---|---|
| Input | UTxO nào bị tiêu? |
| State | Datum cũ được decode từ đâu? |
| Redeemer | Validator được yêu cầu chạy action nào? |
| Signer | Payment key hash nào được yêu cầu ký? |
| Value | ADA/token tăng, giảm hay giữ nguyên? |
| Output | Có continuing script output hay payout nào? |
| Time | Validity range được giới hạn như thế nào? |
| Completion | Builder trả unsigned transaction ở thời điểm nào? |

### Bài tập 10: Xử lý stale campaign reference

Giả sử Alice và Bob cùng query một campaign state. Alice donate trước và transaction được xác nhận; Bob sau đó submit transaction dựng từ reference cũ.

1. Vì sao transaction Bob có thể bị từ chối?
2. Vì sao không nên submit lại cùng transaction body nhiều lần?
3. Builder cần query dữ liệu nào trước khi dựng giao dịch mới?
4. UI nên hiển thị thông báo thế nào để người dùng hiểu cần refresh/retry?
5. Tại sao xung đột UTxO là đặc tính cần thiết kế UX, không chỉ là lỗi provider?

### Bài tập 11: Thiết kế trạng thái giao diện

Vẽ trạng thái UI cho action Donate:

- sẵn sàng;
- đang query/build;
- chờ ký;
- người dùng từ chối ký;
- đang submit;
- đã submit, chờ confirm;
- đã confirm và refresh;
- lỗi.

Ghi sự kiện chuyển trạng thái và giải thích cách tránh double-click khi transaction đang build hoặc submit.

### Bài tập 12: Chẩn đoán lỗi theo tầng

Phân loại mỗi triệu chứng dưới đây thành UI, adapter, builder, wallet, provider/indexer, validator hoặc ledger. Có thể có nhiều tầng liên quan, nhưng hãy chọn bước điều tra đầu tiên:

1. Goal nhập là 0.
2. Builder báo không có seed khác collateral.
3. Ví yêu cầu chuyển sang Preprod.
4. Reclaim báo chưa qua deadline.
5. Submit có hash nhưng danh sách campaign chưa cập nhật.
6. Datum mới ghi contribution khác lượng ADA delta.
7. Withdraw không có UTxO funding riêng cho phí.

Với từng trường hợp, nêu bằng chứng cần lấy trước khi kết luận.

### Bài tập 13: Kiểm thử an toàn

Chạy test local và ghi lại:

- lệnh test on-chain;
- lệnh test frontend;
- test nào kiểm tra parser;
- test nào kiểm tra builder;
- test nào là integration trên Preprod và vì sao không chạy mặc định.

Nếu thay đổi contract, nêu artifact nào cần build và đồng bộ trước khi frontend dùng contract mới.

### Bài tập 14: Thực hành Preprod có kiểm soát

Chỉ làm phần này nếu đã có ví test riêng và cấu hình đúng provider:

1. Tạo campaign nhỏ với deadline đủ xa để thực hành.
2. Lưu transaction hash và kiểm tra datum/identity token trên explorer.
3. Donate từ hai payment key hash khác nhau.
4. Xác nhận datum cập nhật và amount script tăng đúng.
5. Tùy chọn thực hành Reclaim sau deadline hoặc Withdraw ở campaign riêng.
6. Query lại state sau mỗi transaction trước khi tạo transaction tiếp theo.

Nếu không muốn chờ deadline, hãy phân tích nhánh Reclaim bằng Aiken test thay vì sửa đồng hồ hoặc thử vượt validity range.

### Bài tập 15: Báo cáo lỗi không chứa secret

Viết một bug report mẫu gồm action, network, giai đoạn xảy ra lỗi, transaction hash nếu có, campaign reference, thông báo lỗi và các bước đã thử. Không ghi mnemonic, private key, seed phrase hoặc API key.

### Sản phẩm cần hoàn thành

Nộp sơ đồ flow Donate, bảng so sánh input/output của Donate-Reclaim-Withdraw và checklist chẩn đoán một lỗi. Nếu có thực hành Preprod, kèm transaction hash và ảnh chụp state sau query; nếu không, nộp kết quả test local cùng phân tích transaction builder.
