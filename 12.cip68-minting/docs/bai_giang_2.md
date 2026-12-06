# Bài 2: On-chain code và cơ chế minting NFT

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Đọc cấu trúc validator Plutus V3 có cả handler `mint` và `spend`.
2. Theo dõi cách policy ID được dùng để định danh store address và bộ token.
3. Giải thích các helper `user_name_of`, `paid_platform_fee`, `author_of`, `split_pair`.
4. Liệt kê điều kiện của `Mint`, `Burn`, `Update` và `Remove`.
5. Hiểu cách `expect` làm transaction thất bại khi dữ liệu không đúng dạng mong đợi.
6. Dùng test Aiken để phân biệt happy path với negative path.
7. Phân biệt invariant on-chain với các bước tiện ích chỉ tồn tại ở frontend/builder.

Video đi kèm: [Building with Aiken - Bài 12.2: On-chain Code & Cơ chế Minting NFT](https://www.youtube.com/watch?v=xVhcwzNar0Y&t=35s).

## 1. Validator có hai mục đích

Trong [`contract.ak`](../onchain/validators/contract.ak), cùng một validator `cip68_store` có hai handler:

```aiken
validator cip68_store(
  platform_fee: Int,
  issuer: VerificationKeyHash,
  platform_address: Address,
) {
  mint(redeemer: MintRedeemer, policy_id: PolicyId, transaction: Transaction) {
    // kiểm tra mint/burn token theo policy_id
  }

  spend(
    datum: Option<CIP68>,
    redeemer: StoreRedeemer,
    output_reference: OutputReference,
    transaction: Transaction,
  ) {
    // kiểm tra update/remove store UTxO
  }
}
```

- `mint` được gọi khi transaction thay đổi lượng token thuộc policy này.
- `spend` được gọi khi transaction tiêu một UTxO tại store script.

Một giao dịch Burn hợp lệ cần phối hợp cả hai: mint handler xác nhận hai token được burn, còn spend handler xác nhận store UTxO bị remove bởi author và đã trả phí.

Ba tham số validator có ý nghĩa:

| Tham số | Dùng để |
|---|---|
| `platform_fee` | Mức fee tối thiểu của mỗi action yêu cầu fee |
| `issuer` | Xác minh chữ ký issuer lúc Mint và author của datum ban đầu |
| `platform_address` | Xác minh người nhận platform fee |

## 2. Bốn helper làm rõ invariant

### 2.1. Suy ra user token từ reference name

```aiken
fn user_name_of(reference_name: AssetName) -> AssetName {
  bytearray.concat(cip68.prefix_222, bytearray.drop(reference_name, 4))
}
```

Hàm giữ nguyên phần hậu tố sau 4 byte prefix của reference name rồi ghép prefix user token. Nó thao tác trên byte array; con số `4` ở đây không phải “bỏ 4 ký tự Unicode”. Nhờ vậy validator xác định user token nào đi cùng reference token mà không dựa vào tên gần giống.

### 2.2. Kiểm tra platform fee

```aiken
fn paid_platform_fee(
  outputs: List<Output>,
  fee: Int,
  platform_address: Address,
) -> Bool {
  list.any(
    outputs,
    fn(o) { o.address == platform_address && lovelace_of(o.value) >= fee },
  )
}
```

Fee hợp lệ nếu có **ít nhất một output** đến đúng platform address và lượng lovelace của output đó không nhỏ hơn fee. Helper không cộng dồn nhiều output nhỏ; một giao dịch cần thỏa đúng predicate đang viết.

### 2.3. Lấy author từ inline datum

```aiken
fn author_of(output: Output) -> VerificationKeyHash {
  expect InlineDatum(data) = output.datum
  expect metadatum: CIP68 = data
  expect author: VerificationKeyHash = cip68.get(metadatum, author_key)
  author
}
```

Ba `expect` khẳng định lần lượt: datum phải là inline datum, phải giải mã đúng kiểu CIP68, và map phải có `author` đúng kiểu hash. Nếu một bước không khớp thì evaluation thất bại thay vì mặc định author rỗng.

### 2.4. Chuẩn hóa thứ tự cặp

```aiken
fn split_pair(
  a: Pair<AssetName, Int>,
  b: Pair<AssetName, Int>,
) -> (Pair<AssetName, Int>, Pair<AssetName, Int>) {
  if bytearray.starts_with(a.1st, cip68.prefix_100) {
    (a, b)
  } else {
    (b, a)
  }
}
```

Thứ tự các token trong dictionary mint không được dùng làm giả định. `split_pair` đặt token reference ở trước, user token ở sau; sau đó `names_valid` kiểm tra prefix và quan hệ hậu tố.

## 3. Mint: chỉ chấp nhận đúng một cặp

Mint handler bắt đầu bằng việc lấy các asset được mint dưới `policy_id` hiện tại:

```aiken
let own_tokens = mint |> tokens(policy_id) |> dict.to_pairs
expect [first, second] = own_tokens
let (ref_pair, user_pair) = split_pair(first, second)
let Pair(ref_name, ref_qty) = ref_pair
let Pair(user_name, user_qty) = user_pair
let store_address = address.from_script(policy_id)
```

`expect [first, second]` quan trọng: transaction phải tạo đúng hai asset name dưới policy hiện tại, không được lén mint thêm asset thứ ba trong cùng policy. Sau đó validator xác nhận:

```aiken
let names_valid =
  and {
    bytearray.starts_with(ref_name, cip68.prefix_100),
    bytearray.starts_with(user_name, cip68.prefix_222),
    user_name == user_name_of(ref_name),
  }
```

Trong nhánh `Mint`, validator tìm store output mang đúng reference token:

```aiken
Mint -> {
  expect Some(store_output) =
    list.find(
      outputs,
      fn(o) {
        o.address == store_address && quantity_of(
          o.value,
          policy_id,
          ref_name,
        ) == 1
      },
    )
  and {
    names_valid,
    ref_qty == 1,
    user_qty == 1,
    tx.verify_signature(extra_signatories, issuer),
    author_of(store_output) == issuer,
    paid_platform_fee(outputs, platform_fee, platform_address),
  }
}
```

Điều kiện có thể đọc thành checklist:

1. Có đúng một reference và một user asset dưới policy đang xét.
2. Reference có prefix CIP-68 `100`, user có prefix `222`.
3. Phần tên phía sau prefix khớp nhau.
4. Mint đúng quantity `1` cho mỗi token.
5. Có store output tại địa chỉ suy ra từ policy ID, chứa reference token quantity `1`.
6. Issuer parameter đã ký transaction.
7. Datum store ghi đúng issuer làm author.
8. Có output trả platform fee hợp lệ.

`expect Some(store_output)` cũng là một điều kiện bắt buộc, không chỉ là thao tác tìm kiếm. Nếu output không tồn tại hoặc không khớp, nhánh Mint không thể tiếp tục thành công.

## 4. Burn: kiểm tra cặp và store input

Nhánh minting policy `Burn` yêu cầu:

```aiken
Burn ->
  and {
    names_valid,
    ref_qty == -1,
    user_qty == -1,
    list.any(
      inputs,
      fn(i) {
        i.output.address == store_address && quantity_of(
          i.output.value,
          policy_id,
          ref_name,
        ) == 1
      },
    ),
  }
```

Ở handler này, validator xác nhận cặp token có quantity `-1` và transaction có input store chứa đúng reference token. Kiểm tra author và fee nằm ở `spend` branch `Remove`; vì store input là script input, giao dịch phải vượt qua kiểm tra spend tương ứng nữa.

### Điểm dễ nhầm: ai phải sở hữu user token?

Ledger yêu cầu transaction có đủ user token trong inputs để cân bằng việc burn. Nhưng **không nên diễn giải** nhánh policy Burn như một quy tắc “author phải là người đang giữ user token”: điều kiện đó không được so sánh trực tiếp trong nhánh này. Builder `burn` query UTxO của ví kết nối và yêu cầu tổng user token bằng `1`; UI cũng kiểm tra author trước khi gọi action. Đây là kiểm tra phía ứng dụng. On-chain, các điều kiện được thấy rõ là author ký ở `Remove`, burn đủ cặp và tiêu store UTxO.

## 5. Spend handler: nhận diện đúng store state

Spend handler bắt đầu bằng việc yêu cầu datum, tìm input đúng theo `output_reference`, lấy policy ID từ script credential và buộc store input có đúng một reference token:

```aiken
expect Some(metadatum) = datum
expect Some(own_input) = find_input(inputs, output_reference)
let script_address = own_input.output.address
expect Script(policy_id) = script_address.payment_credential
expect [Pair(ref_name, 1)] =
  own_input.output.value |> tokens(policy_id) |> dict.to_pairs
expect author: VerificationKeyHash = cip68.get(metadatum, author_key)
```

Qua các dòng này, validator không lấy reference token từ một tham số tùy ý của frontend; nó xác định input đang tiêu, script address và token trong chính input. `expect [Pair(ref_name, 1)]` loại trường hợp input có thiếu, thừa hoặc chứa nhiều token thuộc policy đó.

## 6. Update: state tiếp diễn, author bất biến

Nhánh `Update` ràng buộc số script input và output:

```aiken
Update -> {
  let script_inputs =
    list.count(inputs, fn(i) { i.output.address == script_address })
  expect [new_output] =
    list.filter(outputs, fn(o) { o.address == script_address })
  and {
    script_inputs == 1,
    tx.verify_signature(extra_signatories, author),
    quantity_of(new_output.value, policy_id, ref_name) == 1,
    author_of(new_output) == author,
    paid_platform_fee(outputs, platform_fee, platform_address),
  }
}
```

- Chỉ có một script input ở store address để action xử lý một record.
- Phải có đúng một output tiếp diễn tại script address.
- Author của datum cũ ký.
- Reference token vẫn nằm trong output mới với quantity `1`.
- Datum mới tiếp tục ghi đúng author cũ.
- Platform nhận đủ fee.

Điều này ngăn đổi author trong lúc update. Tuy nhiên, code không so sánh toàn bộ metadata cũ và mới để buộc “chỉ đúng một field cụ thể thay đổi”; author cùng reference token là những bất biến được kiểm tra rõ ở đây.

## 7. Remove: author ký và burn đủ hai token

```aiken
Remove -> {
  let user_name = user_name_of(ref_name)
  and {
    tx.verify_signature(extra_signatories, author),
    quantity_of(mint, policy_id, ref_name) == -1,
    quantity_of(mint, policy_id, user_name) == -1,
    paid_platform_fee(outputs, platform_fee, platform_address),
  }
}
```

Remove tiêu store UTxO (nên reference token không còn được giữ tại store), yêu cầu author ký, burn reference token và user token, đồng thời trả phí. Không có output store continuation trong nhánh này; nếu vẫn giữ reference token thì hành động không còn là remove đúng theo flow thiết kế.

## 8. Đọc test Aiken như một bảng đặc tả

Các test ở [`tests/contract.ak`](../onchain/validators/tests/contract.ak) mô tả các trường hợp quan trọng:

| Nhóm | Test mẫu |
|---|---|
| Mint hợp lệ | `mint_accepts_valid_pair` |
| Mint thiếu phí | `mint_rejects_insufficient_platform_fee` |
| Sai nơi nhận phí | `mint_rejects_fee_paid_to_another_address` |
| Thiếu chữ ký | `mint_rejects_missing_issuer_signature` |
| Tên token không khớp | `mint_rejects_mismatched_token_names` |
| Quantity sai | `mint_rejects_wrong_token_quantities` |
| Metadata ghi author khác | `mint_rejects_metadata_with_another_author` |
| Burn không có reference input | `burn_rejects_missing_reference_input` |
| Update đổi author/thiếu chữ ký | `update_rejects_changed_author`, `update_rejects_missing_author_signature` |
| Remove thiếu một trong hai token | `remove_rejects_unburned_reference_token`, `remove_rejects_unburned_user_token` |

Chạy kiểm tra từ thư mục `onchain/`:

```bash
aiken check
aiken build
```

Test không chỉ chứng minh trường hợp đúng chạy được; negative test quan trọng vì chúng xác nhận các giao dịch sai cụ thể bị reject. Khi thêm invariant mới, nên thêm ít nhất một test chấp nhận trường hợp hợp lệ và một test từ chối vi phạm đó.

## 9. Bảng đối chiếu action và điều kiện

| Action | Handler chính | Điều kiện cốt lõi |
|---|---|---|
| Mint | `mint(Mint)` | Cặp `100/222` quantity `+1`, tên khớp, store datum ghi issuer, issuer ký, trả fee |
| Update | `spend(Update)` | Tiêu một store input, tạo một continuation, giữ ref token `1`, author ký/không đổi, trả fee |
| Burn/Remove | `mint(Burn)` + `spend(Remove)` | Tiêu store input, burn cả cặp `-1`, author ký, trả fee |

## 10. Giới hạn và cách diễn giải an toàn

- Phí được kiểm tra bằng một output duy nhất thỏa `lovelace_of >= platform_fee`; không cộng nhiều outputs.
- Asset name không được đăng ký độc quyền toàn chain.
- UI kiểm tra author/holder không phải bằng chứng thay thế validator.
- Validator xác minh giao dịch, không biết transaction builder đã hiển thị nội dung gì cho người dùng.
- Không có cơ chế partial burn trong implementation này.
- `expect` sai làm script thất bại; builder cần tạo đúng datum, redeemer, value và output để transaction không bị reject.
- Đừng suy diễn từ tên action trong UI; hãy đọc chính handler mà transaction tiêu hoặc mint sẽ kích hoạt.

## 10.1. Giải thích code Aiken từng nhóm

Phần này dùng hai câu hỏi để đọc code: dữ liệu lấy từ đâu và điều kiện đang buộc điều gì.

### Đầu hàm: xác định dữ liệu thuộc policy

```aiken
let Transaction { inputs, outputs, extra_signatories, mint, .. } =
  transaction
```

- `inputs`: các UTxO transaction đang tiêu.
- `outputs`: các UTxO mới transaction tạo.
- `extra_signatories`: các payment key hash đã được chứng minh chữ ký.
- `mint`: danh sách tài sản token được mint hoặc burn.
- `..`: bỏ qua các field transaction không cần dùng trong nhánh này.

Sau đó:

```aiken
let own_tokens = mint |> tokens(policy_id) |> dict.to_pairs
expect [first, second] = own_tokens
```

`tokens(policy_id)` chỉ lọc tài sản thuộc chính policy đang được đánh giá. `dict.to_pairs` đổi cấu trúc dictionary thành danh sách. `expect [first, second]` không chỉ kiểm tra độ dài danh sách: nếu danh sách có ít hơn hoặc nhiều hơn hai phần tử thì eval của validator thất bại.

### Helper `split_pair`

Danh sách mint không có ý nghĩa thứ tự cố định. `split_pair` nhận hai cặp asset rồi kiểm tra cặp nào có prefix `100`:

```aiken
if bytearray.starts_with(a.1st, cip68.prefix_100) {
  (a, b)
} else {
  (b, a)
}
```

Sau bước này, biến `ref_pair` chắc chắn là reference name và `user_pair` chắc chắn là user name. Điều này giúp phần còn lại không phụ thuộc vào thứ tự token trong mint field.

### Mint: tìm store output và đọc datum

Với redeemer `Mint`, code tìm output tại địa chỉ store:

```aiken
list.find(
  outputs,
  fn(o) {
    o.address == store_address &&
    quantity_of(o.value, policy_id, ref_name) == 1
  },
)
```

Predicate này kiểm tra đồng thời địa chỉ và token. Một output tới cùng store address nhưng không chứa reference token không được nhận là store output hợp lệ. Ngược lại, một output chứa reference token ở địa chỉ khác cũng không thỏa.

Sau khi tìm được output, `author_of(store_output)` đọc inline datum ba tầng:

1. `expect InlineDatum(data)`: buộc datum phải inline.
2. `expect metadatum: CIP68 = data`: buộc dữ liệu giải mã được thành schema CIP68.
3. `expect author: VerificationKeyHash = cip68.get(metadatum, author_key)`: buộc map có field `author` đúng kiểu.

Ba tầng này rất quan trọng: code không chỉ kiểm tra JSON trông giống; nếu sai hình dạng hoặc sai kiểu, transaction không tiếp tục.

### Update: tiêu input cũ và tạo output mới

`spend` bắt đầu bằng tìm đúng input đang kích hoạt validator:

```aiken
expect Some(own_input) = find_input(inputs, output_reference)
```

`output_reference` xác định UTxO cụ thể đang bị tiêu. Sau đó code đọc địa chỉ và policy của input:

```aiken
let script_address = own_input.output.address
expect Script(policy_id) = script_address.payment_credential
```

Input phải nằm ở script address. Policy ID được suy ra từ credential của chính địa chỉ đó, không được truyền bởi builder để làm nguồn tin duy nhất.

`Update` đếm số script input và lọc số output tiếp diễn:

- `script_inputs == 1`: chỉ xử lý một store record trong transaction.
- `new_output` chỉ tồn tại khi danh sách output lọc ra đúng một phần tử.
- `author_of(new_output) == author`: author trong datum mới phải giống author cũ.
- `quantity_of(new_output.value, policy_id, ref_name) == 1`: record mới giữ reference token.

Cardano không sửa datum trực tiếp. Validator mô tả continuation bằng input cũ bị tiêu và output mới được tạo.

### Remove: hai handler phải cùng đạt

Redeemer `Remove` ở spend handler kiểm tra:

- author cũ ký;
- mint field có `-1` reference token;
- mint field có `-1` user token;
- platform fee được trả.

Mint handler `Burn` kiểm tra tên và quantity ở phía mint field. Vì vậy không thể chỉ đọc một handler để kết luận giao dịch Remove hợp lệ: `spend(Remove)` xác nhận quyền đóng record, còn `mint(Burn)` xác nhận chính xác cặp nào đang bị burn.

### Cách debug một validator bị reject

Khi transaction bị reject, hãy lần theo thứ tự này:

1. Đã gọi đúng policy handler và redeemer chưa?
2. Mint field có đúng hai asset name thuộc policy chưa?
3. Prefix `100/222` và hậu tố có khớp chưa?
4. Quantity là `+1`, `-1` hay quantity sai?
5. Store input/output nằm đúng địa chỉ script chưa?
6. Datum là inline và có schema/author đúng chưa?
7. Author/issuer có trong `extra_signatories` chưa?
8. Platform fee có output đúng address và đủ lovelace chưa?

Checklist này cho phép so sánh từng dòng code với dữ liệu transaction thay vì đoán nguyên nhân chung chung.

## 11. Bài tập thực hành

1. Chạy `aiken check` và đọc một test `Mint` hợp lệ cùng một negative test.
2. Giải thích vì sao `Mint` cần kiểm tra cả hai token, trong khi `Update` tập trung vào continuation của reference token.
3. Tạo hoặc mô phỏng một negative test cho Update hoặc Remove; ghi rõ một điều kiện duy nhất bị thay đổi.

## 12. Tổng kết

Đọc validator theo ba bước: (1) xác định dữ liệu đầu vào thật từ transaction context; (2) liệt kê các `expect` và predicate của nhánh redeemer; (3) đối chiếu từng điều kiện với test. Với module này, Mint tạo cặp, Update giữ reference token và author, còn Remove buộc đóng store record và burn đủ cặp.

## 13. Phân tích một transaction từ góc nhìn validator

Khi ledger đánh giá một transaction, validator không nhìn thấy ý định như “Alice muốn mint NFT dễ thương”. Nó chỉ nhận transaction context và kiểm tra điều kiện xác định. Cách đọc đúng là chuyển ý định thành các bất biến cụ thể.

### 13.1. Chuyển yêu cầu nghiệp vụ thành điều kiện có thể kiểm tra

Ví dụ yêu cầu “mint một cặp CIP-68 hợp lệ” cần được tách thành các câu hỏi có thể kiểm tra:

1. Có đúng hai asset name thuộc policy này trong mint field không?
2. Một tên có prefix reference và tên kia có prefix user không?
3. Hai tên có cùng phần hậu tố không?
4. Mỗi token có quantity `+1` không?
5. Có store output đúng địa chỉ và chứa reference token không?
6. Datum có đúng cấu trúc và có author không?
7. Author có trùng issuer parameter không?
8. Issuer có nằm trong signer list không?
9. Có output trả fee tới đúng address không?

Mỗi câu hỏi tương ứng với một loại dữ liệu transaction. Bài tập khi đọc contract là tìm nơi dữ liệu ấy được lấy và predicate nào quyết định chấp nhận.

### 13.2. Điều kiện hình dạng và điều kiện nội dung

Trong validator có hai nhóm kiểm tra cần phân biệt:

- **Điều kiện hình dạng:** danh sách có đúng số phần tử, datum là inline, input có tồn tại, output continuation là duy nhất.
- **Điều kiện nội dung:** quantity bằng một giá trị cụ thể, signer khớp author, token name khớp prefix, fee đủ và đúng địa chỉ.

Một transaction có nội dung đúng nhưng hình dạng sai vẫn có thể thất bại. Ví dụ metadata author đúng nhưng không có inline datum tại store output thì `author_of` không thể đọc được author. Ngược lại, datum có đúng cấu trúc nhưng author khác issuer vẫn không thỏa điều kiện Mint.

## 14. Đi từng nhánh Mint với các trường hợp biên

### Trường hợp hợp lệ

Giả sử policy hiện tại có đúng hai asset trong mint field:

- reference token quantity `+1`;
- user token quantity `+1`;
- hai asset name cùng suffix;
- store output giữ reference token;
- datum ghi issuer làm author;
- issuer ký;
- platform nhận ít nhất mức fee yêu cầu.

Khi đó từng lớp kiểm tra hình dạng và nội dung đều có dữ liệu để thỏa mãn.

### Mint thiếu user token

Nếu chỉ có reference token trong mint field, validator không nhận được cặp gồm đúng hai entry như kỳ vọng. Đây không phải trường hợp “NFT vẫn tạo được nhưng thiếu tính năng”; giao dịch không thỏa cấu trúc mà policy yêu cầu.

### Mint thừa asset dưới cùng policy

Nếu transaction thêm một asset thứ ba dưới policy hiện tại, phép destructure thành đúng hai entry thất bại. Giới hạn này giúp nhánh Mint không vô tình chấp nhận token rời không được liên kết với record CIP-68.

### Prefix đúng nhưng suffix sai

Reference token và user token có thể đều mang prefix đúng, nhưng nếu phần tên logic khác nhau thì vẫn không phải một cặp. Validator suy ra user name mong đợi từ reference name và so sánh với user name trong mint field.

### Metadata thiếu author hoặc sai kiểu

Store output có thể chứa một datum, nhưng nếu datum không giải mã thành CIP68 hoặc không có author đúng kiểu `VerificationKeyHash`, phép đọc author thất bại. Nếu author đúng kiểu nhưng không trùng issuer, phép so sánh cuối vẫn thất bại.

### Fee đúng số nhưng sai nơi nhận

Số lovelace lớn không đủ để chứng minh fee được trả đúng. Helper kiểm tra cả địa chỉ output lẫn số lượng lovelace. Một output tới địa chỉ khác không thỏa điều kiện dù lượng tiền lớn hơn fee.

## 15. Đi sâu vào Update: continuation là state mới

Update bắt đầu từ datum của input đang bị tiêu. Author được lấy từ record cũ; đó là điểm mốc để xác định ai có quyền ký và giá trị author nào cần tiếp tục.

Validator kiểm tra:

1. Input reference được tìm thấy trong transaction.
2. Input nằm tại script address có payment credential là script.
3. Input giữ đúng một reference token dưới policy liên quan.
4. Chỉ có một script input tại cùng địa chỉ trong transaction.
5. Có đúng một output continuation tại địa chỉ đó.
6. Author cũ ký.
7. Output mới giữ reference token quantity `1`.
8. Author trong datum mới bằng author cũ.
9. Platform fee được thanh toán.

Điều quan trọng: contract không khẳng định mọi field metadata phải khác hoặc phải giữ nguyên. Nó ràng buộc những thuộc tính được viết trong predicate. Nếu requirement sản phẩm là “không bao giờ sửa name” hoặc “image chỉ được đổi một lần”, cần thêm logic on-chain tương ứng và test cho từng quy tắc; UI chỉ khóa field là chưa đủ để enforce.

### Những gì `Update` không tự chứng minh

- Không tự chứng minh metadata có URL an toàn hoặc media hợp lệ.
- Không tự chứng minh ảnh tồn tại hay nội dung có bản quyền.
- Không tự chứng minh indexer đã đọc output mới.
- Không buộc metadata chỉ thay đúng một key.
- Không tự chuyển author cho holder mới của user token.

Đây là các requirement ngoài những invariant đang thấy trong nhánh Update hiện tại.

## 16. Đi sâu vào Remove và sự phối hợp của validator

Remove tiêu store input, nên spend handler có datum cũ và có thể lấy author. Nhánh Remove yêu cầu author ký, burn reference token, burn user token và trả fee. Song song, mint handler Burn kiểm tra cặp token có tên tương ứng, mỗi lượng bằng `-1`, và có store input chứa reference token.

Có thể đọc transaction như hai kiểm tra phối hợp:

| Handler | Câu hỏi mà handler trả lời |
|---|---|
| Spend `Remove` | Có được phép đóng store record này không? Author có ký và fee có được trả không? |
| Mint `Burn` | Có đang burn đúng cặp reference/user token gắn với store record không? |

Nếu chỉ có mint Burn mà không tiêu store UTxO, policy kiểm tra input reference sẽ không đạt. Nếu tiêu store UTxO nhưng không burn user token, spend Remove không đạt điều kiện quantity. Transaction cần đồng thời thỏa cả hai nhánh.

## 17. Đọc test như ma trận chấp nhận/từ chối

Test on-chain thường được tổ chức theo cặp:

| Test dương | Test âm tương ứng |
|---|---|
| Mint cặp đúng | Mint sai quantity hoặc mismatched name |
| Mint có issuer signature | Mint thiếu issuer signature |
| Fee đúng recipient/đủ lượng | Sai recipient hoặc fee thiếu |
| Update giữ author | Update đổi author |
| Update có signer | Update thiếu author signature |
| Remove burn đủ cặp | Remove không burn reference hoặc user token |

Khi đọc một test âm, hãy xác định transaction hợp lệ nền trước, sau đó nhìn chính xác trường nào bị sửa. Nếu test thay đổi đồng thời nhiều thứ, test vẫn có thể thất bại nhưng không còn chỉ rõ invariant nào chịu trách nhiệm.

### Bài tập nhỏ: một test, một giả thuyết

Chọn test `remove_rejects_unburned_user_token`:

1. Tìm fixture store input.
2. Tìm helper tạo remove transaction.
3. So sánh cờ bật/tắt mint reference và user.
4. Tìm điều kiện quantity user token trong validator.
5. Dự đoán test sẽ pass khi validator trả `False`.

Đừng nhầm “test pass” với “validator chấp nhận giao dịch”: một test có tên `rejects` pass khi transaction sai bị từ chối đúng như mong muốn.

## 18. Rủi ro khi chỉ dựa vào builder hoặc UI

Builder giúp dựng transaction đúng format nhưng không phải lớp luật cuối cùng:

- Client có thể bỏ qua frontend.
- Input có thể stale sau khi builder query.
- Provider có thể trả dữ liệu không đầy đủ.
- Một người có thể tự tạo transaction khác với transaction mà UI chuẩn bị.
- Wallet có thể ký transaction khác nội dung người dùng nghĩ nếu người dùng không xem kỹ.

Do đó, quy tắc quyền hạn và tính nhất quán của tài sản cần enforce trong validator. Phía off-chain vẫn cần kiểm tra để tạo UX tốt và tránh phí thất bại, nhưng không nên dùng kiểm tra phía off-chain làm cơ chế bảo vệ duy nhất.

## 19. Quy trình cập nhật validator an toàn

Khi thay đổi logic on-chain:

1. Viết requirement bằng ngôn ngữ nghiệp vụ.
2. Chuyển requirement thành invariant transaction có thể kiểm tra.
3. Xác định handler và dữ liệu context tương ứng.
4. Viết test hợp lệ trước để chốt hình dạng transaction.
5. Viết negative test cho từng vi phạm quan trọng.
6. Chạy `aiken check`.
7. Build artifact mới.
8. Đồng bộ artifact sang frontend và bảo đảm builder dùng cùng schema.
9. Chạy lại test frontend có liên quan đến datum/redeemer/script.
10. Chỉ thử Preprod sau khi test local chạy đúng.

Thay đổi schema datum thường cần cập nhật cả Aiken type, helper encode/decode off-chain, builder và test. Nếu chỉ cập nhật một phía, transaction có thể được tạo nhưng bị validator reject hoặc frontend đọc sai.

## 20. Tóm tắt validator bằng state transition

| State trước | Action | Điều kiện quyền | State sau |
|---|---|---|---|
| Chưa có record | Mint | Issuer ký, pair đúng, author/fee đúng | Store record mới + user token |
| Có record với ref token | Update | Author ký, ref tiếp diễn, author giữ nguyên, fee đúng | Record mới với metadata cập nhật |
| Có record và cặp token | Remove/Burn | Author ký, burn đủ cặp, store input đúng, fee đúng | Không còn store record và cặp token |

State table này là bản tóm tắt; khi cần xác minh, quay lại predicate cụ thể và test tương ứng. Không coi bảng tóm tắt là thay thế code đang chạy.

## 21. Bài tập cuối bài

Hoàn thành ba bài ngắn sau:

1. Lập bảng invariant cho nhánh `Mint`: dữ liệu được kiểm tra, predicate tương ứng và hậu quả khi sai.
2. Chọn một test mint hợp lệ và một negative test; giải thích fixture, điều kiện bị thay đổi và vì sao test pass/fail đúng với mục đích.
3. Từ code và test, tóm tắt hành vi của `Update` và `Remove/Burn` bằng một bảng state trước/sau.
