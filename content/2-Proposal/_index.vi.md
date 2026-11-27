---
title: "Đề xuất dự án"
date: 2026-09-14
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AWS Phishing Detection Engine – Trust Check
## Giải pháp Serverless phát hiện và đánh giá mối đe dọa Phishing

### 1. Tóm tắt dự án

Trust Check là nền tảng an toàn thông tin trên môi trường đám mây, được phát triển nhằm hỗ trợ người dùng nhận diện các mối đe dọa Phishing thông qua việc tự động phân tích URL, email và file.

Hệ thống kết hợp các phương pháp phát hiện dựa trên luật, phân tích nội dung tĩnh và các nguồn Threat Intelligence bên ngoài để tạo ra Trust Score trong khoảng từ 0 đến 100, đi kèm với phân loại rủi ro và nội dung giải thích.

Được xây dựng trên kiến trúc AWS Serverless hướng sự kiện, Trust Check tích hợp Amazon API Gateway, AWS Lambda, Amazon SQS, Amazon DynamoDB và Amazon S3 nhằm hỗ trợ xử lý bất đồng bộ, tối ưu tài nguyên và nâng cao khả năng mở rộng của hệ thống.

### 2. Phát biểu bài toán

#### Vấn đề hiện tại

Các cuộc tấn công Phishing ngày càng phát triển thông qua website giả mạo, email lừa đảo và tệp đính kèm độc hại. Người dùng có kiến thức hạn chế về an toàn thông tin thường gặp khó khăn trong việc nhận diện nội dung đáng ngờ và đánh giá các rủi ro bảo mật.

Một số công cụ phát hiện hiện nay phụ thuộc nhiều vào cơ sở dữ liệu độ tin cậy, cung cấp ít thông tin giải thích hoặc chỉ hỗ trợ một loại nội dung nhất định.

#### Giải pháp đề xuất

Trust Check cung cấp nền tảng web tập trung, hỗ trợ ba chế độ quét:

- **URL Detection:** Phân tích cấu trúc URL đáng ngờ, đặc điểm tên miền và thông tin độ tin cậy.
- **Email Detection:** Phân tích Email Headers, nội dung email, liên kết nhúng và các dấu hiệu liên quan đến tệp đính kèm.
- **File Detection:** Thực hiện phân tích tĩnh các file được tải lên, bao gồm chữ ký file, Metadata và kiểm tra độ tin cậy.

Các dấu hiệu thu thập được sẽ được đánh giá thông qua Scoring Engine tập trung nhằm cung cấp kết quả đánh giá bảo mật có khả năng giải thích.

| Trust Score | Phân loại | Mô tả |
| --- | --- | --- |
| 80–100 | SAFE – An toàn | Không phát hiện dấu hiệu đe dọa đáng kể bằng các phương pháp phân tích hiện có. |
| 50–79 | SUSPICIOUS – Đáng ngờ | Phát hiện các rủi ro tiềm ẩn, cần kiểm tra thêm. |
| 0–49 | DANGEROUS – Nguy hiểm | Phát hiện các dấu hiệu đe dọa đáng kể, nên tránh tương tác với nội dung. |

Trust Score phản ánh kết quả đánh giá dựa trên các bằng chứng hiện có, không phải sự bảo đảm tuyệt đối về mức độ an toàn.

#### Lợi ích và giá trị đầu tư

- Đơn giản hóa quá trình đánh giá mối đe dọa Phishing cho người dùng không chuyên.
- Kết hợp nhiều phương pháp phát hiện trên một nền tảng duy nhất.
- Cung cấp nội dung giải thích dễ hiểu cho từng mức độ rủi ro.
- Giảm công việc quản lý cơ sở hạ tầng thông qua các dịch vụ AWS được quản lý.
- Hạn chế việc quét lặp lại và các yêu cầu API bên ngoài bằng cơ chế Cache.
- Xây dựng nền tảng có khả năng tái sử dụng cho các dự án bảo mật đám mây trong tương lai.

Giá trị đầu tư dự kiến chủ yếu đến từ việc giảm thời gian phân tích thủ công, tối ưu tài nguyên và nâng cao nhận thức về bảo mật. Thời gian hoàn vốn tài chính chưa được xác định.

### 3. Kiến trúc giải pháp

Trust Check sử dụng kiến trúc AWS Serverless hướng sự kiện, tách biệt quá trình quản lý yêu cầu, phát hiện mối đe dọa và lưu trữ dữ liệu.

Các tác vụ quét URL và email được xử lý thông qua Fast Queue, trong khi các tác vụ quét file được xử lý thông qua File Queue riêng biệt. Việc phân tách này cho phép các khối lượng công việc có yêu cầu xử lý khác nhau hoạt động độc lập.

![Kiến trúc hệ thống Trust Check](/images/2-Proposal/trust_check_architecture.png)
*Hình 2.1. Kiến trúc tổng thể của hệ thống AWS Phishing Detection Engine.*

#### Các dịch vụ AWS được sử dụng

- **Amazon API Gateway:** Tiếp nhận yêu cầu quét và cung cấp API truy xuất trạng thái Job.
- **AWS Lambda:** Thực hiện xác thực yêu cầu, tạo Job, xử lý phát hiện và truy xuất kết quả.
- **Amazon SQS:** Hỗ trợ phân phối tác vụ bất đồng bộ thông qua các Queue riêng biệt và Dead-Letter Queue.
- **Amazon DynamoDB:** Lưu trữ Scan Jobs, kết quả phát hiện và các kết quả đủ điều kiện lưu Cache.
- **Amazon S3:** Hỗ trợ tải file bằng Presigned URLs và lưu trữ Audit Logs tùy chọn.
- **AWS IAM:** Kiểm soát quyền truy cập dịch vụ theo nguyên tắc đặc quyền tối thiểu.
- **Amazon CloudWatch:** Hỗ trợ lưu Logs và giám sát hoạt động của hệ thống.
- **AWS Systems Manager Parameter Store:** Hỗ trợ lưu trữ an toàn các API Keys bên ngoài khi được cấu hình.

#### Thiết kế các thành phần

- **Frontend:** Giao diện web được phát triển bằng HTML, CSS và JavaScript, cho phép người dùng gửi nội dung đáng ngờ và xem kết quả.
- **Request Management:** API Gateway và Lambda xác thực yêu cầu, khởi tạo Scan Jobs và truy xuất trạng thái.
- **Asynchronous Processing:** Amazon SQS phân phối các tác vụ đến Detection Worker tương ứng.
- **Detection Engine:** Các module chuyên biệt phân tích URL, email và file bằng phương pháp Heuristic và phân tích tĩnh.
- **Threat Intelligence:** Tích hợp các dịch vụ bên ngoài khả dụng, bao gồm VirusTotal, Google Safe Browsing, URLhaus và MalwareBazaar.
- **Scoring Engine:** Đánh giá các dấu hiệu phát hiện và tạo Trust Score, mức độ tin cậy cùng nội dung giải thích.
- **Data Management:** DynamoDB lưu trữ thông tin Job và kết quả Cache, trong khi S3 quản lý các file được tải lên.

#### Luồng hoạt động của hệ thống

1. Người dùng gửi URL, email hoặc file thông qua giao diện web.
2. API Gateway chuyển yêu cầu đến Ingestion Lambda.
3. Hệ thống kiểm tra dữ liệu đầu vào và tìm kiếm kết quả Cache phù hợp.
4. Nếu cần thực hiện lượt quét mới, hệ thống tạo Scan Job trong DynamoDB.
5. Amazon SQS chuyển tác vụ đến Detection Worker tương ứng.
6. Worker phân tích nội dung và truy xuất dữ liệu Threat Intelligence khả dụng.
7. Scoring Engine tạo Trust Score và phân loại mức độ rủi ro.
8. Kết quả được lưu trữ trong DynamoDB.
9. Frontend truy xuất và hiển thị kết quả đánh giá bảo mật cho người dùng.

Đối với chế độ quét file, Amazon S3 Presigned URLs hỗ trợ tải file trực tiếp mà không làm lộ thông tin xác thực AWS cho người dùng.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

- **Giai đoạn 1 – Học tập và chuẩn bị kiến thức AWS:** Tìm hiểu các kiến thức nền tảng về AWS, hệ thống mạng, bảo mật và dịch vụ Serverless.
- **Giai đoạn 2 – Nghiên cứu và thiết kế kiến trúc:** Xác định yêu cầu dự án, các chế độ quét, kiến trúc hệ thống và đặc tả API.
- **Giai đoạn 3 – Phát triển Backend:** Cấu hình tài nguyên AWS và triển khai xử lý bất đồng bộ, quản lý Job và Cache.
- **Giai đoạn 4 – Phát triển Detection Engine:** Xây dựng các module phát hiện URL, email, file và tích hợp Threat Intelligence.
- **Giai đoạn 5 – Tích hợp hệ thống:** Phát triển Frontend và tích hợp Detection Workers với Backend APIs.
- **Giai đoạn 6 – Kiểm thử và hoàn thiện tài liệu:** Đánh giá chức năng hệ thống, xem xét các hạn chế và chuẩn bị tài liệu dự án cuối kỳ.

#### Yêu cầu kỹ thuật

| Danh mục | Công nghệ sử dụng |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python 3.12, AWS Lambda |
| Quản lý API | Amazon API Gateway |
| Hàng đợi thông điệp | Amazon SQS |
| Cơ sở dữ liệu và Cache | Amazon DynamoDB |
| Lưu trữ file | Amazon S3 |
| Bảo mật và phân quyền | AWS IAM |
| Giám sát hệ thống | Amazon CloudWatch |
| Quản lý thông tin xác thực | AWS Systems Manager Parameter Store |
| Threat Intelligence | VirusTotal, Google Safe Browsing, URLhaus, MalwareBazaar |
| AWS SDK | Boto3 |
| Kiểm thử | Python unittest |
| Công cụ phát triển | Visual Studio Code |
| Quản lý phiên bản | Git và GitHub |

#### Repository dự án

[Trust Check – AWS Phishing Detection Engine](https://github.com/thgdoge/AWS-Phishing-Detection)

### 5. Tiến độ và các cột mốc

Dự án được thực hiện trong khuôn khổ chương trình First Cloud AI Journey Workforce Bootcamp 2026, từ ngày 14/09/2026 đến ngày 14/12/2026.

| Thời gian | Hoạt động chính | Kết quả dự kiến |
| --- | --- | --- |
| Tuần 1–2 (14/09–25/09) | Kiến thức AWS cơ bản, IAM, VPC, Compute, Storage và Database | Kiến thức nền tảng AWS |
| Tuần 3–4 (28/09–09/10) | Networking, Migration, Monitoring và Infrastructure as Code | Kiến thức kiến trúc đám mây |
| Tuần 5–6 (12/10–23/10) | Quản lý chi phí, bảo mật đám mây và dịch vụ truyền thông điệp | Chuẩn bị kiến thức kỹ thuật |
| Tuần 7 (26/10–30/10) | Nghiên cứu dự án, xác định yêu cầu và thiết kế kiến trúc | Kiến trúc và phạm vi dự án |
| Tuần 8 (02/11–06/11) | Phát triển Backend Serverless | Luồng Backend cốt lõi |
| Tuần 9 (09/11–13/11) | Phát triển cơ chế phát hiện URL và email | Module phát hiện URL và email |
| Tuần 10 (16/11–20/11) | Phân tích file và phát triển Trust Score | Module phát hiện file và Scoring Engine |
| Tuần 11 (23/11–27/11) | Phát triển Frontend và tích hợp hệ thống | Ứng dụng web tích hợp |
| Tuần 12 (30/11–04/12) | Kiểm thử, đánh giá và hoàn thiện tài liệu | Tài liệu dự án cuối kỳ |
| 07/12–14/12 | Kiểm tra cuối cùng và chuẩn bị nộp báo cáo | Bàn giao dự án |

### 6. Dự toán ngân sách

Trust Check sử dụng các dịch vụ AWS được quản lý với mô hình tính phí dựa trên mức sử dụng nhằm giảm chi phí cơ sở hạ tầng và bảo trì.

Ngân sách sơ bộ được ước tính khoảng **7,68 USD/tháng**, dựa trên giả định hệ thống xử lý 10.000 yêu cầu quét mỗi tháng tại khu vực Asia Pacific (Singapore).

#### Chi phí cơ sở hạ tầng

Các thành phần chi phí chính bao gồm:

- Số lần gọi AWS Lambda và thời gian thực thi.
- Số lượng yêu cầu Amazon API Gateway.
- Quá trình xử lý thông điệp Amazon SQS.
- Công suất và dung lượng lưu trữ Amazon DynamoDB.
- Dung lượng lưu trữ và yêu cầu Amazon S3.
- Lưu Logs và giám sát bằng Amazon CloudWatch.
- Các dịch vụ Threat Intelligence bên ngoài, nếu phát sinh chi phí.

| Danh mục ngân sách | Chi phí ước tính |
| --- | --- |
| Cơ sở hạ tầng AWS mỗi tháng | $7.68 |
| Vận hành trong 3 tháng | $23.04 |
| Vận hành trong 12 tháng | $92.16 |

Đây là các khoản chi phí ước tính sơ bộ trước khi áp dụng AWS Free Tier và các khoản AWS Credits phù hợp. Chi phí thực tế phụ thuộc vào cấu hình tài nguyên và mức sử dụng dịch vụ.

#### Chiến lược tối ưu chi phí

- Sử dụng các dịch vụ Serverless thay cho máy chủ hoạt động liên tục.
- Áp dụng DynamoDB Cache để giảm các lượt quét trùng lặp.
- Phân tách khối lượng công việc Fast Scan và File Scan.
- Cấu hình bộ nhớ và Timeout phù hợp cho AWS Lambda.
- Áp dụng Lifecycle Policies cho các file được tải lên.
- Giám sát mức sử dụng tài nguyên và cấu hình cảnh báo AWS Budgets.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Đánh giá rủi ro

#### Ma trận rủi ro

| Rủi ro | Ảnh hưởng tiềm ẩn | Biện pháp giảm thiểu |
| --- | --- | --- |
| Lỗi API bên ngoài | Dữ liệu Threat Intelligence không đầy đủ | Xử lý lỗi và thông báo các hạn chế của quá trình phân tích |
| Giới hạn API | Giảm khả năng xử lý lượt quét | Áp dụng Cache và tối ưu yêu cầu API |
| False Positive và False Negative | Phân loại bảo mật không chính xác | Đánh giá các quy tắc phát hiện và kiểm thử nhiều kịch bản |
| Job bị lỗi hoặc xử lý trùng lặp | Quá trình xử lý thiếu ổn định | Cấu hình SQS Retry, Visibility Timeout và DLQ Policies |
| Truy cập file trái phép | Rò rỉ file được tải lên | Áp dụng IAM Permissions và Presigned URLs tạm thời |
| Vượt ngân sách | Tăng chi phí vận hành | Giám sát mức sử dụng AWS và tối ưu tài nguyên |
| Kết quả quét không đầy đủ | Đánh giá bảo mật thiếu tin cậy | Theo dõi trạng thái Job và phân biệt lượt quét thất bại với lượt quét hoàn thành |

#### Phương án dự phòng

- Tiếp tục phân tích Heuristic cục bộ khi dịch vụ Threat Intelligence bên ngoài không khả dụng.
- Sử dụng Dead-Letter Queue để quản lý các tác vụ xử lý thất bại.
- Kiểm tra Application Logs để xác định các vấn đề vận hành.
- Áp dụng cảnh báo ngân sách và điều chỉnh cấu hình tài nguyên khi cần thiết.
- Thông báo rõ các kết quả phân tích không đầy đủ và không xem dữ liệu bảo mật không khả dụng là dấu hiệu an toàn.

### 8. Kết quả mong đợi

#### Kết quả kỹ thuật

- Xây dựng nền tảng web hỗ trợ quét URL, email và file.
- Tích hợp các phương pháp phát hiện Heuristic và Threat Intelligence bên ngoài.
- Xây dựng Trust Score có khả năng giải thích với ba mức độ phân loại bảo mật.
- Triển khai kiến trúc AWS Serverless xử lý bất đồng bộ.
- Tối ưu quá trình quét thông qua Cache và phân tách khối lượng công việc.
- Xây dựng cơ chế tải file và quản lý Job an toàn.
- Hoàn thiện tài liệu kỹ thuật và hướng dẫn triển khai hệ thống.

#### Giá trị lâu dài

- Xây dựng nền tảng có khả năng tái sử dụng cho các giải pháp bảo mật đám mây trong tương lai.
- Nâng cao nhận thức về an toàn thông tin thông qua các kết quả đánh giá mối đe dọa dễ hiểu.
- Tạo cơ hội nghiên cứu và phát triển các phương pháp phát hiện Phishing và phân tích mối đe dọa tự động.
- Củng cố kiến thức thực tế về kiến trúc AWS, bảo mật đám mây và phát triển ứng dụng Serverless.

Nhìn chung, Trust Check thể hiện khả năng ứng dụng các công nghệ AWS vào việc xây dựng nền tảng phát hiện Phishing có tính tiếp cận cao, khả năng giải thích và hiệu quả sử dụng tài nguyên.