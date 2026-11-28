---
title: "Tạo bảng DynamoDB"
date: 2026-09-14
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### Tạo bảng
Vào DynamoDB → Tables → Create table, cấu hình như bảng dưới và chờ Active.
| Bảng | Partition key (String) | Capacity |
| --- | --- | --- |
| PhishingScanJobs | job_id | Provisioned 5 RCU / 5 WCU |
| PhishingScanCache | target_hash | Provisioned 5 RCU / 5 WCU |
Không dùng Sort Key; tắt Autoscaling theo lab tham chiếu. Có thể chọn On-demand nếu phù hợp tải.
### Bật TTL
Mở từng bảng → Additional settings → TTL → Turn on. Nhập `expires_at` (Unix seconds). Job hết hạn sau 7 ngày, Cache sau 24 giờ. Kiểm tra hết hạn trong mã ứng dụng.
<!-- TODO: Bổ sung static/images/5-Workshop/dynamodb-tables.png — Hai bảng Active. Sau đó chèn ![Hai bảng Active](/images/5-Workshop/dynamodb-tables.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/dynamodb-ttl.png — Cấu hình TTL. Sau đó chèn ![Cấu hình TTL](/images/5-Workshop/dynamodb-ttl.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.2-dynamodb/)
- REPORT demo.docx (project documentation and demonstration figures).
