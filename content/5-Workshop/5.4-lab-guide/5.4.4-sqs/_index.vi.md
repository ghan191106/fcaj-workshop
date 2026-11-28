---
title: "Tạo SQS Queues"
date: 2026-09-14
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### Tạo Standard Queues
Tạo DLQ trước trong SQS rồi tạo hai Queue xử lý.
| Queue | Visibility Timeout tham chiếu | Timeout khuyến nghị ban đầu |
| --- | --- | --- |
| phishing-dlq | Mặc định | Mặc định |
| phishing-fast-queue | 60 giây | 270 giây |
| phishing-file-queue | 300 giây | 540 giây |
Bật Redrive cho hai Queue xử lý, chọn `phishing-dlq`. Lab tham chiếu dùng Maximum Receives là 3; cân nhắc 5 để Retry. Timeout khuyến nghị bằng sáu lần Timeout Worker khi không có Batching Window. Kiểm tra theo thời gian xử lý thực tế. Lỗi phân tích được mã xử lý không nhất thiết chuyển DLQ.
<!-- TODO: Bổ sung static/images/5-Workshop/sqs-queues.png — Ba Queue và cấu hình Redrive. Sau đó chèn ![Ba Queue và cấu hình Redrive](/images/5-Workshop/sqs-queues.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.4-sqs/)
- REPORT demo.docx (project documentation and demonstration figures).
