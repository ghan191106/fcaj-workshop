---
title: "Tạo các hàng đợi SQS"
date: 2026-11-28
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---

Hệ thống sử dụng ba hàng đợi Standard SQS:

| Queue | Vai trò | Visibility timeout |
| --- | --- | --- |
| `phishing-dlq` | Dead-letter queue, lưu các thông điệp bị lỗi xử lý lặp lại nhiều lần | Mặc định |
| `phishing-fast-queue` | Xử lý các tác vụ quét đường liên kết và email | 60 giây |
| `phishing-file-queue` | Xử lý các tác vụ quét tệp tin | 300 giây |

Dead-letter queue cần được tạo trước vì hai queue còn lại sẽ tham chiếu đến queue này.

### Visibility timeout

Khi một worker nhận được thông điệp, SQS sẽ tạm ẩn thông điệp đó khỏi các worker khác trong khoảng thời gian visibility timeout. Nếu worker không xóa thông điệp trong khoảng thời gian này (do lỗi hoặc hết thời gian xử lý), thông điệp sẽ hiển thị lại và được xử lý thêm một lần nữa. Giá trị này phải lớn hơn hoặc bằng thời gian timeout của hàm Lambda tiêu thụ queue đó. `FastDetectWorker` có timeout 45 giây và `FileDetectWorker` có timeout 90 giây (mục 5.4.6), vì vậy các giá trị 60 giây và 300 giây là phù hợp.

### Tạo dead-letter queue phishing-dlq

1. Mở **Amazon SQS** trong AWS Console và chọn Region **Asia Pacific (Singapore) ap-southeast-1**.
2. Chọn **Create queue**.
3. Nhập:
    - **Type:** Standard
    - **Name:** `phishing-dlq`
4. Giữ nguyên các thiết lập còn lại và chọn **Create queue**.

### Tạo queue phishing-fast-queue

1. Chọn **Create queue**.
2. Nhập:
    - **Type:** Standard
    - **Name:** `phishing-fast-queue`
3. Tại mục **Configuration**, đặt **Visibility timeout** thành **1 Minutes (60 seconds)**.
4. Cuộn xuống mục **Dead-letter queue** và chọn **Enabled**:
    - **Choose queue:** chọn `phishing-dlq`
    - **Maximum receives:** `3`
5. Chọn **Create queue**.

### Tạo queue phishing-file-queue

Thực hiện các bước tương tự như trên, với các thay đổi sau:

- **Name:** `phishing-file-queue`
- **Visibility timeout:** **5 Minutes (300 seconds)**
- **Dead-letter queue:** Enabled, chọn `phishing-dlq`, **Maximum receives** `3`

### Cách dead-letter queue hoạt động

Khi một thông điệp đã được nhận quá số lần **Maximum receives** mà vẫn chưa bị xóa, SQS sẽ chuyển thông điệp đó vào `phishing-dlq`. Cơ chế này giúp tránh việc một thông điệp lỗi bị xử lý lặp vô hạn.

Chỉ những lỗi ở mức hạ tầng, tức là khi hàm Lambda kết thúc bất thường, mới khiến thông điệp quay trở lại queue. Các lỗi phát sinh trong quá trình phân tích được mã nguồn bắt lại và lưu dưới dạng kết quả `SCAN_ERROR`, vì vậy chúng không đưa thông điệp vào dead-letter queue.

### Kết quả

- Ba queue `phishing-dlq`, `phishing-fast-queue` và `phishing-file-queue` đã có sẵn trong Region Singapore.
- Hai queue xử lý chính đều trỏ đến `phishing-dlq` với **Maximum receives** được đặt là `3`.
- Việc kết nối các queue với hàm Lambda sẽ được thực hiện ở mục 5.4.6.