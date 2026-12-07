# Module: Crowdfund

## Bài giảng chi tiết

Phạm vi được chia rõ: **Bài 1 giới thiệu kiến trúc và không có code; Bài 2 tập trung on-chain; Bài 3 tập trung off-chain và frontend. Mỗi bài kết thúc bằng phần bài tập.**

- [Bài 1: Kiến trúc Crowdfund và các pattern cốt lõi](./bai_giang_1.md) — [Video 10.1](https://www.youtube.com/watch?v=EGWiRgjYDo0)
- [Bài 2: On-chain code và cơ chế xử lý chiến dịch](./bai_giang_2.md) — [Video 10.2](https://www.youtube.com/watch?v=w5ZReX7uyY8)
- [Bài 3: Off-chain, frontend và vòng đời dApp](./bai_giang_3.md) — [Video 10.3](https://www.youtube.com/watch?v=mwDCVm0FRd4)

## Bài 1: Campaign như một quỹ có điều kiện

```mermaid
stateDiagram-v2
  [*] --> Funding
  Funding --> Funding: Donate trước deadline
  Funding --> Successful: tổng >= goal
  Funding --> Failed: hết deadline, tổng < goal
  Successful --> [*]: beneficiary Withdraw
  Failed --> Failed: contributor Reclaim
  Failed --> [*]: reclaim cuối cùng
```

Trạng thái Funding/Failed/Successful được suy ra từ datum, tổng đóng góp và thời gian; không có enum status riêng.

## Kiến thức nền tảng: thư viện `logical-mechanism/Assist`

Crowdfund khai báo thư viện [`logical-mechanism/Assist` phiên bản `v0.5.1`](../onchain/aiken.toml) làm dependency. Thư viện cung cấp các building block/helper có thể tái sử dụng trong validator Aiken. Tuy nhiên, mã Crowdfund hiện tại chưa import module nào từ thư viện; các helper `payment_pkh`, `output_datum`, `sum_contributions`, `check_donate` và `find_removed` được triển khai trực tiếp bằng Aiken stdlib.

Khi tích hợp `Assist`, cần kiểm tra API của đúng phiên bản, import module cụ thể và viết test cho mỗi behavior thay thế helper tự viết. Khai báo dependency hoặc một `use` không được coi là bằng chứng tự động rằng validator đã áp dụng đúng thư viện.

## Bài 2: Lũy kế contribution

Khi contributor góp lần nữa, off-chain builder gộp amount vào cặp địa chỉ cũ. Khi reclaim, builder tạo output trả amount cho ví và xóa cặp đó khỏi datum. Validator kiểm tra cả số dư ADA lẫn cấu trúc danh sách, nên chỉ sửa datum mà không chuyển tiền sẽ fail.

## Bài 3: Deadline và validity range

Donate dùng upper bound để chứng minh giao dịch kết thúc trước deadline. Reclaim dùng lower bound để chứng minh campaign đã hết hạn. Beneficiary không được withdraw khi chưa đạt goal.

## Bài tập

1. Donate với delta bằng 0 và quan sát validator fail.
2. Thay đổi goal trong continuing datum.
3. Reclaim một contributor nhưng giữ contributor đó trong datum.
4. Kiểm thử hai contributor reclaim tuần tự và kiểm tra remaining balance.
