---
title: "Chuẩn bị mã nguồn"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### Clone và chuẩn bị
```bash
git clone https://github.com/thgdoge/AWS-Phishing-Detection.git
cd AWS-Phishing-Detection/backend
python -m unittest discover -s tests -t .
python build_zip.py
```
Cài thư viện theo phiên bản repository đã chọn. Gói Worker dự kiến là `dist/detect-workers.zip`. Kiểm tra Handler và Module dùng chung đúng vị trí. Report có kết quả Unit Test nhưng đây chưa phải bằng chứng tích hợp đám mây.
![Cấu trúc mã nguồn](/images/5-Workshop/source-tree.png)

*Cấu trúc mã nguồn.*

![Kết quả Unit Test đã ghi nhận](/images/5-Workshop/unit-test.png)

*Kết quả Unit Test đã ghi nhận.*



### Tài liệu tham khảo
- [Trust Check repository](https://github.com/thgdoge/AWS-Phishing-Detection)
- [Team workshop reference](https://tran-phu-security.github.io/aws-workshop/5-workshop/5.4-lab-guide/5.4.1-source/)
- REPORT demo.docx (project documentation and demonstration figures).
