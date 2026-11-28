---
title: "Tổng quan"
date: 2026-11-28
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

### Trust Check là gì?

Trust Check kiểm tra đường liên kết, email hoặc tệp tin để phát hiện các dấu hiệu lừa đảo (phishing) hoặc mã độc (malware). Thay vì chỉ đưa ra kết quả “an toàn” hoặc “không an toàn”, hệ thống cung cấp điểm tin cậy (Trust Score) từ 0 đến 100 và giải thích lý do điểm bị trừ.

| Điểm | Mức độ |
| --- | --- |
| 80 – 100 | SAFE (An toàn) |
| 50 – 79 | SUSPICIOUS (Đáng ngờ) |
| Dưới 50 | DANGEROUS (Nguy hiểm) |

Mỗi kết quả cũng có trường `confidence` (HIGH, MEDIUM, LOW), thể hiện mức độ tin cậy dựa trên số lượng nguồn thông tin uy tín bên ngoài đã phản hồi. Kết quả SAFE với độ tin cậy LOW chỉ có nghĩa là chưa phát hiện dấu hiệu nguy hiểm, không đồng nghĩa với việc nội dung đã được xác nhận là an toàn.

### Những gì bạn sẽ xây dựng

- **API Gateway (HTTP API):** tiếp nhận các yêu cầu `POST /scan` và `GET /scan/{job_id}`.
- **Lambda (Python 3.12):** gồm bốn hàm: `IngestLambda`, `StatusLambda`, `FastDetectWorker`, `FileDetectWorker`.
- **SQS:** `phishing-fast-queue` dành cho đường liên kết và email, `phishing-file-queue` dành cho tệp tin, và `phishing-dlq` dành cho các thông điệp xử lý thất bại.
- **DynamoDB:** `PhishingScanJobs` lưu trạng thái và kết quả xử lý, `PhishingScanCache` lưu kết quả vào bộ nhớ đệm với thời gian tồn tại (TTL).
- **S3:** một bucket tiếp nhận các tệp tin được người dùng tải lên thông qua presigned URL.
- **Systems Manager Parameter Store (tùy chọn):** lưu trữ các API key dưới dạng `SecureString`.
- **CloudWatch:** theo dõi nhật ký và các chỉ số hoạt động.
- **Giao diện web frontend** được xây dựng bằng HTML, CSS và JavaScript, chạy trên máy tính cá nhân.

Ngoài AWS, hệ thống còn sử dụng VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar và RDAP thông qua các gói miễn phí.

### Sau khi hoàn thành workshop, bạn sẽ

- Hiểu được chức năng của từng dịch vụ và lý do đường liên kết, email được xử lý riêng biệt với tệp tin.
- Triển khai được một hệ thống Serverless hoàn chỉnh trên AWS Console.
- Kiểm thử hệ thống với các mẫu đường liên kết, email và tệp tin, đồng thời đọc hiểu điểm số và các lý do đánh giá.
- Biết cách theo dõi nhật ký, chỉ số hoạt động và Dead-Letter Queue trong CloudWatch và SQS.
- Xóa toàn bộ tài nguyên sau khi hoàn thành workshop.

### Thông tin chung

- **Region:** Singapore (`ap-southeast-1`).
- **Thời gian:** khoảng 2 đến 3 giờ (ước tính).
- **Chi phí:** tất cả dịch vụ đều tính phí theo mức sử dụng và với quy mô của workshop, phần lớn tài nguyên có thể nằm trong phạm vi AWS Free Tier. Tuy nhiên, bạn vẫn cần kiểm tra trang Billing và thực hiện mục 5.6 sau khi hoàn thành.

### Những tính năng không bao gồm

Workshop được xây dựng dựa trên mã nguồn hiện tại, do đó có một số giới hạn như sau:

- ClamAV chỉ hoạt động khi môi trường có `clamscan`. Trên môi trường Lambda thông thường, bước này sẽ được bỏ qua.
- YARA là tập hợp các quy tắc nhận diện chuỗi byte được viết thủ công, không sử dụng thư viện YARA chính thức.
- Phân tích email sử dụng các quy tắc tiếng Anh và tiếng Việt, không sử dụng mô hình Machine Learning.
- SPF, DKIM và DMARC được đọc từ phần email header mà người dùng nhập vào. Hệ thống không trực tiếp truy vấn DNS.
- Hệ thống không hỗ trợ xuất báo cáo PDF và không có chức năng đăng nhập người dùng.

![Kiến trúc hệ thống](/images/5-Workshop/5.1-Workshop-overview/architecture.png)