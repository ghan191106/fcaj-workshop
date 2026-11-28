---
title: "Kiểm thử lỗi và Cache"
date: 2026-09-14
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

### Kịch bản lỗi và Cache
Chỉ sử dụng Endpoint Lab. Bảng dưới là hành vi kỳ vọng từ hướng dẫn tham chiếu, không phải kết quả PASS đã ghi nhận.
| Kịch bản | Hành vi kỳ vọng |
| --- | --- |
| Type không hỗ trợ | HTTP 400 |
| Job ID không tồn tại | HTTP 404 |
| URL không phải HTTP(S) | SCAN ERROR |
| Job file chưa tải lên | SCAN ERROR sau thời gian chờ |
| API bên ngoài không khả dụng | Giảm Confidence, không mặc định an toàn |
| Lặp URL/email có Cache hợp lệ | Tái sử dụng Cache |
| Confidence LOW hoặc SCAN ERROR | Không lưu Cache |

### Kiểm tra tài nguyên AWS
Mở DynamoDB → Explore table items, đối chiếu trạng thái Job và `expires_at`; kiểm tra Cache sau khi lặp yêu cầu đủ điều kiện. Trong CloudWatch xem Log Group `/aws/lambda/` của bốn hàm. Trong SQS kiểm tra độ sâu Queue và DLQ, không xóa bằng chứng. Hướng dẫn tham chiếu ghi nhận khả năng HTTP 500 khi Cache Hit do chuyển kiểu Decimal của DynamoDB sang JSON; kiểm tra và ghi lại nếu xảy ra, không khẳng định đã sửa. Cache file lúc tiếp nhận còn hạn chế do chưa có Hash nội dung.

### Ghi nhận bằng chứng
Lưu phản hồi thực tế và chỉ đánh dấu PASS hoặc FAIL sau khi thực hiện.
<!-- TODO: Bổ sung static/images/5-Workshop/test-error.png — Phản hồi lỗi. Sau đó chèn ![Phản hồi lỗi](/images/5-Workshop/test-error.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/cloudwatch.png — Logs thực thi Worker. Sau đó chèn ![Logs thực thi Worker](/images/5-Workshop/cloudwatch.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/cache-items.png — Bản ghi Cache. Sau đó chèn ![Bản ghi Cache](/images/5-Workshop/cache-items.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.5-testing-validation/5.5.2-errors-cache/)
- REPORT demo.docx (project documentation and demonstration figures).
