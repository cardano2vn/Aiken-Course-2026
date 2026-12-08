# Bài 1: Kiến trúc CIP-68 Minting

Video đi kèm: [Building with Aiken - Bài 12.1: Kiến trúc CIP-68 & Các Pattern Cốt lõi](https://www.youtube.com/watch?v=T9iaky43uKo).

Bài này xây dựng mô hình tư duy trước khi đọc Aiken hoặc transaction builder: asset gồm những phần nào, metadata nằm ở đâu, mỗi thành phần của dApp làm gì và trạng thái thay đổi ra sao qua Mint, Update, Burn. Các ví dụ bám theo thiết kế trong Module 12; những ứng dụng CIP-68 khác có thể chọn chính sách quyền hạn và cách tổ chức dữ liệu khác.

## Mục tiêu bài học

Sau bài này, học viên có thể giải thích vì sao module dùng hai token cho một asset, lần theo mối quan hệ giữa reference token và metadata, phân biệt issuer/author với người đang giữ user token, mô tả luồng tổng quát từ form đến ledger, và nêu được giới hạn của cách thiết kế hiện tại. Bài tập trung vào kiến trúc và ý nghĩa của state; phần điều kiện Aiken cụ thể nằm trong [Bài 2](./bai_giang_2.md), còn transaction builder và frontend được trình bày ở [Bài 3](./bai_giang_3.md).

## 1. Bài toán và mô hình tài sản

Một NFT thường cần những thông tin để người dùng nhận biết và ứng dụng hiển thị, chẳng hạn tên, hình ảnh, mô tả hoặc thuộc tính. Nhưng tài sản có thể cần tiếp tục tồn tại trong khi một số thông tin mô tả được cập nhật. Nếu chỉ gắn mọi thứ vào một token duy nhất, ứng dụng phải cân nhắc đồng thời hai mục đích: người dùng cần một tài sản có thể nắm giữ/chuyển giao, còn ứng dụng cần một record có thể được tìm và cập nhật theo chính sách rõ ràng.

[CIP-0068](https://cips.cardano.org/cip/CIP-68) là tiêu chuẩn metadata dùng datum cho native asset trên Cardano, không chỉ riêng NFT. Chuẩn mô tả cách liên kết user token với reference NFT mang datum metadata; CIP-67 quy định cách mã hóa label vào asset name. Module dùng cặp label `100` và `222` để minh họa mô hình này:

| Thành phần | Prefix | Vai trò trong module | Vị trí thông thường |
|---|---:|---|---|
| Reference token | `100` | Định danh record chứa metadata | Store UTxO của smart contract |
| User token | `222` | Đại diện cho tài sản người dùng có thể nắm giữ/chuyển | Ví của người nhận |

Hai token không phải hai NFT độc lập. Chúng là hai phần có liên hệ của cùng một asset logic. Reference token giúp xác định UTxO chứa record; user token là phần người dùng tương tác như một tài sản trong ví. Cùng policy ID và cùng phần hậu tố cho phép ứng dụng liên kết đúng cặp. Prefix giúp phân biệt chức năng của từng token.

### Ví dụ nhận diện một cặp asset

Giả sử issuer tạo một asset có hậu tố `Dragon01` dưới policy `P`. Hai asset name sẽ có cùng phần hậu tố nhưng khác label:

```text
P + label 100 + Dragon01  -> reference NFT
P + label 222 + Dragon01  -> user token
```

Khi frontend tìm metadata của user token, nó không tìm datum trong chính user token ở ví người dùng. Thay vào đó, ứng dụng dùng policy và hậu tố để tìm reference token tại store address, rồi đọc datum từ UTxO đang giữ reference token đó. Mối liên kết này giúp một asset unit được chuyển từ Alice sang Bob mà record metadata vẫn nằm ở store.

Tên asset cũng không duy nhất trên toàn Cardano chỉ vì chuỗi hậu tố giống nhau. Asset unit được xác định bởi cả policy ID lẫn asset name. Nếu policy ID khác, `Dragon01` dưới hai policy là hai asset unit khác nhau. Module không xây dựng registry toàn mạng để khóa tên hoặc ngăn issuer khác dùng cùng chuỗi tên.

### CIP-25 và CIP-68: metadata được đặt ở đâu?

Cả CIP-25 lẫn CIP-68 đều giúp các ứng dụng Cardano diễn giải metadata của asset, nhưng chúng đặt dữ liệu ở những vị trí khác nhau. CIP-25 thường gắn metadata vào transaction tạo asset. CIP-68 dùng một reference NFT để trỏ tới output chứa datum metadata; output này trở thành state mà ứng dụng có thể query, còn validator có thể kiểm tra khi transaction tham chiếu hoặc tiêu UTxO đó.

| Khía cạnh | CIP-25 | CIP-68 trong module |
|---|---|---|
| Vị trí metadata | Metadata của transaction mint | Datum của store UTxO chứa reference token |
| Cách tìm metadata | Đọc metadata gắn với transaction/asset | Tìm reference token rồi đọc datum ở UTxO tương ứng |
| Cập nhật dữ liệu | Không phải continuation datum của một UTxO | Có thể tiêu store UTxO cũ và tạo state mới theo luật validator |
| Quyền chỉnh sửa | Không định nghĩa quyền cập nhật state của ứng dụng | Validator và ứng dụng quyết định ai được cập nhật |

Điểm khác biệt không có nghĩa CIP-68 tự động làm metadata có thể sửa. Khả năng Update chỉ xuất hiện khi reference token được khóa bằng một script cho phép continuation phù hợp. Nếu script không cho phép tiêu output ấy, metadata sẽ không thể được cập nhật theo luồng này. Trong module, author phải ký Update và datum mới phải giữ nguyên author.

CIP-68 quy ước cách biểu diễn và tra cứu metadata, nhưng không tự quyết định ai được cập nhật record, có thu platform fee hay cách burn tài sản. Những quyền hạn đó do ứng dụng và validator thiết kế; trong module này, author trong datum được dùng làm căn cứ cho Update và Remove.

Có thể hình dung một record như sau:

```text
policy ID
  ├─ reference token: 100 + asset name
  │    └─ store UTxO + inline datum metadata
  └─ user token: 222 + asset name
       └─ ví người nhận
```

Khi asset được mint, transaction tạo cả hai token. Reference token được giữ tại store cùng datum; user token được gửi tới người nhận. Khi metadata thay đổi, app thay đổi store state mà không cần mint lại user token. Khi user token được chuyển sang ví khác, bản thân hành động chuyển token không tự thay đổi record hoặc author.

Mô hình này tách **quyền nắm giữ token** khỏi **quyền quản lý metadata**. Module chọn author được ghi trong record lúc Mint làm chủ thể có quyền Update và Remove. Đây là chính sách của project, không phải kết luận rằng mọi tài sản CIP-68 đều phải có cùng mô hình quyền hạn.

### Metadata là state công khai

Metadata được lưu trong datum gắn với reference token tại store UTxO. Datum là dữ liệu có cấu trúc mà contract và ứng dụng cùng diễn giải; nó không chỉ là một object JSON tùy ý. Trong module, record có các cặp key/value, trường `author` và version schema. Frontend mã hóa metadata trước khi đưa vào transaction; contract yêu cầu có thể giải mã datum theo kiểu CIP-68 và đọc được author.

Có thể chia dữ liệu thành ba nhóm để tránh gộp mọi thứ vào một khái niệm “metadata”:

| Nhóm dữ liệu | Ví dụ trong module | Dùng để làm gì? |
|---|---|---|
| Metadata hiển thị | `name`, `description`, `image` | Giao diện mô tả asset cho người dùng |
| Author | Payment key hash của issuer lúc Mint | Validator xác định ai được Update hoặc Remove |
| Version | Số version trong cấu trúc CIP-68 | Giúp parser biết schema datum đang dùng |

Các trường hiển thị có thể thay đổi qua Update theo logic ứng dụng, còn author được giữ nguyên trong implementation này. Version là một phần của cấu trúc record, không phải một quyền hạn. Ảnh hoặc nội dung lớn thường được tham chiếu bằng URI thay vì lưu toàn bộ bytes của file vào datum; khi đó blockchain lưu URI, còn tính sẵn sàng của file phụ thuộc nơi lưu trữ.

Vì datum và lịch sử transaction nằm trên blockchain, nên hãy xem chúng là dữ liệu công khai. Không đưa mnemonic, private key, thông tin cá nhân nhạy cảm hoặc dữ liệu cần giữ bí mật vào metadata. Nếu giá trị metadata trỏ tới nội dung ngoài chain, chẳng hạn ảnh qua URL, tính sẵn sàng của nội dung còn phụ thuộc hạ tầng lưu trữ bên ngoài; record on-chain không tự bảo đảm URL luôn tồn tại.

## 2. Các thành phần của dApp và ranh giới trách nhiệm

Một thao tác trong dApp không phải một hàm duy nhất. Nó đi qua các lớp khác nhau, mỗi lớp giải quyết một phần của vấn đề:

```text
Người dùng nhập dữ liệu
  -> frontend kiểm tra cơ bản và gọi ứng dụng
  -> off-chain builder query state, chuẩn bị transaction
  -> browser wallet hiển thị và ký
  -> transaction được submit lên Cardano
  -> ledger chạy kiểm tra giao thức và smart contract
  -> provider/indexer giúp ứng dụng đọc state mới
  -> frontend cập nhật giao diện
```

| Thành phần | Làm gì | Không làm gì |
|---|---|---|
| Người dùng | Nhập metadata, chọn action và quyết định có ký hay không | Không biến transaction sai thành hợp lệ |
| Frontend | Thu input, preview, hướng dẫn thao tác, hiển thị trạng thái | Không phải nguồn luật bảo vệ asset |
| Off-chain builder | Query UTxO, mã hóa dữ liệu, dựng inputs/outputs/redeemers/signers | Không quyết định cuối cùng transaction có được ledger chấp nhận |
| Browser wallet | Giữ private key, hiển thị yêu cầu và ký khi người dùng chấp thuận | Không thay validator hoặc tự tạo state on-chain |
| Provider/indexer | Giúp query UTxO, asset, metadata và transaction | Không quyết định transaction đúng theo contract |
| Smart contract | Kiểm tra invariant được lập trình cho Mint/Update/Remove | Không tạo UI, không ký và không tự query dịch vụ ngoài chain |
| Cardano ledger | Xác minh quy tắc protocol và đưa transaction hợp lệ vào chain | Không đảm bảo indexer/UI cập nhật tức thời |

Sự phân chia này quan trọng khi chẩn đoán lỗi. Nếu form báo input sai, đó có thể là validation phía UI. Nếu builder không tìm thấy UTxO, vấn đề có thể ở query hoặc state cũ. Nếu wallet từ chối, transaction chưa được ký. Nếu đã có transaction hash nhưng ledger reject, cần xem lỗi transaction/script. Nếu ledger đã xác nhận nhưng UI chưa hiện asset, cần kiểm tra indexer, parser và cache.

Hãy phân biệt bốn trạng thái:

| Trạng thái | Ý nghĩa |
|---|---|
| Built | Builder tạo unsigned transaction |
| Signed | Wallet ký transaction |
| Submitted | Transaction được gửi lên mạng và có thể nhận hash |
| Confirmed | Ledger ghi nhận transaction hợp lệ |

`Built` không đồng nghĩa `Signed`; `Submitted` không đồng nghĩa `Confirmed`. Một indexer chậm cũng không làm thay đổi kết quả xác thực của ledger. Giao diện tốt cần thể hiện đúng các trạng thái này thay vì báo thành công ngay khi builder trả về transaction.

### Issuer, author, holder và platform

Các vai trò sau không nên bị gộp thành một khái niệm:

- **Issuer** là danh tính dùng khi khởi tạo script/policy của module.
- **Author** là payment key hash được ghi trong datum lúc Mint và được dùng để kiểm soát Update/Remove.
- **Holder** là ví đang nắm user token ở thời điểm hiện tại.
- **Platform** là địa chỉ nhận phí theo cấu hình ứng dụng.

Khi Alice mint rồi chuyển user token cho Bob, Bob trở thành holder nhưng datum vẫn ghi author theo cấu hình lúc mint. Trong module này Bob không tự có quyền Update chỉ vì đã nhận user token. Ngược lại, author có thể vẫn quản lý record dù không còn nắm user token. Đây là một quyết định kiến trúc cần được giải thích rõ trong sản phẩm để tránh người dùng nghĩ rằng quyền quản lý tự động đi theo NFT.

## 3. Vòng đời của asset: Mint, Update và Burn

Một cách dễ hiểu state là theo dõi các UTxO trước và sau mỗi transaction. Cardano không sửa một UTxO tại chỗ: transaction tiêu các input hiện tại và tạo outputs mới. Vì thế “cập nhật metadata” thực tế là thay một store UTxO bằng một store UTxO tiếp diễn.

### Mint: tạo cặp token và record ban đầu

Trước Mint, form có thể đã chứa asset name và metadata, nhưng những dữ liệu đó mới chỉ tồn tại trong ứng dụng. Chúng chưa chứng minh asset đã có trên chain.

Trong transaction Mint theo module:

1. Builder xác định issuer, policy và store address.
2. User token prefix `222` được mint với quantity `1` và gửi đến người nhận.
3. Reference token prefix `100` được mint với quantity `1` và gửi tới store.
4. Store output chứa inline datum với metadata ban đầu và author.
5. Transaction có platform fee, funding inputs, required signer và collateral theo yêu cầu.
6. Wallet yêu cầu issuer ký; ledger và minting policy xác thực transaction.

Chỉ sau khi transaction được xác nhận mới có thể coi cặp token và record là state on-chain. Nếu người dùng mới thấy preview trong form hoặc transaction mới được submit, đó chưa phải bằng chứng asset đã tồn tại.

### Update: thay store state, giữ nguyên danh tính record

Update không phát hành lại cặp token. Transaction tiêu store UTxO cũ rồi tạo store UTxO mới, vẫn chứa reference token quantity `1` nhưng có datum metadata mới. User token không đổi chỉ vì record được cập nhật.

Quyền Update trong module gắn với author cũ. Transaction mới phải được author ký và output tiếp diễn phải giữ author đó. Vì UTxO cũ chỉ có thể bị tiêu một lần, dữ liệu có thể stale: ứng dụng query một reference UTxO, nhưng trước khi submit transaction khác đã Update hoặc Remove record. Khi ấy transaction dựng từ input cũ không còn phù hợp; ứng dụng phải query lại state thay vì retry mãi cùng một UTxO.

Sau Update thành công:

```text
store UTxO cũ (ref + datum cũ) -> bị tiêu
store UTxO mới (ref + datum mới) -> trở thành state hiện hành
user token -> không bị phát hành lại
```

Lịch sử cũ vẫn tồn tại trên chain; chỉ UTxO chưa bị tiêu mới đại diện state hiện hành.

### Burn/Remove: đóng record và đốt toàn bộ cặp

Module chọn cách Remove toàn phần. Transaction tiêu store UTxO, burn reference token `100` và burn user token `222`. Author ký và platform fee được kiểm tra theo logic on-chain.

Đây không phải thao tác đốt một phần quantity, cũng không phải chỉ xóa metadata nhưng giữ user token hoặc reference token lại. Nếu một ứng dụng muốn hỗ trợ loại bỏ record nhưng giữ token, hoặc burn chỉ một phần, đó là chính sách khác và cần thiết kế lại rule on-chain. Không nên giả định mọi dApp CIP-68 đều phải burn theo cách module này.

### So sánh state transition

| Trạng thái trước | Action | Thành phần thay đổi | Trạng thái sau |
|---|---|---|---|
| Chưa có record | Mint | Tạo reference `100`, user `222`, datum và fee output | Store có record; người nhận có user token |
| Có record | Update | Tiêu store UTxO cũ, tạo continuation với datum mới | Reference tiếp tục ở store; user token không đổi |
| Có record và cặp token | Burn/Remove | Tiêu store UTxO, burn cả `100` và `222` | Không còn record hay cặp token theo mô hình này |

## 4. Những giả định, giới hạn và đánh đổi

Thiết kế nào cũng tối ưu một số yêu cầu và đánh đổi ở những chỗ khác. Trước khi dùng mẫu này như blueprint cho sản phẩm, cần hiểu rõ các giới hạn của nó.

| Quyết định trong module | Lợi ích | Đánh đổi hoặc giới hạn |
|---|---|---|
| Tách reference token và user token | Metadata record không phụ thuộc trực tiếp vào ví đang giữ user token | App phải liên kết đúng cặp và tìm đúng record |
| Lưu metadata trong datum on-chain | State có thể kiểm tra và truy vấn từ blockchain | Dữ liệu công khai, transaction tốn phí và output có giới hạn |
| Author được ghi lúc Mint | Có danh tính rõ để kiểm tra quyền quản lý record | Quyền không tự chuyển khi user token đổi chủ |
| Policy/store phụ thuộc issuer/cấu hình | Tạo namespace theo script parameter | Không tạo tên duy nhất toàn Cardano |
| Query qua provider/indexer | Đơn giản hóa việc tìm asset cho frontend | Có thể trễ, lỗi hoặc không sẵn sàng |
| Thu platform fee trong transaction | Fee được kiểm tra cùng action | Cần phân biệt platform fee, network fee và minimum ADA |
| Remove burn toàn bộ cặp | Không để record/token rời rạc theo flow hiện tại | Không hỗ trợ xóa record mà vẫn giữ token |

Tên asset chỉ được kiểm tra trong namespace mà builder đang query. Nếu hai issuer có hai policy ID khác nhau, cùng một chuỗi tên vẫn tạo ra hai asset unit khác nhau. Module không cung cấp registry toàn mạng để giữ tên độc quyền.

### Quyền author và hệ quả khi mất khóa

Quyền Update/Remove gắn với payment key hash được ghi làm author tại thời điểm Mint, không tự chuyển cùng user token. Thiết kế này dễ hiểu và có thể kiểm tra bằng chữ ký, nhưng tạo ra một số hệ quả vận hành:

- Nếu author mất private key, holder vẫn có thể giữ và chuyển user token, nhưng không thể thay metadata hoặc thực hiện Remove theo chính sách hiện tại.
- Nếu private key của author bị lộ, người khác có thể tạo chữ ký hợp lệ cho các action mà validator cho phép, kể cả cập nhật metadata hoặc burn cặp token.
- Module không có cơ chế khôi phục author, nhiều chữ ký, guardian hay thời gian chờ trước khi thay đổi metadata.
- Muốn quyền đi theo holder, dùng multisig hoặc có quy trình khôi phục thì cần thiết kế lại datum và predicate; chỉ sửa giao diện không đủ để thay đổi quyền on-chain.

Do đó, cần quyết định trước khi phát hành asset xem author là cá nhân, tổ chức hay một script governance. Một private key đơn giản cho demo, nhưng không mặc nhiên là lựa chọn phù hợp cho bộ sưu tập hoặc tài sản cần tồn tại lâu dài.

Provider/indexer là thành phần phục vụ đọc dữ liệu, nên response có thể đến trễ hoặc có hình dạng không như ứng dụng mong đợi. Ứng dụng cần validate response và phân biệt lỗi query với state on-chain. Dữ liệu indexer không phải source of truth cho việc validator đã chấp nhận transaction hay chưa.

Fee cũng có nhiều loại:

- **Platform fee** là khoản trả theo cấu hình ứng dụng và được validator kiểm tra.
- **Network fee** là phí giao dịch Cardano.
- **Minimum ADA** là lượng ADA cần để output đáp ứng điều kiện ledger.

Một transaction có thể trả đúng platform fee nhưng vẫn thiếu ADA để hoàn tất output hoặc network fee. Tương tự, hiển thị phí trong UI không tự chứng minh output fee nằm đúng địa chỉ.

Trước khi thiết kế dApp, hãy quyết định: ai là author; quyền có đi theo holder không; metadata có field/version nào; field nào được cập nhật; Remove có burn toàn phần không; provider nào được dùng; UI phân biệt submit/confirm ra sao; và người dùng xác minh policy ID, store address, transaction hash ở đâu. Nếu những quyết định này chưa rõ, code frontend có thể trông hoàn thiện nhưng chính sách tài sản vẫn mơ hồ.

## 5. Ví dụ, câu hỏi tự kiểm tra và điểm chuyển sang bài sau

Hãy theo dõi “Dragon #001” qua ba trạng thái.

**Trước Mint:** Alice điền tên và metadata trên giao diện. Chưa có store UTxO, chưa có reference token, chưa có user token mới và chưa có transaction hash. Alice có thể sửa hoặc bỏ form mà không làm thay đổi blockchain.

**Sau Mint được xác nhận:** Store có reference token cùng datum. Người nhận có user token. Datum ghi author theo payment key hash của issuer. Transaction hash cho phép tra cứu giao dịch đã tạo state này. Nếu indexer chưa cập nhật, UI có thể chưa hiển thị ngay dù cần phân biệt độ trễ query với kết quả ledger.

**Sau Update được xác nhận:** Store UTxO cũ bị tiêu và UTxO mới được tạo với reference token cùng metadata mới. User token vẫn là tài sản người nhận đang nắm. Author vẫn giữ nguyên. Lịch sử transaction cho phép lần lại các state cũ; state hiện hành nằm trong UTxO mới chưa bị tiêu.

Từ ví dụ này, có thể tự kiểm tra:

1. Vì sao module cần cả reference token lẫn user token?
2. Metadata nằm ở đâu và thành phần nào giúp ứng dụng truy vấn nó?
3. Vì sao Update tạo UTxO mới thay vì sửa UTxO cũ?
4. Nếu Bob nhận user token từ Alice, Bob có tự trở thành author không?
5. Khác biệt giữa transaction đã submit và transaction đã được xác nhận là gì?
6. Nếu UI chưa thấy metadata, cần kiểm tra transaction, store UTxO, provider, parser hay component trước?
7. Cùng một tên asset dưới hai policy ID khác nhau có nhất thiết là cùng một asset không?
8. Burn/Remove trong module này kết thúc những thành phần nào?

Khi có thể trả lời các câu hỏi đó, bạn đã có mô hình kiến trúc để đọc code. Ở Bài 2, hãy chuyển mỗi khái niệm thành predicate cụ thể trong Aiken: pair token nào được chấp nhận, ai cần ký, output nào phải tồn tại và phí được xác minh như thế nào. Ở Bài 3, hãy lần theo cách frontend và builder tạo transaction để đáp ứng các điều kiện đó.
