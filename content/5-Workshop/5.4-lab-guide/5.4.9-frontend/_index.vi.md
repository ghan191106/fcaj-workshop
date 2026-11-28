---
title: "Chạy giao diện web frontend"
date: 2026-11-28
weight: 9
chapter: false
pre: "<b>5.4.9. </b>"
---

Giao diện web frontend của Trust Check là một trang web tĩnh được xây dựng bằng HTML, CSS và JavaScript, nằm trong thư mục `frontend` của mã nguồn. Trong workshop này, giao diện chạy trên máy tính cá nhân và gọi API đã được tạo tại mục 5.4.7.

### Cấu hình địa chỉ API

Địa chỉ API được khai báo trong tệp `frontend\js\config.js`.

1. Mở tệp `frontend\js\config.js` trong Visual Studio Code.
2. Thay thế giá trị `API_BASE` bằng **Invoke URL** đã ghi lại tại mục 5.4.7, không có dấu `/` ở cuối:

```javascript
const CONFIG = {
  API_BASE: "https://<api-id>.execute-api.ap-southeast-1.amazonaws.com",

  POLL_INTERVAL_MS: 2000,
  POLL_MAX_ATTEMPTS: { link: 30, email: 30, file: 45 },

  MAX_FILE_MB: 10,
  MAX_URL_CHARS: 2048,
  MAX_EMAIL_CHARS: 20000,
};
```

3. Lưu tệp.

Tệp này chỉ chứa các thông tin công khai. Tuyệt đối không đưa AWS key, API key hoặc mật khẩu vào tệp này.

### Chạy frontend

Mở PowerShell, di chuyển đến thư mục `frontend` và khởi động một web server đơn giản:

```powershell
cd AWS-Phishing-Detection\frontend
python -m http.server 8000
```

Mở trình duyệt và truy cập địa chỉ:

```text
http://localhost:8000/index.html
```

Port phải là `8000` và địa chỉ phải là `localhost`, vì cấu hình CORS của S3 bucket tại mục 5.4.3 chỉ cho phép origin `http://localhost:8000`. Việc sử dụng một địa chỉ khác (ví dụ `127.0.0.1`) sẽ khiến trình duyệt chặn quá trình tải tệp tin lên.

Nếu trình duyệt vẫn hiển thị phiên bản cũ của trang web, nhấn `Ctrl + F5` để tải lại trang mà không sử dụng bộ nhớ đệm.

![Giao diện web Trust Check](/images/5-Workshop/5.4-lab-guide/5.4.9-frontend/frontend.png)

### Các chức năng của giao diện

Giao diện bao gồm ba tab:

| Tab | Dữ liệu đầu vào | Giới hạn |
| --- | --- | --- |
| Link | Một đường liên kết URL | Tối đa 2048 ký tự |
| Email | Toàn bộ nội dung email. Dán kèm email header để hệ thống có thể kiểm tra SPF, DKIM và DMARC | Tối đa 20.000 ký tự |
| File | Một tệp tin được chọn từ máy tính | Tối đa 10 MB |

Sau khi gửi yêu cầu, giao diện sẽ truy vấn kết quả mỗi 2 giây cho đến khi job hoàn thành hoặc đạt đến số lần truy vấn tối đa.

### Kết quả

- Trang `http://localhost:8000/index.html` được mở thành công và hiển thị ba tab Link, Email và File.
- `API_BASE` trong tệp `config.js` trỏ đến Invoke URL của API đã được tạo.
- Hệ thống đã sẵn sàng để thực hiện kiểm thử tại mục 5.5.