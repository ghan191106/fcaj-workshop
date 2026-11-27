---
title: "Nhật ký công việc tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Phát triển luồng phân tích file và kiểm tra độ tin cậy.
* Triển khai cơ chế đánh giá rủi ro tập trung dựa trên luật.
* Xác định cơ chế đánh giá độ tin cậy và phân loại điểm số.
* Tích hợp Fast Detection Worker và File Detection Worker.
* Kiểm tra các hạn chế của cơ chế phát hiện và các trường hợp đặc biệt.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Phát triển cơ chế nhận diện và kiểm tra file <br> - Tính toán giá trị Hash SHA-256 và MD5 <br> - So sánh phần mở rộng file với Magic Bytes <br> - Nhận diện tên file gây hiểu nhầm và file có phần mở rộng kép | 16/11/2026 | 16/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 3 | - Kiểm tra các dấu hiệu trong nội dung tĩnh <br>&emsp; + Dấu hiệu Office Macro và Remote Template <br>&emsp; + Nội dung PDF có khả năng thực thi và các mục trong file nén <br>&emsp; + Biểu mẫu nhập mật khẩu HTML <br> - Đánh giá Entropy và các Findings dựa trên mẫu Byte bằng YARA-lite | 17/11/2026 | 17/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 4 | - Tích hợp kiểm tra độ tin cậy của file bằng VirusTotal và MalwareBazaar <br> - Kiểm tra cơ chế hoạt động tùy chọn của ClamAV khi clamscan khả dụng <br> - Xử lý các dịch vụ không khả dụng mà không xem chúng là kết quả an toàn <br> - Kiểm thử bằng các file mẫu vô hại và phản hồi mô phỏng | 18/11/2026 | 18/11/2026 | [Detection modules](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Shared modules |
| 5 | - Phát triển các quy tắc tính điểm tập trung trong common/scoring.py <br> - Áp dụng cơ chế trừ điểm, loại bỏ dấu hiệu trùng lặp và giới hạn điểm theo nhóm <br> - Phân loại điểm số thành SAFE, SUSPICIOUS hoặc DANGEROUS <br> - Tạo nội dung giải thích và mức độ tin cậy | 19/11/2026 | 19/11/2026 | [Shared modules](https://github.com/thgdoge/AWS-Phishing-Detection) |
| 6 | - Tích hợp FastDetectWorker và FileDetectWorker với Scoring Pipeline <br> - Cập nhật kết quả Job vào DynamoDB <br> - Kiểm tra điều kiện lưu Cache và cơ chế lưu Audit Logs tùy chọn trên S3 <br> - Kiểm thử các trạng thái lỗi và kết quả có độ tin cậy thấp | 20/11/2026 | 20/11/2026 | [Backend source](https://github.com/thgdoge/AWS-Phishing-Detection) <br> Unit tests |

### Kết quả đạt được trong tuần 10:

* Chuẩn bị cơ chế phân tích file dựa trên Metadata, chữ ký và dữ liệu độ tin cậy, bao gồm:
  * Giá trị Hash SHA-256 và MD5
  * Phần mở rộng file và Magic Bytes
  * Tên file gây hiểu nhầm và phần mở rộng kép
  * Dấu hiệu Office Macro
  * Nội dung PDF có khả năng thực thi
  * Phân tích Entropy
  * Findings dựa trên mẫu Byte bằng YARA-lite
  * Kiểm tra độ tin cậy bằng VirusTotal và MalwareBazaar

* Xây dựng cơ chế Trust Score tập trung và nội dung giải thích kết quả, bao gồm:
  * Tính điểm rủi ro dựa trên luật
  * Cơ chế trừ điểm rủi ro
  * Phân loại SAFE
  * Phân loại SUSPICIOUS
  * Phân loại DANGEROUS
  * Giải thích mức độ rủi ro

* Kiểm tra cơ chế đánh giá độ tin cậy và ngăn ngừa việc trừ điểm trùng lặp, bao gồm:
  * Mức độ tin cậy
  * Loại bỏ dấu hiệu trùng lặp
  * Giới hạn điểm theo nhóm
  * Dịch vụ bên ngoài không khả dụng
  * Kết quả phát hiện có độ tin cậy thấp

* Tích hợp luồng xử lý Worker với cơ chế lưu trữ kết quả và Cache, bao gồm:
  * FastDetectWorker
  * FileDetectWorker
  * Scoring Pipeline tập trung
  * Lưu trữ kết quả trên DynamoDB
  * Điều kiện lưu Cache
  * Audit Logs tùy chọn trên S3
  * Xử lý trạng thái lỗi