---
title: "Tạo API Gateway"
date: 2026-09-14
weight: 7
chapter: false
pre: " <b> 5.4.7. </b> "
---

### Tạo HTTP API
Trong API Gateway chọn HTTP API → Build. Đặt tên `PhishingDetectionAPI`, thêm hai Lambda Integration với Payload Format 2.0 và tạo Route:
| Method | Route | Integration |
| --- | --- | --- |
| POST | /scan | IngestLambda |
| GET | /scan/{job_id} | StatusLambda |
Giữ `$default` với Auto-deploy. Cấu hình CORS cho `http://localhost:8000`, GET, POST, OPTIONS và content-type. Ghi lại Invoke URL. Có thể giới hạn Rate 10 request/giây và Burst 20. CORS không phải xác thực; cần kiểm soát truy cập và giám sát khi triển khai công khai.
### Kiểm tra
Gửi URL vô hại qua Frontend và kiểm tra Job ID hoặc kết quả Cache hợp lệ.
<!-- TODO: Bổ sung static/images/5-Workshop/api-routes.png — API Routes. Sau đó chèn ![API Routes](/images/5-Workshop/api-routes.png) -->

<!-- TODO: Bổ sung static/images/5-Workshop/api-cors.png — Cấu hình API CORS. Sau đó chèn ![Cấu hình API CORS](/images/5-Workshop/api-cors.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.7-api-gateway/)
- REPORT demo.docx (project documentation and demonstration figures).
