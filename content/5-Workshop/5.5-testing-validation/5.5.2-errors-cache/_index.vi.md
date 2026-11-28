---
title: "Kiểm thử lỗi và bộ nhớ đệm"
date: 2026-11-28
weight: 2
chapter: false
pre: "<b>5.5.2. </b>"
---

Phần này kiểm tra cách hệ thống phản hồi đối với dữ liệu đầu vào không hợp lệ, job không tồn tại, tệp tin chưa được tải lên và cách hoạt động của bộ nhớ đệm. Các câu lệnh được thực hiện bằng PowerShell. Thay thế `<INVOKE_URL>` bằng địa chỉ đã ghi lại tại mục 5.4.7.

Khai báo địa chỉ API và một hàm hỗ trợ chờ kết quả, được sử dụng trong các phần bên dưới:

```powershell
$base = "<INVOKE_URL>"
function Wait-Scan($id) {
  do {
    Start-Sleep 5
    $r = Invoke-RestMethod -Uri "$base/scan/$id"
  } while ($r.status -ne "COMPLETED")
  $r
}
```

### Kiểm thử 1: Dữ liệu đầu vào không hợp lệ

Gửi yêu cầu với một giá trị `type` không được hỗ trợ:

```powershell
try {
  Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
    -Body '{"type":"sms","payload":"abc"}'
} catch {
  $_.Exception.Response.StatusCode.value__
  $_.ErrorDetails.Message
}
```

Kết quả mong đợi: mã trạng thái `400` và nội dung phản hồi `{"error":"invalid input"}`. `IngestLambda` chỉ chấp nhận các giá trị `link`, `email` hoặc `file` cho trường `type`.

### Kiểm thử 2: Job không tồn tại

```powershell
try {
  Invoke-RestMethod -Uri "$base/scan/khong-ton-tai"
} catch {
  $_.Exception.Response.StatusCode.value__
  $_.ErrorDetails.Message
}
```

Kết quả mong đợi: mã trạng thái `404` và nội dung phản hồi `{"error":"Job ID not found!"}`.

### Kiểm thử 3: Đường liên kết không được hỗ trợ

Hệ thống chỉ phân tích các đường liên kết sử dụng giao thức `http` và `https`. Gửi một đường liên kết sử dụng giao thức khác:

```powershell
$job = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
  -Body '{"type":"link","payload":"ftp://example.com/file"}'
$r = Wait-Scan $job.job_id
$r.result.risk_level
$r.result.details.error
```

Kết quả mong đợi: `risk_level` là `SCAN_ERROR` và `details.error` là `ValueError: Chỉ hỗ trợ link http/https`. Lỗi phát sinh trong quá trình phân tích được ghi nhận vào kết quả thay vì làm gián đoạn hoạt động của hệ thống. Trên giao diện web frontend, kết quả này được hiển thị là “Chưa kiểm tra được”.

### Kiểm thử 4: Tệp tin chưa được tải lên

Tạo một job quét tệp tin nhưng không tải bất kỳ dữ liệu nào lên `upload_url`:

```powershell
$job = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
  -Body '{"type":"file","payload":"chua_tai_len.pdf"}'
$r = Wait-Scan $job.job_id
$r.result.risk_level
$r.result.details.error
```

`FileDetectWorker` chờ tối đa 30 giây để tệp tin xuất hiện trong S3, vì vậy câu lệnh mất khoảng 30 đến 40 giây để trả về kết quả.

Kết quả mong đợi: `risk_level` là `SCAN_ERROR` và `details.error` là `FileNotFoundError: Không nhận được tệp tải lên (hết thời gian chờ)`.

### Kiểm thử 5: Bộ nhớ đệm

`IngestLambda` thực hiện băm nội dung của đường liên kết hoặc email bằng SHA-256 và tra cứu trong bảng `PhishingScanCache` trước khi tạo một job mới. Kết quả chỉ được ghi vào bộ nhớ đệm khi `confidence` không phải là `LOW` và `risk_level` không phải là `SCAN_ERROR`. Các kết quả được lưu trữ trong vòng 24 giờ.

Do đó, cách hoạt động của bộ nhớ đệm phụ thuộc vào việc các API key (mục 5.4.6 hoặc 5.4.8) đã được cấu hình hay chưa:

| Trường hợp | Điều xảy ra khi quét cùng một đường liên kết hai lần |
| --- | --- |
| Không có API key | Kết quả có độ tin cậy `LOW` và không được lưu vào bộ nhớ đệm. Lần quét thứ hai tạo một job mới với `job_id` khác. |
| API key đã được cấu hình và kết quả có đủ độ tin cậy | Lần quét đầu tiên lưu kết quả vào bộ nhớ đệm. Lần quét thứ hai sử dụng lại kết quả đã lưu (Cache hit). |

Để kiểm tra kết quả đã được ghi vào bộ nhớ đệm:

1. Quét một đường liên kết (ví dụ `https://example.com`) và chờ quá trình quét hoàn thành.
2. Mở **DynamoDB**, chọn **Tables**, chọn bảng `PhishingScanCache`, sau đó chọn **Explore table items**.
3. Khi API key đã được cấu hình và kết quả có đủ độ tin cậy, bảng sẽ có một bản ghi chứa `target_hash`, `job_id`, `result` và `expires_at` có giá trị bằng thời điểm quét cộng thêm 24 giờ. Nếu không có API key, kết quả có độ tin cậy LOW sẽ không tạo bản ghi cache mới.

**Hạn chế đã biết trong nhánh xử lý bộ nhớ đệm.** Trong phiên bản mã nguồn hiện tại, khi lần quét thứ hai sử dụng kết quả từ bộ nhớ đệm, `IngestLambda` có thể trả về lỗi `HTTP 500` với nội dung `Object of type Decimal is not JSON serializable`. Nguyên nhân là DynamoDB trả về các giá trị số dưới dạng `Decimal`, trong khi nhánh xử lý cache của `ingest_lambda.py` chuyển đổi kết quả sang JSON mà chưa xử lý kiểu dữ liệu này. Nhánh xử lý tạo job mới không bị ảnh hưởng.

Để khắc phục, trong hàm `response` của `ingest_lambda.py`, thay đổi dòng `'body': json.dumps(body)` thành `'body': json.dumps(body, default=str)`, sau đó chọn **Deploy** để triển khai lại hàm Lambda. Lần quét thứ hai sẽ trả về `cached` với giá trị `true`, cùng với `job_id` và `result` của lần quét đầu tiên.

### Kết quả

| Trường hợp kiểm thử | Kết quả mong đợi |
| --- | --- |
| Dữ liệu đầu vào không hợp lệ | `400`, `invalid input` |
| Job không tồn tại | `404`, `Job ID not found!` |
| Đường liên kết không sử dụng http/https | `SCAN_ERROR` với `ValueError: Chỉ hỗ trợ link http/https` |
| Tệp tin chưa được tải lên | `SCAN_ERROR` với `FileNotFoundError: ...` sau khoảng 30 giây |
| Bộ nhớ đệm | Một bản ghi trong `PhishingScanCache` khi kết quả có đủ độ tin cậy |