---
title: "Dọn dẹp tài nguyên"
date: 2026-09-14
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Xóa tài nguyên Lab
Trước khi xóa, lưu bằng chứng không nhạy cảm cần thiết và xác nhận tài nguyên chỉ thuộc Lab này. Thao tác xóa không thể hoàn tác.
1. Dừng Frontend Server và xóa HTTP API của Lab để ngừng nhận yêu cầu mới.
2. Tắt/xóa Event Source Mapping của Worker, sau đó xóa bốn Lambda của Lab.
3. Xóa hai Queue xử lý và DLQ sau khi xác nhận không còn Job cần giữ.
4. Xóa hai bảng DynamoDB của Lab sau khi lưu bản ghi cần thiết.
5. Làm trống S3 Bucket của Lab (gồm Versions nếu bật), sau đó xóa Bucket.
6. Xóa Parameter `/phishing/` được tạo riêng cho Lab nếu có; thu hồi Key bên ngoài không còn sử dụng nếu phù hợp.
7. Xóa IAM Role và Inline Policy của Lab; xóa Log Group và Alarm CloudWatch không còn cần thiết.
8. Kiểm tra Billing và Cost Explorer để phát hiện chi phí còn lại. Không xóa tài nguyên dùng chung hoặc Production.

Report ước tính 7,68 USD/tháng cho 10.000 lượt quét trước Credits theo mô hình Provisioned Capacity giả định. Đây không phải hóa đơn thực tế. Cảnh báo ngân sách không tự động ngừng tiêu thụ tài nguyên.


### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.6-cleanup/)
- REPORT demo.docx (project documentation and demonstration figures).
