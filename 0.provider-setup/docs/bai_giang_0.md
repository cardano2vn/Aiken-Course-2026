> **🌐 Language / Ngôn ngữ:** **Tiếng Việt** | [**English**](./lesson_0.md)

# Phụ Lục (Module 0): Thiết Lập Blockchain Provider — Chuyển Đổi Từ Blockfrost Sang Demeter

> **Tại sao có phụ lục này?**
> Toàn bộ dự án trong khóa học sử dụng Blockfrost làm Blockchain Provider. Nhà cung cấp API này sẽ ngừng dịch vụ vào ngày **30/12/2026** (đối với Cardano Preprod Testnet). Phụ lục này hướng dẫn các bạn chuyển sang sử dụng dịch vụ của **Demeter (Cardano Blockfrost Port)** để thay thế, giúp trải nghiệm học tập không bị gián đoạn.

---

## 1. Blockchain Provider là gì?

Khi xây dựng một ứng dụng Web3 trên Cardano, trình duyệt web của bạn không thể tự nói chuyện trực tiếp với mạng lưới blockchain mà cần đi qua một **"cổng trung gian"** gọi là **Blockchain Provider** (giúp ứng dụng đọc dữ liệu trên mạng lưới và gửi giao dịch đi).

Trong suốt thời gian dài, **Blockfrost** (`blockfrost.io`) là cổng API phổ biến nhất để các ứng dụng Off-chain đọc dữ liệu UTxO, đánh giá chi phí thực thi Plutus Script và gửi giao dịch lên mạng lưới Cardano. Toàn bộ mã nguồn Off-chain và Frontend trong 12 module của khóa học đều được xây dựng xoay quanh lớp `BlockfrostProvider` của thư viện `@meshsdk/core`.

Tuy nhiên, đội ngũ vận hành Blockfrost đã chính thức thông báo lộ trình đóng cửa hạ tầng API tập trung theo từng giai đoạn:
- **15/12/2026:** Ngừng truy cập API mạng **Preview Testnet**.
- **30/12/2026:** Ngừng truy cập API mạng **Preprod Testnet** và dịch vụ lưu trữ **IPFS**.
- **31/01/2027:** Ngừng truy cập API mạng **Cardano Mainnet**.

### Tại sao chúng ta chọn Demeter làm giải pháp chuyển đổi chính?

Chính đội ngũ Blockfrost khuyến nghị lập trình viên chuyển sang **Demeter (`demeter.run`)** — nền tảng hạ tầng Web3 trên Cardano được phát triển bởi **TxPipe** (đơn vị đứng sau nhiều công cụ cốt lõi trong hệ sinh thái Aiken/Cardano). Demeter cung cấp dịch vụ **Cardano Blockfrost Port** tương thích hoàn toàn về chuẩn REST API với Blockfrost gốc.

Đặc biệt, lớp `BlockfrostProvider` trong thư viện **MeshJS** hỗ trợ sẵn hai chế độ khởi tạo:
1. Truyền mã Blockfrost `projectId` truyền thống (bắt đầu bằng `preprod...` hoặc `mainnet...`).
2. Truyền trực tiếp đường dẫn **`baseUrl`** (bắt đầu bằng `https://...`) trỏ tới một cổng tương thích chuẩn Blockfrost.

Nhờ cơ chế này, bạn chỉ cần tạo một cổng Preprod trên Demeter và dán đường dẫn Endpoint vào tệp cấu hình `.env` của dự án mà **không cần sửa bất kỳ dòng mã nguồn nào**.

---

## 2. Tạo Cổng Kết Nối Miễn Phí Trên Demeter (3 Bước)

### Bước 1: Tạo tài khoản trên Demeter Console

1. Truy cập [https://console.demeter.run](https://console.demeter.run) và đăng nhập bằng tài khoản **GitHub**, **Google** hoặc Email.
2. Ở lần đăng nhập đầu tiên, làm theo hướng dẫn trên màn hình để tạo một **Project** mới (bạn có thể đặt tên tùy ý, ví dụ `Aiken-Course`).

### Bước 2: Tạo cổng Blockfrost cho mạng `cardano-preprod`

1. Ở thanh menu bên trái của Project, chọn mục **`Ports`** → nhấn nút tạo Port mới và chọn dịch vụ **Blockfrost**.
2. Chọn mạng lưới **`cardano-preprod`** và nhấn `DEPLOY`. Gói **`FREE`** cho phép tới **430.000 lượt gọi/ngày** miễn phí, hoàn toàn dư dả cho cả khóa học.
3. Đợi vài giây để trạng thái chuyển sang **`Running`** màu xanh. Màn hình sẽ hiển thị khung thông tin gồm hai dòng **`ENDPOINT`** và **`API KEY`** (bắt đầu bằng `blockfro...`):

![Giao diện cổng Blockfrost trên Demeter Console](./resources/demeter-blockfrost-port.png)

### Bước 3: Ghép đường dẫn kết nối & Kiểm tra nhanh

1. Nhấn nút **`COPY`** ở dòng **`API KEY`** để sao chép mã khóa của bạn.
2. Ghép mã vừa sao chép vào **`ENDPOINT`**, ngay sau `https://` (ngăn cách bằng dấu chấm `.`), sau đó thêm `/api/v0` ở cuối dòng **`ENDPOINT`** *(lưu ý **không** đặt dấu `/` ở cuối cùng)*:

  ```text
  https://<API_KEY_CỦA_BẠN>.cardano-preprod.blockfrost-m1.dmtr.host/api/v0
  ```

  *Ví dụ minh họa một đường dẫn hoàn chỉnh:*

  ```text
  https://blockfro1a2b3c4d5e6fcdr7.cardano-preprod.blockfrost-m1.dmtr.host/api/v0
  ```

3. **Kiểm tra nhanh bằng trình duyệt Web:** Bạn hãy mở một tab trình duyệt mới, dán đường dẫn vừa ghép kèm thêm `/blocks/latest` ở cuối rồi nhấn Enter:
  ```text
  https://<API_KEY_CỦA_BẠN>.cardano-preprod.blockfrost-m1.dmtr.host/api/v0/blocks/latest
  ```
  Nếu trình duyệt hiển thị một đoạn dữ liệu JSON chứa thông tin khối mới nhất (như `"height"`, `"hash"`, `"slot"`...), xin chúc mừng — cổng kết nối của bạn đã hoạt động hoàn hảo! Hãy **lưu lại đường dẫn ở mục 2** vào ghi chú cá nhân để dùng cho toàn bộ các bài học sau.

---

## 3. Cách Dùng Đường Dẫn Này Trong Các Bài Học

Bạn chỉ cần nhớ **một quy tắc** xuyên suốt từ Module 01 đến Module 12:

> **Quy tắc thay thế:** Bất cứ khi nào tệp cấu hình `.env` của một dự án yêu cầu bạn điền **Blockfrost API Key** (dù tên tham số cấu hình là `BLOCKFROST_API_KEY`, `NEXT_PUBLIC_BLOCKFROST_API_KEY` hay `NEXT_PUBLIC_BLOCKFROST_KEY`), bạn chỉ cần dán nguyên đường dẫn Demeter ở Bước 3 vào vị trí đó là ứng dụng sẽ chạy bình thường mà **không cần sửa bất kỳ dòng mã nguồn nào**.

*Ví dụ minh họa trong tệp cấu hình `.env`:*

- **Trước đây (khi dùng Blockfrost cũ):**
  ```env
  NEXT_PUBLIC_BLOCKFROST_API_KEY="preprodxxxxxxxxxxxxxxxxxxxxxxxx"
  ```
- **Bây giờ (thay bằng đường dẫn Demeter của bạn):**
  ```env
  NEXT_PUBLIC_BLOCKFROST_API_KEY="https://blockfro1a2b3c4d5e6fcdr7.cardano-preprod.blockfrost-m1.dmtr.host/api/v0"
  ```

---

Mọi chuẩn bị về kết nối mạng Cardano Preprod đã hoàn tất! Bây giờ bạn có thể yên tâm bước vào **Module 01: Secret Number** để bắt đầu hành trình xây dựng dApp với Aiken.
