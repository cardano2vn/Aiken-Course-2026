# Bài 2: On-chain code và cơ chế xử lý chiến dịch

> Video: [Building with Aiken - Bài 10.2: On-chain Code và Cơ chế xử lý chiến dịch](https://www.youtube.com/watch?v=w5ZReX7uyY8)

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Đọc kiểu `Datum`, `Redeemer` và `MintAction` được dùng trong validator.
2. Tách biệt nhánh mint token với nhánh tiêu campaign UTxO.
3. Giải thích từng điều kiện của `Create`, `Donate`, `Reclaim` và `Withdraw`.
4. Theo dõi cách validator đối chiếu datum, ADA, signer, identity token và validity range.
5. Đọc test Aiken theo cặp “transaction hợp lệ / transaction bị từ chối”.
6. Nhận diện sự khác biệt giữa kiểm tra off-chain và invariant được validator thực thi on-chain.

## 1. Đọc validator theo cách có hệ thống

Mã nguồn chính là [crowdfund.ak](../onchain/validators/crowdfund.ak). Validator có hai entry point:

```aiken
validator crowdfund {
  mint(action: MintAction, policy_id: PolicyId, self: Transaction) {
    // Kiểm tra mint/burn identity token
  }

  spend(
    datum_option: Option<Datum>,
    redeemer: Redeemer,
    output_reference: OutputReference,
    transaction: Transaction,
  ) {
    // Kiểm tra cách campaign UTxO được tiêu
  }
}
```

### Hai entry point giải quyết hai câu hỏi khác nhau

- **Minting policy:** asset nào được mint/burn, bao nhiêu bản, và với seed nào?
- **Spending validator:** ai được tiêu campaign UTxO, datum thay đổi ra sao, ADA đi đâu và thời gian nào được chấp nhận?

Một transaction `Create` mint identity token và tạo campaign output. Một transaction `Donate`, `Reclaim` hoặc `Withdraw` tiêu campaign UTxO; nhánh cuối cùng có thể đồng thời burn identity token.

### Các kiểu dữ liệu

```aiken
pub type Datum {
  contributions: Pairs<VerificationKeyHash, Int>,
  beneficiary: Address,
  goal: Int,
  deadline: Int,
}

pub type Redeemer {
  Donate
  Reclaim
  Withdraw
}

pub type MintAction {
  Create(OutputReference)
  Close
}
```

`datum_option` trong `spend` là `Option<Datum>` vì input có thể không có datum. Validator dùng `expect Some(datum_in) = datum_option`; nếu datum thiếu hoặc không giải mã được về đúng kiểu, transaction bị từ chối. Redeemer là lời khai của người dựng transaction về ý định; bản thân `Donate` không chứng minh đã donate. Validator phải kiểm tra transaction context để xác nhận ý định đó được thực hiện đúng.

## 2. Helpers: chuẩn bị dữ liệu để kiểm tra

### 2.1 Đọc inline datum

```aiken
fn output_datum(out: Output) -> Datum {
  expect InlineDatum(raw) = out.datum
  expect datum: Datum = raw
  datum
}
```

Các bước:

1. Output phải có inline datum.
2. Plutus Data phải decode được thành `Datum`.
3. Nếu một bước không đạt, `expect` làm validation fail.

Validator không tin rằng output mới do builder tạo ra là đúng. Nó tự đọc output candidate và xác thực datum đó.

### 2.2 Tính tổng contribution

```aiken
fn sum_contributions(
  contributions: Pairs<VerificationKeyHash, Int>,
) -> Int {
  pairs.foldl(contributions, 0, fn(_key, value, acc) { acc + value })
}
```

`foldl` bắt đầu từ 0, đi qua từng cặp, cộng `value` vào accumulator. `key` không ảnh hưởng tới tổng nhưng sẽ quan trọng ở các kiểm tra signer, donate và reclaim.

### 2.3 Trích payment key hash từ beneficiary

```aiken
fn payment_pkh(addr: Address) -> Option<VerificationKeyHash> {
  when addr.payment_credential is {
    VerificationKey(hash) -> Some(hash)
    Script(_) -> None
  }
}
```

Một script address không thể được kiểm tra bằng cách chỉ yêu cầu chữ ký ví tương ứng. Vì vậy, khi tạo campaign hoặc withdraw, validator yêu cầu beneficiary có payment credential dạng `VerificationKey`.

## 3. Khởi tạo campaign: nhánh mint `Create(seed)`

Đây là đoạn lõi của nhánh `Create` trong minting policy:

```aiken
Create(seed) -> {
  expect Some(_) = find_input(inputs, seed)
  expect Finite(upper_bound) = validity_range.upper_bound.bound_type
  expect [out] =
    list.filter(
      outputs,
      fn(o) { o.address.payment_credential == Script(policy_id) },
    )
  let datum = output_datum(out)
  expect Some(beneficiary_pkh) = payment_pkh(datum.beneficiary)
  and {
    asset_name == campaign_id(seed),
    quantity == 1,
    quantity_of(out.value, policy_id, asset_name) == 1,
    list.is_empty(datum.contributions),
    datum.goal > 0,
    upper_bound <= datum.deadline,
    list.has(extra_signatories, beneficiary_pkh),
  }
}
```

### Giải thích lần lượt

1. `find_input(inputs, seed)` yêu cầu seed reference phải thật sự được tiêu. Không thể dùng một reference tùy ý chưa thuộc transaction.
2. `Finite(upper_bound)` đòi hỏi transaction có upper bound hữu hạn; validator cần một giới hạn thời gian để so với deadline.
3. `expect [out]` yêu cầu đúng một output có payment credential là script policy này.
4. `output_datum(out)` lấy datum campaign mới từ output ấy.
5. `payment_pkh` xác nhận beneficiary có thể được xác thực bằng public-key signature.
6. `asset_name == campaign_id(seed)` liên kết token name với seed.
7. `quantity == 1` và `quantity_of(...) == 1` kiểm tra vừa mint đúng một token, vừa đặt đúng token trong campaign output.
8. `contributions` ban đầu phải rỗng.
9. Goal phải dương; beneficiary phải ký; transaction upper bound không được vượt deadline.

Tại sao policy cần seed? Nếu ai cũng có thể tự chọn token name, hai campaign có thể cố ý dùng chung một định danh. Hash từ seed đã tiêu tạo identity duy nhất trong thực tế của mô hình này.

### Builder tạo cùng transaction như thế nào?

Trong [mesh.txbuilder.ts](../frontend/src/txbuilders/mesh.txbuilder.ts), phía off-chain dựng tương ứng:

```ts
const beneficiaryAddress = deserializeAddress(beneficiary);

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
    .requiredSignerHash(beneficiaryAddress.pubKeyHash)
```

Đây là đoạn chain của builder; source đầy đủ kiểm tra beneficiary trước đó, dựng `seedRef`/`assetName`, chọn funding UTxO, change address, collateral và network. Builder chuẩn bị các trường; validator mới quyết định chúng có khớp hay không. Ví dụ builder có thể nói `.mint("1", ...)`, nhưng nếu token name không phải hash seed hoặc seed không nằm trong inputs, policy sẽ từ chối.

## 4. Donate: so sánh state cũ với state mới

Đây là action tiếp tục campaign. Validator lấy script input của campaign, tìm script output mới và tính phần ADA thay đổi:

```aiken
expect Finite(upper_bound) = validity_range.upper_bound.bound_type
expect [out] = script_outputs
let datum_out = output_datum(out)
let delta = lovelace_of(out.value) - lovelace_in

and {
  upper_bound <= datum_in.deadline,
  delta > 0,
  out.address == script_address,
  quantity_of(out.value, policy_id, identity) == 1,
  minted_identity == 0,
  datum_out.beneficiary == datum_in.beneficiary,
  datum_out.goal == datum_in.goal,
  datum_out.deadline == datum_in.deadline,
  check_donate(
    datum_in.contributions,
    datum_out.contributions,
    datum_in.contributions,
    delta,
    extra_signatories,
  ),
}
```

### Đọc các điều kiện

- `upper_bound <= deadline`: transaction chỉ hợp lệ trong khoảng không trễ hơn hạn.
- `expect [out]`: phải có đúng một script output tiếp nối campaign.
- `delta > 0`: ADA bị khóa trong campaign phải tăng.
- `out.address == script_address`: state mới ở đúng địa chỉ campaign hiện tại.
- Identity token vẫn bằng 1 và không bị mint/burn.
- Beneficiary, goal, deadline không được đổi.
- `check_donate` đảm bảo đúng một contribution được thêm/tăng, amount tăng bằng đúng ADA delta, và contributor đó đã ký.

Nếu contribution tăng 5 ADA nhưng script output chỉ tăng 4 ADA, validator fail. Nếu ADA tăng 5 ADA nhưng không ai được ghi nhận 5 ADA contribution, validator cũng fail.

### Helper `check_donate`

Đoạn dưới đây là helper thật trong validator. Nó duyệt old/new lists theo thứ tự:

```aiken
fn check_donate(
  old: Pairs<VerificationKeyHash, Int>,
  new: Pairs<VerificationKeyHash, Int>,
  old_all: Pairs<VerificationKeyHash, Int>,
  delta: Int,
  signers: List<VerificationKeyHash>,
) -> Bool {
  when (old, new) is {
    ([], []) -> False

    ([], [Pair(key, value)]) ->
      and {
        value == delta,
        !pairs.has_key(old_all, key),
        list.has(signers, key),
      }

    ([old_head, ..old_rest], [new_head, ..new_rest]) ->
      if old_head == new_head {
        check_donate(old_rest, new_rest, old_all, delta, signers)
      } else {
        let Pair(old_key, old_value) = old_head
        let Pair(new_key, new_value) = new_head
        and {
          old_key == new_key,
          new_value - old_value == delta,
          list.has(signers, new_key),
          old_rest == new_rest,
        }
      }

    _ -> False
  }
}
```

### Cách đọc helper bằng ví dụ

**Trường hợp A: contributor cũ donate thêm**

```text
old = [(Alice, 10), (Bob, 5)]
new = [(Alice, 13), (Bob, 5)]
delta = 3
```

Helper bỏ qua các phần tử giống nhau đến entry Alice, rồi xác nhận:

- key vẫn là Alice;
- `13 - 10 == 3`;
- Alice có trong `signers`;
- phần danh sách phía sau không đổi: Bob vẫn là `(Bob, 5)`.

**Trường hợp B: contributor mới**

```text
old = [(Alice, 10)]
new = [(Alice, 10), (Bob, 3)]
delta = 3
```

Sau khi bỏ qua Alice, danh sách old đã hết. Helper chỉ chấp nhận đúng một entry mới ở cuối, amount bằng delta, key chưa có trong danh sách cũ và Bob đã ký.

**Trường hợp C: không hợp lệ**

```text
old = [(Alice, 10), (Bob, 5)]
new = [(Alice, 12), (Bob, 8)]
delta = 5
```

Hai contributor cùng thay đổi; helper thấy phần còn lại sau entry thay đổi không giống nhau và trả về `False`. Một transaction Donate chỉ được ghi nhận một contributor cho một lần tăng ADA.

## 5. Reclaim: xóa đúng một khoản và hoàn tiền

Reclaim chỉ dành cho campaign thất bại. Validator cần chứng minh ba việc: đã qua deadline, campaign chưa đạt goal và đúng contributor đang rút contribution của mình.

### Tìm entry bị xóa

```aiken
fn find_removed(
  old: Pairs<VerificationKeyHash, Int>,
  new: Pairs<VerificationKeyHash, Int>,
) -> Option<Pair<VerificationKeyHash, Int>> {
  when old is {
    [] -> None
    [first, ..old_rest] ->
      when new is {
        [] ->
          if list.is_empty(old_rest) {
            Some(first)
          } else {
            None
          }
        [head, ..new_rest] ->
          if head == first {
            find_removed(old_rest, new_rest)
          } else if old_rest == new {
            Some(first)
          } else {
            None
          }
      }
  }
}
```

Helper chỉ trả về một entry nếu danh sách mới bằng danh sách cũ sau khi xóa đúng một cặp và giữ nguyên thứ tự của các cặp còn lại. Không tìm thấy entry bị xóa, không có thay đổi hoặc thay đổi nhiều entry đều bị từ chối.

### Các điều kiện Reclaim quan trọng

```aiken
and {
  lower_bound > datum_in.deadline,
  total_in < datum_in.goal,
  amount > 0,
  list.has(extra_signatories, donor),
  refunded,
  continuity,
}
```

- `lower_bound > deadline`: cả transaction phải bắt đầu sau hạn theo mốc interval.
- `total_in < goal`: nếu đạt mục tiêu, contributor không được reclaim.
- `amount > 0`: entry bị rút phải chứa số tiền dương.
- `donor` phải ký.
- `refunded`: phải có output tới payment credential của donor với ADA ít nhất bằng amount.
- `continuity`: nếu còn donor thì giữ campaign với ADA giảm đúng amount; nếu không còn donor thì burn token và đóng state.

Phần `continuity` có thể đọc như sau:

```aiken
when script_outputs is {
  [] -> minted_identity == -1

  [out] -> {
    let datum_out = output_datum(out)
    and {
      out.address == script_address,
      quantity_of(out.value, policy_id, identity) == 1,
      minted_identity == 0,
      lovelace_of(out.value) == lovelace_in - amount,
      datum_out.beneficiary == datum_in.beneficiary,
      datum_out.goal == datum_in.goal,
      datum_out.deadline == datum_in.deadline,
    }
  }

  _ -> False
}
```

`[]` nghĩa là donor cuối cùng: không có script output; identity bị burn. `[out]` nghĩa là còn một continuing output: giữ nguyên các tham số campaign và identity, trừ ADA script giảm amount reclaim. Nhiều script output là không hợp lệ vì state tiếp theo sẽ không còn duy nhất.

Validator kiểm tra refund có ít nhất `amount`; builder hiện tạo output trả đúng amount. Validator so payment credential với donor key hash, còn UI/builder gửi tới địa chỉ đang kết nối.

Khi reclaim contributor cuối cùng, validator không tạo continuing script output. Builder vẫn tạo output refund rõ ràng bằng contribution, đặt `changeAddress` là ví contributor và để transaction builder cân bằng phần ADA còn lại. Do đó deposit còn trong campaign UTxO thường được trả về dưới dạng change cho contributor cuối cùng, sau khi trừ phí. Điều kiện “ai nhận phần change” đến từ builder/transaction, không phải một điều kiện payout deposit riêng trong nhánh validator.

## 6. Withdraw: chỉ beneficiary kết thúc campaign thành công

Nhánh `Withdraw` lấy beneficiary từ datum, xác định payment key hash rồi xác nhận output payout:

```aiken
expect Some(beneficiary_pkh) = payment_pkh(datum_in.beneficiary)
expect [payout] =
  list.filter(outputs, fn(o) { o.address == datum_in.beneficiary })

and {
  total_in >= datum_in.goal,
  list.has(extra_signatories, beneficiary_pkh),
  list.is_empty(script_outputs),
  lovelace_of(payout.value) >= lovelace_in,
  minted_identity == -1,
}
```

Đọc tuần tự:

1. Beneficiary phải là địa chỉ public-key.
2. Phải có đúng một output tới địa chỉ beneficiary.
3. Tổng contributions phải đạt goal.
4. Beneficiary phải ký transaction.
5. Không được tạo continuing script output cho campaign này.
6. Payout phải nhận ít nhất lượng ADA khóa trong campaign input.
7. Identity token phải bị burn.

Ở nhánh này validator không kiểm tra deadline. Nếu campaign đạt goal, beneficiary có thể withdraw ngay hoặc sau deadline. Builder cũng không đặt validity interval cho withdraw.

## 7. Validity range: hợp đồng không tin đồng hồ của trình duyệt

| Action | Biên thời gian phải có | Điều kiện |
|---|---|---|
| `Create` | Upper bound hữu hạn | `upper_bound <= deadline` |
| `Donate` | Upper bound hữu hạn | `upper_bound <= deadline` |
| `Reclaim` | Lower bound hữu hạn | `lower_bound > deadline` |
| `Withdraw` | Không yêu cầu interval trong validator | Goal đạt và beneficiary ký |

`Date.now()` ở trình duyệt có thể giúp UI quyết định có nên hiện nút, nhưng người dùng có thể thay frontend hoặc đồng hồ máy. Validator chỉ tin validity range trong transaction đã được ledger kiểm tra. Builder quy đổi POSIX milliseconds sang slot theo Preprod; validator so sánh range đã được đưa vào transaction.

## 8. Thư viện `logical-mechanism/Assist`

### 8.1. Assist giải quyết vấn đề gì?

`logical-mechanism/Assist` là thư viện mã nguồn mở dành cho Aiken, bổ sung các hàm chuyên biệt bên cạnh những module chuẩn. Các hàm được tổ chức thành module nhỏ để lập trình viên có thể tái sử dụng thao tác phổ biến khi viết validator: tìm input/output, kiểm tra signer, đối chiếu `Value`, xác nhận payout, làm việc với datum và một số kiểu dữ liệu Cardano.

Trong validator, những thao tác đó thường xuất hiện lặp đi lặp lại. Chẳng hạn, một giao dịch cần tìm input theo `OutputReference`, xác nhận output trả tiền cho đúng địa chỉ, hoặc kiểm tra output có chứa đủ một nhóm asset. Helper đóng gói thao tác tổng quát để code nghiệp vụ tập trung hơn vào câu hỏi: *điều kiện nào phải luôn đúng để state transition được chấp nhận?*

Assist không tự tạo hay gửi transaction. Đây là thư viện Aiken; các hàm được gọi sẽ được biên dịch cùng validator và chạy trong quá trình ledger đánh giá script. Vì thế, helper không thay validator, cũng không thay thế việc thiết kế invariant, viết test và xem xét chi phí thực thi.

### 8.2. Khai báo package, import module và chọn phiên bản

Dự án ghim phiên bản `v0.5.1` trong `onchain/aiken.toml` và `onchain/aiken.lock`:

```toml
[[dependencies]]
name = "logical-mechanism/assist"
version = "v0.5.1"
source = "github"
```

Ba khái niệm cần phân biệt:

1. **Dependency** khai báo package và phiên bản mà project phụ thuộc.
2. **Lock file** ghi phiên bản cụ thể được resolve để các lần build dùng cùng nguồn thư viện.
3. **`use` trong file `.ak`** import module hoặc hàm cụ thể vào mã nguồn.

Ví dụ cài package cho một project mới và kiểm tra API:

```bash
aiken packages add logical-mechanism/assist --version v0.5.1
aiken check
```

Phiên bản `v0.5.1` thuộc nhánh hỗ trợ Plutus V3 và tương thích với Aiken `v1.1.4` trở lên. Cần tra tài liệu đúng phiên bản vì module, hàm và kiểu dữ liệu có thể thay đổi. Lệnh `aiken docs` có thể tạo tài liệu API cục bộ từ package đã cài; `aiken check` giúp xác nhận import, kiểu dữ liệu và test của project.

### 8.3. Bản đồ module

Các nhóm module trong Assist được chia theo loại dữ liệu và nhiệm vụ:

| Nhóm | Một số module | Dùng để làm gì? |
|---|---|---|
| `cardano/` | `addresses`, `datum`, `minting`, `tx`, `value` | Thao tác với địa chỉ, datum, transaction, mint field và giá trị tài sản |
| `validation/` | `count`, `find`, `payout` | Đếm hoặc tìm dữ liệu trong transaction và kiểm tra khoản chi |
| `types/` | `cip68`, `moment`, `registry`, `token`, `wallet` | Các kiểu dữ liệu, cấu trúc metadata và tiện ích theo domain |
| `maths/` | `boolean`, `circuits`, `constants`, `routines` | Phép toán và biểu thức logic có thể tái sử dụng |

Không cần import cả thư viện. Chỉ import module liên quan giúp người đọc nhìn thấy nguồn của helper và giới hạn phạm vi phụ thuộc trong code:

```aiken
use cardano/value
use validation/payout
```

Với cách import này, `value.contains(...)` là helper trong module thao tác `Value`, còn `payout.at_least(...)` thuộc nhóm xác thực payout. Khi đọc code của người khác, hãy lần theo tên module trước để biết hàm làm việc trên kiểu dữ liệu nào; sau đó xem chữ ký và phần mô tả của hàm trong tài liệu đúng phiên bản.

### 8.4. So sánh `Value` và xác nhận payout

`Value` trên Cardano có thể gồm lovelace và nhiều native asset. So sánh hai `Value` không chỉ là so tổng số lượng token; cần kiểm tra từng policy ID, asset name và quantity cần thiết.

`value.contains(total, target)` trả về `True` khi `total` chứa ít nhất lượng của từng asset trong `target`. Ví dụ, một validator có thể xác nhận continuation output giữ đủ một token bắt buộc:

```aiken
use cardano/assets.{Value}
use cardano/value

fn keeps_required_assets(actual: Value, required: Value) -> Bool {
  value.contains(actual, required)
}
```

Helper này kiểm tra quan hệ “chứa ít nhất”, không đòi hai `Value` bằng nhau. Nếu cần kiểm tra chính xác toàn bộ value, hãy dùng phép so sánh phù hợp với requirement thay vì diễn giải `contains` thành equality.

Nhóm `validation/payout` có hai dạng kiểm tra hữu ích:

```aiken
use cardano/address.{Address}
use cardano/assets.{Value}
use cardano/transaction.{Output}
use validation/payout

fn recipient_gets_minimum(
  recipient: Address,
  required: Value,
  outputs: List<Output>,
) -> Bool {
  payout.at_least(recipient, required, outputs)
}
```

`payout.at_least` tìm **một output** đúng địa chỉ và chứa ít nhất `required`. Nó không cộng gộp nhiều output cùng địa chỉ. Ví dụ, nếu cần payout 10 ADA, hai output mỗi output 5 ADA không thỏa một lần gọi helper này. `payout.exact` cũng tìm một output, nhưng đòi cả address lẫn `Value` bằng chính xác giá trị truyền vào. Hai hàm trả Boolean; việc không tìm thấy payout không tự tạo output thay thế.

Trước khi chọn helper, hãy trả lời: giao thức yêu cầu “ít nhất” hay “đúng bằng”? Có chấp nhận nhiều output không? Asset cần kiểm tra là một output hay tổng các output? Đây là những quyết định nghiệp vụ, không thể suy ra chỉ từ tên hàm.

### 8.5. Signer, multisig và tìm input/output

Module `cardano/tx` có các hàm kiểm tra chữ ký. Ví dụ `verify_multisig(signatories, owners, threshold)` đếm số phần tử trong `owners` xuất hiện trong danh sách signer rồi so với ngưỡng:

```aiken
use aiken/crypto.{VerificationKeyHash}
use cardano/tx

fn enough_owners_signed(
  signatories: List<VerificationKeyHash>,
  owners: List<VerificationKeyHash>,
  threshold: Int,
) -> Bool {
  tx.verify_multisig(signatories, owners, threshold)
}
```

Hàm này kiểm tra số chữ ký đạt ngưỡng; nó không xác thực toàn bộ cấu hình multisig thay cho ứng dụng. Khi dùng, cần bảo đảm danh sách `owners` không có phần tử trùng, `threshold` dương và không lớn hơn số owner hợp lệ. Nếu owner bị lặp, một helper đếm từng phần tử trong list có thể làm kết quả khác với ý nghĩa “số người độc lập đã ký”.

Module `validation/find` hỗ trợ tra cứu dữ liệu, ví dụ:

```aiken
use cardano/transaction.{Input, OutputReference, Transaction}
use validation/find

fn find_seed_input(
  transaction: Transaction,
  seed: OutputReference,
) -> Input {
  find.input_by_ref(transaction.inputs, seed)
}
```

`input_by_ref` trả về input khớp reference; nếu không tìm thấy, hàm thất bại thay vì trả một giá trị mặc định. Một số helper `find` khác trả phần tử đầu tiên khớp address hoặc điều kiện value. Vì vậy, nếu invariant yêu cầu **đúng một** output, tìm thấy “một output đầu tiên” chưa đủ: cần kiểm tra thêm số lượng phần tử phù hợp, như cách dùng `expect [output]` hoặc đếm list trong Aiken.

### 8.6. Liên hệ các helper với một giao dịch Crowdfund

Có thể dùng các nhóm hàm trên để phân tích những câu hỏi transaction thường gặp trong một ứng dụng gây quỹ:

| Câu hỏi cần xác minh | Nhóm helper có thể tham khảo | Điều kiện vẫn cần xác định |
|---|---|---|
| Seed có thực sự bị tiêu không? | `validation/find` hoặc `cardano/tx` | Reference nào được chấp nhận và khi nào thiếu input phải làm script fail |
| Output có chứa đủ asset/payout không? | `cardano/value`, `validation/payout` | Kiểm tra một output hay cộng tổng; địa chỉ nào được xem là người nhận |
| Có đủ signer theo ngưỡng không? | `cardano/tx` | Danh sách owner hợp lệ, uniqueness và quy tắc threshold |
| Có tiếp tục đúng state campaign không? | Kết hợp helper dữ liệu với predicate riêng | Beneficiary, goal, deadline và contribution nào phải bất biến |

Assist cung cấp thao tác tổng quát, nhưng không biết ý nghĩa của `Donate`, `Reclaim` hay `Withdraw` nếu ứng dụng không định nghĩa. Chẳng hạn, kiểm tra output có đủ ADA cho payout chưa chứng minh contributor bị xóa đúng khỏi datum; kiểm tra signer đạt threshold cũng chưa chứng minh người ký có quyền cho action cụ thể. Validator cần ghép các predicate phù hợp để chứng minh toàn bộ state transition.

### 8.7. Ví dụ cụ thể với transaction Crowdfund

Các ví dụ dưới đây dùng một campaign minh họa: Alice là beneficiary, campaign UTxO có 125 ADA, token thưởng có policy `policy_id` và asset name `asset_name`. Đây là các pattern để hiểu API Assist; mỗi hợp đồng cần chọn helper và điều kiện theo đúng luật nghiệp vụ của mình.

#### Ví dụ 1: xác nhận beneficiary nhận đủ ADA

Khi campaign thành công, yêu cầu đặt ra là có một output trả ít nhất 125 ADA tới đúng địa chỉ Alice:

```aiken
let required_payout = assets.from_lovelace(125_000_000)
let paid =
  payout.at_least(
    alice_address,
    required_payout,
    transaction.outputs,
  )
```

`paid` là `True` nếu có **một output** thỏa cả hai điều kiện: địa chỉ bằng `alice_address` và lovelace trong output không dưới `125_000_000`. Ví dụ:

| Outputs liên quan | Kết quả | Lý do |
|---|---:|---|
| Alice nhận 125 ADA trong một output | `True` | Đúng địa chỉ và đủ ngưỡng |
| Alice nhận 130 ADA trong một output | `True` | Hàm kiểm tra “ít nhất”, không yêu cầu bằng đúng |
| Alice nhận 60 ADA và 65 ADA trong hai output | `False` | Hàm không cộng gộp nhiều output |
| Bob nhận 130 ADA | `False` | Đủ tiền nhưng sai địa chỉ |

Nếu quy tắc yêu cầu payout đúng bằng một `Value` cụ thể, có thể xem `payout.exact`. Nếu muốn cộng các output trước khi so sánh, cần viết phép tổng hợp phù hợp rồi kiểm tra; không thể kỳ vọng `payout.at_least` tự làm việc đó.

#### Ví dụ 2: kiểm tra một `Value` có giữ đủ nhiều loại tài sản

Giả sử continuing output phải giữ ít nhất 8 ADA và 4 token. Giá trị thực tế có 10 ADA và 5 token:

```aiken
let required =
  assets.from_lovelace(8_000_000)
    |> assets.merge(assets.from_asset(policy_id, asset_name, 4))

let actual =
  assets.from_lovelace(10_000_000)
    |> assets.merge(assets.from_asset(policy_id, asset_name, 5))

let has_required_value = value.contains(actual, required)
```

Ở ví dụ này, `has_required_value` là `True`: từng thành phần trong `required` đều hiện diện với quantity đủ lớn trong `actual`. Nếu `actual` chỉ có 3 token dù vẫn có 10 ADA, kết quả là `False`. Helper kiểm tra theo từng asset unit, không so sánh tổng quy đổi ra ADA và không coi hai token khác policy/name là cùng một tài sản.

#### Ví dụ 3: kiểm tra multisig M-of-N

Một treasury có ba owner là Alice, Bob và Carol, đặt ngưỡng `2`. Nếu transaction có chữ ký Alice và Carol, hai owner trong danh sách đã ký nên predicate trả `True`:

```aiken
let owners = [alice_pkh, bob_pkh, carol_pkh]
let signed_by = transaction.extra_signatories
let enough_signatures =
  tx.verify_multisig(signed_by, owners, 2)
```

Nếu chỉ Alice ký, kết quả là `False`; Bob ký nhưng không nằm trong `owners` cũng không làm tăng số owner đã ký. Hàm chỉ so signer list với owner list và đếm phần tử khớp. Hợp đồng vẫn phải kiểm tra cấu hình trước đó: owner không trùng, ngưỡng lớn hơn `0`, và ngưỡng không vượt số owner hợp lệ. Nếu không, danh sách có duplicate hoặc ngưỡng không hợp lý có thể làm kết quả khác ý nghĩa “M trong N người”.

#### Ví dụ 4: tìm seed input bằng `OutputReference`

Khi Create dùng một UTxO làm seed, transaction phải thực sự tiêu đúng reference đó. Với `seed_ref` là `T#0`, helper tìm input có transaction ID `T` và output index `0`:

```aiken
let seed_input =
  find.input_by_ref(transaction.inputs, seed_ref)
```

Nếu `T#0` có trong `transaction.inputs`, hàm trả về `Input` để validator có thể tiếp tục kiểm tra output hoặc value của input ấy. Nếu không tìm thấy, helper thất bại thay vì trả một input giả. Đây là khác biệt quan trọng so với hàm trả `Option`: dùng `find.input_by_ref` có nghĩa “không thấy input thì transaction này không hợp lệ” trong luồng gọi đó.

### 8.8. Cách đánh giá và kiểm thử helper

Khi cân nhắc một helper, đọc chữ ký hàm và xác định ít nhất bốn điểm:

1. **Đầu vào:** hàm nhận một `Output`, danh sách output, `Value` hay `Transaction`?
2. **Phạm vi tìm kiếm:** trả phần tử đầu tiên, kiểm tra toàn danh sách hay cộng gộp?
3. **Điều kiện so sánh:** chính xác bằng, lớn hơn/bằng hay chỉ tồn tại?
4. **Khi thiếu dữ liệu:** trả `False`, `Option`, hay thất bại bằng `fail`?

Sau đó viết test dương cho transaction đúng và test âm cho từng trường hợp biên có ý nghĩa: thiếu signer, sai address, thiếu asset, quantity chưa đủ, input không tồn tại hoặc danh sách có duplicate. Helper giúp giảm code lặp nhưng không tự chứng minh cách ghép helper thành quy tắc nghiệp vụ là chính xác. Vì hàm chạy on-chain, cần xét thêm chi phí execution và tránh quét list lớn nhiều lần nếu có thể.

Tham khảo [mã nguồn Assist v0.5.1](https://github.com/logical-mechanism/assist/tree/v0.5.1) và [tài liệu API](https://www.logicalmechanism.io/docs/index.html) để xem chữ ký hàm, mô tả và test của từng module.

## 9. Các invariant và giới hạn implementation hiện tại

### Những gì validator bảo đảm

- Chỉ beneficiary ký tạo campaign.
- Seed phải bị tiêu và token name gắn với seed.
- Goal dương; datum khởi tạo chưa có contributor.
- Donate phải tăng ADA và cập nhật đúng một contributor đã ký.
- Các tham số beneficiary/goal/deadline không đổi qua Donate/Reclaim.
- Reclaim phải sau deadline, campaign chưa đạt goal, donor ký và entry bị xóa đúng một lần.
- Withdraw cần đạt goal, beneficiary ký, payout đủ ADA và burn identity token.
- Chỉ có một campaign input tương ứng policy trong một spend validation.

### Điều builder hiện kiểm tra nhưng validator Donate chưa kiểm tra

Trong TypeScript `donate()`, builder từ chối nếu `totalContributions >= goal`. Nhánh Aiken `Donate` hiện không kiểm tra điều kiện này; nó kiểm tra deadline, delta dương, signer, datum bất biến và thay đổi contribution. Vì vậy, client chuẩn chỉ tạo donate trước khi goal đạt, nhưng validator chưa tự ngăn một client khác tiếp tục donate sau khi goal đạt hoặc khiến tổng vượt goal.

Phân biệt hai tầng này là bài học quan trọng:

```text
Frontend/builder check = phản hồi sớm, tiện cho UX
Validator check        = điều kiện thực thi bởi chain
```

Nếu một luật là điều kiện bắt buộc về tài sản, hãy đánh giá xem nó cần nằm ở validator hay không; không nên mặc định kiểm tra UI đã đủ.

## 10. Đọc test Aiken

Test nằm trong [validators/tests/crowdfund.ak](../onchain/validators/tests/crowdfund.ak). Một test hợp lệ dựng transaction rồi gọi validator:

```aiken
test donate_adds_new_donor_and_preserves_campaign() {
  let beneficiary = mock_pub_key_address(1, None)
  let donor = mock_pub_key_hash(2)
  let datum_in = campaign_datum(beneficiary, [])
  let datum_out = campaign_datum(
    beneficiary,
    [Pair(donor, 25_000_000)],
  )

  let transaction = mocktail_tx()
    |> tx_out(
        True,
        campaign_script_address(),
        campaign_value(125_000_000, 1),
      )
    |> tx_out_inline_datum(True, datum_out)
    |> required_signer_hash(True, donor)
    |> complete()
    |> with_campaign_input(datum_in, 100_000_000)
  let transaction = Transaction {
    ..transaction,
    validity_range: interval.between(10, 50),
  }

  run_spend(datum_in, Donate, transaction)
}
```

Các hàm `campaign_datum`, `campaign_script_address`, `campaign_value`, `mocktail_tx` và `with_campaign_input` là fixture được khai báo ở đầu file test. Ý nghĩa fixture:

- Script input có 100 ADA.
- Script output có 125 ADA.
- Delta là 25 ADA.
- Datum mới ghi donor góp 25 ADA.
- Donor có trong signer list.
- Thời gian test được đặt trước deadline ở phần transaction đầy đủ.

Một test âm thường phủ định kết quả mong đợi:

```aiken
test donate_rejects_unsigned_donor() {
  let beneficiary = mock_pub_key_address(1, None)
  let donor = mock_pub_key_hash(2)
  let datum_in = campaign_datum(beneficiary, [])
  let datum_out = campaign_datum(
    beneficiary,
    [Pair(donor, 25_000_000)],
  )

  let transaction = mocktail_tx()
    |> tx_out(
        True,
        campaign_script_address(),
        campaign_value(125_000_000, 1),
      )
    |> tx_out_inline_datum(True, datum_out)
    |> complete()
    |> with_campaign_input(datum_in, 100_000_000)
  let transaction = Transaction {
    ..transaction,
    validity_range: interval.between(10, 50),
  }

  !run_spend(datum_in, Donate, transaction)
}
```

Dấu `!` nói rằng validator phải trả `False`; nếu transaction này được chấp nhận, test thất bại.

Các nhóm test hiện có trong file:

- Create: token name, số lượng, seed, chữ ký beneficiary, goal/deadline.
- Donate: contributor mới, cộng dồn contributor cũ, signer, delta, deadline, nhiều campaign input.
- Reclaim: hoàn tiền, giữ continuing state, burn token khi donor cuối cùng, deadline, chữ ký.
- Withdraw: goal, beneficiary signer, payout đủ tiền, script output và token burn.

Chạy:

```bash
cd onchain
aiken check
```

## 11. Checklist phân tích một transaction

Khi đọc action bất kỳ, điền bảng sau trước khi đọc hết code:

| Câu hỏi | Donate | Reclaim | Withdraw |
|---|---|---|---|
| Input campaign UTxO? | Có | Có | Có |
| Ai ký? | Contributor | Contributor bị xóa | Beneficiary |
| Có continuing output? | Bắt buộc một | Nếu còn donor thì một | Không |
| Datum thay đổi? | Tăng/thêm một entry | Xóa một entry | Không cần datum mới |
| ADA script thay đổi? | Tăng đúng delta | Giảm đúng amount nếu tiếp tục | Toàn bộ ADA được payout |
| Identity token? | Giữ một | Giữ, hoặc burn nếu donor cuối | Burn |
| Điều kiện thời gian? | Upper bound trước deadline | Lower bound sau deadline | Không kiểm tra deadline |

## 11.1. Giải thích code Aiken từng đoạn

### Đầu mint/spend: destructure transaction context

Hai entry point nhận `Transaction` thay vì chỉ nhận tên action. Trong body, code thường đọc:

```aiken
let Transaction {
  inputs,
  outputs,
  extra_signatories,
  mint,
  validity_range,
  ..
} = transaction
```

- `inputs` là seed hoặc campaign UTxO transaction đang tiêu.
- `outputs` là campaign continuation, refund, payout hoặc output balancing.
- `mint` là lượng identity token được mint hoặc burn.
- `extra_signatories` là payment key hash đã ký.
- `validity_range` là interval mà ledger đánh giá để áp dụng điều kiện thời gian.

Khi đọc một predicate, hãy tự hỏi: giá trị đang lấy ở đâu, và predicate ấy đang chứng minh điều gì.

### Helper `output_datum`: không tin datum do builder khai báo

```aiken
expect InlineDatum(raw) = out.datum
expect datum: Datum = raw
```

Hai `expect` thực hiện hai việc khác nhau:

1. Đầu tiên buộc datum của output là inline; datum hash hoặc datum dạng khác không bị đoạn code này chấp nhận.
2. Thứ hai buộc dữ liệu giải mã thành đúng kiểu `Datum` gồm contributions, beneficiary, goal và deadline.

Nếu một builder tự tạo object nhìn giống datum nhưng encode sai field thứ tự hoặc sai kiểu, helper sẽ fail thay vì dùng giá trị mặc định.

### Mint `Create`: chứng minh seed, output và identity cùng transaction

Nhánh `Create(seed)` tìm seed input:

```aiken
expect Some(_) = find_input(inputs, seed)
```

Không đủ để frontend nói “wallet đang có seed UTxO”; transaction phải thật sự tiêu đúng output reference trong redeemer.

Sau đó code yêu cầu upper bound finite:

```aiken
expect Finite(upper_bound) = validity_range.upper_bound.bound_type
```

Upper bound bị so với deadline. Điều này không chứng minh đồng hồ máy người dùng; nó chứng minh transaction đã tuyên bố giới hạn thời gian mà campaign datum chấp nhận.

Cuối cùng code lọc đúng một campaign output tại script address:

```aiken
expect [out] =
  list.filter(
    outputs,
    fn(o) { o.address.payment_credential == Script(policy_id) },
  )
```

Output này sau đó được đọc datum; datum phải có contributions rỗng, goal dương, beneficiary ký và deadline không muộn hơn transaction interval.

Asset name phải khớp với hàm `campaign_id(seed)`, quantity mint bằng `1`, và cùng identity quantity `1` phải nằm trong campaign output.

### Spend `Donate`: so state cũ, state mới và khoản ADA tăng

Phần quan trọng nhất là delta lovelace:

```aiken
let delta = lovelace_of(out.value) - lovelace_in
```

Delta không lấy từ một field `donation_amount` do người dùng nhập. Nó được suy ra trực tiếp từ hai value: UTxO campaign trước và campaign output sau.

Validator sau đó yêu cầu:

- `upper_bound <= deadline`;
- `delta > 0`;
- output tiếp diễn nằm đúng script address;
- identity token quantity vẫn bằng `1`;
- mint field không mint/burn identity;
- beneficiary, goal và deadline giữ nguyên;
- `check_donate` xác nhận đúng một contribution thay đổi theo cùng delta.

Nếu chỉ có một trong ba nhóm sai, một user action có thể được builder chuẩn bị nhưng transaction vẫn bị reject:

```text
Thời gian sai        → upper bound kiểm tra fail
Quản lý state sai    → continuation/identity/datum kiểm tra fail
Contribution sai     → check_donate kiểm tra fail
```

### Helper `check_donate`: đối chiếu từng entry

Đầu tiên helper so hai danh sách từ đầu. Nếu hai cặp giống nhau, nó đệ quy và tiếp tục qua phần sau:

```aiken
if old_head == new_head {
  check_donate(old_rest, new_rest, old_all, delta, signers)
}
```

Khi gặp cặp đầu tiên khác nhau, helper buộc key không đổi và quantity mới trừ quantity cũ bằng đúng delta:

```aiken
old_key == new_key
new_value - old_value == delta
list.has(signers, new_key)
```

Phần sau `old_rest == new_rest` ngăn cùng một transaction sửa đồng thời hai contributor khác nhau.

Trường hợp contributor mới được xử lý riêng: danh sách cũ đã hết, danh sách mới còn đúng một cặp, value bằng delta, key chưa có trong danh sách cũ và signer chứa key đó.

### Spend `Reclaim`: contribution bị xóa và output refund

Trước hết helper `find_removed(old, new)` phải trả đúng một entry bị xóa:

- danh sách mới không thể chứa thêm entry mới;
- thứ tự của các entry còn lại phải giữ nguyên;
- không được xóa đồng thời nhiều contributor.

Sau đó branch kiểm tra:

```aiken
lower_bound > datum_in.deadline
total_in < datum_in.goal
amount > 0
list.has(extra_signatories, donor)
```

Nội dung `refund` bảo đảm có payout cho payment credential của donor ít nhất bằng `amount`. Phần `continuity` quyết định state sau:

- Không có script output: donor cuối, identity token quantity phải là `-1`.
- Một script output: identity giữ `1`, lovelace giảm đúng amount, beneficiary/goal/deadline giữ nguyên.

Refund và campaign balance là hai điều kiện cần đọc riêng. Việc transaction balancing có thể tạo change không thay thế yêu cầu refund tối thiểu được validator xác nhận.

### Spend `Withdraw`: payout và burn identity

Nhánh Withdraw lấy beneficiary payment key hash từ datum, tìm output payout tới beneficiary rồi kiểm tra:

```aiken
total_in >= datum_in.goal
list.has(extra_signatories, beneficiary_pkh)
list.is_empty(script_outputs)
lovelace_of(payout.value) >= lovelace_in
minted_identity == -1
```

Không có datum mới vì campaign được đóng. Payout phải nhận toàn bộ lovelace từ campaign input, và transaction phải burn identity token thay vì tạo continuation.

## Thực hành nhanh trong lúc đọc bài

1. Chạy `aiken check` và đọc tên từng test trước khi xem thân test.
2. Sửa tạm test donate để datum tăng 20 ADA nhưng script chỉ tăng 19 ADA. Dự đoán test sẽ fail ở điều kiện nào.
3. Tạo test reclaim có hai entry bị xóa cùng lúc. Xác định helper nào sẽ từ chối.
4. Tạo test withdraw đúng goal nhưng không có beneficiary signature.
5. Đề xuất cách bổ sung kiểm tra goal trong Donate, rồi viết test cho donate hợp lệ, donate khiến tổng vượt goal và donate sau khi đã đạt goal.

## Tóm tắt

Validator không tin tên action trong UI hay lời khai từ builder. Nó đọc transaction context và xác nhận quan hệ giữa input, output, datum, token, chữ ký và validity range. Điểm cốt lõi của Crowdfund là mỗi state transition phải bảo toàn các invariant: contribution phải khớp với ADA, contributor/beneficiary đúng người ký, và campaign chỉ đóng qua nhánh được phép.

## 14. Bài tập cuối bài

Hoàn thành các bài tập sau:

1. Chọn `Create`, `Donate`, `Reclaim` hoặc `Withdraw`; lập bảng dữ liệu transaction được kiểm tra, predicate tương ứng và hậu quả khi vi phạm.
2. Chạy `aiken check`, chọn một test hợp lệ và một negative test, giải thích handler được gọi và invariant được test bảo vệ.
3. Vẽ state trước/sau của action đã chọn, ghi rõ campaign input, output/continuation, ADA, identity token, datum và signer.
4. Nâng cấp hợp đồng `crowdfund` và viết unit test cho ba cải tiến sau:
   - **4a. Giới hạn mức đóng góp tối thiểu:** Hiện tại `Donate` chỉ kiểm tra `delta > 0`, dễ bị spam các khoản góp cực nhỏ (dust attack) làm phình kích thước Datum. Hãy bổ sung ngưỡng đóng góp tối thiểu (ví dụ `2 ADA`) vào nhánh `Donate`.
   - **4b. Thêm hành động `Cancel`:** Nếu chiến dịch chưa có ai đóng góp (`contributions` rỗng), hiện không thể `Withdraw` cũng không thể `Reclaim`, khiến UTxO bị khóa vĩnh viễn. Hãy thêm redeemer `Cancel` cho phép beneficiary hủy chiến dịch rỗng và burn identity token (bất cứ lúc nào).
   - **4c. Thu phí nền tảng (Platform Fee) khi `Withdraw`:** Bổ sung cơ chế thu phí nền tảng (ví dụ `2%` tổng đóng góp) chuyển về địa chỉ ví nền tảng khi beneficiary rút quỹ thành công.
