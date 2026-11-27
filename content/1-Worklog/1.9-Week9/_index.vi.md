---
title: "Nhật ký công việc tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Phát triển các module phân tích URL và email.
* Tích hợp các dịch vụ kiểm tra độ tin cậy của URL.
* Phân tích Email Headers và các dấu hiệu Phishing dựa trên văn bản.
* Kết hợp kết quả phân tích từ các liên kết và tệp đính kèm trong email.
* Chuẩn bị các bài kiểm thử cục bộ cho Detection Logic.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Phát triển cơ chế kiểm tra cấu trúc URL <br>&emsp; + Sử dụng HTTPS và các từ khóa đáng ngờ <br>&emsp; + URL sử dụng địa chỉ IP và Hostname bất thường <br>&emsp; + Giả mạo thương hiệu và liên kết rút gọn <br> - Kiểm tra quá trình chuẩn hóa URL và các dấu hiệu được trích xuất | 09/11/2026 | 09/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Phát triển cơ chế kiểm tra Domain và Landing Page <br> - Kiểm tra thông tin tuổi tên miền bằng RDAP <br> - Phân tích chuỗi chuyển hướng và thông tin chứng chỉ <br> - Kiểm tra biểu mẫu nhập mật khẩu trên Landing Page mà không gửi thông tin xác thực | 10/11/2026 | 10/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Shared modules |
| 4 | - Tích hợp các dịch vụ kiểm tra độ tin cậy của URL <br>&emsp; + VirusTotal <br>&emsp; + Google Safe Browsing <br>&emsp; + URLhaus <br> - Xử lý trường hợp thiếu API Keys, vượt giới hạn API và lỗi kết nối mạng | 11/11/2026 | 11/11/2026 | [Shared modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 5 | - Phát triển cơ chế phân tích nội dung và Header của email <br> - Kiểm tra kết quả SPF, DKIM và DMARC trong các Header hiện có <br> - Kiểm tra sự không nhất quán giữa Reply-To, Return-Path và tên hiển thị <br> - Nhận diện các nội dung mang tính khẩn cấp và yêu cầu thông tin nhạy cảm bằng tiếng Anh và tiếng Việt | 12/11/2026 | 12/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Trích xuất và phân tích liên kết trong nội dung email <br> - So sánh văn bản hiển thị của liên kết với địa chỉ đích thực tế <br> - Kiểm tra các Findings liên quan đến tệp đính kèm <br> - Thực hiện kiểm thử Offline bằng các mẫu an toàn và mẫu Phishing mô phỏng | 13/11/2026 | 13/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Unit tests |

### Kết quả đạt được trong tuần 9:

* Phát triển luồng phát hiện URL và email dựa trên các dấu hiệu đã xác định, bao gồm:
  * Sử dụng HTTPS
  * Từ khóa đáng ngờ trong URL
  * URL sử dụng địa chỉ IP và Hostname bất thường
  * Giả mạo thương hiệu
  * Liên kết rút gọn
  * Sự không nhất quán trong Email Headers

* Kiểm tra thông tin tên miền, độ tin cậy và bằng chứng xác thực email, bao gồm:
  * Thông tin tuổi tên miền bằng RDAP
  * Chuỗi chuyển hướng
  * Thông tin chứng chỉ
  * VirusTotal
  * Google Safe Browsing
  * URLhaus
  * Kết quả SPF, DKIM và DMARC

* Kết hợp nhiều dấu hiệu thành các Findings có cấu trúc, bao gồm:
  * Đặc điểm đáng ngờ của URL
  * Kết quả xác thực email
  * Sự không nhất quán trong thông tin người gửi
  * Yêu cầu cung cấp thông tin nhạy cảm
  * Các Findings liên quan đến liên kết và tệp đính kèm

* Chuẩn bị các bài kiểm thử Offline và kiểm thử lỗi từ nguồn bên ngoài, bao gồm:
  * Mẫu an toàn
  * Mẫu Phishing mô phỏng
  * Trường hợp thiếu API Keys
  * Giới hạn API bên ngoài
  * Lỗi kết nối mạng