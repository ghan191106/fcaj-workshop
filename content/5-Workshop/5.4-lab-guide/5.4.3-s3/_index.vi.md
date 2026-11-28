---
title: "Tạo S3 Buckets"
date: 2026-09-14
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### Thiết lập lưu trữ
Trong S3 tạo General purpose bucket `phishing-raw-uploads-<ACCOUNT_ID>` và tùy chọn `phishing-audit-logs-<ACCOUNT_ID>`. Thay bằng mã tài khoản hoặc hậu tố duy nhất. Chọn Singapore, tắt ACL, bật Block Public Access và SSE-S3. Ghi lại tên thực tế.
### Quyền tải file từ trình duyệt
Trong tab Permissions của Upload Bucket, chỉnh CORS:
```json
[{"AllowedHeaders":["*"],"AllowedMethods":["PUT"],"AllowedOrigins":["http://localhost:8000"],"ExposeHeaders":[]}]
```
Thay Origin nếu Frontend chạy ở địa chỉ khác. Trong Management tạo Lifecycle Rule `expire-uploads` với prefix `uploads/`, hết hạn sau một ngày theo lab. Audit Bucket tùy chọn không cần CORS tải file. Không công khai file tải lên.
<!-- TODO: Bổ sung static/images/5-Workshop/s3-buckets.png — Danh sách Bucket. Sau đó chèn ![Danh sách Bucket](/images/5-Workshop/s3-buckets.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/s3-cors.png — Cấu hình CORS. Sau đó chèn ![Cấu hình CORS](/images/5-Workshop/s3-cors.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/s3-lifecycle.png — Lifecycle Rule. Sau đó chèn ![Lifecycle Rule](/images/5-Workshop/s3-lifecycle.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.3-s3/)
- REPORT demo.docx (project documentation and demonstration figures).
