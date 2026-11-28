---
title: "Kiểm thử chức năng"
date: 2026-11-28
weight: 1
chapter: false
pre: "<b>5.5.1. </b>"
---

Phần này kiểm thử ba luồng quét của hệ thống bằng các mẫu vô hại: đường liên kết, email và tệp tin. Giao diện web frontend đã được khởi động tại mục 5.4.9 sẽ được sử dụng trong phần kiểm thử chính. Phần cuối sẽ thực hiện kiểm thử trực tiếp thông qua API.

### Chuẩn bị các mẫu kiểm thử

Các mẫu đường liên kết và email đã có sẵn trong mã nguồn (`backend\samples`). Hai tệp tin mẫu cần được tạo bằng PowerShell trong một thư mục tùy chọn:

```powershell
mkdir workshop-samples
cd workshop-samples
Set-Content -Path ghi_chu.txt -Value "Bien ban hop nhom. Noi dung: ke hoach workshop." -Encoding ascii
Set-Content -Path hoa_don_thang_11.pdf -Value "MZ This is an inert text file used only for testing the file scanner. It is not a program." -Encoding ascii
```

- `ghi_chu.txt` là một tệp văn bản thuần túy, được sử dụng làm mẫu an toàn.
- `hoa_don_thang_11.pdf` thực chất là một tệp văn bản vô hại bắt đầu bằng các ký tự `MZ`, dấu hiệu nhận dạng của tệp thực thi Windows. Tệp này mô phỏng một tệp tin có phần mở rộng bị giả mạo.

### Cách đọc kết quả

| Điểm | Mức độ rủi ro |
| --- | --- |
| Từ 80 trở lên | `SAFE` |
| Từ 50 đến 79 | `SUSPICIOUS` |
| Dưới 50 | `DANGEROUS` |

Mỗi kết quả cũng có trường `confidence` (`HIGH`, `MEDIUM`, `LOW`), thể hiện số lượng nguồn thông tin bên ngoài đã phản hồi. Kết quả `SAFE` với độ tin cậy `LOW` chỉ có nghĩa là chưa phát hiện dấu hiệu nguy hiểm và chưa có kết quả đối chiếu từ nguồn thông tin bên ngoài. Khi các API key tại mục 5.4.6 hoặc 5.4.8 được cấu hình, mức độ tin cậy `confidence` thường sẽ cao hơn.

### Kiểm thử quét đường liên kết

1. Mở `http://localhost:8000/index.html` và chọn tab **Link**.
2. Dán đường liên kết `http://paypal-security-update-fake.com/login` và gửi yêu cầu kiểm tra.
3. Chờ kết quả (từ vài giây đến khoảng một phút).

Kết quả mong đợi: mức độ rủi ro `DANGEROUS`. Các lý do điển hình: tên miền chứa tên “paypal” nhưng không phải trang web chính thức, chứa các từ khóa nhạy cảm (login, update, security), tên miền có quá nhiều dấu gạch ngang và không sử dụng HTTPS.

![Kết quả quét đường liên kết](/images/5-Workshop/5.5-testing-validation/5.5.1-functional/url-result.png)

Mẫu đối chứng: quét `https://example.com`. Kết quả mong đợi là `SAFE`.

### Kiểm thử quét email

1. Mở tệp `backend\samples\email_lua_dao.txt` trong Visual Studio Code, chọn và sao chép toàn bộ nội dung.
2. Trong giao diện web frontend, chọn tab **Email**, dán nội dung vừa sao chép và gửi yêu cầu kiểm tra.

Kết quả mong đợi: mức độ rủi ro `DANGEROUS`. Các lý do điển hình: tên miền người gửi giả mạo thương hiệu, tên hiển thị giả danh một tổ chức khác, email không đáp ứng chính sách xác thực DMARC, chứa các cụm từ gây áp lực hoặc thúc giục, và địa chỉ trả lời khác với tên miền người gửi.

![Kết quả quét email](/images/5-Workshop/5.5-testing-validation/5.5.1-functional/email-result.png)

Mẫu đối chứng: quét nội dung của tệp `backend\samples\email_binh_thuong.txt`. Kết quả mong đợi là `SAFE`.

### Kiểm thử quét tệp tin

1. Trong giao diện web frontend, chọn tab **File**.
2. Chọn tệp `hoa_don_thang_11.pdf` và gửi yêu cầu kiểm tra.

Kết quả mong đợi: mức độ rủi ro `SUSPICIOUS`, với lý do tệp tin có phần mở rộng `.pdf` nhưng bắt đầu bằng dấu hiệu nhận dạng của chương trình thực thi.

![Kết quả quét tệp tin](/images/5-Workshop/5.5-testing-validation/5.5.1-functional/file-result.png)

Mẫu đối chứng: quét tệp `ghi_chu.txt`. Kết quả mong đợi là `SAFE`.

### Kiểm thử trực tiếp thông qua API

Phần này kiểm thử luồng xử lý bất đồng bộ mà không cần sử dụng giao diện web frontend. Thay thế `<INVOKE_URL>` bằng địa chỉ đã ghi lại tại mục 5.4.7.

**Quét đường liên kết và theo dõi trạng thái:**

```powershell
$base = "<INVOKE_URL>"
$job = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
  -Body '{"type":"link","payload":"http://paypal-security-update-fake.com/login"}'
$job

do {
  Start-Sleep 5
  $r = Invoke-RestMethod -Uri "$base/scan/$($job.job_id)"
  $r.status
} while ($r.status -ne "COMPLETED")

$r.result.risk_level
$r.result.confidence
$r.result.reasons
```

Trạng thái của job lần lượt chuyển qua `PENDING`, `PROCESSING` và sau đó là `COMPLETED`. Các giá trị số trong phản hồi của `StatusLambda` có thể xuất hiện dưới dạng chuỗi ký tự (ví dụ `"45"`), vì vậy cần chuyển đổi kiểu dữ liệu khi sử dụng chúng trong mã nguồn.

**Quét tệp tin (hai bước):** hệ thống trả về một `upload_url` có hiệu lực trong 5 phút. Hãy tải tệp tin lên địa chỉ đó ngay lập tức, sau đó truy vấn kết quả như thông thường.

```powershell
$path = (Resolve-Path .\hoa_don_thang_11.pdf).Path
$job = Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
  -Body (@{type="file"; payload=(Split-Path $path -Leaf)} | ConvertTo-Json)
Invoke-RestMethod -Uri $job.upload_url -Method Put -InFile $path -ContentType "application/octet-stream"

do {
  Start-Sleep 5
  $r = Invoke-RestMethod -Uri "$base/scan/$($job.job_id)"
  $r.status
} while ($r.status -ne "COMPLETED")
$r.result.risk_level
```

### Kết quả

| Mẫu kiểm thử | Mức độ rủi ro mong đợi |
| --- | --- |
| Link `paypal-security-update-fake.com` | `DANGEROUS` |
| Link `example.com` | `SAFE` |
| Email `email_lua_dao.txt` | `DANGEROUS` |
| Email `email_binh_thuong.txt` | `SAFE` |
| File `hoa_don_thang_11.pdf` | `SUSPICIOUS` |
| File `ghi_chu.txt` | `SAFE` |

Điểm tin cậy cụ thể có thể thay đổi tùy thuộc vào dữ liệu được trả về từ các nguồn thông tin bên ngoài. Mức độ rủi ro là tiêu chí chính được sử dụng để đối chiếu kết quả.