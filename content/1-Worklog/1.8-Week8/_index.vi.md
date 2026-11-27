---
title: "Nhật ký công việc tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Thiết lập các tài nguyên Serverless cốt lõi.
* Triển khai cơ chế gửi Job và truy xuất trạng thái bất đồng bộ.
* Cấu hình Cache cơ sở dữ liệu và cơ chế tải file trực tiếp.
* Kiểm tra quyền IAM và cơ chế xử lý lỗi.
* Kiểm tra khả năng tích hợp Backend.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Cấu hình các bảng DynamoDB để lưu trữ Scan Jobs và kết quả Cache <br>&emsp; + PhishingScanJobs <br>&emsp; + PhishingScanCache <br> - Xác định Job ID và Cache Keys <br> - Kiểm tra TTL và công suất được cấp phát | 02/11/2026 | 02/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 3 | - Cấu hình các Amazon SQS Queues <br>&emsp; + phishing-fast-queue <br>&emsp; + phishing-file-queue <br>&emsp; + phishing-dlq <br> - Kiểm tra Visibility Timeout và cơ chế chuyển thông điệp đến Dead-Letter Queue | 03/11/2026 | 03/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 4 | - Phát triển luồng tiếp nhận yêu cầu trong ingest_lambda.py <br> - Kiểm tra loại quét và Payload <br> - Tạo Cache Keys bằng SHA-256 và kiểm tra kết quả đã lưu trữ <br> - Tạo Jobs và chuyển thông điệp đến Queue tương ứng | 04/11/2026 | 04/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 5 | - Cấu hình Amazon S3 để tải file lên và lưu Audit Logs tùy chọn <br> - Triển khai luồng tải file bằng Presigned URL <br> - Kiểm tra quyền truy cập Object và Lifecycle Rules <br> - Cấu hình quyền truy cập cho Workers bằng IAM Roles | 05/11/2026 | 05/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Phát triển luồng truy xuất trạng thái trong status_lambda.py <br> - Cấu hình API Gateway HTTP API Routes và CORS <br> - Kiểm thử cơ chế gửi Job và truy xuất trạng thái bằng các Request mẫu <br> - Kiểm tra cơ chế xử lý lỗi và chuyển đổi trạng thái | 06/11/2026 | 06/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Kết quả đạt được trong tuần 8:

* Xây dựng luồng Backend bất đồng bộ cốt lõi, bao gồm:
  * Gửi yêu cầu quét
  * Kiểm tra dữ liệu đầu vào
  * Tạo Jobs
  * Định tuyến thông điệp
  * Truy xuất trạng thái Job

* Xác định các Queue riêng biệt cho Fast Scan và File Scan, bao gồm:
  * phishing-fast-queue
  * phishing-file-queue
  * phishing-dlq
  * Visibility Timeout
  * Dead-Letter Routing

* Chuẩn bị cơ chế lưu trữ Jobs và Cache trên DynamoDB, bao gồm:
  * Bảng PhishingScanJobs
  * Bảng PhishingScanCache
  * Cache Keys bằng SHA-256
  * Time to Live (TTL)

* Kiểm tra khả năng tích hợp tải file trực tiếp và truy xuất trạng thái, bao gồm:
  * Amazon S3 Presigned URLs
  * Quyền truy cập IAM
  * S3 Lifecycle Rules
  * API Gateway HTTP API Routes
  * Cross-Origin Resource Sharing (CORS)
  * Xử lý lỗi và chuyển đổi trạng thái Job