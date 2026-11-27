---
title: "Nhật ký công việc tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Đánh giá hệ thống phát hiện Phishing sau khi tích hợp.
* Xem xét các trường hợp kiểm thử chức năng và kiểm thử hồi quy.
* Phân tích các hạn chế về bảo mật, độ tin cậy và chi phí.
* Hoàn thiện tài liệu kỹ thuật và các nội dung thuyết trình dự án.
* Chuẩn bị buổi Demo cuối kỳ và bàn giao dự án.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra các Backend Unit Tests và cách tổ chức kiểm thử <br> - Thực hiện kiểm thử Offline cục bộ cho các module phát hiện URL, email và file <br> - Kiểm tra các ngưỡng phân loại điểm số và dấu hiệu trùng lặp <br> - Ghi nhận kết quả mong đợi và kết quả thực tế để đánh giá | 30/11/2026 | 30/11/2026 | [Unit tests](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 3 | - Chuẩn bị các kịch bản kiểm thử End-to-End cho tất cả chế độ quét <br> - Kiểm tra các mẫu an toàn và mẫu đáng ngờ mô phỏng <br> - Kiểm tra nội dung giải thích kết quả và mức độ tin cậy <br> - Ghi nhận các kết quả ngoài dự kiến và khả năng xảy ra False Positive | 01/12/2026 | 01/12/2026 | [Unit tests](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Project README |
| 4 | - Kiểm tra các kịch bản lỗi và phục hồi <br> - Kiểm thử hoặc mô phỏng lỗi API bên ngoài và giới hạn API <br> - Xem xét vấn đề Cache Serialization được ghi nhận trong README <br> - Kiểm tra cơ chế Retry của Queue và báo cáo lỗi | 02/12/2026 | 02/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Backend source |
| 5 | - Hoàn thiện báo cáo dự án và phần giải thích kiến trúc <br> - Tài liệu hóa các dịch vụ AWS, thao tác API và Scoring Logic <br> - Mô tả các yếu tố bảo mật và tối ưu chi phí <br> - Ghi nhận các hạn chế: <br>&emsp; + NLP dựa trên luật <br>&emsp; + YARA-lite <br>&emsp; + ClamAV tùy chọn <br>&emsp; + Chưa hỗ trợ xuất báo cáo PDF | 03/12/2026 | 03/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |
| 6 | - Chuẩn bị bài thuyết trình cuối kỳ và quy trình Demo <br> - Kiểm tra Repository và User Guide <br> - Diễn tập các kịch bản quét URL, email và file bằng các mẫu an toàn <br> - Tổng hợp kết quả dự án, các hạn chế và hướng phát triển trong tương lai | 04/12/2026 | 04/12/2026 | [Project README](https://github.com/thgdoge/AWS-Phishing-Detection) <br> User guide |

### Kết quả dự kiến đạt được trong tuần 12:

* Chuẩn bị các kịch bản đánh giá chức năng, kiểm thử hồi quy và kiểm thử End-to-End, bao gồm:
  * Kiểm thử phát hiện URL
  * Kiểm thử phát hiện email
  * Kiểm thử phát hiện file
  * Các ngưỡng phân loại Trust Score
  * Loại bỏ dấu hiệu trùng lặp
  * Phân tích False Positive
  * Giải thích kết quả và mức độ tin cậy

* Kiểm tra các hạn chế đã xác định và yêu cầu xử lý lỗi, bao gồm:
  * Lỗi API bên ngoài
  * Giới hạn API
  * Cache Serialization
  * Cơ chế Retry của Queue
  * Báo cáo lỗi
  * Hạn chế của NLP dựa trên luật
  * Cơ chế phát hiện YARA-lite
  * Tích hợp ClamAV tùy chọn
  * Chưa hỗ trợ xuất báo cáo PDF

* Tổng hợp tài liệu kiến trúc, Detection Logic và triển khai hệ thống, bao gồm:
  * Kiến trúc AWS Serverless
  * Chức năng của các dịch vụ AWS
  * Các thao tác API
  * Luồng phát hiện mối đe dọa
  * Cơ chế Trust Score
  * Các yếu tố bảo mật
  * Tối ưu chi phí
  * Các hạn chế của dự án

* Chuẩn bị nội dung thuyết trình và Demo cuối kỳ, bao gồm:
  * Báo cáo dự án
  * Giải thích kiến trúc
  * Slides thuyết trình
  * User Guide
  * Demo quét URL, email và file
  * Kết quả dự án
  * Hướng phát triển trong tương lai