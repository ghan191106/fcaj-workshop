---
title: "Tạo IAM Roles"
date: 2026-09-14
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

### Execution Roles
Trong IAM → Roles → Create role, chọn AWS service / Lambda. Tạo bốn Role và gắn quyền ghi Logs cơ bản. Thêm Inline Policy giới hạn theo ARN thực tế của bảng, Queue và Bucket.
| Role | Quyền cần thiết |
| --- | --- |
| PhishingIngestLambdaRole | DynamoDB GetItem trên Cache, PutItem trên Jobs; SQS GetQueueUrl và SendMessage trên Queue xử lý; S3 PutObject trên uploads/* |
| PhishingStatusLambdaRole | DynamoDB GetItem trên Jobs |
| PhishingFastWorkerRole | SQS ReceiveMessage, DeleteMessage, GetQueueAttributes trên Fast Queue; DynamoDB GetItem, UpdateItem trên Jobs và PutItem trên Cache |
| PhishingFileWorkerRole | Quyền tương tự trên File Queue và DynamoDB; S3 GetObject trên uploads/* |
Hai Worker có thể cần S3 PutObject trên Audit `logs/*` và SSM GetParameter trên `/phishing/*` nếu bật. Bổ sung quyền KMS nếu dùng khóa do khách hàng quản lý. Đối chiếu các lệnh trong Repository và IAM Access Analyzer trước triển khai; không cấp quyền Administrator toàn bộ.
<!-- TODO: Bổ sung static/images/5-Workshop/iam-roles.png — Bốn Role và tóm tắt Policy. Sau đó chèn ![Bốn Role và tóm tắt Policy](/images/5-Workshop/iam-roles.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.5-iam/)
- REPORT demo.docx (project documentation and demonstration figures).
