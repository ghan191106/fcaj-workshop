---
title: "Tạo API Gateway"
date: 2026-11-28
weight: 7
chapter: false
pre: "<b>5.4.7. </b>"
---

Giao diện web frontend giao tiếp với hệ thống thông qua Amazon API Gateway HTTP API với hai route:

| Phương thức | Route | Hàm Lambda |
| --- | --- | --- |
| `POST` | `/scan` | `IngestLambda` |
| `GET` | `/scan/{job_id}` | `StatusLambda` |

HTTP API có chi phí thấp hơn REST API, đồng thời hai hàm Lambda tại mục 5.4.6 được xây dựng để sử dụng định dạng sự kiện của HTTP API (payload version 2.0).

### Tạo API và hai route

1. Mở **API Gateway** trong AWS Console và chọn Region **Asia Pacific (Singapore) ap-southeast-1**.

2. Tại mục **HTTP API**, chọn **Build**.

3. Tại mục **Integrations**, chọn **Add integration** và nhập:

    - **Integration type:** Lambda
    - **Lambda function:** `IngestLambda`

4. Chọn **Add integration** một lần nữa và chọn hàm `StatusLambda`.

5. Nhập **API name:** `PhishingDetectionAPI` và chọn **Next**.

6. Tại mục **Configure routes**, tạo hai route:

    - **Method** `POST`, **Resource path** `/scan`, **Integration target** `IngestLambda`
    - **Method** `GET`, **Resource path** `/scan/{job_id}`, **Integration target** `StatusLambda`

    Xóa route mặc định `ANY /{proxy+}` nếu route này tồn tại.

7. Chọn **Next**. Tại mục **Configure stages**, giữ nguyên stage `$default` với tính năng **Auto-deploy** được bật, sau đó chọn **Next**.

8. Chọn **Create**.

Khi một Integration được tạo thông qua AWS Console, API Gateway sẽ tự động thiết lập quyền để gọi từng hàm Lambda. Không cần cấu hình quyền này theo cách thủ công.

### Cấu hình CORS

Trình duyệt gửi một yêu cầu preflight (`OPTIONS`) trước khi gọi `POST /scan` với nội dung JSON. API phải phản hồi chính xác yêu cầu này, nếu không giao diện web frontend sẽ báo lỗi CORS.

1. Mở API vừa tạo, chọn **CORS** trong menu bên trái (mục Develop), sau đó chọn **Configure**.
2. Nhập các thông tin sau:
    - **Access-Control-Allow-Origin:** `*`
    - **Access-Control-Allow-Methods:** `GET`, `POST`, `OPTIONS`
    - **Access-Control-Allow-Headers:** `content-type`
3. Chọn **Save**.

Giá trị `*` cho phép mọi origin gọi API từ trình duyệt, phù hợp với môi trường workshop. Trong môi trường production, hãy thay thế giá trị này bằng địa chỉ cụ thể của giao diện web frontend.

### Giới hạn tốc độ yêu cầu (tùy chọn)

Việc giới hạn tốc độ gửi yêu cầu giúp bảo vệ hệ thống và hạn mức sử dụng của các nguồn thông tin bên ngoài.

1. Chọn **Stages** trong menu bên trái và chọn stage `$default`.
2. Tại mục **Default route throttling**, chọn **Edit**.
3. Đặt **Rate** thành `10` yêu cầu mỗi giây và **Burst** thành `20`, sau đó chọn **Save**.

### Ghi lại địa chỉ API

Chọn **API details** (hoặc trang tổng quan API) và sao chép **Invoke URL**, có định dạng như sau:

```text
https://<api-id>.execute-api.ap-southeast-1.amazonaws.com
```

Địa chỉ này sẽ được sử dụng tại mục 5.4.9 để cấu hình frontend và tại mục 5.5 để kiểm thử hệ thống.

### Kiểm tra nhanh

Mở PowerShell và thay thế `<INVOKE_URL>` bằng địa chỉ vừa sao chép:

```powershell
$base = "<INVOKE_URL>"
Invoke-RestMethod -Uri "$base/scan" -Method Post -ContentType "application/json" `
  -Body '{"type":"link","payload":"http://paypal-security-update-fake.com/login"}'
```

Kết quả hợp lệ là một đối tượng chứa `job_id` và `status` có giá trị `PENDING`.

### Kết quả

- API `PhishingDetectionAPI` có hai route: `POST /scan` và `GET /scan/{job_id}`.
- CORS đã được cấu hình.
- **Invoke URL** đã được ghi lại.
- Quá trình kiểm tra nhanh trả về một `job_id`.