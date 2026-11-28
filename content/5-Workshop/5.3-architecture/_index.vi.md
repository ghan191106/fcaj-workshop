---
title: "Kiến trúc và luồng dữ liệu"
date: 2026-09-14
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Các thành phần
| Thành phần | Trách nhiệm |
| --- | --- |
| HTTP API | POST /scan và GET /scan/{job_id} |
| IngestLambda | Kiểm tra đầu vào, Cache, tạo Job và URL tải file |
| StatusLambda | Truy xuất trạng thái và kết quả |
| FastDetectWorker | Phân tích URL và email |
| FileDetectWorker | Phân tích tĩnh file |
| SQS | Hai hàng đợi xử lý và DLQ |
| DynamoDB | Job và kết quả Cache |
| S3 | File tải lên và Audit Logs tùy chọn |
| IAM / CloudWatch | Phân quyền và giám sát |

### Luồng dữ liệu
1. Frontend gửi `type` và `payload` đến API.
2. IngestLambda kiểm tra Cache URL/email bằng SHA-256; nếu không có kết quả hợp lệ thì tạo Job PENDING.
3. SQS chuyển Job URL/email đến Fast Worker và Job file đến File Worker. File được tải trực tiếp lên S3 bằng Presigned URL có thời hạn ngắn.
4. Worker chuyển trạng thái PROCESSING, phân tích dấu hiệu nội bộ và bằng chứng bên ngoài, sau đó tính điểm.
5. Kết quả hoàn thành lưu vào DynamoDB; kết quả đủ điều kiện lưu Cache 24 giờ. Job hết hạn sau 7 ngày.
6. Frontend truy vấn trạng thái đến khi hoàn thành. Lỗi phân tích có thể được lưu ở trạng thái COMPLETED với SCAN ERROR thay vì chuyển DLQ.

### Nguyên tắc thiết kế
Hai Queue tách biệt giúp cô lập tải. IAM giới hạn quyền và S3 giữ riêng tư. Ứng dụng phải kiểm tra thời gian hết hạn vì TTL xóa bất đồng bộ. Không lưu Cache kết quả lỗi hoặc Confidence thấp. Sáu trụ cột Well-Architected định hướng giám sát, phân quyền, Retry, cấu hình tài nguyên, chi phí và tính bền vững.
![Kiến trúc tổng thể](/images/5-Workshop/architecture.png)

*Kiến trúc tổng thể.*

![Luồng dữ liệu bất đồng bộ](/images/5-Workshop/data-flow.png)

*Luồng dữ liệu bất đồng bộ.*

![Sơ đồ hạ tầng (không phải ảnh Console)](/images/5-Workshop/infrastructure.png)

*Sơ đồ hạ tầng (không phải ảnh Console).*



