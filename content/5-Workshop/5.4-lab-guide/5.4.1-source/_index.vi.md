---
title: "Chuẩn bị mã nguồn"
date: 2026-11-28
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

Trước khi tạo bất kỳ tài nguyên AWS nào, hãy xác nhận rằng mã nguồn hoạt động chính xác trên máy tính cá nhân và xây dựng gói triển khai cho hai hàm Worker.

### Chạy bộ kiểm thử

Mở PowerShell, di chuyển đến thư mục `backend` của mã nguồn đã clone tại mục 5.2 và thực hiện các lệnh sau:

```powershell
cd AWS-Phishing-Detection\backend
python -m unittest discover -s tests -t .
```

Bộ kiểm thử không yêu cầu kết nối mạng hoặc tài khoản AWS. Khi quá trình kiểm thử thành công, kết quả sẽ kết thúc bằng dòng `Ran ... tests`, theo sau là `OK`.

![Kết quả chạy bộ kiểm thử](/images/5-Workshop/5.4-lab-guide/5.4.1-source/unitest.png)

Kết quả đầu ra có thể chứa các dòng `Traceback`. Đây là những nhật ký từ các trường hợp lỗi được bộ kiểm thử chủ động kích hoạt và không phải là lỗi kiểm thử thực sự. Kết quả kiểm thử được xác định dựa trên dòng cuối cùng.

### Xây dựng gói triển khai

Trong thư mục `backend`, thực hiện lệnh:

```powershell
python build_zip.py
```

Lệnh này tạo tệp `dist\detect-workers.zip` (khoảng 33 KB). Gói triển khai chứa hai tệp handler `fast_detect_worker.py` và `file_detect_worker.py` tại thư mục gốc của tệp ZIP, cùng với hai thư mục `common` và `detectors`.

`FastDetectWorker` và `FileDetectWorker` sử dụng chung gói triển khai này. `IngestLambda` và `StatusLambda` lần lượt là hai tệp Python độc lập, `backend\ingest_lambda.py` và `backend\status_lambda.py`, nên không cần đóng gói.

### Kết quả

- Bộ kiểm thử hoàn thành với trạng thái `OK`.
- Tệp `backend\dist\detect-workers.zip` đã được tạo thành công.