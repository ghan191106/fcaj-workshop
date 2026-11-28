---
title: "Lưu trữ API key trong Parameter Store (tùy chọn)"
date: 2026-11-28
weight: 8
chapter: false
pre: "<b>5.4.8. </b>"
---

Tại mục 5.4.6, các API key có thể được thiết lập trực tiếp trong biến môi trường của Lambda. Một phương án an toàn hơn là lưu trữ các key dưới dạng mã hóa trong AWS Systems Manager Parameter Store. Các key được lưu trữ tập trung tại một nơi và cả hai hàm Worker sẽ đọc chúng trong quá trình thực thi. Phần này là tùy chọn. Bạn có thể bỏ qua nếu các key đã được thiết lập dưới dạng biến môi trường hoặc không sử dụng API key.

Mã nguồn tìm kiếm API key theo thứ tự sau: biến môi trường, sau đó đến Parameter Store. Nếu không tìm thấy, hệ thống sẽ bỏ qua nguồn thông tin tương ứng.

### Tạo các Parameter

1. Mở **Systems Manager** trong AWS Console và chọn Region **Asia Pacific (Singapore) ap-southeast-1**.
2. Chọn **Parameter Store** trong menu bên trái, sau đó chọn **Create parameter**.
3. Nhập thông tin của từng Parameter theo bảng sau:

| Name | Value |
| --- | --- |
| `/phishing/VT_API_KEY` | VirusTotal key |
| `/phishing/GSB_API_KEY` | Google Safe Browsing key |
| `/phishing/ABUSECH_AUTH_KEY` | abuse.ch key |
| `/phishing/VT_BACKUP_API_KEYS` | Các VirusTotal key dự phòng, được phân cách bằng dấu phẩy (tùy chọn) |

Đối với mỗi Parameter, đặt **Tier** thành **Standard**, **Type** thành **SecureString**, sau đó dán API key vào trường **Value**. Giữ nguyên **KMS key source** là My current account với key mặc định `alias/aws/ssm`.

4. Chọn **Create parameter**.

Tên các Parameter phải khớp hoàn toàn, bao gồm cả chữ hoa và chữ thường. Standard tier không tính phí lưu trữ Parameter.

### Cấp quyền đọc

Quyền `ssm:GetParameter` đối với `/phishing/*` đã được mô tả tại mục 5.4.5 trong phần các quyền tùy chọn. Thêm Statement `ReadApiKeys` vào Inline Policy `PhishingAccess` của cả hai Role `PhishingFastWorkerRole` và `PhishingFileWorkerRole` nếu Statement này chưa được thêm trước đó. Khóa mã hóa mặc định `alias/aws/ssm` không yêu cầu cấp thêm quyền `kms:Decrypt`. Nếu sử dụng khóa KMS do khách hàng quản lý (Customer-managed KMS key), quyền này cũng cần được cấp.

### Cấu hình hai hàm Worker

Thực hiện các bước sau cho cả `FastDetectWorker` và `FileDetectWorker`:

1. Mở hàm Lambda, chọn **Configuration**, sau đó chọn **Environment variables** và **Edit**.
2. Thêm biến `SSM_PREFIX` với giá trị `/phishing`.
3. **Xóa** các biến chứa API key: `VT_API_KEY`, `GSB_API_KEY`, `ABUSECH_AUTH_KEY` và `VT_BACKUP_API_KEYS`.
4. Chọn **Save**.

Việc xóa các biến này là cần thiết vì mã nguồn luôn ưu tiên sử dụng biến môi trường. Nếu một biến cũ vẫn còn tồn tại, hàm Lambda sẽ không đọc API key tương ứng từ Parameter Store.

### Lưu ý khi vận hành

- API key được đọc từ Parameter Store sẽ được lưu trong bộ nhớ trong suốt vòng đời của môi trường thực thi Lambda. Khi một key được thay đổi trong Parameter Store, giá trị mới chỉ có hiệu lực khi hàm Lambda khởi tạo một môi trường thực thi mới. Để áp dụng ngay, hãy lưu lại cấu hình của hàm nhằm buộc môi trường thực thi khởi động lại.
- Nếu thiếu một API key, nguồn thông tin tương ứng sẽ được bỏ qua và kết quả có mức độ tin cậy `confidence` thấp hơn. Hệ thống vẫn tiếp tục hoạt động.
- Nhật ký của Worker có thể hiển thị `ParameterNotFound` đối với `/phishing/VT_BACKUP_API_KEYS` nếu Parameter này chưa được tạo. Đây là hiện tượng bình thường.

### Kết quả

- Các Parameter `/phishing/...` thuộc kiểu SecureString đã được tạo tại Region Singapore.
- Cả hai Worker đều có biến `SSM_PREFIX` được đặt thành `/phishing` và không còn biến môi trường chứa API key.