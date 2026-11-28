---
title: "Tạo các S3 bucket"
date: 2026-11-28
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

Hệ thống sử dụng hai S3 bucket:

| Bucket | Bắt buộc | Mục đích |
| --- | --- | --- |
| `phishing-raw-uploads-<ACCOUNT_ID>` | Có | Tiếp nhận các tệp tin được người dùng tải lên trực tiếp từ trình duyệt thông qua presigned URL |
| `phishing-audit-logs-<ACCOUNT_ID>` | Không | Lưu trữ nhật ký dưới dạng JSON của mỗi lần quét tại `logs/<job_id>.json` |

Tên S3 bucket phải là duy nhất trên toàn cầu. Thay thế `<ACCOUNT_ID>` bằng mã tài khoản AWS gồm 12 chữ số của bạn. Chỉ sử dụng chữ cái viết thường, chữ số và dấu gạch ngang.

### Tạo bucket lưu trữ tệp tải lên

1. Mở **S3** trong AWS Console và chọn **Create bucket**.
2. Nhập các thông tin sau:
    - **Bucket type:** General purpose
    - **Bucket name:** `phishing-raw-uploads-<ACCOUNT_ID>`
    - **AWS Region:** Asia Pacific (Singapore) ap-southeast-1
    - **Object Ownership:** ACLs disabled
    - **Block Public Access settings for this bucket:** giữ nguyên lựa chọn **Block all public access**
    - **Bucket Versioning:** Disable
    - **Default encryption:** Server-side encryption with Amazon S3 managed keys (SSE-S3)
3. Chọn **Create bucket**.

### Cấu hình CORS

Trình duyệt tải tệp tin lên S3 thông qua yêu cầu `PUT` từ một origin khác với S3. Vì vậy, bucket cần cho phép origin đó truy cập.

1. Mở bucket vừa tạo và chọn tab **Permissions**.
2. Cuộn xuống mục **Cross-origin resource sharing (CORS)** và chọn **Edit**.
3. Dán cấu hình sau và chọn **Save changes**:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT"],
    "AllowedOrigins": ["http://localhost:8000"],
    "ExposeHeaders": []
  }
]
```

`http://localhost:8000` là địa chỉ của giao diện web frontend khi chạy trên máy tính cá nhân (mục 5.4.9). Nếu frontend được triển khai tại một địa chỉ khác, hãy thêm địa chỉ đó vào `AllowedOrigins`.

### Tự động xóa các tệp tin đã tải lên

Các tệp tin tải lên chỉ cần được lưu trữ trong thời gian phân tích. Lifecycle Rule sẽ tự động xóa những tệp tin này.

1. Trong bucket, mở tab **Management** và chọn **Create lifecycle rule**.
2. Nhập các thông tin sau:
    - **Lifecycle rule name:** `expire-uploads`
    - **Choose a rule scope:** Limit the scope of this rule using one or more filters
    - **Prefix:** `uploads/`
    - **Lifecycle rule actions:** chọn **Expire current versions of objects**
    - **Days after object creation:** `1`
3. Xác nhận cảnh báo của S3 và chọn **Create rule**.

Mã nguồn lưu trữ mỗi tệp tin tại key `uploads/<job_id>/<file name>`, do đó tiền tố `uploads/` bao gồm tất cả các tệp tin được tải lên.

### Tạo bucket lưu trữ nhật ký (tùy chọn)

Bucket này chỉ được sử dụng khi biến môi trường `REPORTS_BUCKET` của Worker được thiết lập. Nếu biến môi trường này không được thiết lập, hệ thống sẽ bỏ qua việc ghi nhật ký vào S3.

Tạo bucket `phishing-audit-logs-<ACCOUNT_ID>` với các thiết lập tương tự như trên (Region Singapore, Block all public access, SSE-S3). Bucket này không cần cấu hình CORS.

### Kết quả

- Bucket `phishing-raw-uploads-<ACCOUNT_ID>` đã được cấu hình Block all public access, CORS cho phương thức `PUT` và quy tắc tự động xóa các đối tượng có tiền tố `uploads/` sau 1 ngày.
- Nếu cần lưu trữ nhật ký: bucket `phishing-audit-logs-<ACCOUNT_ID>` đã được tạo.
- Ghi lại tên các bucket để sử dụng tại mục 5.4.5 và 5.4.6.