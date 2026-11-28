---
title: "Các bước chuẩn bị"
date: 2026-11-28
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Trước khi triển khai **Trust Check** tại mục 5.4, hãy chuẩn bị tài khoản AWS, quyền IAM, các công cụ trên máy tính cá nhân và mã nguồn cần thiết dưới đây.

### 1. Tài khoản AWS và quyền truy cập

- Một **tài khoản AWS** đang hoạt động, sử dụng Region **Asia Pacific (Singapore)** `ap-southeast-1`.
- IAM User hoặc Role có quyền tạo và quản lý các dịch vụ: **DynamoDB, Amazon S3, Amazon SQS, IAM, AWS Lambda, API Gateway (HTTP API), Systems Manager Parameter Store (tùy chọn) và CloudWatch.**
- Đảm bảo đã bật cảnh báo chi phí hoặc tính năng giám sát AWS Free Tier để theo dõi mức sử dụng tài nguyên trong quá trình thực hành.

### 2. Môi trường và công cụ trên máy tính cá nhân

Kiểm tra các công cụ sau đã được cài đặt trên máy tính của bạn thông qua Windows PowerShell hoặc Terminal:

- **Python 3.12** (tương ứng với môi trường thực thi `Python 3.12` của Lambda) — kiểm tra bằng lệnh `python --version`. Không cần cài đặt thêm các gói `pip` bên ngoài vì backend chỉ sử dụng thư viện chuẩn của Python và `boto3` (được tích hợp sẵn trong Lambda).
- **Git** — kiểm tra bằng lệnh `git --version`.
- **Trình duyệt web hiện đại** (Chrome hoặc Edge) để thao tác trên AWS Management Console và kiểm thử giao diện frontend.

### 3. API Key của các dịch vụ Threat Intelligence bên ngoài (Tùy chọn)

Hệ thống có thể hoạt động mà không cần API key bên ngoài (với độ tin cậy thấp hơn), hoặc bạn có thể chuẩn bị các API key thuộc gói miễn phí để sử dụng đầy đủ khả năng phát hiện tại mục 5.4.6 / 5.4.8:

- **VirusTotal** (`VT_API_KEY`, API key dự phòng tùy chọn `VT_BACKUP_API_KEYS`)
- **Google Safe Browsing** (`GSB_API_KEY`)
- **abuse.ch** (`ABUSECH_AUTH_KEY`)

### 4. Sao chép mã nguồn

Mở PowerShell và clone repository `AWS-Phishing-Detection` được sử dụng tại mục 5.4.1:

```bash
git clone https://github.com/thgdoge/AWS-Phishing-Detection.git
cd AWS-Phishing-Detection
```

Kiểm tra thư mục `backend` có chứa các tệp và thư mục `ingest_lambda.py`, `status_lambda.py`, `build_zip.py`, `common/`, `detectors/` và `tests/`.