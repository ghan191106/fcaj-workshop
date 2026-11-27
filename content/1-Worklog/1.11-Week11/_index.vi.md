---
title: "Nhật ký công việc tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Phát triển giao diện web cho cả ba chế độ quét.
* Tích hợp các yêu cầu từ Frontend với Backend APIs.
* Triển khai và cấu hình các Detection Workers.
* Kiểm tra cơ chế bảo vệ thông tin xác thực và chi phí vận hành.
* Kiểm tra quy trình xử lý yêu cầu từ đầu đến cuối.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Phát triển giao diện web bằng HTML, CSS và JavaScript <br> - Tạo các biểu mẫu đầu vào cho URL, email và file <br> - Kiểm tra cơ chế xác thực dữ liệu đầu vào phía Client <br> - Chuẩn bị các thành phần hiển thị kết quả và thông báo lỗi | 23/11/2026 | 23/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Kết nối Frontend với API Gateway bằng API_BASE <br> - Triển khai cơ chế gửi yêu cầu quét và xử lý Job ID <br> - Triển khai tải file trực tiếp lên S3 bằng Presigned URL <br> - Kiểm tra cơ chế xử lý lỗi trình duyệt và lỗi tải file | 24/11/2026 | 24/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 4 | - Triển khai cơ chế truy vấn kết quả bất đồng bộ (Polling) <br> - Hiển thị tiến độ Job và Trust Score <br> - Hiển thị mức độ rủi ro, độ tin cậy và nội dung giải thích bằng tiếng Việt <br> - Kiểm tra cách hiển thị SCAN ERROR và kết quả không đầy đủ trên giao diện | 25/11/2026 | 25/11/2026 | [Frontend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Project README |
| 5 | - Đóng gói mã nguồn Worker bằng build_zip.py <br> - Cấu hình Lambda Handlers, bộ nhớ và Timeout <br> - Cấu hình biến môi trường hoặc SSM SecureString Parameters <br> - Kiểm tra quyền IAM và tránh đưa API Keys vào Git Commit | 26/11/2026 | 26/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Kiểm thử toàn bộ luồng hoạt động từ trình duyệt đến Backend <br> - Kiểm tra Logs và quá trình xử lý Queue trong các lần quét thử nghiệm <br> - Kiểm tra hoạt động Cache, TTL và cấu hình S3 Lifecycle <br> - Kiểm tra mức sử dụng API và các thiết lập kiểm soát chi phí | 27/11/2026 | 27/11/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Kết quả đạt được trong tuần 11:

* Chuẩn bị giao diện Frontend cho việc gửi URL, email và file, bao gồm:
  * Giao diện HTML, CSS và JavaScript
  * Biểu mẫu quét URL
  * Biểu mẫu quét email
  * Biểu mẫu tải file
  * Kiểm tra dữ liệu đầu vào phía Client
  * Các thành phần hiển thị kết quả và thông báo lỗi

* Kết nối giao diện với quy trình xử lý API bất đồng bộ và hiển thị kết quả, bao gồm:
  * Tích hợp Amazon API Gateway
  * Gửi yêu cầu quét
  * Xử lý Job ID
  * Tải file bằng Amazon S3 Presigned URLs
  * Truy vấn kết quả bất đồng bộ
  * Trực quan hóa Trust Score
  * Phân loại rủi ro và mức độ tin cậy
  * Giải thích rủi ro bằng tiếng Việt

* Kiểm tra quy trình đóng gói, triển khai Workers và cấu hình thông tin xác thực, bao gồm:
  * Worker Deployment Packages
  * Lambda Handlers
  * Cấu hình bộ nhớ và Timeout
  * Biến môi trường
  * SSM SecureString Parameters
  * IAM Permissions
  * Bảo vệ API Keys

* Xây dựng các kịch bản kiểm thử End-to-End và kiểm soát chi phí, bao gồm:
  * Luồng hoạt động từ trình duyệt đến Backend
  * Application Logs
  * Xử lý thông điệp trên Amazon SQS
  * Hoạt động Cache trên DynamoDB
  * Time to Live (TTL)
  * Cấu hình Amazon S3 Lifecycle
  * Mức sử dụng API bên ngoài
  * Kiểm soát chi phí vận hành