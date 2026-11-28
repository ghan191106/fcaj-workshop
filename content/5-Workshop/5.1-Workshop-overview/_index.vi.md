---
title: "Tổng quan"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Giới thiệu
Trust Check kết hợp luật heuristic, phân tích tĩnh và dữ liệu độ tin cậy bên ngoài. Workshop sử dụng vùng Singapore (`ap-southeast-1`), Python 3.12 và giao diện HTML/CSS/JavaScript chạy cục bộ. Thời lượng dự kiến 2–3 giờ.

### Trust Score
| Điểm | Phân loại |
| --- | --- |
| 80–100 | SAFE – An toàn |
| 50–79 | SUSPICIOUS – Đáng ngờ |
| 0–49 | DANGEROUS – Nguy hiểm |

Confidence (HIGH, MEDIUM, LOW) phản ánh mức độ đầy đủ của bằng chứng; SAFE không bảo đảm an toàn tuyệt đối. Phân tích thất bại được báo là SCAN ERROR.

### Mục tiêu
- Triển khai API Gateway, bốn Lambda, SQS, DynamoDB và S3.
- Tích hợp nguồn độ tin cậy, theo dõi Job và đọc kết quả.
- Kiểm tra luồng hoạt động và dọn dẹp tài nguyên.

### Phạm vi và hạn chế
Detector sử dụng luật thay vì ML; phân tích file là phân tích tĩnh, YARA-lite không phải YARA đầy đủ và ClamAV cần clamscan. Dấu hiệu xác thực email lấy từ Header đã cung cấp. Chưa hỗ trợ đăng nhập và xuất PDF. Chi phí phụ thuộc mức sử dụng; kiểm tra Billing.
![Kiến trúc tổng thể](/images/5-Workshop/architecture.png)

*Kiến trúc tổng thể.*

![Ví dụ phân loại điểm](/images/5-Workshop/score-examples.png)

*Ví dụ phân loại điểm.*





