# Bài 1: Giới thiệu kiến trúc CIP-68 Minting

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Nêu được bài toán metadata mà CIP-68 hướng tới.
2. Phân biệt vai trò của reference token và user token.
3. Mô tả nơi metadata được lưu và cách ứng dụng tìm metadata.
4. Trình bày kiến trúc tổng thể của dApp từ người dùng đến Cardano.
5. Giải thích luồng nghiệp vụ Mint, Update và Burn ở mức khái niệm.
6. Phân biệt người đang giữ NFT với tác giả có quyền quản lý metadata trong mô hình này.
7. Nhận biết ranh giới giữa frontend, dịch vụ off-chain, ví và smart contract on-chain.

Video đi kèm: [Building with Aiken - Bài 12.1: Kiến trúc CIP-68 & Các Pattern Cốt lõi](https://www.youtube.com/watch?v=T9iaky43uKo).

> Bài này chỉ giới thiệu khái niệm và kiến trúc, không đi vào mã nguồn. Phần code on-chain được trình bày ở Bài 2; phần off-chain và frontend được trình bày ở Bài 3.

## 1. Bài toán: NFT có metadata linh hoạt

Một NFT thường có các thông tin mô tả như tên, hình ảnh, mô tả hoặc thuộc tính. Với cách thiết kế đơn giản, metadata có thể gắn với tài sản theo cách khó cập nhật. Nếu muốn sửa dữ liệu, ứng dụng có thể phải tạo tài sản mới hoặc dựa vào một dịch vụ ngoài chuỗi để giữ thông tin mới nhất.

CIP-68 đưa ra một mô hình để lưu dữ liệu metadata trên Cardano và cho phép ứng dụng cập nhật dữ liệu theo những quy tắc đã định. Trong module này, tài sản được chia thành hai phần có liên hệ với nhau:

| Thành phần | Nhãn CIP-68 | Vai trò | Nơi thường được lưu trong module |
|---|---:|---|---|
| Reference token | 100 | Định danh bản ghi chứa metadata | UTxO tại địa chỉ store của smart contract |
| User token | 222 | Đại diện cho NFT người dùng nhận và có thể chuyển | Ví của người nhận |

Hai token có cùng policy ID và cùng phần tên logic; label 100 và 222 giúp phân biệt mục đích của chúng. Chúng không phải hai NFT độc lập. Reference token gắn với bản ghi metadata, còn user token là tài sản người dùng tương tác và chuyển giao.

## 2. Vì sao tách reference token và user token?

Hãy xem hai khía cạnh riêng:

- Người dùng cần một token để sở hữu, nhận và chuyển NFT.
- Ứng dụng cần một nơi có thể tra cứu metadata và thay đổi metadata khi người có quyền thực hiện cập nhật.

Nếu dùng một token duy nhất cho cả hai mục đích, việc chuyển token và quản lý metadata sẽ bị trộn lẫn. CIP-68 tách chúng ra:

- **User token** đại diện cho tài sản mà người dùng nắm giữ.
- **Reference token** nhận diện UTxO lưu metadata tương ứng.

Nhờ vậy, khi metadata được cập nhật, ứng dụng có thể thay state ở store mà không cần phát hành lại user token. Việc chuyển user token cũng không tự động thay nội dung metadata hay thay tác giả được ghi trong record.

Đây là cách module hiện thực hóa CIP-68; các ứng dụng khác có thể chọn chính sách quyền hạn và cách tổ chức dữ liệu khác.

## 3. Metadata nằm ở đâu?

Metadata được đặt trong datum đi cùng reference token ở một UTxO tại địa chỉ store của smart contract. Có thể hình dung record gồm:

- một tập các trường mô tả, ví dụ tên, hình ảnh và phần mô tả;
- thông tin tác giả được ghi nhận khi mint;
- phiên bản cấu trúc metadata.

Đây là dữ liệu có cấu trúc trên chain, không phải một JSON tùy ý mà smart contract không cần kiểm tra. Frontend và các dịch vụ đọc blockchain cần diễn giải cấu trúc ấy để hiển thị thông tin dễ hiểu cho người dùng.

Thông tin đã ghi on-chain có thể được đọc công khai. Không nên đưa mnemonic, private key, thông tin cá nhân nhạy cảm hoặc dữ liệu cần giữ bí mật vào metadata.

## 4. Kiến trúc tổng thể của dApp

Một thao tác trong dApp đi qua các thành phần sau:

| Thành phần | Trách nhiệm chính | Không chịu trách nhiệm |
|---|---|---|
| Người dùng | Nhập thông tin, chọn hành động và xem nội dung cần xác nhận | Không tự làm cho một giao dịch sai trở thành hợp lệ |
| Frontend | Hiển thị tài sản, nhận dữ liệu từ form, cung cấp trải nghiệm ký và theo dõi kết quả | Không phải nguồn luật cuối cùng cho giao dịch |
| Off-chain transaction builder | Tìm dữ liệu cần thiết, chuẩn bị các phần của transaction và tính toán giao dịch | Không thể bỏ qua quy tắc validator |
| Ví | Giữ khóa của người dùng, hiển thị yêu cầu và ký khi người dùng chấp thuận | Không thay thế việc kiểm tra của ledger |
| Provider hoặc indexer | Giúp truy vấn UTxO và thông tin tài sản; hỗ trợ ứng dụng đọc blockchain | Không quyết định giao dịch có hợp lệ theo smart contract hay không |
| Smart contract on-chain | Kiểm tra các điều kiện được định nghĩa cho mint, update và remove | Không tạo giao diện, không tự query dịch vụ ngoài chuỗi và không tự ký |
| Cardano ledger | Kiểm tra quy tắc giao thức và ghi nhận transaction hợp lệ | Không đảm bảo dữ liệu từ indexer luôn được cập nhật tức thời |

Luồng tổng quát:

1. Người dùng thao tác trên frontend.
2. Ứng dụng lấy dữ liệu cần thiết từ blockchain thông qua provider/indexer.
3. Off-chain builder chuẩn bị transaction theo hành động đã chọn.
4. Ví hiển thị transaction để người dùng xem xét và ký.
5. Transaction đã ký được gửi lên mạng Cardano.
6. Ledger thực thi các kiểm tra cần thiết, bao gồm smart contract khi có tương tác với script.
7. Frontend truy vấn lại dữ liệu để cập nhật trạng thái hiển thị.

Provider có thể gặp lỗi hoặc chậm cập nhật, khiến giao diện chưa thấy trạng thái mới. Điều đó khác với quy tắc của smart contract: provider phục vụ việc đọc và tích hợp, còn ledger mới quyết định transaction có được chấp nhận hay không.

## 5. Địa chỉ store, policy ID và issuer

Trong mô hình của module, người tạo asset được gọi là issuer. Thông tin nhận diện của issuer tham gia vào việc tạo policy và địa chỉ store tương ứng. Vì vậy, hai issuer khác nhau có thể có hai policy ID và hai store address khác nhau.

Điều này có nghĩa:

- Cùng một tên asset dưới hai policy ID khác nhau là hai asset unit khác nhau.
- Việc kiểm tra tên đã tồn tại chỉ có ý nghĩa trong phạm vi policy/store mà ứng dụng đang sử dụng.
- Module không có một registry chung cho toàn Cardano để giữ tên asset độc quyền.
- Tên asset không được bảo đảm duy nhất trên toàn mạng chỉ vì frontend đã kiểm tra trước khi tạo transaction.

Issuer và platform là hai vai trò riêng. Issuer tạo record và là tác giả được ghi trong metadata; platform là địa chỉ nhận khoản phí theo thiết kế của ứng dụng.

## 6. Vòng đời nghiệp vụ ở mức kiến trúc

### 6.1. Mint: tạo cặp token và record

Khi mint, hệ thống cần tạo cặp token liên quan, đặt reference token cùng metadata vào store, gửi user token cho người nhận, thu phí theo cấu hình và yêu cầu issuer ký.

Kết quả cần hiểu ở mức tài sản:

- Store giữ reference token và metadata tương ứng.
- Người nhận giữ user token.
- Transaction có thông tin chứng minh issuer đã chấp thuận việc mint.
- Có output thanh toán platform fee theo thiết kế của module.

### 6.2. Update: thay metadata nhưng giữ record

UTxO trên Cardano không được sửa trực tiếp tại chỗ. Khi update, transaction tiêu UTxO store cũ rồi tạo UTxO store mới. Bản ghi mới tiếp tục giữ reference token, nhưng chứa metadata mới.

Trong module, quyền update gắn với author được ghi khi tạo record. Việc user token được chuyển sang ví khác không tự chuyển quyền author.

### 6.3. Burn/Remove: kết thúc toàn bộ cặp

Module thiết kế thao tác remove theo kiểu burn toàn phần: xóa record store bằng cách tiêu UTxO tương ứng và burn cả reference token lẫn user token. Author phải ký và giao dịch phải trả phí theo điều kiện của ứng dụng.

Vì cả cặp bị burn, đây không phải thao tác đốt một phần số lượng token hay chỉ xóa metadata nhưng giữ lại reference token. Đây là lựa chọn thiết kế cụ thể của module, không phải quy tắc bắt buộc cho mọi dApp CIP-68.

## 7. Quyền sở hữu token và quyền quản lý metadata

Trong mô hình này, cần phân biệt:

- **Người giữ user token**: ví hiện có token đại diện cho NFT.
- **Author**: payment key hash được ghi nhận trong metadata record khi mint.

Người giữ user token có thể khác author nếu token được chuyển đi. Quyền update/remove trong project được ràng buộc với author, không tự động đi theo mỗi lần chuyển user token.

Giao diện có thể ẩn thao tác không phù hợp để người dùng dễ hiểu. Tuy nhiên, giao diện không phải lớp bảo vệ cuối cùng: transaction vẫn cần được smart contract kiểm tra trên chain. Ngược lại, việc ví giữ user token cũng không tự động chứng minh ví ấy có quyền sửa metadata.

## 8. Ranh giới tin cậy và các giả định

Khi phân tích một dApp, hãy hỏi:

1. Dữ liệu nào là state có thẩm quyền? Trong module này, record metadata gắn với store UTxO.
2. Ai có quyền thay đổi state? Author được ghi nhận và phải đáp ứng quy tắc của hợp đồng.
3. Vai trò nào ký giao dịch? Người dùng ký bằng ví của mình.
4. Thành phần nào chỉ hỗ trợ? Frontend, builder và provider giúp tạo/đọc giao dịch nhưng không thay validator.
5. Điều gì xảy ra nếu dữ liệu query bị cũ? Transaction có thể cần được dựng lại dựa trên UTxO mới.
6. Có thông tin nào công khai? Datum và lịch sử transaction trên blockchain không nên được coi là dữ liệu bí mật.

Một giao dịch được dựng thành công ở frontend chưa chắc được ledger chấp nhận. Ngược lại, frontend hoặc indexer bị gián đoạn không đồng nghĩa contract đã đổi quy tắc; đó có thể chỉ là lỗi ở tầng hiển thị hoặc truy vấn.

## 9. Phạm vi và giới hạn của mô hình

- Mỗi issuer có identity theo policy/store riêng; không có tên asset duy nhất toàn mạng.
- Quyền update/remove gắn với author; việc chuyển user token không đổi author.
- Burn chỉ đóng toàn bộ cặp reference/user token.
- Metadata được lưu công khai trên chain.
- Giao diện phụ thuộc dịch vụ đọc blockchain để cập nhật danh sách và chi tiết tài sản.
- Đây là mô hình phục vụ học tập. Triển khai thực tế cần đánh giá thêm khả năng phục hồi của dịch vụ, trải nghiệm người dùng, phí, chính sách metadata, quản trị khóa và threat model.

## 10. Ví dụ kiến trúc: tạo và cập nhật một asset

Alice muốn tạo một asset có tên “Dragon #001”:

1. Alice điền tên và các trường metadata trên giao diện.
2. Ứng dụng xác định issuer đang kết nối và chuẩn bị một transaction mint.
3. Ví của Alice hiển thị yêu cầu để Alice xem và ký.
4. Transaction tạo user token cho người nhận, reference token cùng metadata tại store và output phí.
5. Ledger kiểm tra transaction và ghi nhận các output nếu hợp lệ.
6. Ứng dụng truy vấn store để đọc metadata và hiển thị asset.
7. Khi Alice cập nhật mô tả, transaction mới tiêu store UTxO cũ và tạo UTxO mới giữ reference token cùng datum mới.
8. User token vẫn là tài sản người nhận đang nắm giữ; record mới tiếp tục ghi nhận author ban đầu.

Điểm quan trọng của ví dụ là mỗi thành phần làm đúng một phần việc: frontend thu thập và trình bày, builder chuẩn bị transaction, ví ký, provider hỗ trợ truy vấn, còn ledger và smart contract xác thực.

## 11. Câu hỏi tự kiểm tra

1. Vì sao mô hình tách reference token và user token?
2. Metadata của asset được tìm thấy thông qua thành phần nào?
3. Khi update, vì sao cần một UTxO mới thay vì sửa UTxO cũ?
4. Nếu Bob nhận user token từ Alice, Bob có tự trở thành author không? Vì sao?
5. Provider/indexer khác smart contract ở điểm nào?
6. Tại sao frontend kiểm tra quyền không thay được kiểm tra on-chain?
7. Một tên asset giống nhau dưới hai policy ID khác nhau có nhất thiết là cùng một asset không?
8. Burn trong module này kết thúc những thành phần nào?

## 12. Phân tích sâu một transaction dưới góc nhìn kiến trúc

Ở Bài 1, ta chưa cần đọc cách transaction được viết bằng code. Ta có thể hiểu transaction bằng cách hỏi ba câu hỏi kiến trúc:

1. **State nào đang được tiêu hoặc được tạo?** Với Mint, state store và cặp token mới được tạo. Với Update, store state cũ bị tiêu và state mới được tạo. Với Burn, store state bị đóng và cặp token bị burn.
2. **Ai phải đồng ý?** Ví thực hiện chữ ký của issuer/author theo action; quyền này khác với việc ai đang xem asset hoặc ai đang giữ user token.
3. **Ledger có thể tự xác minh điều gì?** Các quy tắc được mã hóa trong smart contract và điều kiện giao thức có thể được xác minh bởi ledger. Một lời hứa ở giao diện hoặc dữ liệu trả về từ indexer không thay thế được bước này.

### 12.1. Trước khi Mint: dữ liệu nào đã có, dữ liệu nào sắp được tạo?

Trước transaction Mint, ứng dụng biết dữ liệu do người dùng cung cấp, ví đang kết nối, network và cấu hình tích hợp. Ứng dụng cần dùng các dữ liệu ấy để đề xuất transaction:

- tên logic của asset;
- metadata ban đầu;
- issuer sẽ ký;
- nơi nhận user token;
- policy/store mà ứng dụng sẽ dùng;
- platform address và fee theo cấu hình.

Sau khi transaction hợp lệ, chain mới có reference token, user token và store record. Trước thời điểm đó, preview trong form chỉ là dữ liệu cục bộ của trình duyệt; nó chưa phải state on-chain và chưa phải bằng chứng rằng asset đã tồn tại.

### 12.2. Trong Mint: cùng một transaction nối các vai trò

Mint là điểm giao nhau của nhiều thành phần:

| Thành phần | Đóng góp vào Mint |
|---|---|
| Người dùng | Cung cấp tên và metadata, chọn ký hay từ chối |
| Frontend | Thu thập dữ liệu và cho xem preview |
| Builder | Chuẩn bị cặp token, store output, datum, fee và signer requirement |
| Ví | Ký transaction nếu người dùng chấp thuận |
| Validator | Kiểm tra các invariant của cặp và record |
| Ledger | Xác nhận transaction và tạo các UTxO mới |
| Provider/indexer | Giúp ứng dụng tìm và hiển thị kết quả sau đó |

Một thành phần không thể “làm thay” vai trò của thành phần khác. Chẳng hạn, frontend có thể hiển thị chữ “Mint thành công” quá sớm nếu thiết kế kém; nhưng chữ đó không tạo UTxO. Tương tự, provider trả về metadata không chứng minh chữ ký hoặc luật validator đã đúng.

### 12.3. Sau Mint: cách suy luận từ record đến màn hình

Khi asset đã được ghi nhận:

1. Reference token định danh store UTxO chứa metadata.
2. Provider/indexer cho ứng dụng tìm UTxO hoặc thông tin asset.
3. Ứng dụng diễn giải datum thành những trường có ý nghĩa đối với UI.
4. User token được hiển thị như phần tài sản người dùng có thể nắm giữ/chuyển.
5. Author được hiển thị như danh tính chịu trách nhiệm theo logic quản trị của project.

Nếu UI không hiển thị metadata, cần lần ngược theo chuỗi này: transaction có thành công không, reference output có tồn tại không, provider đã thấy output chưa, response có chứa datum không, parser có đọc đúng format không, cuối cùng component có render đúng field không.

## 13. Cùng một asset qua ba thời điểm

Hãy theo dõi asset “Dragon #001” qua ba thời điểm thay vì chỉ nhìn một transaction đơn lẻ.

### Thời điểm A: trước khi tạo

- Chưa có reference record của asset này trong store của issuer.
- Người dùng mới có metadata trong form.
- Chưa có transaction hash.
- Chưa có người nhận nào có user token vừa được mint.

Thông tin trong form có thể bị thay đổi hoặc bỏ đi mà không ảnh hưởng tới blockchain.

### Thời điểm B: sau khi Mint được xác nhận

- Store có reference token và datum metadata.
- Ví người nhận có user token.
- Transaction hash cho phép tra cứu lần mint.
- Author được ghi trong record.

Đây là thời điểm ứng dụng có thể query chain để xây dựng giao diện asset. Một lần submit đơn thuần chưa đủ để kết luận đã tới trạng thái này.

### Thời điểm C: sau khi Update được xác nhận

- Reference UTxO cũ đã được tiêu.
- Reference token tiếp tục xuất hiện trong output store mới.
- Datum mới thay cho datum cũ trong state hiện hành.
- User token vẫn đại diện asset; nó không phải được phát hành lại chỉ vì metadata đổi.
- Transaction history có thêm một lần chuyển state.

Trong mô hình UTxO, lịch sử cũ không bị viết lại. State hiện hành được xác định từ UTxO chưa bị tiêu; lịch sử transaction cho phép lần theo các state trước.

## 14. Tình huống phân biệt quyền và trạng thái

### Tình huống 1: Người giữ token không phải author

Alice mint asset, sau đó gửi user token cho Bob. Bob có thể là holder hiện tại. Tuy nhiên, record vẫn ghi author theo lúc Mint. Khi Bob xem metadata, ứng dụng có thể đọc record bình thường; điều đó không đồng nghĩa Bob được quyền Update.

### Tình huống 2: Ví của Alice kết nối sai network

Alice có đúng private key nhưng mở ứng dụng trên network khác. Provider có thể truy vấn một chain khác hoặc địa chỉ/script được suy ra khác. Kết quả “không thấy asset” không chứng minh asset đã bị xóa; trước hết phải xác nhận network và môi trường ứng dụng.

### Tình huống 3: Builder thành công, indexer chưa cập nhật

Transaction đã submit và có hash, nhưng danh sách asset chưa đổi. Có thể transaction đang chờ xác nhận hoặc indexer chưa lập chỉ mục. Cần phân biệt trạng thái transaction trên chain với trạng thái cache/query của UI.

### Tình huống 4: UI ẩn thao tác

UI có thể ẩn nút Update khi author không khớp ví. Đây là cách hướng dẫn người dùng, không phải bằng chứng độc lập về quyền. Nếu một client khác vẫn dựng transaction, validator vẫn phải kiểm tra signer và state.

## 15. Quyết định kiến trúc và đánh đổi

| Quyết định | Lợi ích | Đánh đổi/câu hỏi cần cân nhắc |
|---|---|---|
| Tách reference token và user token | Metadata record không phụ thuộc trực tiếp vào ví đang giữ user token | Ứng dụng phải liên kết đúng cặp và query đúng reference record |
| Lưu metadata on-chain | Dữ liệu có thể được xác minh và truy xuất từ chain | Dữ liệu công khai, phát sinh chi phí và giới hạn kích thước |
| Ghi author lúc Mint | Có danh tính để kiểm tra quyền quản trị metadata | Quyền không tự chuyển theo user token; cần giải thích rõ với người dùng |
| Mỗi issuer có policy/store riêng | Phân tách namespace theo issuer | Không tạo được tên độc quyền toàn mạng chỉ bằng mô hình này |
| Dùng provider/indexer để query | Frontend truy vấn thuận tiện hơn | Dữ liệu có thể trễ, lỗi hoặc không sẵn sàng; cần xử lý trạng thái query |
| Thu platform fee trong transaction | Fee được gắn với từng action theo thiết kế | Cần phân biệt platform fee với network fee và minimum ADA |

Không có một kiến trúc duy nhất phù hợp mọi sản phẩm. Khi thay đổi một lựa chọn, hãy xem xét ảnh hưởng tới policy ID, store address, quyền update, cách query, trải nghiệm ví và khả năng tương thích dữ liệu cũ.

## 16. Câu hỏi kiến trúc khi bắt đầu thiết kế một CIP-68 dApp

Trước khi viết code, nhóm phát triển nên thống nhất:

1. Asset name được giới hạn và chuẩn hóa như thế nào?
2. Metadata gồm field nào, version ra sao, giới hạn kích thước thế nào?
3. Ai là author và author có được chuyển giao hay không?
4. Việc chuyển user token có ảnh hưởng tới quyền quản lý record không?
5. Update có được phép xóa hoặc thêm field metadata không?
6. Burn đóng cả cặp hay chỉ đóng reference record?
7. Platform fee là bao nhiêu, ai nhận và có thay đổi theo thời gian không?
8. DApp query trạng thái từ provider nào và phản ứng ra sao nếu provider lỗi?
9. Giao diện phân biệt “đã submit” và “đã xác nhận” như thế nào?
10. Người dùng có thể xác minh policy ID, store address và transaction hash ở đâu?

Nếu chưa trả lời được các câu hỏi này, việc bắt đầu từ form hoặc transaction builder dễ tạo ra một ứng dụng có UX đẹp nhưng chính sách tài sản không rõ.

## 17. Tóm tắt

- CIP-68 tách reference token lưu record metadata khỏi user token đại diện tài sản có thể chuyển.
- Metadata nằm cùng reference token trong store UTxO.
- Mint tạo cặp và record; Update thay store state; Burn/Remove kết thúc toàn bộ cặp theo thiết kế module.
- Issuer, author, người giữ user token và platform là các vai trò cần phân biệt.
- Frontend, builder, ví và provider hỗ trợ người dùng; ledger cùng smart contract quyết định tính hợp lệ on-chain.
- Bài 1 tập trung vào kiến trúc. Hãy chuyển sang Bài 2 để xem các quy tắc on-chain và Bài 3 để theo dõi off-chain/frontend.

## 18. Bài tập cuối bài

Các bài tập dưới đây chỉ yêu cầu phân tích kiến trúc và giải thích bằng lời; không cần viết code.

### Bài tập 1: Vẽ sơ đồ kiến trúc

Vẽ sơ đồ một dApp CIP-68 gồm người dùng, frontend, off-chain builder, ví, provider/indexer, smart contract và Cardano ledger. Thể hiện:

1. Thành phần nào nhận metadata do người dùng nhập?
2. Thành phần nào query reference UTxO?
3. Thành phần nào giữ khóa và ký?
4. Thành phần nào xác thực transaction?
5. Dữ liệu nào quay trở lại frontend sau khi transaction được submit?

**Gợi ý tự kiểm tra:** Ví giữ khóa; builder chuẩn bị transaction; provider giúp đọc/gửi dữ liệu; validator và ledger quyết định transaction có hợp lệ hay không. Frontend không được tự tuyên bố transaction thành công chỉ vì đã gọi builder.

### Bài tập 2: So sánh reference token và user token

Điền bảng sau bằng lời của bạn:

| Câu hỏi | Reference token | User token |
|---|---|---|
| Nhãn CIP-68 |  |  |
| Vai trò chính |  |  |
| Được giữ ở đâu trong mô hình module? |  |  |
| Có đi cùng metadata record không? |  |  |
| Có thể được chuyển cho người dùng không? |  |  |

Sau đó giải thích vì sao update metadata không cần mint lại user token.

### Bài tập 3: Phân tích luồng Update

Giả sử Alice đã mint asset và sau đó sửa trường mô tả:

1. UTxO nào bị tiêu?
2. UTxO nào được tạo mới?
3. Reference token nằm ở đâu sau update?
4. User token có cần bị tiêu hoặc mint lại không?
5. Vì sao không thể nói rằng ứng dụng “sửa trực tiếp datum cũ”?

Viết câu trả lời theo thứ tự trước transaction và sau transaction.

### Bài tập 4: Ai là author?

Alice mint asset, sau đó chuyển user token cho Bob. Hãy phân tích ba tình huống:

- Bob xem metadata.
- Bob muốn update metadata.
- Alice muốn update metadata sau khi đã chuyển user token.

Nêu rõ đâu là hành động đọc, đâu là quyền quản trị record, và vì sao người đang giữ user token không nhất thiết là author.

### Bài tập 5: Phân biệt vai trò của các thành phần

Với mỗi phát biểu, ghi thành phần chịu trách nhiệm chính: frontend, builder, ví, provider/indexer, validator hoặc ledger.

1. Hiển thị form metadata.
2. Chuyển asset name thành biểu diễn dùng trong transaction.
3. Giữ private key của người dùng.
4. Ký transaction sau khi người dùng chấp thuận.
5. Tra cứu UTxO tại store address.
6. Kiểm tra author có ký update hay không.
7. Ghi transaction hợp lệ thành state mới trên chain.
8. Hiển thị metadata đã query lại cho người dùng.

### Bài tập 6: Nhận diện ranh giới tin cậy

Một người dùng nói: “Giao diện đã hiện nút Update nên chắc chắn tôi có quyền cập nhật.” Hãy giải thích vì sao kết luận này chưa đủ. Trong câu trả lời, phân biệt:

- kiểm tra điều kiện để hiển thị nút;
- transaction được builder tạo;
- chữ ký thực sự của ví;
- điều kiện validator kiểm tra on-chain.

### Bài tập 7: Phân tích một lỗi query

Sau khi Alice submit Mint và nhận transaction hash, asset chưa xuất hiện trong danh sách giao diện. Liệt kê ít nhất bốn khả năng cần kiểm tra trước khi kết luận contract có lỗi.

**Gợi ý:** Xác nhận transaction trên chain, độ trễ indexer, đúng network, đúng policy ID/asset unit, đúng store address và khả năng parser đọc metadata.

### Bài tập 8: Giới hạn của tên asset

Hai issuer khác nhau cùng tạo asset tên “Dragon #001”. Giải thích khi nào chúng là hai asset khác nhau và vì sao kiểm tra tên tại frontend không thể bảo đảm tên duy nhất toàn Cardano.

### Sản phẩm cần hoàn thành

Viết một trang ghi chú hoặc trình bày miệng 3–5 phút gồm sơ đồ kiến trúc, luồng Mint/Update/Burn và phần giải thích quyền của author. Không đưa code vào bài tập này; mục đích là xác nhận bạn hiểu kiến trúc trước khi sang bài đọc validator.
