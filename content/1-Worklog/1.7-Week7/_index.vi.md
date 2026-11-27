---
title: "Nhật ký công việc tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Xác định yêu cầu phát hiện Phishing và phạm vi dự án.
* Nghiên cứu các mối đe dọa từ URL, email và tệp đính kèm.
* Thiết kế kiến trúc AWS Serverless hướng sự kiện (Event-driven).
* Xác định chức năng của các dịch vụ, đặc tả API và quy trình phát triển nhóm.
* Lập kế hoạch về bảo mật, chi phí và kiểm thử.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Xem xét bài toán của dự án và đối tượng người dùng mục tiêu <br> - Nghiên cứu các dấu hiệu Phishing trong URL, email và tệp đính kèm <br> - Xác định ba hình thức quét được hỗ trợ <br> - Thảo luận phạm vi dự án và kết quả mong đợi | 26/10/2026 | 26/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - So sánh phương pháp phát hiện dựa trên luật và Threat Intelligence bên ngoài <br> - Xác định các nguồn dữ liệu kiểm tra độ tin cậy: <br>&emsp; + VirusTotal <br>&emsp; + Google Safe Browsing <br>&emsp; + URLhaus <br>&emsp; + MalwareBazaar <br> - Xác định Trust Score và các mức độ rủi ro <br> - Xem xét giới hạn API và kết quả kiểm tra không đầy đủ | 27/10/2026 | 27/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 4 | - Thiết kế luồng xử lý bất đồng bộ <br>&emsp; + Amazon API Gateway và AWS Lambda <br>&emsp; + Amazon SQS Fast Queue và File Queue <br>&emsp; + Amazon DynamoDB và Amazon S3 <br> - Xây dựng luồng gửi yêu cầu, xử lý và truy xuất kết quả | 28/10/2026 | 28/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 5 | - Xác định đặc tả API <br>&emsp; + POST /scan <br>&emsp; + GET /scan/{job_id} <br> - Lập kế hoạch quản lý Job ID và chuyển đổi trạng thái <br> - Thiết kế mô hình lưu trữ Scan Jobs và Cache | 29/10/2026 | 29/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Tổ chức thư mục dự án và phân chia trách nhiệm phát triển <br> - Xem xét quy trình cộng tác bằng Git và cấu trúc mã nguồn <br> - Lập kế hoạch phân quyền tối thiểu và quản lý Secrets <br> - Chuẩn bị các mốc triển khai và kịch bản kiểm thử | 30/10/2026 | 30/10/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Backend source |

### Kết quả đạt được trong tuần 7:

* Xác định phạm vi dự án và ba chế độ quét:
  * Quét URL
  * Quét email
  * Quét file và tệp đính kèm

* Xây dựng kiến trúc AWS Serverless hướng sự kiện, kết nối các thành phần API, Compute, Queue và Storage, bao gồm:
  * Amazon API Gateway
  * AWS Lambda
  * Amazon SQS
  * Amazon DynamoDB
  * Amazon S3

* Xác định các thao tác API, trạng thái Job và yêu cầu về Trust Score, bao gồm:
  * Gửi yêu cầu quét bất đồng bộ
  * Truy xuất trạng thái Job
  * Phân loại mức độ rủi ro
  * Lưu Cache kết quả quét

* Xác định các yêu cầu về bảo mật, chi phí và kiểm thử trong quá trình triển khai, bao gồm:
  * Phân quyền IAM theo nguyên tắc đặc quyền tối thiểu
  * Quản lý Secrets an toàn
  * Giới hạn API bên ngoài
  * Tối ưu chi phí
  * Các kịch bản kiểm thử chức năng