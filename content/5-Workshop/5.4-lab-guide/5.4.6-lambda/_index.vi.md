---
title: "Tạo Lambda Functions"
date: 2026-09-14
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

### Tạo các hàm
Trong Lambda tạo bốn hàm (Python 3.12, arm64 nếu thư viện tương thích) với Role tương ứng.
| Hàm | Handler | Memory | Timeout |
| --- | --- | --- | --- |
| IngestLambda | lambda_function.lambda_handler | mặc định | 10 giây |
| StatusLambda | lambda_function.lambda_handler | mặc định | 10 giây |
| FastDetectWorker | fast_detect_worker.lambda_handler | 512 MB | 45 giây |
| FileDetectWorker | file_detect_worker.lambda_handler | 1024 MB | 90 giây |
Dán `ingest_lambda.py` và `status_lambda.py` vào lambda_function.py tương ứng rồi Deploy (kiểm tra Imports). Upload ZIP cho hai Worker, đặt Handler và cấp 1024 MB Ephemeral Storage cho File Worker.
### Biến môi trường
| Hàm | Key | Value |
| --- | --- | --- |
| Tất cả | JOBS_TABLE | PhishingScanJobs |
| Ingest + Workers | CACHE_TABLE | PhishingScanCache |
| Ingest | FAST_QUEUE_NAME | phishing-fast-queue |
| Ingest | FILE_QUEUE_NAME | phishing-file-queue |
| Ingest | RAW_BUCKET | tên Upload Bucket thực tế |
| Workers (tùy chọn) | REPORTS_BUCKET | tên Audit Bucket thực tế |
| File Worker | VT_UPLOAD_UNKNOWN_FILES | false |
Các Key `VT_API_KEY`, `GSB_API_KEY` và `ABUSECH_AUTH_KEY` có thể đặt trên Worker phù hợp hoặc lưu SSM. Mã tham chiếu mặc định tải file chưa biết lên VirusTotal; lab này tắt tính năng đó để không gửi nội dung file ra ngoài. Đối chiếu tên biến với phiên bản triển khai.
### Kết nối Queue
Thêm SQS Trigger: Fast Queue → FastDetectWorker, File Queue → FileDetectWorker. Bắt đầu Batch Size 1 và kiểm tra Event Source Mapping đã bật.
<!-- TODO: Bổ sung static/images/5-Workshop/lambda-functions.png — Bốn Lambda Functions. Sau đó chèn ![Bốn Lambda Functions](/images/5-Workshop/lambda-functions.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/lambda-trigger.png — SQS Triggers. Sau đó chèn ![SQS Triggers](/images/5-Workshop/lambda-trigger.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.6-lambda/)
- REPORT demo.docx (project documentation and demonstration figures).
