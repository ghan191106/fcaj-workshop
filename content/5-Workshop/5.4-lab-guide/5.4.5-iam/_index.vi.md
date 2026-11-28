---
title: "Tạo các IAM Role"
date: 2026-11-28
weight: 5
chapter: false
pre: "<b>5.4.5. </b>"
---

Mỗi hàm Lambda sử dụng một IAM Role riêng và chỉ được cấp những quyền cần thiết cho chức năng của nó. Nhờ đó, khi một hàm gặp lỗi hoặc bị lạm dụng, hàm đó không thể truy cập các tài nguyên nằm ngoài phạm vi quyền được cấp.

| Role | Được sử dụng bởi | Quyền cần thiết |
| --- | --- | --- |
| `PhishingIngestLambdaRole` | `IngestLambda` | Đọc và ghi hai bảng DynamoDB, gửi thông điệp đến hai queue, tạo presigned URL để ghi dữ liệu vào upload bucket |
| `PhishingStatusLambdaRole` | `StatusLambda` | Đọc bảng `PhishingScanJobs` |
| `PhishingFastWorkerRole` | `FastDetectWorker` | Nhận thông điệp từ `phishing-fast-queue`, cập nhật job và ghi bộ nhớ đệm |
| `PhishingFileWorkerRole` | `FileDetectWorker` | Các quyền tương tự cho file queue, đồng thời có quyền đọc tệp tin từ upload bucket |

Cả bốn Role đều được gắn Managed Policy `AWSLambdaBasicExecutionRole` để các hàm Lambda có thể ghi nhật ký vào CloudWatch.

Trong các đoạn JSON bên dưới, thay thế `<ACCOUNT_ID>` bằng mã tài khoản AWS gồm 12 chữ số của bạn. Tên các bảng, queue và bucket được lấy từ mục 5.4.2 đến 5.4.4.

### Cách tạo IAM Role

Thực hiện các bước sau cho từng Role trong bốn Role:

1. Mở **IAM**, chọn **Roles** trong menu bên trái, sau đó chọn **Create role**.
2. Tại mục **Trusted entity type**, chọn **AWS service**. Tại mục **Use case**, chọn **Lambda**, sau đó chọn **Next**.
3. Tìm kiếm và chọn Policy **AWSLambdaBasicExecutionRole**, sau đó chọn **Next**.
4. Nhập **Role name** tương ứng từ bảng trên và chọn **Create role**.
5. Mở Role vừa tạo, chọn **Add permissions**, sau đó chọn **Create inline policy**.
6. Chuyển sang tab **JSON** và dán đoạn JSON tương ứng bên dưới.
7. Chọn **Next**, đặt **Policy name** là `PhishingAccess`, sau đó chọn **Create policy**.

### PhishingIngestLambdaRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ScanTables",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanJobs",
        "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanCache"
      ]
    },
    {
      "Sid": "SendToQueues",
      "Effect": "Allow",
      "Action": ["sqs:GetQueueUrl", "sqs:SendMessage"],
      "Resource": [
        "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:phishing-fast-queue",
        "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:phishing-file-queue"
      ]
    },
    {
      "Sid": "PresignedUpload",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::phishing-raw-uploads-<ACCOUNT_ID>/uploads/*"
    }
  ]
}
```

Presigned URL mang quyền của IAM Role đã tạo ra URL đó. Vì vậy, Role này cần quyền `s3:PutObject` đối với tiền tố `uploads/`. Nếu không có quyền này, S3 sẽ từ chối yêu cầu tải tệp tin từ trình duyệt mặc dù URL vẫn hợp lệ.

### PhishingStatusLambdaRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadJobs",
      "Effect": "Allow",
      "Action": "dynamodb:GetItem",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanJobs"
    }
  ]
}
```

### PhishingFastWorkerRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeFastQueue",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:phishing-fast-queue"
    },
    {
      "Sid": "UpdateJobs",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanJobs"
    },
    {
      "Sid": "WriteCache",
      "Effect": "Allow",
      "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanCache"
    }
  ]
}
```

### PhishingFileWorkerRole

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeFileQueue",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:ap-southeast-1:<ACCOUNT_ID>:phishing-file-queue"
    },
    {
      "Sid": "UpdateJobs",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanJobs"
    },
    {
      "Sid": "WriteCache",
      "Effect": "Allow",
      "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/PhishingScanCache"
    },
    {
      "Sid": "ReadUploadedFile",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::phishing-raw-uploads-<ACCOUNT_ID>/uploads/*"
    },
    {
      "Sid": "CheckUploadExists",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::phishing-raw-uploads-<ACCOUNT_ID>"
    }
  ]
}
```

Quyền `s3:ListBucket` được áp dụng trực tiếp cho bucket (không có `/*`). Worker kiểm tra xem tệp tin đã được tải lên S3 hay chưa bằng cách yêu cầu metadata của đối tượng. Khi có quyền ListBucket nhưng tệp tin chưa tồn tại, S3 trả về lỗi 404 và Worker sẽ chờ rồi thử lại. Nếu không có quyền này, S3 trả về lỗi 403 và Worker sẽ dừng ngay lập tức, kể cả khi tệp tin sau đó được tải lên thành công.

### Các quyền tùy chọn cho hai Worker

Hai Statement dưới đây chỉ cần thiết khi các tính năng tùy chọn được bật. Thêm chúng vào mảng `Statement` của **cả hai** Worker Role.

Ghi nhật ký JSON vào reports bucket (khi biến môi trường `REPORTS_BUCKET` được thiết lập):

```json
{
  "Sid": "WriteAuditLog",
  "Effect": "Allow",
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::phishing-audit-logs-<ACCOUNT_ID>/logs/*"
}
```

Đọc API key từ Parameter Store (mục 5.4.8):

```json
{
  "Sid": "ReadApiKeys",
  "Effect": "Allow",
  "Action": "ssm:GetParameter",
  "Resource": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/phishing/*"
}
```

### Kết quả

- Bốn IAM Role đã được tạo: `PhishingIngestLambdaRole`, `PhishingStatusLambdaRole`, `PhishingFastWorkerRole`, `PhishingFileWorkerRole`.
- Mỗi Role đều có Managed Policy `AWSLambdaBasicExecutionRole` và một Inline Policy có tên `PhishingAccess`.
- Tại mục 5.4.6, mỗi Role sẽ được gán cho hàm Lambda tương ứng.