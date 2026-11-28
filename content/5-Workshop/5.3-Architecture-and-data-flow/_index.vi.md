---
title: "Luồng dữ liệu"
date: 2026-11-28
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

### Luồng dữ liệu

Trust Check xử lý các yêu cầu quét theo cơ chế bất đồng bộ. Tùy thuộc vào loại dữ liệu đầu vào, yêu cầu sẽ được chuyển đến hàng đợi và detection worker tương ứng.

![Luồng dữ liệu của quá trình quét](/images/5-Workshop/5.3-Architecture-and-data-flow/data-flow.png)

*Hình: Luồng dữ liệu trong quá trình kiểm tra của hệ thống Trust Check.*

**Đối với URL và email**

1. Frontend gửi yêu cầu `POST /scan` với trường `type` được đặt thành `link` hoặc `email`, cùng với dữ liệu `payload`.

2. API Gateway chuyển yêu cầu đến `IngestLambda`. Hàm này kiểm tra dữ liệu đầu vào và trả về lỗi HTTP `400` nếu dữ liệu không hợp lệ.

3. `IngestLambda` sử dụng SHA-256 để tạo giá trị hash của payload và kiểm tra bảng `PhishingScanCache`. Nếu tồn tại kết quả cache hợp lệ, hàm sẽ thực hiện trả về kết quả ngay lập tức.

4. Nếu không có kết quả cache, hàm tạo một job với trạng thái `PENDING` trong bảng `PhishingScanJobs`, gửi thông điệp đến `phishing-fast-queue` và trả về `job_id`.

5. Amazon SQS kích hoạt `FastDetectWorker`. Worker chuyển trạng thái job thành `PROCESSING`, phân tích dữ liệu đầu vào và truy vấn các nguồn threat intelligence bên ngoài.

6. **Scoring Engine** chuyển các phát hiện bảo mật thành Trust Score, mức độ rủi ro, mức độ tin cậy và danh sách lý do đánh giá.

7. Worker cập nhật trạng thái job thành `COMPLETED`, lưu các kết quả đủ điều kiện vào cache với TTL là 24 giờ và ghi nhật ký JSON lên S3 nếu reports bucket được cấu hình.

8. Frontend gọi `GET /scan/{job_id}` mỗi 2 giây. `StatusLambda` đọc dữ liệu từ DynamoDB và trả về trạng thái hiện tại cùng kết quả cuối cùng khi job hoàn thành.

**Đối với tệp tin**

Quá trình quét tệp tin sử dụng luồng xử lý tương tự, với một số điểm khác biệt:

- `IngestLambda` tạo một **presigned URL** có hiệu lực trong 5 phút. Phản hồi chứa trường `upload_url`, cho phép frontend tải tệp trực tiếp lên S3 bằng phương thức `PUT` mà không cần truyền tệp qua Lambda hoặc API Gateway.

- Job kiểm tra tệp tin được gửi đến `phishing-file-queue` thay vì fast queue.

- `FileDetectWorker` chờ tối đa 30 giây để tệp xuất hiện trong S3, sau đó tải tệp về thư mục `/tmp` để phân tích.

- Worker tính toán giá trị hash SHA-256 và MD5, kiểm tra magic bytes, các quy tắc theo kiểu YARA, macro, nội dung thực thi trong PDF, tệp thực thi bên trong tệp nén và entropy của tệp.

- Hệ thống truy vấn VirusTotal và MalwareBazaar thông qua giá trị hash của tệp.

- Tệp tin không được tải lên các nguồn dữ liệu bên ngoài này, ngoại trừ VirusTotal khi `VT_UPLOAD_UNKNOWN_FILES` được bật. Tùy chọn này được bật mặc định trong phiên bản hiện tại.

Những thông điệp xử lý thất bại nhiều lần sẽ được chuyển đến dead-letter queue (`phishing-dlq`) theo redrive policy đã cấu hình.

### Trạng thái của job

Một job kiểm tra trải qua ba trạng thái chính:

`PENDING` (đã tiếp nhận) → `PROCESSING` (đang phân tích) → `COMPLETED` (hoàn thành và có `result`).

| Trạng thái | Mô tả |
|---|---|
| `PENDING` | Yêu cầu đã được tiếp nhận và đang chờ xử lý. |
| `PROCESSING` | Worker đang thực hiện phân tích dữ liệu. |
| `COMPLETED` | Quá trình xử lý đã hoàn thành và có kết quả. |

Nếu quá trình phân tích thất bại và worker ghi nhận kết quả lỗi, job vẫn kết thúc với trạng thái `COMPLETED`, nhưng trường `risk_level` được đặt thành `SCAN ERROR`.

Các kết quả lỗi không được lưu vào cache.

### Kết quả phân tích

Mỗi lượt phân tích thành công tạo ra Trust Score từ 0 đến 100, tương ứng với một mức độ rủi ro.

| Điểm số | Mức độ rủi ro |
|---|---|
| 80 – 100 | `SAFE` – An toàn |
| 50 – 79 | `SUSPICIOUS` – Đáng ngờ |
| Dưới 50 | `DANGEROUS` – Nguy hiểm |

Mỗi kết quả còn bao gồm một mức độ tin cậy:

- `HIGH` – Cao
- `MEDIUM` – Trung bình
- `LOW` – Thấp

Khi quá trình phân tích thất bại, mức độ rủi ro được đặt thành `SCAN ERROR`.

Các kết quả có độ tin cậy `LOW` hoặc `SCAN ERROR` không được lưu vào cache. Những kết quả đủ điều kiện khác được lưu trong 24 giờ thông qua thuộc tính `expires_at` được sử dụng bởi DynamoDB TTL.

### Cơ chế tính điểm

Trust Score bắt đầu từ 100 điểm và giảm dần dựa trên các phát hiện bảo mật.

Các detector có nhiệm vụ báo cáo những dấu hiệu được phát hiện, trong khi bảng quy tắc trong `common/scoring.py` xác định số điểm bị trừ và nội dung giải thích tương ứng.

Cơ chế tính điểm tuân theo các nguyên tắc sau:

- Mỗi mã phát hiện chỉ được tính một lần và mỗi nhóm có giới hạn điểm trừ tối đa, nhằm tránh việc trừ điểm quá mức.
- Những phát hiện nghiêm trọng sẽ giới hạn điểm tối đa. Ví dụ, nếu Google Safe Browsing hoặc URLhaus đánh dấu một URL là độc hại, Trust Score sẽ không vượt quá 20 điểm.
- Những nguồn dữ liệu bên ngoài bị thiếu API key, hết hạn mức truy vấn hoặc gặp lỗi kết nối sẽ được bỏ qua, đồng thời làm giảm mức độ tin cậy. Hệ thống không xem việc không thể truy vấn một nguồn dữ liệu là bằng chứng cho thấy nội dung an toàn.
- Những kết quả có độ tin cậy `LOW` hoặc `SCAN ERROR` không được lưu vào cache.

### Các lưu ý kỹ thuật

- **Thông điệp trùng lặp:** Amazon SQS Standard có thể gửi một thông điệp nhiều lần. Worker sẽ bỏ qua những job đã có trạng thái `COMPLETED`.

- **Giới hạn thời gian xử lý:** Mỗi worker theo dõi thời gian thực thi còn lại của Lambda và dừng truy vấn các nguồn bên ngoài đủ sớm để có thể lưu kết quả.

- **Dọn dẹp tự động:** Các job được gán giá trị `expires_at` là 7 ngày, trong khi dữ liệu cache có thời hạn 24 giờ. Do DynamoDB TTL không xóa dữ liệu ngay lập tức, ứng dụng cũng trực tiếp kiểm tra thời gian hết hạn.

- **Kết nối mạng ra bên ngoài:** Khi kiểm tra URL, worker truy cập địa chỉ đích để theo dõi các chuyển hướng và phân tích trang đích. Hệ thống chặn các địa chỉ nội bộ nhằm giảm thiểu nguy cơ Server-Side Request Forgery (SSRF).

- **Phân quyền:** Mỗi hàm Lambda sử dụng IAM execution role riêng, giới hạn quyền truy cập vào các bảng, hàng đợi và bucket cần thiết. Chi tiết cấu hình được trình bày trong mục 5.4.

### Các giới hạn hiện tại

- Việc quét lại cùng một URL hoặc email trong vòng 24 giờ có thể trả về lỗi HTTP `500`. Nguyên nhân là nhánh xử lý cache của `IngestLambda` chưa chuyển đổi kiểu dữ liệu số của DynamoDB khi xây dựng phản hồi JSON. Vấn đề này cũng được đề cập trong phần kiểm thử tại mục 5.5.

- Cơ chế cache hiện tại chủ yếu mang lại lợi ích cho việc kiểm tra URL và email. Đối với tệp tin, cache key là giá trị SHA-256 của nội dung tệp. Tuy nhiên, tại thời điểm tiếp nhận yêu cầu, hệ thống chỉ biết tên tệp nên không thể thực hiện quá trình kiểm tra cache ban đầu tương tự.

- ClamAV trong môi trường Lambda tiêu chuẩn, thư viện YARA chính thức và chức năng xuất báo cáo PDF chưa khả dụng trong phiên bản hiện tại, như đã trình bày tại mục 5.1.