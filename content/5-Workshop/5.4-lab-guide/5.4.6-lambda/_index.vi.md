---
title: "Tạo các hàm Lambda"
date: 2026-11-28
weight: 6
chapter: false
pre: "<b>5.4.6. </b>"
---

Hệ thống bao gồm bốn hàm Lambda. Tất cả đều sử dụng môi trường thực thi Python 3.12 và kiến trúc arm64. Mã nguồn chỉ sử dụng thư viện chuẩn của Python và `boto3` (đã được tích hợp sẵn trong Lambda), vì vậy không cần cài đặt thêm các gói thư viện bên ngoài.

| Hàm Lambda | Role (mục 5.4.5) | Mã nguồn | Bộ nhớ | Timeout |
| --- | --- | --- | --- | --- |
| `IngestLambda` | `PhishingIngestLambdaRole` | `backend\ingest_lambda.py` | 128 MB | 10 giây |
| `StatusLambda` | `PhishingStatusLambdaRole` | `backend\status_lambda.py` | 128 MB | 10 giây |
| `FastDetectWorker` | `PhishingFastWorkerRole` | `detect-workers.zip` | 512 MB | 45 giây |
| `FileDetectWorker` | `PhishingFileWorkerRole` | `detect-workers.zip` | 1024 MB | 90 giây |

### Tạo IngestLambda

1. Mở **Lambda** trong AWS Console, chọn Region **Asia Pacific (Singapore) ap-southeast-1**, sau đó chọn **Create function**.
2. Chọn **Author from scratch** và nhập:
    - **Function name:** `IngestLambda`
    - **Runtime:** Python 3.12
    - **Architecture:** arm64
3. Mở rộng mục **Change default execution role**, chọn **Use an existing role** và chọn `PhishingIngestLambdaRole`.
4. Chọn **Create function**.
5. Tại tab **Code**, mở tệp `lambda_function.py`, xóa đoạn mã mẫu và dán toàn bộ nội dung của `backend\ingest_lambda.py`. Chọn **Deploy**.
6. Mở tab **Configuration**, chọn **General configuration**, chọn **Edit** và đặt **Timeout** thành `10` giây. Chọn **Save**.
7. Chọn **Environment variables**, chọn **Edit** và thêm các biến môi trường sau:

| Key | Value |
| --- | --- |
| `JOBS_TABLE` | `PhishingScanJobs` |
| `CACHE_TABLE` | `PhishingScanCache` |
| `FAST_QUEUE_NAME` | `phishing-fast-queue` |
| `FILE_QUEUE_NAME` | `phishing-file-queue` |
| `RAW_BUCKET` | `phishing-raw-uploads-<ACCOUNT_ID>` |

Biến `RAW_BUCKET` là bắt buộc. Nếu không có biến này, hệ thống không thể tạo presigned URL cho các tệp tin. Bốn biến còn lại có giá trị mặc định giống với các giá trị trong bảng trên, tuy nhiên nên thiết lập chúng một cách rõ ràng.

Vì mã nguồn được dán vào tệp `lambda_function.py`, hãy giữ nguyên **Handler** mặc định là `lambda_function.lambda_handler`.

### Tạo StatusLambda

Thực hiện các bước tương tự như `IngestLambda` với các thông tin sau:

- **Function name:** `StatusLambda`
- **Execution role:** `PhishingStatusLambdaRole`
- **Code:** sao chép nội dung của `backend\status_lambda.py` vào `lambda_function.py`, sau đó chọn **Deploy**
- **Timeout:** `10` giây
- **Environment variables:** `JOBS_TABLE` = `PhishingScanJobs`

### Tạo FastDetectWorker

1. Chọn **Create function**, chọn **Author from scratch** và nhập:
    - **Function name:** `FastDetectWorker`
    - **Runtime:** Python 3.12
    - **Architecture:** arm64
    - **Existing role:** `PhishingFastWorkerRole`
2. Tại tab **Code**, chọn **Upload from**, chọn **.zip file**, chọn tệp `backend\dist\detect-workers.zip` đã được tạo ở mục 5.4.1, sau đó chọn **Save**.
3. Tại mục **Runtime settings**, chọn **Edit** và đặt **Handler** thành `fast_detect_worker.lambda_handler`. Chọn **Save**.
4. Tại **Configuration → General configuration → Edit**, đặt **Memory** thành `512` MB và **Timeout** thành `45` giây.
5. Tại **Configuration → Environment variables**, thêm các biến môi trường sau:

| Key | Value | Ghi chú |
| --- | --- | --- |
| `JOBS_TABLE` | `PhishingScanJobs` | Bắt buộc |
| `CACHE_TABLE` | `PhishingScanCache` | Bắt buộc |
| `REPORTS_BUCKET` | `phishing-audit-logs-<ACCOUNT_ID>` | Tùy chọn, ghi nhật ký JSON vào S3 |
| `VT_API_KEY` | VirusTotal key | Tùy chọn |
| `GSB_API_KEY` | Google Safe Browsing key | Tùy chọn |
| `ABUSECH_AUTH_KEY` | abuse.ch key | Tùy chọn |

Các biến môi trường chứa API key là tùy chọn. Nếu một nguồn không có API key, hệ thống sẽ bỏ qua nguồn đó và kết quả có mức độ tin cậy `confidence` thấp hơn. Các API key có thể được lưu trữ trong Parameter Store thay vì sử dụng biến môi trường trực tiếp (mục 5.4.8).

6. Tại **Configuration → Triggers**, chọn **Add trigger** và nhập:
    - **Source:** SQS
    - **SQS queue:** `phishing-fast-queue`
    - **Batch size:** `1`
7. Chọn **Add**.

### Tạo FileDetectWorker

Thực hiện các bước tương tự như `FastDetectWorker` với các thông tin sau:

- **Function name:** `FileDetectWorker`
- **Existing role:** `PhishingFileWorkerRole`
- **Code:** sử dụng cùng tệp `detect-workers.zip`
- **Handler:** `file_detect_worker.lambda_handler`
- **Memory:** `1024` MB, **Timeout:** `90` giây
- **Ephemeral storage** (trong General configuration): `1024` MB, vì tệp tin được tải xuống sẽ được lưu trữ tạm thời trong `/tmp`
- **Trigger:** SQS `phishing-file-queue`, **Batch size** `1`

Các biến môi trường dành cho hàm này:

| Key | Value | Ghi chú |
| --- | --- | --- |
| `JOBS_TABLE` | `PhishingScanJobs` | Bắt buộc |
| `CACHE_TABLE` | `PhishingScanCache` | Bắt buộc |
| `REPORTS_BUCKET` | `phishing-audit-logs-<ACCOUNT_ID>` | Tùy chọn |
| `VT_API_KEY` | VirusTotal key | Tùy chọn |
| `ABUSECH_AUTH_KEY` | abuse.ch key | Tùy chọn |
| `VT_UPLOAD_UNKNOWN_FILES` | `true` hoặc `false` | Tùy chọn, mặc định `true` |

Khi `VT_UPLOAD_UNKNOWN_FILES` được đặt thành `true`, những tệp tin chưa được VirusTotal nhận diện sẽ được tải lên VirusTotal để phân tích. Đặt biến này thành `false` để chỉ tra cứu bằng giá trị hash và không gửi nội dung tệp tin ra bên ngoài.

### Batch size và giới hạn của VirusTotal

Batch size bằng 1 có nghĩa là mỗi lần gọi hàm Lambda chỉ xử lý một thông điệp, giúp quá trình kiểm tra và gỡ lỗi trở nên dễ dàng hơn. Gói miễn phí của VirusTotal cho phép 4 yêu cầu mỗi phút, vì vậy việc quét liên tiếp nhiều tệp tin có thể gây ra lỗi `HTTP 429`. Trong trường hợp đó, kết quả sẽ có mức độ tin cậy `confidence` thấp hơn thay vì khiến quá trình quét thất bại.

### Kết quả

- Bốn hàm Lambda đã được tạo: `IngestLambda`, `StatusLambda`, `FastDetectWorker`, `FileDetectWorker`.
- `FastDetectWorker` được kích hoạt bởi `phishing-fast-queue` và `FileDetectWorker` được kích hoạt bởi `phishing-file-queue`, cả hai Trigger đều ở trạng thái **Enabled**.
- `IngestLambda` và `StatusLambda` sẽ được kết nối với API Gateway tại mục 5.4.7.