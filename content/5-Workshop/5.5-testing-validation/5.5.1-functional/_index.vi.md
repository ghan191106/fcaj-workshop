---
title: "Kiểm thử chức năng"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

### Quy trình kiểm thử
Mở Trust Check và gửi URL hợp lệ như https://example.com, URL mô phỏng Phishing dùng tên miền ví dụ dành riêng, email an toàn, email đáng ngờ mô phỏng và file thử nghiệm vô hại. Không thực thi file được gửi. Kiểm tra trạng thái Job, điểm, phân loại và giải thích. Với file, kiểm tra Object tải lên và kết quả Worker.
### Kết quả Demo đã ghi nhận
| Chế độ | Điểm quan sát | Phân loại | Dấu hiệu |
| --- | --- | --- | --- |
| URL | 45 | DANGEROUS | Giả mạo thương hiệu, từ khóa đáng ngờ và HTTP |
| Email | 0 | DANGEROUS | Người gửi không nhất quán và dấu hiệu xác thực |
| File | 55 | SUSPICIOUS | Phần mở rộng không khớp chữ ký file |
Các ảnh lấy từ hình 4.2–4.4 của report demo. Ví dụ chưa có bằng chứng từ nguồn bên ngoài; ClamAV bị bỏ qua ở file. Đây là kết quả minh họa, không phải độ chính xác đo được hay bằng chứng tất cả Test Case đều PASS. Ghi nhận thêm mẫu an toàn và bằng chứng Backend riêng.
![Kết quả quét URL](/images/5-Workshop/test-link.png)

*Kết quả quét URL.*

![Kết quả quét email](/images/5-Workshop/test-email.png)

*Kết quả quét email.*

![Kết quả quét file](/images/5-Workshop/test-file.png)

*Kết quả quét file.*

![Kết quả hoàn thành trên giao diện](/images/5-Workshop/scan-complete.png)

*Kết quả hoàn thành trên giao diện.*



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.5-testing-validation/5.5.1-functional/)
- REPORT demo.docx (project documentation and demonstration figures).
