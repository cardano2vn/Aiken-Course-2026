# Bài 1: Kiến trúc Crowdfund và các pattern cốt lõi

> Video: [Building with Aiken - Bài 10.1: Kiến trúc Crowdfunding và các pattern cốt lõi](https://www.youtube.com/watch?v=EGWiRgjYDo0)

## Mục tiêu bài học

Sau bài này, học viên có thể:

1. Giải thích bài toán gây quỹ có điều kiện và phân biệt các vai trò trong campaign.
2. Mô tả campaign state được lưu trong UTxO và datum như thế nào.
3. Phân biệt campaign deposit với contribution, collateral và wallet funding.
4. Tính tổng contribution và xác định campaign đạt goal hay đã hết hạn.
5. Mô tả vòng đời Create, Donate, Reclaim và Withdraw bằng ngôn ngữ kiến trúc.
6. Giải thích vì sao campaign có identity token và UTxO seed.
7. Phân biệt trách nhiệm frontend, off-chain builder, wallet, provider/indexer, validator và ledger.
8. Nêu giới hạn của mô hình hiện tại trước khi thiết kế thêm tính năng.

> Bài 1 chỉ giới thiệu kiến trúc và khái niệm, không đi vào code. Bài 2 phân tích validator on-chain; Bài 3 theo dõi off-chain, transaction builder và frontend.

## 1. Bài toán: quỹ cộng đồng với điều kiện hoàn tiền

Một campaign gây quỹ cho phép nhiều người đóng góp ADA để đạt một mục tiêu trong khoảng thời gian nhất định. Nếu đạt mục tiêu, beneficiary được nhận quỹ. Nếu hết thời hạn mà chưa đạt mục tiêu, mỗi contributor có thể lấy lại khoản đã được ghi nhận cho mình.

Campaign cần trả lời một số câu hỏi quan trọng:

- Ai là người nhận tiền nếu campaign thành công?
- Mục tiêu gây quỹ là bao nhiêu?
- Đóng góp được nhận đến thời điểm nào?
- Mỗi contributor đã đóng góp tổng cộng bao nhiêu?
- Điều gì ngăn dữ liệu beneficiary, goal hoặc deadline bị thay đổi giữa chừng?
- Khi nào campaign được phép rút tiền, hoàn tiền hoặc đóng?

Trong module này, campaign được xây dựng như state trên Cardano. Tiền và trạng thái không được giữ trong một database trung tâm có quyền quyết định cuối cùng; ứng dụng đọc state từ blockchain và đề xuất transaction. Transaction chỉ hợp lệ nếu đáp ứng quy tắc on-chain.

## 2. Các vai trò trong campaign

| Vai trò | Trách nhiệm | Điều cần phân biệt |
|---|---|---|
| Creator | Khởi tạo campaign, chọn beneficiary, goal và deadline | Trong flow frontend hiện tại, creator cũng phải là beneficiary |
| Beneficiary | Nhận tiền sau khi campaign đạt mục tiêu | Phải là địa chỉ có payment key hash để validator xác minh chữ ký |
| Contributor | Đóng góp ADA và có thể reclaim khi campaign thất bại | Contribution được theo dõi theo payment key hash |
| Frontend | Thu thập dữ liệu, hiển thị campaign và cho phép người dùng khởi tạo action | Nút được hiển thị không phải bằng chứng giao dịch hợp lệ |
| Off-chain builder | Query UTxO, dựng input/output, datum, redeemer và validity range | Không có quyền bỏ qua validator |
| Wallet | Giữ khóa của người dùng, ký transaction sau khi được chấp thuận | Không nên gửi seed phrase lên server |
| Provider/indexer | Giúp truy vấn UTxO, asset và transaction | Có thể trễ hoặc lỗi; không phải nơi định nghĩa luật campaign |
| Validator | Kiểm tra các điều kiện của transaction campaign | Không tự hiển thị UI, query campaign hay ký transaction |
| Ledger | Xác minh quy tắc giao thức và ghi nhận transaction hợp lệ | Là nguồn xác nhận state on-chain |

Một campaign là sự phối hợp giữa các vai trò này. Frontend tạo trải nghiệm; builder dựng transaction; ví chứng minh sự đồng ý của người dùng; validator kiểm tra logic; ledger ghi nhận kết quả.

## 3. Campaign state nằm ở đâu?

Cardano dùng mô hình EUTxO. Mỗi UTxO chưa bị tiêu là một output có địa chỉ và value; output ở script address có thể mang datum mô tả state của campaign.

Campaign UTxO có thể chứa:

- ADA bị khóa tại script;
- một identity token nhận diện campaign;
- datum ghi danh sách contribution cùng beneficiary, goal và deadline.

UTxO là bất biến sau khi được tạo. Khi một action làm thay đổi campaign, transaction tiêu UTxO hiện tại rồi tạo UTxO mới với state tiếp theo. Nếu campaign kết thúc, transaction có thể tiêu UTxO mà không tạo output campaign tiếp diễn.

### 3.1. Vì sao không giống một hàng trong database?

Trong database thông thường, ứng dụng có thể cập nhật một hàng tại chỗ. Với EUTxO, state mới được hình thành bằng cách tiêu output cũ và tạo output mới. Điều này đem lại một lợi ích quan trọng: transaction phải chỉ rõ state đầu vào và state đầu ra, để validator có thể kiểm tra quan hệ giữa hai state.

Hệ quả thực tế là:

- Mỗi state hiện hành được xác định bởi UTxO chưa bị tiêu.
- Một campaign có thể có nhiều state lịch sử, nhưng chỉ state mới nhất còn unspent là state hiện tại.
- Hai transaction cùng tiêu một campaign UTxO sẽ cạnh tranh; không thể cả hai cùng tiêu thành công cùng một input.
- Sau khi một transaction thành công, client còn lại cần query state mới rồi dựng lại transaction.

### 3.2. Campaign reference và identity

Ứng dụng cần biết UTxO nào tương ứng với campaign người dùng vừa chọn. Định danh tham chiếu tới UTxO có transaction hash và output index; identity token giúp nhận diện campaign trong transaction và lọc UTxO ở script address.

Không nên nhầm:

- **Campaign reference**: tham chiếu tới một UTxO state cụ thể tại một thời điểm.
- **Identity token**: native asset nhận diện campaign qua các state tiếp diễn.
- **Datum**: nội dung state, gồm các điều khoản và contributions.

Sau Donate/Reclaim, campaign reference thay đổi vì UTxO cũ bị tiêu và UTxO mới được tạo, nhưng identity token vẫn được giữ nếu campaign còn hoạt động.

## 4. Datum và mô hình dữ liệu

Datum của campaign chứa bốn nhóm thông tin:

| Trường | Ý nghĩa | Vai trò trong luồng |
|---|---|---|
| Contributions | Danh sách payment key hash và tổng lovelace tương ứng | Tính tổng quỹ, xác định ai được reclaim |
| Beneficiary | Địa chỉ nhận tiền nếu campaign thành công | Xác định signer và payout của Withdraw |
| Goal | Mục tiêu gây quỹ, tính bằng lovelace | Xác định campaign đã đạt mục tiêu chưa |
| Deadline | Mốc kết thúc gây quỹ, lưu dưới dạng Unix milliseconds | Đối chiếu với validity range của transaction |

Datum không lưu riêng status như Funding, Successful hoặc Failed. Ứng dụng suy ra trạng thái từ contributions, goal và deadline.

### 4.1. Vì sao lưu payment key hash cho contributor?

Mỗi contribution được gắn với payment key hash thay vì dựa vào chuỗi địa chỉ hiển thị. Payment key hash là định danh dùng để xác minh chữ ký. Nếu contributor góp nhiều lần từ cùng một payment key hash, các khoản đó được cộng dồn vào cùng một entry.

Điều này cho phép ứng dụng:

- xác định ví hiện tại có contribution hay không;
- cộng khoản donate mới vào khoản đã có;
- hoàn đúng khoản được ghi nhận cho contributor đó;
- yêu cầu chữ ký từ đúng key khi reclaim.

Địa chỉ đầy đủ có thể chứa cả payment credential và stake credential; payment key hash là phần cần cho việc xác thực signer. Hai khái niệm này có liên quan nhưng không thể thay thế nhau trong mọi phép so sánh.

### 4.2. Tổng contribution được suy ra

Tổng tiền góp được tính bằng cách cộng tất cả quantity trong danh sách contributions. Không có trường total độc lập trong datum cần được cập nhật riêng.

Lợi ích:

- Tổng được suy ra từ các khoản của từng người.
- Có thể xác định số tiền refund của từng contributor.
- Không phải duy trì hai con số độc lập là total và các khoản chi tiết.

Trách nhiệm đi kèm:

- Mỗi Donate phải cập nhật đúng contribution tương ứng với lượng ADA tăng trong script UTxO.
- Mỗi Reclaim phải xóa đúng entry và giảm ADA script đúng bằng khoản hoàn nếu campaign còn tiếp diễn.
- Validator phải ngăn thay đổi không liên quan tới contributor đang donate/reclaim.

Nếu danh sách và số ADA trong UTxO lệch nhau, campaign state không còn đáng tin và transaction phải bị từ chối.

## 5. Đơn vị tiền và thời gian

Trên Cardano, ADA được biểu diễn trong transaction bằng lovelace. Một ADA bằng một triệu lovelace. Goal, contribution và lượng ADA trong output đều cần được hiểu theo cùng một đơn vị khi so sánh.

Deadline được lưu như Unix milliseconds, còn transaction được giới hạn bằng validity range theo slot của network. Builder chuyển mốc thời gian sang slot; ledger kiểm tra transaction có nằm trong khoảng hiệu lực hợp lệ hay không.

### 5.1. Bốn loại ADA/UTxO không nên nhầm lẫn

| Khái niệm | Ý nghĩa | Có được tính là contribution không? |
|---|---|---:|
| Campaign deposit | ADA ban đầu được đặt trong campaign UTxO để duy trì output | Không |
| Contribution | ADA contributor đóng góp, được phản ánh trong datum | Có |
| Wallet funding UTxO | UTxO ADA của ví dùng để trả phí và cân bằng transaction | Không |
| Collateral | UTxO được khai báo cho transaction Plutus theo quy tắc ledger | Không |

Campaign deposit tối thiểu là 2 ADA trong builder hiện tại. Collateral hiện được chọn từ UTxO chỉ chứa ADA với lượng tối thiểu 5 ADA. Đây là hai điều kiện triển khai của demo, không phải cùng một khoản và không được cộng vào total contribution.

### 5.2. Ví dụ tính trạng thái

Giả sử goal là 100 ADA. Alice góp 60 ADA, Bob góp 25 ADA. Tổng là 85 ADA nên campaign chưa đạt goal. Nếu Alice góp thêm 15 ADA, khoản của Alice trở thành 75 ADA và tổng đạt 100 ADA. Campaign khi đó có thể được beneficiary withdraw nếu các điều kiện chữ ký và transaction khác hợp lệ.

Nếu tổng vẫn là 95 ADA khi qua deadline, campaign thất bại theo điều kiện của demo. Alice và Bob có thể reclaim từng khoản riêng; mỗi lần reclaim tạo state tiếp diễn nếu vẫn còn contributor khác.

Campaign deposit không thuộc các con số contribution ở ví dụ trên. Khi withdraw, validator yêu cầu beneficiary nhận ít nhất toàn bộ ADA trong campaign input, bao gồm cả deposit đang nằm trong output đó. Khi reclaim người cuối, phần ADA còn dư được đưa vào transaction balancing/change theo flow builder hiện tại; không nên nhầm điều này với amount contribution ghi trong datum.

## 6. Trạng thái campaign được suy ra

Ba điều kiện chính để hiểu state:

- Tổng contribution nhỏ hơn goal và chưa qua deadline: campaign còn nhận Donate.
- Tổng contribution đạt hoặc vượt goal: campaign thành công và beneficiary có thể Withdraw.
- Deadline đã qua nhưng tổng vẫn dưới goal: campaign thất bại và contributor có thể Reclaim.

State này không phải một trường status độc lập. Nếu lưu status riêng, nó có thể mâu thuẫn với tổng contribution hoặc deadline. Suy ra state từ dữ liệu giúp giảm khả năng dữ liệu tự mâu thuẫn.

### 6.1. Goal đạt trước deadline

Trong UI, campaign được xem là đạt mục tiêu khi tổng contribution lớn hơn hoặc bằng goal. Builder chuẩn hiện tại từ chối Donate nếu đã đạt goal. Withdraw không yêu cầu campaign vẫn còn trước deadline; điều kiện cốt lõi là goal đạt và beneficiary ký.

### 6.2. Hết deadline nhưng chưa đạt goal

Contributor có thể yêu cầu reclaim khoản của chính mình. Validator dùng validity range để xác minh transaction xảy ra sau deadline, không tin vào đồng hồ của trình duyệt.

### 6.3. Thời điểm biên

Điều kiện thời gian thường có các điểm biên quan trọng:

- Donate phải có cận trên của validity range không muộn hơn deadline.
- Reclaim phải có cận dưới chứng minh đã qua deadline; đúng tại deadline chưa đủ để thỏa điều kiện “sau deadline”.
- UI có thể dùng đồng hồ để ẩn/hiện nút, nhưng đó chỉ là hướng dẫn; validator kiểm tra validity range mà ledger đánh giá.

Khi debug, hãy so sánh mốc deadline đã lưu, thời gian/slot trong validity range và cách UI diễn giải thời điểm. Không nên giả định đồng hồ máy tính là nguồn xác thực.

## 7. Identity token và seed UTxO

Nhiều campaign có thể cùng nằm tại một script address. Chỉ biết địa chỉ script chưa đủ để phân biệt campaign nào đang được chọn. Module dùng một identity token cho mỗi campaign.

Ở mức khái niệm, quá trình tạo identity diễn ra như sau:

1. Builder chọn một wallet UTxO làm seed.
2. Seed được định danh bằng transaction hash và output index.
3. Tên identity token được tạo từ biểu diễn đã serialize của seed.
4. Transaction phải tiêu seed khi mint identity token.
5. Identity token được giữ trong campaign UTxO.
6. Khi campaign còn hoạt động, token tiếp tục ở state mới.
7. Khi Withdraw hoặc contributor cuối cùng Reclaim đóng campaign, identity token bị burn.

Vì một UTxO chỉ có thể bị tiêu một lần, seed giúp định danh riêng campaign và ngăn cùng seed được tái sử dụng để tạo campaign khác. Identity token không đại diện cho ADA gây quỹ; nó chỉ nhận diện campaign state.

## 8. Vòng đời campaign qua bốn hành động

### 8.1. Create

Creator chọn beneficiary, goal, deadline và deposit. Campaign bắt đầu với contribution rỗng, có identity token và UTxO được khóa ở script address. Trong frontend hiện tại, ví tạo campaign phải trùng payment key hash với beneficiary; đây là giới hạn flow của ứng dụng.

### 8.2. Donate

Contributor gửi một lượng ADA dương trước deadline. Campaign UTxO cũ bị tiêu và state mới được tạo:

- ADA trong script tăng đúng lượng donate;
- entry contributor mới được thêm hoặc entry cũ được cộng dồn;
- beneficiary, goal và deadline không đổi;
- identity token vẫn còn trong campaign UTxO.

### 8.3. Reclaim

Sau deadline, nếu campaign chưa đạt goal, contributor ký để lấy lại khoản của mình:

- entry của contributor bị xóa khỏi datum;
- contributor nhận ADA tối thiểu bằng khoản được ghi nhận;
- nếu còn contributor, campaign UTxO mới tiếp tục tồn tại và giữ identity token;
- nếu đây là contributor cuối, campaign đóng và identity token bị burn.

### 8.4. Withdraw

Khi tổng contribution đạt goal, beneficiary ký để nhận số ADA đang khóa trong campaign UTxO. Campaign UTxO bị tiêu, payout tới beneficiary phải đủ lượng ADA trong input, và identity token bị burn. Đây là cách đóng campaign thành công.

## 9. Campaign state và tiền phải nhất quán

Campaign có hai biểu diễn liên quan:

1. **Danh sách đóng góp trong datum**: ai đã góp bao nhiêu.
2. **Lượng ADA ở script UTxO**: tiền thực tế đang bị khóa.

Mỗi transition cần cập nhật chúng đồng bộ:

| Action | Thay đổi datum | Thay đổi ADA script |
|---|---|---|
| Create | Contribution rỗng | Tạo deposit ban đầu |
| Donate | Thêm/cộng contribution của signer | Tăng đúng delta |
| Reclaim còn contributor | Xóa đúng một contribution | Giảm đúng amount được hoàn |
| Reclaim cuối cùng | Xóa contribution cuối | Campaign output đóng; identity bị burn |
| Withdraw | Không cần continuation datum | Payout toàn bộ ADA input; identity bị burn |

Nếu builder tạo datum mới nhưng không di chuyển đúng ADA, validator phải từ chối. Nếu chỉ chuyển ADA mà datum không ghi khoản đóng góp tương ứng, cũng phải từ chối. Đây là điểm trung tâm của mô hình campaign state.

## 10. Kiến trúc dApp và ranh giới tin cậy

Một thao tác trong Crowdfund đi qua các lớp:

1. Frontend nhận input và hiển thị campaign.
2. Off-chain builder query campaign UTxO, decode datum và chuẩn bị transaction.
3. Wallet hiển thị yêu cầu ký cho người dùng.
4. Provider hỗ trợ query, evaluation hoặc submit theo tích hợp.
5. Cardano ledger kiểm tra transaction.
6. Validator kiểm tra các điều kiện campaign.
7. Frontend query lại state mới để cập nhật màn hình.

### 10.1. Điều gì đáng tin ở mỗi lớp?

- Frontend có thể hiển thị sai hoặc bị thay đổi; không phải nơi bảo vệ tiền.
- Builder có thể dựng giao dịch hợp lý nhưng vẫn có thể nhận state cũ.
- Wallet giữ khóa và tạo chữ ký, nhưng chữ ký không chứng minh mọi điều kiện campaign đúng.
- Provider giúp lấy dữ liệu nhưng có thể trễ, lỗi hoặc không đầy đủ.
- Validator enforce các điều kiện on-chain, nhưng không biết UI đã hiển thị nội dung gì cho người dùng.
- Ledger ghi nhận transaction hợp lệ và xác định UTxO nào còn unspent.

Vì vậy, kiểm tra ở UI và builder hữu ích cho trải nghiệm, nhưng các luật quyết định quyền và số tiền phải được validator enforce.

## 11. Những giới hạn cần biết trước khi mở rộng

- Demo gây quỹ bằng ADA, chưa hỗ trợ nhiều native asset.
- Datum tập trung vào state campaign; tên/mô tả/hình ảnh campaign không nằm trong schema hiện tại.
- Campaign state tập trung vào một UTxO, nên các Donate/Reclaim đồng thời có thể cạnh tranh input.
- Builder từ chối Donate sau khi đạt goal, nhưng validator Donate hiện chưa tự kiểm tra tổng contribution trước Donate nhỏ hơn goal. Đây là khác biệt quan trọng giữa kiểm tra off-chain và on-chain, sẽ được phân tích ở Bài 2.
- Người tạo campaign trong flow UI hiện phải là beneficiary.
- Một contributor reclaim toàn bộ khoản đã ghi nhận, không reclaim một phần theo flow hiện tại.
- Refund và withdraw chịu giới hạn ADA, minimum UTxO, network fee và transaction balancing.
- Metadata không phải phần chính của datum campaign hiện tại; thêm metadata cần cân nhắc versioning và chi phí.
- Đây là demo học tập trên Preprod, không phải lời khẳng định rằng contract đã được kiểm toán hoặc sẵn sàng production.

## 12. Walkthrough kiến trúc: campaign của Alice

Alice tạo campaign goal 100 ADA, deadline trong tương lai và beneficiary là chính ví Alice.

1. Frontend nhận goal, deadline và beneficiary.
2. Builder chuẩn bị seed, identity token và campaign output.
3. Datum ban đầu có contribution rỗng; campaign UTxO có deposit và identity.
4. Alice ký Create; ledger xác nhận transaction.
5. Bob donate 40 ADA; campaign state mới ghi Bob 40 ADA và script value tăng cùng lượng.
6. Carol donate 60 ADA; tổng đạt goal.
7. Alice ký Withdraw; validator kiểm tra goal và payout.
8. Campaign UTxO bị đóng, identity token bị burn; beneficiary nhận tiền.

Nếu thay bước 6 thành Bob góp thêm 10 ADA nhưng deadline qua khi tổng mới 50 ADA, campaign không đạt goal. Bob và Carol reclaim từng khoản của mình. Sau mỗi lần reclaim, người kế tiếp cần dùng campaign UTxO mới, không dùng reference của state trước.

## 13. Gợi ý tự kiểm tra trước khi sang Bài 2

Trước khi đọc validator, hãy chắc rằng bạn có thể trả lời:

1. Total contribution được tính từ dữ liệu nào?
2. Vì sao campaign deposit không được cộng vào total?
3. Donate thay đổi những phần nào trong datum và script value?
4. Tại sao contributor reclaim cần ký?
5. Khi nào identity token được giữ, khi nào bị burn?
6. Tại sao validator cần kiểm tra validity range thay vì tin giờ trên trình duyệt?
7. Vì sao một campaign UTxO có thể tạo xung đột khi nhiều giao dịch đồng thời?
8. Kiểm tra nào hiện chỉ được builder thực hiện mà validator Donate chưa thực hiện?

## 14. Tóm tắt

- Campaign là state on-chain gồm UTxO, datum, ADA và identity token.
- Datum theo dõi contributions theo payment key hash, beneficiary, goal và deadline.
- State Funding/Successful/Failed được suy ra từ total contribution và thời gian.
- Donate tăng đồng thời script ADA và entry contributor; Reclaim xóa đúng entry và hoàn tiền; Withdraw đóng campaign cho beneficiary.
- Deposit, contribution, wallet funding và collateral là các khái niệm khác nhau.
- Frontend/builder hỗ trợ tạo giao dịch; validator và ledger là lớp xác thực cuối cùng.

## 15. Bài tập cuối bài

Các bài tập trong Bài 1 chỉ yêu cầu phân tích kiến trúc và giải thích bằng lời; chưa cần đọc hoặc viết code.

### Bài tập 1: Vẽ kiến trúc hệ thống

Vẽ sơ đồ có creator, contributor, beneficiary, frontend, builder, wallet, provider/indexer, validator và ledger. Dùng mũi tên để chỉ:

- ai gửi input metadata;
- ai query campaign state;
- ai ký transaction;
- ai kiểm tra transaction;
- dữ liệu nào quay về UI sau khi được ghi nhận.

**Tự kiểm tra:** sơ đồ phải thể hiện provider không thay validator, frontend không ký thay ví và builder không quyết định cuối cùng transaction hợp lệ.

### Bài tập 2: Tính state campaign

Campaign có goal 120 ADA, deposit 2 ADA và contributions:

- Alice: 40 ADA;
- Bob: 35 ADA;
- Carol: 25 ADA.

Trả lời:

1. Total contribution là bao nhiêu?
2. Deposit có được cộng vào total không?
3. Campaign đã đạt goal chưa?
4. Nếu deadline chưa qua, action nào có ý nghĩa?
5. Nếu deadline qua mà không có donate mới, action nào có thể dành cho contributors?

### Bài tập 3: Phân biệt bốn loại tiền/UTxO

Giải thích sự khác nhau giữa campaign deposit, contribution, wallet funding UTxO và collateral. Cho một ví dụ tình huống trong đó ví có contribution token/state nhưng thiếu collateral, hoặc có collateral nhưng không có UTxO funding phù hợp.

### Bài tập 4: Mô tả Create bằng sơ đồ

Không viết code; vẽ đầu vào và đầu ra của Create. Sơ đồ cần chỉ ra seed UTxO, identity token, script output, datum ban đầu, beneficiary signer và wallet funding. Giải thích vì sao datum ban đầu có contribution rỗng.

### Bài tập 5: Theo dõi Donate hai lần

Alice donate 10 ADA rồi donate thêm 15 ADA. Viết state contribution của Alice sau mỗi lần và mô tả script UTxO cũ/mới. Nêu điều gì cần giữ nguyên trong campaign datum giữa hai lần.

### Bài tập 6: Trình tự Reclaim

Campaign thất bại với Alice góp 10 ADA, Bob góp 20 ADA. Hãy mô tả:

1. Điều kiện để Alice reclaim.
2. State sau khi Alice reclaim trước.
3. Vì sao Bob cần query lại campaign state trước khi reclaim.
4. Điều gì xảy ra nếu Bob là contributor cuối.

### Bài tập 7: Phân biệt quyền và vai trò

Alice tạo campaign cho beneficiary là Bob. Trong UI hiện tại builder yêu cầu creator phải trùng beneficiary. Phân tích:

- Đây là giới hạn của product flow hay nguyên tắc bắt buộc cho mọi crowdfunding?
- Ai phải ký Donate?
- Ai phải ký Withdraw?
- Contributor thất bại cần chứng minh điều gì khi Reclaim?

### Bài tập 8: Phân tích ranh giới tin cậy

Một người dùng thay JavaScript trên trình duyệt để hiện nút Withdraw dù goal chưa đạt. Thành phần nào cần ngăn việc lấy tiền? Vì sao không thể chỉ dựa vào việc ẩn nút trên UI?

### Bài tập 9: Thời điểm biên

Giải thích bằng lời vì sao:

- Donate cần được chứng minh xảy ra không muộn hơn deadline.
- Reclaim cần được chứng minh xảy ra sau deadline.
- Đồng hồ của trình duyệt không đủ để xác thực thời gian giao dịch.

### Bài tập 10: Vẽ state transition

Vẽ campaign từ lúc chưa tồn tại đến:

1. Create;
2. một hoặc nhiều Donate;
3. nhánh thành công rồi Withdraw;
4. nhánh thất bại rồi nhiều Reclaim;
5. Reclaim cuối cùng đóng campaign.

Trên mỗi mũi tên, ghi người ký và thay đổi của identity token.

### Bài tập 11: Phân tích lỗi query

Transaction Donate đã có hash nhưng danh sách campaign chưa cập nhật. Liệt kê các nguyên nhân có thể thuộc chain, provider/indexer, cache frontend hoặc parser. Nêu cách kiểm chứng từng khả năng, không kết luận ngay là validator sai.

### Bài tập 12: Giới hạn và yêu cầu sản phẩm

Chọn một tính năng muốn bổ sung: metadata campaign, nhiều native asset, creator khác beneficiary, contribution nhiều lần hoặc donate sau khi goal đạt. Với mỗi tính năng, ghi:

- state nào cần thêm/thay đổi;
- quyền của ai bị ảnh hưởng;
- validator cần kiểm tra gì;
- frontend/provider cần thay đổi gì;
- test nào cần có.

### Sản phẩm cần hoàn thành

Nộp một sơ đồ kiến trúc, bảng trạng thái cho hai nhánh thành công/thất bại và câu trả lời cho ít nhất tám bài tập. Không cần code trong Bài 1; mục tiêu là thống nhất mô hình trước khi đọc on-chain ở Bài 2.
