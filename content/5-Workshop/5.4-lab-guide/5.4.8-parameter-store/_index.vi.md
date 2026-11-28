---
title: "Lưu API Keys trong Parameter Store (tùy chọn)"
date: 2026-09-14
weight: 8
chapter: false
pre: " <b> 5.4.8. </b> "
---

### Tạo Parameters (tùy chọn)
Trong Systems Manager → Parameter Store, tạo Standard SecureString `/phishing/VT_API_KEY`, `/phishing/GSB_API_KEY`, `/phishing/ABUSECH_AUTH_KEY` nếu có. Sử dụng KMS Key phù hợp. Cấp Worker quyền đọc đúng ARN cần thiết (và giải mã nếu cần).
Đặt `SSM_PREFIX=/phishing` trên hai Worker. Xóa biến chứa Key trùng lặp khi chuyển sang SSM vì mã ưu tiên biến môi trường. Thiếu Key làm giảm bằng chứng khả dụng. Không để lộ giá trị bí mật trong ảnh.
<!-- TODO: Bổ sung static/images/5-Workshop/parameter-store.png — Chỉ hiển thị tên Parameter. Sau đó chèn ![Chỉ hiển thị tên Parameter](/images/5-Workshop/parameter-store.png) -->



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.8-parameter-store/)
- REPORT demo.docx (project documentation and demonstration figures).
