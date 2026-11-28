---
title: "Dọn dẹp tài nguyên"
date: 2026-11-28
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

Các tài nguyên được sử dụng trong workshop này có thể tiếp tục phát sinh chi phí nếu không được xóa, đặc biệt là dung lượng Provisioned của DynamoDB, dữ liệu lưu trữ trong S3 và nhật ký CloudWatch. Sau khi hoàn thành quá trình kiểm thử, hãy xóa các tài nguyên theo thứ tự bên dưới. Thứ tự này được thực hiện từ các lớp bên ngoài vào bên trong nhằm tránh các lỗi do tài nguyên vẫn còn được tham chiếu.

### Bước 1: Xóa API Gateway

1. Mở **API Gateway** và chọn HTTP API của hệ thống.
2. Chọn **Actions**, chọn **Delete**, sau đó xác nhận.

### Bước 2: Xóa các hàm Lambda

1. Mở **Lambda**.
2. Chọn bốn hàm `IngestLambda`, `StatusLambda`, `FastDetectWorker` và `FileDetectWorker`.
3. Chọn **Actions**, chọn **Delete**, nhập `confirm`, sau đó xác nhận.

Khi xóa một hàm Lambda, các Event Source Mapping kết nối hàm đó với SQS cũng sẽ được xóa.

### Bước 3: Xóa các hàng đợi SQS

1. Mở **SQS**.
2. Lần lượt chọn ba queue `phishing-fast-queue`, `phishing-file-queue` và `phishing-dlq`.
3. Chọn **Delete**, nhập `delete`, sau đó xác nhận.

### Bước 4: Xóa các bảng DynamoDB

1. Mở **DynamoDB** và chọn **Tables**.
2. Chọn bảng `PhishingScanJobs`, chọn **Delete**, sau đó xác nhận.
3. Thực hiện tương tự đối với bảng `PhishingScanCache`.

### Bước 5: Xóa các S3 bucket

Bucket phải được làm trống trước khi có thể xóa.

1. Mở **S3** và chọn upload bucket (giá trị của `RAW_BUCKET`).
2. Chọn **Empty**, nhập `permanently delete`, sau đó xác nhận.
3. Chọn **Delete**, nhập tên bucket, sau đó xác nhận.
4. Thực hiện tương tự đối với reports bucket (giá trị của `REPORTS_BUCKET`) nếu bucket này đã được tạo.

### Bước 6: Xóa các IAM Role và Policy

1. Mở **IAM** và chọn **Roles**.
2. Chọn các Execution Role đã được tạo tại mục 5.4.5, sau đó chọn **Delete**.
3. Chọn **Policies**, lọc theo **Customer managed**, sau đó xóa các Policy được tạo riêng cho hệ thống nếu có.

### Bước 7: Xóa các Parameter trong Parameter Store

1. Mở **AWS Systems Manager** và chọn **Parameter Store**.
2. Chọn các Parameter có tiền tố `/phishing/` đã được tạo cho workshop này, chọn **Delete**, sau đó xác nhận.

Bước này sẽ xóa các API key đã được lưu trữ tại mục 5.4.8.

### Bước 8: Xóa các CloudWatch Log Group

Các Log Group không được tự động xóa cùng với các hàm Lambda và có thể tiếp tục phát sinh chi phí lưu trữ.

1. Mở **CloudWatch**, chọn **Logs**, sau đó chọn **Log groups**.
2. Nhập `/aws/lambda/` vào ô tìm kiếm.
3. Chọn các Log Group tương ứng với bốn hàm Lambda đã đề cập ở trên, chọn **Actions**, chọn **Delete log group(s)**, sau đó xác nhận.

### Kiểm tra lần cuối

Mở lại từng dịch vụ trên và xác nhận rằng tất cả các tài nguyên được tạo cho hệ thống đã được xóa. Bạn có thể kiểm tra trang **Billing and Cost Management** vào ngày hôm sau để đảm bảo không có thêm các khoản phí ngoài dự kiến.