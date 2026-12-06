# Module 12: CIP-68 Minting

Ba bài dưới đây đi theo đúng thứ tự và phạm vi của ba video: Bài 1 giới thiệu kiến trúc (không đi vào code), Bài 2 phân tích on-chain, Bài 3 phân tích off-chain và frontend.

## Lộ trình học

1. [Bài 1: Kiến trúc CIP-68 và các pattern cốt lõi](./bai_giang_1.md) — xem [video 12.1](https://www.youtube.com/watch?v=T9iaky43uKo).
2. [Bài 2: On-chain code và cơ chế minting NFT](./bai_giang_2.md) — xem [video 12.2](https://www.youtube.com/watch?v=xVhcwzNar0Y&t=35s).
3. [Bài 3: Off-chain, frontend và vòng đời dApp](./bai_giang_3.md) — xem [video 12.3](https://www.youtube.com/watch?v=3OBfrFphySU&t=862s).

## Cách học đề xuất

- Đọc Bài 1 để nắm kiến trúc, mô hình dữ liệu và luồng tài sản trước khi đi vào code.
- Ở Bài 2, mở `onchain/validators/contract.ak` và đối chiếu từng nhánh `Mint`, `Burn`, `Update`, `Remove`.
- Ở Bài 3, lần theo luồng từ form, server action, `MeshAdapter`, transaction builder đến ví ký và submit.
- Chạy `aiken check` để kiểm tra các test on-chain. Chỉ chạy các test Preprod khi đã cấu hình đúng mạng, API key và ví test chuyên dụng.

> Đây là tài liệu học tập dựa trên implementation hiện tại của repository. Khi có khác biệt giữa bài viết và mã nguồn, hãy lấy mã nguồn cùng test làm chuẩn.
