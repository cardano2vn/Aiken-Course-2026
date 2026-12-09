# Bài 2: On-chain code và các điều kiện của CIP-68 Minting

Video đi kèm: [Building with Aiken - Bài 12.2: On-chain Code & Cơ chế Minting NFT](https://www.youtube.com/watch?v=xVhcwzNar0Y&t=35s).

Bài này đọc validator từ transaction context đến từng nhánh redeemer. Mục tiêu không phải ghi nhớ từng dòng Aiken, mà hiểu contract lấy dữ liệu nào từ transaction, mỗi điều kiện đang bảo vệ invariant nào, và test chứng minh điều gì. Mã nguồn chính là [`contract.ak`](../onchain/validators/contract.ak); test nằm tại [`tests/contract.ak`](../onchain/validators/tests/contract.ak).

## Mục tiêu bài học

Sau bài này, học viên có thể giải thích sự khác nhau giữa minting purpose và spending purpose, đọc các helper xử lý token name/fee/datum, diễn giải điều kiện Mint, Burn, Update và Remove, hiểu các điểm thất bại của `expect`, và đối chiếu test dương/âm với predicate tương ứng. Bài cũng nhấn mạnh ranh giới: builder chuẩn bị transaction, nhưng validator chỉ chấp nhận những điều kiện nó tự kiểm tra từ context.

## 1. Validator, purpose và dữ liệu transaction

Validator `cip68_store` có ba tham số:

```aiken
validator cip68_store(
  platform_fee: Int,
  issuer: VerificationKeyHash,
  platform_address: Address,
) {
  mint(
    redeemer: MintRedeemer,
    policy_id: PolicyId,
    transaction: Transaction,
  ) {
    // Điều kiện khi mint/burn tài sản dưới policy này
  }

  spend(
    datum: Option<CIP68>,
    redeemer: StoreRedeemer,
    output_reference: OutputReference,
    transaction: Transaction,
  ) {
    // Điều kiện khi tiêu một store UTxO
  }
}
```

Các tham số cố định theo script instance:

| Tham số | Ý nghĩa |
|---|---|
| `platform_fee` | Số lovelace tối thiểu cần trả cho platform |
| `issuer` | Payment key hash của issuer được dùng ở Mint |
| `platform_address` | Địa chỉ phải nhận platform fee |

Hai handler được chạy ở hai purpose khác nhau:

- `mint` chạy khi transaction thay đổi lượng token thuộc `policy_id`. Handler kiểm tra cặp asset name và quantity đang được mint hoặc burn.
- `spend` chạy khi transaction tiêu một UTxO được khóa tại store script. Handler kiểm tra datum cũ, author, redeemer và output tiếp diễn hoặc điều kiện xóa.

Một transaction có thể kích hoạt nhiều purpose cùng lúc. Đặc biệt, Burn/Remove cần cả hai: minting purpose `Burn` xác minh cặp token bị đốt; spending purpose `Remove` xác minh record store bị tiêu, author ký và fee được trả. Chỉ kiểm tra một handler là chưa đủ để kết luận transaction hoàn chỉnh đạt toàn bộ luật.

### Transaction context là dữ liệu có thẩm quyền

Validator không nhận lời giải thích tự do từ frontend như “đây là asset Alice muốn cập nhật”. Nó nhận transaction context và kiểm tra:

- `inputs`: UTxO bị tiêu;
- `outputs`: UTxO mới được tạo;
- `mint`: token được tạo hoặc đốt;
- `extra_signatories`: các payment key hash có chữ ký;
- `datum`: dữ liệu gắn với store input;
- `redeemer`: action được yêu cầu;
- `output_reference`: input cụ thể đang kích hoạt spend validator.

Đây là ranh giới tin cậy cốt lõi. Frontend có thể ẩn nút; builder có thể từ chối dựng transaction; nhưng contract không thể dựa vào việc client đã làm các kiểm tra ấy. Contract phải tự xác minh những invariant quan trọng từ context.

---

## 2. Helper functions và cách chúng định nghĩa invariant

Các helper trong đầu [`contract.ak`](../onchain/validators/contract.ak) gom những phép kiểm tra được dùng ở nhiều nhánh. Hiểu helper trước sẽ giúp phần Mint/Update/Remove dễ đọc hơn.

### Ghép cặp tên user/reference

```aiken
fn user_name_of(reference_name: AssetName) -> AssetName {
  bytearray.concat(
    cip68.prefix_222,
    bytearray.drop(reference_name, 4),
  )
}
```

Hàm giữ hậu tố của reference name sau khi bỏ bốn byte prefix, rồi ghép prefix `222`. Ví dụ khái niệm:

```text
reference name: 100 + suffix
user name:      222 + suffix
```

Con số `4` là thao tác trên byte array, không phải bỏ bốn ký tự Unicode. Điều cần bảo đảm là hai token cùng một hậu tố logic; chỉ giống prefix thôi chưa đủ để chứng minh chúng là một cặp.

### Kiểm tra platform fee

```aiken
fn paid_platform_fee(
  outputs: List<Output>,
  fee: Int,
  platform_address: Address,
) -> Bool {
  list.any(
    outputs,
    fn(o) {
      o.address == platform_address
        && lovelace_of(o.value) >= fee
    },
  )
}
```

Predicate yêu cầu có ít nhất một output thỏa đồng thời hai điều kiện:

1. Địa chỉ output bằng đúng `platform_address`.
2. Lượng lovelace trong output đó lớn hơn hoặc bằng `fee`.

Helper không cộng nhiều output nhỏ lại. Ví dụ, hai output cùng tới platform, mỗi output có một nửa mức fee, không thỏa predicate nếu không output riêng lẻ nào đạt ngưỡng. Output có đủ tiền nhưng gửi sai địa chỉ cũng không hợp lệ.

### Lấy author từ inline datum

```aiken
fn author_of(output: Output) -> VerificationKeyHash {
  expect InlineDatum(data) = output.datum
  expect metadatum: CIP68 = data
  expect author: VerificationKeyHash =
    cip68.get(metadatum, author_key)
  author
}
```

Đây là chuỗi ba khẳng định:

1. Output phải có inline datum.
2. Datum phải giải mã đúng thành kiểu `CIP68`.
3. Metadata phải có khóa `author` với giá trị kiểu `VerificationKeyHash`.

Nếu một bước không khớp, `expect` làm evaluation thất bại. Contract không thay datum thiếu/sai bằng author mặc định. Vì thế builder phải encode datum theo đúng schema; chỉ gửi một object nhìn giống JSON là chưa đủ.

### Chuẩn hóa thứ tự cặp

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

Danh sách token trong mint value không nên được diễn giải theo thứ tự mà builder gọi `.mint()`. `split_pair` đặt reference pair trước, user pair sau, rồi `names_valid` xác minh prefix và quan hệ hậu tố. Helper chuẩn hóa vị trí; nó không tự chứng minh token name hợp lệ.

### `expect` và hai loại điều kiện

Trong Aiken, các câu lệnh như:

```aiken
expect [first, second] = own_tokens
expect Some(store_output) = ...
expect InlineDatum(data) = output.datum
```

là điều kiện cấu trúc. Nếu dữ liệu không đúng hình dạng được mong đợi, validator không tiếp tục như thể đã tìm thấy giá trị hợp lệ.

Sau đó các biểu thức Boolean như `ref_qty == 1` hoặc `author == issuer` là điều kiện nội dung. Một transaction chỉ hợp lệ khi cả hình dạng lẫn nội dung đều thỏa. Datum author đúng nhưng không phải inline datum vẫn thất bại; inline datum đúng kiểu nhưng author khác issuer cũng thất bại.

---

## 3. Mint và Burn ở minting purpose

### Phần chung: chỉ xét token thuộc policy hiện tại

Handler mint lấy context cần thiết:

```aiken
let Transaction {
  inputs,
  outputs,
  extra_signatories,
  mint,
  ..
} = transaction
```

Sau đó lọc mint field về policy đang được kiểm tra:

```aiken
let own_tokens =
  mint
    |> tokens(policy_id)
    |> dict.to_pairs

expect [first, second] = own_tokens
```

Lọc theo `policy_id` nghĩa là validator chỉ xét những asset do policy instance này quản lý. `expect [first, second]` yêu cầu đúng hai entry asset name trong mint field dưới policy. Nếu chỉ có một entry hoặc có thêm entry thứ ba, destructuring thất bại.

Tiếp theo:

```aiken
let (ref_pair, user_pair) =
  split_pair(first, second)

let Pair(ref_name, ref_qty) = ref_pair
let Pair(user_name, user_qty) = user_pair

let store_address =
  address.from_script(policy_id)
```

Validator chuẩn hóa hai entry, lấy name và quantity, rồi xác định store address từ policy ID theo thiết kế của module.

Predicate tên:

```aiken
let names_valid =
  and {
    bytearray.starts_with(
      ref_name,
      cip68.prefix_100,
    ),
    bytearray.starts_with(
      user_name,
      cip68.prefix_222,
    ),
    user_name == user_name_of(ref_name),
  }
```

Điều này đòi hỏi reference name có prefix `100`, user name có prefix `222`, và hậu tố sau prefix phải tương ứng. Hai token đều có prefix đúng nhưng suffix khác nhau vẫn không tạo thành một cặp hợp lệ.

Label CIP-68 là quy ước tên tài sản, không thay thế các phép kiểm tra của validator. Contract phải tự kiểm tra pair, quantity, store output, chữ ký, datum và fee theo chính sách của ứng dụng. Vì vậy, khi đánh giá transaction, cần đối chiếu predicate trong [`contract.ak`](../onchain/validators/contract.ak), không suy ra rằng chỉ có prefix `100/222` là đã thỏa toàn bộ quy tắc CIP-68 hay chính sách của project.

Có thể tách trách nhiệm thành bốn lớp:

| Lớp | Kiểm tra hoặc cung cấp điều gì? | Ví dụ trong module |
|---|---|---|
| Quy ước CIP-68/CIP-67 | Nhận diện vai trò token qua label và quan hệ name | Reference `100`, user `222`, cùng suffix |
| Validator Aiken | Enforce các predicate đã viết trong contract | Quantity, issuer/author, datum, store output, platform fee |
| Builder/frontend | Chọn dữ liệu và tạo transaction phù hợp với flow ứng dụng | Chọn receiver của user token, chọn UTxO, mã hóa datum |
| Ledger | Kiểm tra transaction theo protocol và thực thi validator | Cân bằng value, xác thực chữ ký và chấp nhận hoặc reject |

Nếu một yêu cầu nghiệp vụ chỉ được kiểm tra ở builder, người dùng có thể tạo transaction theo cách khác để bỏ qua kiểm tra đó. Ngược lại, không nên gán cho validator một điều kiện mà predicate thực tế không hề kiểm tra.

### Nhánh Mint

Nhánh Mint tìm store output mang reference token quantity `1` tại địa chỉ store:

```aiken
expect Some(store_output) =
  list.find(
    outputs,
    fn(o) {
      o.address == store_address
        && quantity_of(
          o.value,
          policy_id,
          ref_name,
        ) == 1
    },
  )
```

Sau khi tìm được output, validator yêu cầu:

```aiken
and {
  names_valid,
  ref_qty == 1,
  user_qty == 1,
  tx.verify_signature(extra_signatories, issuer),
  author_of(store_output) == issuer,
  paid_platform_fee(
    outputs,
    platform_fee,
    platform_address,
  ),
}
```

Đọc như checklist:

1. Mint field dưới policy có đúng hai asset entry.
2. Hai asset tạo thành một cặp `100/222` có cùng hậu tố.
3. Reference token được mint đúng `+1`.
4. User token được mint đúng `+1`.
5. Có store output đúng địa chỉ, giữ đúng reference token.
6. Issuer parameter có chữ ký trong `extra_signatories`.
7. Datum store là inline CIP-68 có author bằng issuer.
8. Có một platform output đúng address với ít nhất mức fee yêu cầu.

`list.find()` tìm một output thỏa điều kiện địa chỉ và quantity. Sau đó `author_of()` đọc datum của output được chọn. Validator không lấy author từ form hoặc từ một trường do builder khai báo riêng; nó đọc giá trị từ output transaction thực tế.

### Đọc một transaction Mint mẫu

Giả sử issuer Alice tạo asset `Hydra NFT`. Builder dựng một transaction có hai asset được mint dưới cùng policy:

```text
reference token (100, Hydra NFT): +1
user token      (222, Hydra NFT): +1
```

Trong outputs, reference token được khóa tại store address cùng inline datum có metadata và `author = Alice`; user token được gửi tới receiver do builder chọn; một output khác trả platform fee. Khi minting purpose chạy, validator không nhìn vào tên asset trên form. Nó lọc mint field theo policy, xác nhận hai tên tạo thành pair, quantity của mỗi token bằng `1`, tìm store output mang reference token, đọc author từ datum, rồi kiểm tra issuer ký và fee đúng địa chỉ.

Lưu ý ranh giới: validator xác nhận user token được mint đúng lượng, nhưng không ràng buộc địa chỉ nhận user token trong nhánh Mint. Việc chọn receiver thuộc transaction builder; nếu sản phẩm yêu cầu chỉ một địa chỉ cụ thể được nhận token, điều kiện đó cần được enforce on-chain bằng predicate bổ sung và test tương ứng.

### Nhánh Burn của minting purpose

Burn yêu cầu:

```aiken
Burn ->
  and {
    names_valid,
    ref_qty == -1,
    user_qty == -1,
    list.any(
      inputs,
      fn(i) {
        i.output.address == store_address
          && quantity_of(
            i.output.value,
            policy_id,
            ref_name,
          ) == 1
      },
    ),
  }
```

Nhánh này kiểm tra cặp token có đúng name relationship, cả hai quantity đều `-1`, và transaction có input tại store address chứa reference token quantity `1`.

Burn handler không tự kiểm tra author signature hoặc platform fee trong nhánh này. Chúng được kiểm tra ở spend handler `Remove`, vì transaction Remove cũng tiêu store UTxO. Đây là lý do phải đọc đồng thời hai purpose khi phân tích Burn toàn phần.

### Người giữ user token và author là hai khái niệm

Ledger cần có user token trong inputs để cân bằng việc burn quantity `-1`. Tuy nhiên minting purpose không so sánh địa chỉ sở hữu user token với author trong datum. Builder hiện kiểm tra tổng user token trong ví đang kết nối bằng `1`; UI cũng có thể giới hạn action theo author. Những kiểm tra đó hỗ trợ flow ứng dụng, không nên mô tả nhầm thành một predicate on-chain nếu không thấy predicate ấy trong validator.

Quy tắc on-chain có thể xác minh từ code là:

- Burn handler kiểm tra pair, quantity âm và store input phù hợp.
- Remove handler kiểm tra author ký, cặp token bị burn và fee.
- Ledger kiểm tra transaction có đủ tài sản đầu vào để cân bằng mint âm.

---

## 4. Spend purpose: nhận diện state, Update và Remove

### Xác định input đang được tiêu

Spend handler nhận `datum`, `redeemer`, `output_reference` và transaction. Trước tiên nó yêu cầu datum, tìm input tương ứng rồi lấy policy từ payment credential của địa chỉ:

```aiken
expect Some(metadatum) = datum

let Transaction {
  inputs,
  outputs,
  extra_signatories,
  mint,
  ..
} = transaction

expect Some(own_input) =
  find_input(inputs, output_reference)

let script_address = own_input.output.address

expect Script(policy_id) =
  script_address.payment_credential
```

`output_reference` định danh chính xác UTxO đang kích hoạt validator. Validator không tin một policy ID tùy ý do frontend gửi; nó đọc credential từ địa chỉ của input thực tế.

Sau đó contract buộc input chứa đúng một reference token quantity `1` dưới policy đó:

```aiken
expect [Pair(ref_name, 1)] =
  own_input.output.value
    |> tokens(policy_id)
    |> dict.to_pairs

expect author: VerificationKeyHash =
  cip68.get(metadatum, author_key)
```

Nếu input không có token thuộc policy, có quantity khác `1`, hoặc có nhiều token entry thuộc policy, `expect` thất bại. Author được lấy từ datum của chính store input.

### Nhánh Update

```aiken
Update -> {
  let script_inputs =
    list.count(
      inputs,
      fn(i) {
        i.output.address == script_address
      },
    )

  expect [new_output] =
    list.filter(
      outputs,
      fn(o) {
        o.address == script_address
      },
    )

  and {
    script_inputs == 1,
    tx.verify_signature(extra_signatories, author),
    quantity_of(
      new_output.value,
      policy_id,
      ref_name,
    ) == 1,
    author_of(new_output) == author,
    paid_platform_fee(
      outputs,
      platform_fee,
      platform_address,
    ),
  }
}
```

Các điều kiện nói rõ state transition được phép:

1. Transaction chỉ có một input tại script address đang xử lý.
2. Danh sách output tại cùng địa chỉ phải có đúng một phần tử, được bind vào `new_output`.
3. Author từ datum cũ phải ký.
4. Continuation giữ reference token với quantity `1`.
5. Datum của output mới phải là inline CIP-68 và có author bằng author cũ.
6. Có platform output đủ fee.

Điều này thực hiện continuation: UTxO cũ bị tiêu, output mới trở thành record hiện hành. Contract ràng buộc những thuộc tính được ghi rõ trong predicate; nó không so sánh toàn bộ metadata cũ và mới để giới hạn chỉ một field được thay đổi. Nếu requirement sản phẩm là “không đổi name” hoặc “chỉ được cập nhật image”, cần viết invariant on-chain riêng và có test riêng.

Điều kiện `script_inputs == 1` cùng với `expect [new_output]` cũng giới hạn transaction chỉ xử lý một script input và một output tiếp diễn tại địa chỉ này. Không nên bỏ qua các điều kiện hình dạng này khi đọc nhánh Update.

### Nhánh Remove

```aiken
Remove -> {
  let user_name = user_name_of(ref_name)

  and {
    tx.verify_signature(extra_signatories, author),
    quantity_of(mint, policy_id, ref_name) == -1,
    quantity_of(mint, policy_id, user_name) == -1,
    paid_platform_fee(
      outputs,
      platform_fee,
      platform_address,
    ),
  }
}
```

Handler Remove được kích hoạt khi store UTxO bị tiêu. Vì vậy datum cũ vẫn có thể được dùng để lấy author. Nhánh này yêu cầu author ký, mint field đốt đúng reference và user token mỗi loại `-1`, đồng thời trả phí.

Không có store continuation được yêu cầu ở nhánh Remove. Nếu transaction chỉ tiêu store UTxO nhưng không burn một trong hai token, điều kiện quantity tương ứng thất bại. Nếu burn token mà không tiêu reference store input, minting purpose Burn không tìm được input store phù hợp.

### Burn/Remove là hai phép xác minh phối hợp

| Purpose | Kiểm tra chính |
|---|---|
| `mint(Burn)` | Hai token có tên khớp, quantity `-1`, có store input chứa reference token |
| `spend(Remove)` | Store input đang bị tiêu có datum/author, author ký, burn đủ hai token và trả fee |

Transaction chỉ đúng theo flow toàn phần khi cả hai phần đều cùng thỏa. Đây là một ví dụ quan trọng về cách nhiều validator purpose có thể kiểm tra những khía cạnh khác nhau của cùng một transaction.

### Walkthrough Burn/Remove

Giả sử store UTxO hiện tại chứa reference token `100 + Dragon01`, datum có `author = Alice`, còn ví Alice nắm user token `222 + Dragon01`. Khi builder tạo Burn, transaction dự kiến có cấu trúc:

```text
Inputs:
  - store UTxO chứa reference token và datum
  - wallet UTxO chứa user token, dùng để cân bằng burn

Mint:
  - reference token: -1
  - user token:      -1

Outputs:
  - platform fee
  - change còn lại (nếu có)

Signer:
  - author payment key hash của Alice
```

Trong transaction này có hai lần kiểm tra độc lập. Minting purpose `Burn` xác nhận tên token tạo thành cặp, cả hai lượng mint đều là `-1`, và inputs có store reference tương ứng. Spending purpose `Remove` đọc datum của store input, xác nhận Alice ký, kiểm tra cả hai token bị burn và platform fee được trả. Ledger đồng thời kiểm tra value của các inputs/outputs cân bằng được giao dịch.

Nếu chỉ burn hai token mà không tiêu store UTxO, minting purpose không tìm thấy reference input phù hợp. Nếu tiêu store UTxO mà không burn đủ cặp, `Remove` thất bại. Nếu author không ký hoặc fee đến sai địa chỉ, spending purpose từ chối transaction dù minting purpose đã chấp nhận phần burn.

---

## 5. Đọc test như đặc tả hành vi

Test Aiken không chỉ là ví dụ chạy thử; chúng cho biết transaction nào contract chấp nhận và transaction nào phải bị từ chối. Trong [`tests/contract.ak`](../onchain/validators/tests/contract.ak), các helper dựng fixture có policy ID, issuer, platform, store address, output reference và datum. Các hàm `mint_transaction`, `update_transaction` và `remove_transaction` tạo transaction mock, sau đó test gọi đúng mint hoặc spend handler.

### Test Mint

Các trường hợp tiêu biểu:

| Test | Thay đổi so với trường hợp hợp lệ | Ý nghĩa |
|---|---|---|
| `mint_accepts_valid_pair` | Pair, datum, signer và fee hợp lệ | Happy path được chấp nhận |
| `mint_rejects_insufficient_platform_fee` | Fee thấp hơn ngưỡng | Lượng fee phải đạt tối thiểu |
| `mint_rejects_fee_paid_to_another_address` | Recipient sai | Fee phải đến đúng platform |
| `mint_rejects_missing_issuer_signature` | Không có issuer signer | Issuer phải ký Mint |
| `mint_rejects_mismatched_token_names` | Suffix không khớp | Prefix đúng chưa đủ |
| `mint_rejects_wrong_token_quantities` | Quantity khác `+1` | Mỗi token của pair phải mint đúng một |
| `mint_rejects_metadata_with_another_author` | Author trong datum khác issuer | Record mới phải ghi đúng issuer |
| `mint_fails_on_malformed_metadata` | Datum không decode đúng | `expect`/schema phải thỏa |

`mint_fails_on_malformed_metadata` được đánh dấu `fail`, nghĩa là test mong muốn evaluation thất bại. Khi đọc test, phân biệt “test pass” với “transaction được chấp nhận”: một negative test pass khi validator từ chối transaction sai như dự kiến.

### Test Burn, Update và Remove

| Test | Invariant được kiểm tra |
|---|---|
| `burn_accepts_a_matching_reference_input` | Burn đúng pair và có reference input |
| `burn_rejects_missing_reference_input` | Không thể burn theo nhánh này nếu thiếu store input |
| `update_accepts_authorized_continuation` | Author ký, output tiếp diễn giữ ref và author |
| `update_rejects_missing_author_signature` | Thiếu author signature |
| `update_rejects_changed_author` | Output datum đổi author |
| `update_rejects_insufficient_fee` | Fee Update thấp hơn ngưỡng |
| `remove_accepts_authorized_burn_and_fee` | Author ký, burn đủ pair và trả fee |
| `remove_rejects_missing_author_signature` | Remove thiếu author signature |
| `remove_rejects_insufficient_fee` | Fee Remove không đủ |
| `remove_rejects_unburned_reference_token` | Reference không bị burn |
| `remove_rejects_unburned_user_token` | User token không bị burn |

Test được tổ chức tốt thường thay đổi một điều kiện chính so với fixture hợp lệ. Nhờ vậy, khi test fail, dễ xác định invariant nào đang được kiểm chứng. Khi thêm một rule on-chain, hãy xác định transaction hợp lệ nền, thêm test chấp nhận, rồi thêm negative test chỉ vi phạm rule mới.

Chạy từ thư mục `onchain`:

```bash
aiken check
aiken build
```

`aiken check` chạy test và type-check liên quan. `aiken build` tạo artifact để ứng dụng off-chain có thể dùng. Nếu thay schema hoặc logic, cần đồng bộ artifact và cách encode/decode tương ứng ở frontend.

---

## 6. Cách phân tích transaction, giới hạn và bài tập

Khi transaction bị validator từ chối, không nên bắt đầu bằng suy đoán “contract lỗi” hoặc đổi nhiều thứ một lúc. Hãy xác định purpose và đối chiếu dữ liệu theo thứ tự:

1. Action mong muốn là Mint, Update hay Remove/Burn?
2. Purpose nào được kích hoạt: minting hay spending?
3. Redeemer có đúng kiểu và đúng nhánh không?
4. Policy ID và script address lấy từ transaction context có đúng không?
5. Mint field dưới policy có đúng số entry và đúng token name không?
6. Prefix `100/222`, suffix và quantity có khớp không?
7. Input/output nào chứa reference token?
8. Datum có inline, decode được thành CIP-68 và có author đúng kiểu không?
9. Author/issuer có nằm trong signer list không?
10. Fee có một output đúng địa chỉ và đủ lovelace không?
11. Các điều kiện của purpose thứ hai có đồng thời thỏa không?

Một số giới hạn nên nhớ khi diễn giải contract:

- Fee được kiểm tra bằng một output duy nhất; helper không cộng nhiều output.
- Tên asset không được đăng ký độc quyền toàn chain.
- Builder/UI có thể giới hạn holder, nhưng chỉ predicate on-chain mới là luật được contract enforce.
- Validator xác minh transaction context; nó không biết UI đã hiển thị đúng thông tin cho người ký hay chưa.
- Module Remove burn cả reference và user token; không có partial burn trong flow này.
- `expect` là điều kiện hình dạng, không phải giá trị mặc định hoặc fallback.
- Test mô tả hành vi code hiện tại; nếu requirement thay đổi, phải sửa contract và test thay vì chỉ sửa giao diện.

### Ma trận: contract enforce gì và builder phụ trách gì?

| Action | Contract xác minh | Builder/UI hỗ trợ | Điều không nên mặc định |
|---|---|---|---|
| Mint | Pair `100/222`, quantity `+1`, issuer ký, author của store datum khớp issuer, platform fee đúng | Chọn receiver, tạo outputs, encode metadata, chọn funding/collateral | Validator không ràng buộc user token phải tới receiver cụ thể |
| Update | Một store input và một continuation, author ký, reference token tiếp tục, author không đổi, fee đúng | Tìm reference UTxO, tạo datum mới, dùng ví author | Contract không giới hạn chỉ một metadata field được sửa |
| Burn/Remove | Burn đủ cặp, tiêu store UTxO, author ký và fee đúng | Kiểm tra ví có user token, dựng mint âm và chọn collateral | Holder user token không tự trở thành author |

Ma trận này giúp tách lỗi do transaction builder khỏi điều kiện enforce trên chain. Ví dụ, nếu UI chỉ cho Alice bấm Update thì đó chưa phải luật. Luật là predicate kiểm tra author từ datum cũ có nằm trong signer list hay không. Tương tự, nếu builder gửi user token tới Alice nhưng validator không kiểm tra địa chỉ output ấy, một transaction được dựng thủ công vẫn có thể chọn receiver khác, miễn thỏa các điều kiện on-chain còn lại.

### Tóm tắt state transition

| State trước | Action/purpose | Điều kiện quyền và tài sản | State sau |
|---|---|---|---|
| Chưa có store record | Minting `Mint` | Pair đúng, mỗi token `+1`, issuer ký, datum author khớp, fee đúng | Store record và user token mới |
| Store có reference token | Spending `Update` | Một input/continuation, author ký, ref `1` tiếp tục, author giữ nguyên, fee đúng | Store UTxO mới với datum mới |
| Store có record và pair | Minting `Burn` + spending `Remove` | Burn cả hai `-1`, có store input, author ký, fee đúng | Không còn store record hay pair |

Bảng này là bản tóm tắt để suy luận, không thay thế predicate trong code. Khi có tranh chấp giữa cách diễn giải tài liệu và validator, phải kiểm tra code thực thi cùng test hiện hành.

### Bài tập

1. Nếu có hai output fee nhỏ trả về platform nhưng không output nào đạt `platform_fee`, helper hiện tại có chấp nhận không? Giải thích từ code.

2. Bổ sung tính năng **Đóng băng metadata vĩnh viễn (`Freeze`)**: Khả năng cập nhật metadata là điểm mạnh nổi bật của CIP-68, nhưng giả sử đến một thời điểm nào đó trong vòng đời NFT (chẳng hạn sau khi hoàn thiện thông tin hoặc phát hành bản chính thức ...), ta không muốn NFT bị thay đổi thông tin nữa. Hãy nâng cấp hợp đồng để bổ sung hành động `Freeze` cho phép `author` khóa cứng record (đánh dấu trạng thái đã khóa trong metadata, ví dụ `"frozen": "true"`, giữ nguyên reference token và các trường cũ), đồng thời ràng buộc nhánh `Update` phải từ chối mọi cập nhật khi record đã bị đóng băng.

3. Bổ sung tính năng **Chuyển giao quyền quản trị (`TransferAuthor`)**: Hiện tại nhánh `Update` luôn khóa cứng `author`, tác giả không thể đổi ví quản trị để bàn giao quyền quản lý metadata sang địa chỉ khác. Hãy nâng cấp hợp đồng  để bổ sung hành động `TransferAuthor { new_author: VerificationKeyHash }` cho phép chuyển quyền `author` sang ví mới (`new_author != author`). 
*Nâng cao: yêu cầu cả `author` cũ lẫn `new_author` cùng ký giao dịch để tránh chuyển nhầm sang VerificationKeyHash không tồn tại.*
