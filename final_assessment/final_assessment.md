# 🏆 ĐỒ ÁN CUỐI KHÓA: BUILDING WITH AIKEN

**Đề tài:** **Web3 Subscription Vault — Giao thức Thu Phí Thuê Bao Định Kỳ & Thẻ Hội Viên Động CIP-68**

**Mạng triển khai:** Cardano Preprod Testnet | **Công nghệ:** `Aiken (Plutus V3)` • `MeshJS` • `Next.js` | **Hạn nộp bài:** **20/12/2026**

---

## 1. Mô Tả dApp

Trong thế giới Web2, các dịch vụ quen thuộc như **Netflix, Spotify hay ChatGPT Plus** đều vận hành theo mô hình thuê bao định kỳ tự động trừ tiền qua thẻ ngân hàng — điều vốn khó thực hiện trên Blockchain do mọi giao dịch ví đều yêu cầu chủ ví tự ký thủ công (*Push-payment*). **Web3 Subscription Vault** giải quyết bài toán thu phí thuê bao định kỳ (*Pull-payment*) trên Cardano kết hợp thẻ hội viên động chuẩn **CIP-68**:
- Người dùng nạp trước một khoản ngân sách ADA vào hợp đồng thông minh để đăng ký dịch vụ và nhận về ví thẻ thành viên **User NFT (`222`)** mang **số thứ tự duy nhất tự động tăng dần** (ví dụ: `#1`, `#2`, `#3`...), trong khi thẻ **Reference NFT (`100`)** lưu trạng thái gói thuê bao được khóa trực tiếp cùng khoản ADA đã nạp trên hợp đồng.
- Sau mỗi chu kỳ thanh toán (thường là 30 ngày), Nhà cung cấp dịch vụ có quyền rút **đúng mức phí của 1 chu kỳ** từ quỹ trả trước của người dùng. Càng gắn bó qua nhiều chu kỳ, thẻ CIP-68 tự động thăng hạng trên chuỗi để hưởng **ưu đãi giảm giá trực tiếp** cho các kỳ thanh toán tiếp theo.
- Người dùng giữ toàn quyền kiểm soát tài sản: có thể nạp thêm tiền hoặc hủy gói, rút toàn bộ số dư chưa dùng bất cứ lúc nào.

> **Lưu ý:** *Mở rộng trong thực tế, ngoài ưu đãi giảm giá, nhà cung cấp dịch vụ hoặc các ứng dụng bên thứ ba còn có thể đọc hạng thẻ thành viên CIP-68 này để cấp các đặc quyền riêng cho người dùng (phần này nằm ngoài phạm vi bài tập).*

### Thông Số Chuẩn Của Giao Thức
Để đảm bảo công bằng khi đo đạc và so sánh phí giao dịch giữa các bài dự thi, toàn bộ dự án thống nhất sử dụng 3 tham số cấu hình của hợp đồng:
- **Nhà cung cấp (kiểu cardano/address.{Address}):** Địa chỉ nhận thanh toán của Nhà cung cấp.
- **Chu kỳ thanh toán:** **10 phút** (`600_000 ms` POSIXTime) để thuận tiện demo và chấm trực tiếp trên Preprod.
- **Mức phí gốc:** **10 ADA / chu kỳ** (`10_000_000` Lovelace).

### Bảng Hạng Thẻ & Ưu Đãi Giảm Giá

| Hạng Thẻ | Số Kỳ Đã Thanh Toán | Ưu Đãi Giảm Giá | Phí Thực Thu Kỳ Đó |
| :---: | :---: | :---: | :--- |
| **Bronze** *(Đồng)* | Kỳ **1** $\rightarrow$ Kỳ **2** | **0%** | **10 ADA** (`10_000_000` Lovelace) |
| **Silver** *(Bạc)* | Kỳ **3** $\rightarrow$ Kỳ **5** | **10%** | **9 ADA** (`9_000_000` Lovelace) |
| **Gold** *(Vàng)* | Từ Kỳ **6** trở đi | **20%** | **8 ADA** (`8_000_000` Lovelace) |

---

## 2. Quy Tắc On-Chain

### 2.1. Phần Cơ Bản (Bắt Buộc)
Học viên tự thiết kế cấu trúc dữ liệu, validator và kiểm thử để đáp ứng đầy đủ các quy tắc sau:

1. **Đăng ký mới (`Subscribe`):**
   - Thanh toán ngay phí **Kỳ 1 (`10 ADA`)** về địa chỉ Nhà cung cấp, gửi phần ngân sách trả trước vào Vault và đúc cặp thẻ thành viên CIP-68 (`100` và `222`) mang **số thứ tự duy nhất tự động tăng dần** (`Member #1`, `Member #2`...), quản lý trạng thái số thứ tự trực tiếp trên chuỗi theo mô hình của **Module 04 (`4.membership-nft`)**.
   - Khởi tạo trạng thái ban đầu với số kỳ đã thanh toán là **1** và hạn thu phí tiếp theo được ấn định sau **10 phút** kể từ thời điểm đăng ký (chú ý kiểm soát thời gian hợp lệ của giao dịch, chống gian lận đẩy lùi hạn thu phí vào tương lai xa).
2. **Nạp thêm ngân sách (`TopUp`):**
   - Cho phép nạp thêm ADA vào Vault đang tồn tại mà vẫn bảo toàn nguyên vẹn thẻ `100` và toàn bộ dữ liệu trạng thái hiện tại của gói.
   - Bất kỳ ai cũng có quyền thực hiện hành động này.
3. **Thu phí định kỳ (`Charge`):**
   - Chỉ được thực thi bởi `Provider`.
   - Chỉ được phép thực thi khi thời điểm hiện tại đã đến hoặc vượt qua hạn thu phí (tuyệt đối không cho thu sớm).
   - Mỗi lần thu xử lý đúng **1 chu kỳ**: tăng số kỳ đã thanh toán thêm **1** và cập nhật trạng thái động trên metadata CIP-68 tương ứng, khấu trừ đúng mức phí sau giảm giá (`10 / 9 / 8 ADA`) chuyển về địa chỉ Nhà cung cấp và giữ nguyên thẻ `100` cùng phần ADA còn lại trong Vault.
   - **Quy tắc khi thu trễ:** Nếu Nhà cung cấp quên rút và để trôi sang chu kỳ sau mới rút, hệ thống **không truy thu dồn các kỳ đã bỏ lỡ** — giao dịch chỉ thu **1 kỳ duy nhất** và **trượt hạn thu tiếp theo cách thời điểm thu thực tế 10 phút**.
4. **Hủy gói (`Cancel`):**
   - Quyền sở hữu gắn với thẻ **User NFT (`222`)**: chỉ ví đang nắm giữ thẻ `222` tương ứng mới có quyền hủy gói.
   - Bắt buộc đốt (**Burn**) cả cặp thẻ `222` và `100`, giải phóng toàn bộ số dư ADA còn lại trong Vault về ví người hủy.
5. **Kiểm thử (`aiken check`):**
   - Viết bộ Unit Tests (`vodka` / `mocktail`) vượt qua 100%, bao phủ đủ các luồng hợp lệ lẫn kịch bản tấn công (*thu sớm, thu sai mức giá ưu đãi, sửa lậu Datum, hủy bằng thẻ giả, Double Satisfaction...*).

### 2.2. Phần Nâng Cao
- **Thu phí hàng loạt (`Batch Collect`):** Cho phép gộp thu phí đồng thời nhiều gói thuê bao đã đến hạn (thuộc nhiều hạng thẻ khác nhau) trong **1 giao dịch duy nhất**, gom doanh thu trả về Nhà cung cấp, chống tuyệt đối *Double Satisfaction* và tối ưu hóa phí giao dịch (`Tx Fee` & `ExUnits`) xuống mức thấp nhất.

> **💡 Gợi ý kỹ thuật:**
> Nếu xử lý Batch chỉ bằng `spend` validator thuần túy, mỗi Vault input sẽ kích hoạt lại toàn bộ vòng lặp duyệt giao dịch, khiến chi phí tăng cao do tính toán dư thừa và khó chống *Double Satisfaction* khi có nhiều script inputs. Hãy nghiên cứu kỹ thuật **"Withdraw-Zero Trick"**, trong đó mượn `withdraw` handler đảm nhận vai trò khối kiểm tra trung tâm chỉ chạy 1 lần, trong khi `spend` chỉ cần kiểm tra sự hiện diện của lệnh `withdraw`.

---

## 3. Yêu Cầu Giao Diện

Xây dựng ứng dụng Web bằng **Next.js** kết nối ví **CIP-30** trên mạng **Preprod**, gồm 2 màn hình chính:

1. **Cổng Khách hàng (Subscriber Portal):**
   - Đăng ký gói thuê bao mới.
   - Hiển thị trực quan Thẻ Hội viên CIP-68 của ví đang kết nối (số thứ tự thẻ, hạng thẻ hiện tại, số kỳ đã thanh toán, số dư còn lại trong Vault, đồng hồ đếm ngược đến hạn thu tiếp theo).
   - Thực hiện Nạp thêm (`TopUp`) và Hủy gói (`Cancel`).
   - Cho phép tìm kiếm Vault theo số thứ tự thẻ (`Member #1, #2...`) để thực hiện `TopUp` hộ người khác.
2. **Bảng điều khiển Nhà cung cấp (Provider Dashboard):**
   - Liệt kê danh sách toàn bộ thuê bao trên hệ thống và phân loại trạng thái rõ ràng: ***Còn hạn***, ***Đến hạn (Đủ số dư)***, ***Đến hạn (Thiếu số dư)***. (Lưu ý: Tính toán số dư đủ hay thiếu cần tính đến cả điều kiện min-UTxO để duy trì continuing output).
   - Cung cấp nút thu phí đơn lẻ và nút **Batch Collect** (phần Nâng cao) cho các gói thuộc nhóm *Đến hạn (Đủ số dư)*.

---

## 4. Hình Thức Tham Gia & Nộp Bài

- **Đối tượng hợp lệ:** Học viên đã đăng ký (*Enroll*) và theo học thực tế trên hệ thống **LMS của khóa học** (Ban Tổ Chức sẽ đối chiếu Email nộp bài với dữ liệu học tập trên LMS).
- **Quy trình nộp bài (3 bước):**
  1. **Phát triển trên Private Repo:** Tạo một **GitHub Repository ở chế độ Private** của riêng bạn để lưu mã nguồn (không đẩy trực tiếp code vào repo khóa học để tránh lộ bài trước giờ chốt sổ). File `README.md` cần hướng dẫn chạy local và đính kèm danh sách **Preprod TxHash** các giao dịch sau:
     - Giao dịch đăng ký gói thuê bao.
     - Giao dịch `TopUp`.
     - Giao dịch `Cancel` gói.
     - Giao dịch thu phí đơn lẻ đúng hạn *(có ít nhất 1 giao dịch chạm mốc thăng hạng giảm giá)*.
     - Giao dịch thu phí đơn lẻ quá hạn (thu trễ).
     - Giao dịch `Batch Collect` *(thu gộp **chính xác 3 gói** đúng hạn — dành cho Phần Nâng cao)*.
  2. **Điền Google Form trước Deadline:** Gửi thông tin qua **Google Form chính thức** *(link công bố trên LMS)* gồm:
     - **Email đăng ký trên LMS** & **Telegram ID** *(dùng để xác thực học viên và liên hệ trao giải — được bảo mật theo quy định Catalyst)*.
     - **Đường dẫn GitHub Repository** & **`Commit ID`** của phiên bản mã nguồn muốn nộp.
     - *Lưu ý:* Trong thời gian còn hạn nộp bài, bạn có thể cập nhật `Commit ID` mới trên Form; Ban Giám Khảo sẽ chấm theo **`Commit ID` mới nhất gửi trước thời hạn đóng cổng**. Tuyệt đối **không dùng `git push --force`** làm mất lịch sử `Commit ID` đã nộp.
  3. **Mở Public Repository:** Trong vòng **24 giờ** ngay sau khi hết hạn nộp bài, học viên chuyển Repository từ **Private $\rightarrow$ Public** để Ban Giám Khảo `git checkout <Commit ID>` tiến hành chấm điểm.
- Chúng tôi sẽ lựa chọn các dự án tiêu biểu để tích hợp vào kho mã nguồn chính của khóa học.

---

## 5. Tiêu Chí Đánh Giá

| Hạng Mục | Tiêu Chí Trọng Tâm |
| :--- | :--- |
| **1. Tính chính xác, Ổn định & Bảo mật On-Chain** | Đáp ứng đầy đủ và chính xác các quy tắc nghiệp vụ của đề bài; hệ thống vận hành ổn định, **không có lỗi nghiêm trọng hay lỗ hổng bảo mật**. |
| **2. Off-chain & Giao diện UI/UX** | Code sạch, tách lớp rõ ràng; giao diện mượt, lọc tốt Vault thiếu số dư, chặn lỗi bấm đúp giao dịch và báo lỗi thân thiện. |
| **3. Bộ Kiểm thử (on-chain & off-chain)** | Test chạy xanh 100%, bao phủ đủ Happy Paths, kịch bản biên và mô phỏng tấn công thất bại *(điểm cộng nếu có Property-based)*. |
| **4. Tài liệu & Báo cáo TxHash** | `README.md` rõ ràng, hướng dẫn chạy local đầy đủ, kèm danh sách Preprod `TxHash` chứng minh và bảng thống kê chỉ số phí (`Fee` & `ExUnits`). |
| **5. Phí giao dịch tối ưu & Hoàn thành tính năng nâng cao `Batch Collect`** | Tối ưu phí (**Tx Fee** & **ExUnits**) trên các giao dịch; tính năng **`Batch Collect`** hoạt động ổn định trên lô nhiều gói (so sánh phí giao dịch & `ExUnits` qua Preprod TxHash và khả năng mở rộng số gói gộp được). |

---

## 6. Cơ Cấu Giải Thưởng (Tổng Quỹ Thưởng: `2.000 ADA`)

- **🥇 Giải Nhất (01 giải): `1.000 ADA`**
  - Dành cho dự án hoàn thiện trọn vẹn cả Phần Cơ bản lẫn Nâng cao và đạt chất lượng xuất sắc nhất theo các tiêu chí đánh giá.
- **🎖️ Giải Hoàn Thành Cơ Bản (tối đa 20 giải): `50 ADA` / bài**
  - Dành cho các học viên hoàn thành tính năng cơ bản *(trường hợp số bài hợp lệ vượt quá khả năng chi trả của quỹ thưởng, ưu tiên xét chọn theo chất lượng bài làm và thời gian nộp bài sớm hơn)*.

> **Lưu ý:** Mỗi học viên chỉ nhận tối đa **01 giải thưởng**. Các bài nộp có dấu hiệu sao chép mã nguồn hoặc không phải học viên thực tế trên hệ thống LMS sẽ bị hủy tư cách nhận thưởng.


