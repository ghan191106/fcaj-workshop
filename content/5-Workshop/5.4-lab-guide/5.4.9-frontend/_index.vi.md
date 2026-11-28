---
title: "Chạy giao diện web"
date: 2026-09-14
weight: 9
chapter: false
pre: " <b> 5.4.9. </b> "
---

### Cấu hình và chạy
Mở `frontend/js/config.js`, đặt `API_BASE` bằng Invoke URL thực tế theo cú pháp JavaScript hiện có. Từ thư mục gốc Repository:
```bash
cd frontend
python -m http.server 8000
```
Mở `http://localhost:8000/index.html`. Chọn URL, email hoặc file. Kiểm tra trình duyệt gọi đúng API và tải file trực tiếp lên S3. Xem Network/Console nếu lỗi CORS hoặc HTTP. Dừng Server bằng Ctrl+C khi hoàn tất.
![Giao diện Trust Check](/images/5-Workshop/frontend.png)

*Giao diện Trust Check.*

![Quá trình quét](/images/5-Workshop/scan-progress.png)

*Quá trình quét.*



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.9-frontend/)
- REPORT demo.docx (project documentation and demonstration figures).
