---
title: "Tạo các bảng DynamoDB"
date: 2026-11-28
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---

Hệ thống sử dụng hai bảng DynamoDB: `PhishingScanJobs` lưu trữ từng job quét và kết quả tương ứng, trong khi `PhishingScanCache` lưu trữ các kết quả để tái sử dụng trong vòng 24 giờ.

![Các bảng DynamoDB](/images/5-Workshop/5.4-lab-guide/5.4.2-dynamodb/dynamodb-schema.png)

### Tạo bảng PhishingScanJobs

1. Mở AWS Console và chọn Region **Asia Pacific (Singapore) ap-southeast-1**.
2. Mở **DynamoDB**, chọn **Tables** trong menu bên trái, sau đó chọn **Create table**.
3. Nhập các thông tin sau:
    - **Table name:** `PhishingScanJobs`
    - **Partition key:** `job_id`, kiểu dữ liệu **String**
    - Không thiết lập Sort key.
4. Tại mục **Table settings**, chọn **Customize settings**.
5. Tại mục **Read/write capacity settings**, chọn **Provisioned**. Đối với cả **Read capacity** và **Write capacity**, đặt **Auto scaling** thành **Off** và **Provisioned capacity units** thành `5`.
6. Chọn **Create table**. Chờ đến khi trạng thái của bảng chuyển thành **Active**.

### Tạo bảng PhishingScanCache

Lặp lại các bước trên với những thông tin sau:

- **Table name:** `PhishingScanCache`
- **Partition key:** `target_hash`, kiểu dữ liệu **String**
- **Capacity mode:** Provisioned, Read `5`, Write `5`, Auto scaling **Off**

Việc sử dụng 5 RCU và 5 WCU cho mỗi bảng nằm trong giới hạn miễn phí của DynamoDB Free Tier (tổng cộng 25 RCU và 25 WCU), phù hợp với quy mô của workshop này.

### Bật TTL cho cả hai bảng

TTL cho phép DynamoDB tự động xóa các bản ghi đã hết hạn. Cả hai bảng đều sử dụng cùng một tên thuộc tính là `expires_at`, lưu trữ thời điểm hết hạn dưới dạng Unix time (giây).

Lần lượt thực hiện các bước sau cho từng bảng:

1. Chọn tên bảng để mở trang thông tin chi tiết.
2. Mở tab **Additional settings**.
3. Tại mục **Time to Live (TTL)**, chọn **Turn on**.
4. Nhập **TTL attribute name:** `expires_at`, sau đó chọn **Turn on TTL**.

| Bảng | Giá trị của `expires_at` |
| --- | --- |
| `PhishingScanJobs` | Thời điểm tạo job cộng thêm 7 ngày |
| `PhishingScanCache` | Thời điểm quét cộng thêm 24 giờ |

DynamoDB thực hiện việc xóa các bản ghi hết hạn trong nền, vì vậy thời điểm xóa thực tế có thể muộn hơn thời điểm hết hạn. Do đó, mã nguồn luôn chủ động kiểm tra thuộc tính `expires_at` trước khi sử dụng kết quả trong bộ nhớ đệm, thay vì phụ thuộc vào việc bản ghi đã được xóa hay chưa.

### Kết quả

- Cả hai bảng `PhishingScanJobs` và `PhishingScanCache` đều ở trạng thái **Active** tại Region Singapore.
- Cả hai bảng đều đã bật TTL cho thuộc tính `expires_at`.