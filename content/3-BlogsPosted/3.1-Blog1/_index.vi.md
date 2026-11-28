---
title: "Blog 1"
date: 2026-10-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# TÌM HIỂU AWS CONTINUUM: ĐƯA PENTEST VÀO TỪNG LẦN TRIỂN KHAI CI/CD

## 1. Giới thiệu

Trong quá trình phát triển phần mềm hiện đại, các ứng dụng cần được cập nhật và cải tiến liên tục. Mỗi tính năng mới, thay đổi thư viện phụ thuộc hoặc điều chỉnh cấu hình đều có thể làm phát sinh những rủi ro bảo mật tiềm ẩn.

Mặc dù kiểm thử xâm nhập định kỳ vẫn là một hoạt động bảo mật quan trọng, phương pháp này không đảm bảo rằng những thay đổi sau thời điểm kiểm thử sẽ được đánh giá với mức độ tương đương.

AWS Continuum for Penetration Testing giải quyết vấn đề này bằng cách đưa hoạt động kiểm tra bảo mật với sự hỗ trợ của AI vào quy trình triển khai phần mềm.

![AWS Continuum for Penetration Testing](/images/3-BlogsPosted/blog1.jpg)

*Hình 1. Kiến trúc tích hợp AWS Continuum vào CI/CD Pipeline.*

## 2. Tìm hiểu những khái niệm quan trọng

### 2.1. SAST, DAST và SCA

Ba kỹ thuật phổ biến trong bảo mật ứng dụng bao gồm:

- **Static Application Security Testing (SAST):** Phân tích mã nguồn mà không cần thực thi ứng dụng.
- **Dynamic Application Security Testing (DAST):** Đánh giá hành vi bảo mật của ứng dụng trong quá trình hoạt động.
- **Software Composition Analysis (SCA):** Đánh giá các thành phần và thư viện bên thứ ba nhằm phát hiện những vấn đề bảo mật.

Các phương pháp này cung cấp những góc nhìn bổ sung cho nhau về tình trạng bảo mật của ứng dụng.

### 2.2. Penetration Testing

Kiểm thử xâm nhập là quá trình đánh giá khả năng khai thác thực tế và mức độ ảnh hưởng của những điểm yếu bảo mật trong phạm vi được cấp phép.

### 2.3. CI/CD Pipeline

Continuous Integration và Continuous Delivery hỗ trợ đội ngũ phát triển tự động hóa quy trình phát hành phần mềm.

Một giai đoạn kiểm tra bảo mật có thể được bổ sung nhằm đảm bảo các thay đổi của ứng dụng đáp ứng những yêu cầu bảo mật của tổ chức.

### 2.4. OpenID Connect (OIDC)

OIDC hỗ trợ liên kết danh tính giữa nền tảng triển khai và AWS, giúp giảm sự phụ thuộc vào các thông tin xác thực được lưu trữ dài hạn.

## 3. Hạn chế của phương pháp kiểm thử bảo mật truyền thống

Kết quả đánh giá bảo mật phản ánh trạng thái của ứng dụng tại một thời điểm nhất định.

Khi quá trình phát triển tiếp tục, những kết quả này có thể không còn phản ánh chính xác trạng thái hiện tại của hệ thống.

Ví dụ, việc bổ sung một cơ chế xác thực mới sau khi ứng dụng đã vượt qua quá trình kiểm thử có thể tạo ra những rủi ro chưa từng xuất hiện trong lần đánh giá trước đó.

Tuy nhiên, thực hiện lại toàn bộ quá trình kiểm thử xâm nhập sau mỗi thay đổi nhỏ cũng có thể làm tăng thời gian và chi phí vận hành.

Kiểm thử liên tục dựa trên những thay đổi cụ thể là một hướng tiếp cận giúp giải quyết vấn đề này.

## 4. AWS Continuum for Penetration Testing hoạt động như thế nào?

AWS Continuum thiết lập một giai đoạn kiểm tra bảo mật giữa môi trường Staging và Production.

Quy trình hoạt động tổng quát bao gồm:

1. Developer cập nhật mã nguồn ứng dụng.
2. CI/CD Pipeline thực hiện Build và Deploy lên Staging.
3. AWS Continuum đánh giá những thay đổi vừa được triển khai.
4. Pipeline tiếp nhận kết quả đánh giá bảo mật.
5. Việc triển khai lên Production phụ thuộc vào chính sách bảo mật đã cấu hình.

Quá trình kiểm thử được thực hiện trên phía AWS thay vì chạy trực tiếp trên CI/CD Runner.

### 4.1. Security Gate

Doanh nghiệp có thể cấu hình ngưỡng mức độ nghiêm trọng của các phát hiện bảo mật để quyết định việc triển khai ứng dụng.

Ví dụ, khi thiết lập ngưỡng HIGH, những phát hiện thuộc mức HIGH và CRITICAL sẽ ngăn chặn quá trình triển khai, trong khi các phát hiện có mức độ thấp hơn vẫn được ghi nhận.

### 4.2. Hiểu đúng kết quả của Pipeline

Khi Pipeline thất bại, đội ngũ phát triển cần xác định nguyên nhân trước khi đưa ra kết luận.

Một lỗ hổng đã được xác nhận, một thay đổi nằm ngoài phạm vi kiểm thử và một lỗi vận hành là những tình huống khác nhau, đòi hỏi các biện pháp xử lý tương ứng.

## 5. Change-Based Scoping – Kiểm thử dựa trên thay đổi

AWS Continuum thực hiện so sánh giữa Commit hiện tại (Head) và Commit đã được chấp nhận trước đó (Base).

Quá trình đánh giá phạm vi đưa ra một trong ba kết quả:

| Scope Decision | Ý nghĩa |
| --- | --- |
| In Scope | Thay đổi liên quan đến bề mặt tấn công cần được đánh giá bảo mật. |
| Scoped Out | Không có thay đổi liên quan đến bề mặt tấn công cần kiểm thử. |
| Scope Conflict | Thay đổi nằm ngoài phạm vi kiểm thử đã được cấp phép. |

Việc phân biệt các kết quả này giúp đội ngũ phát triển tránh nhầm lẫn giữa một thay đổi chưa được kiểm thử và một thay đổi đã vượt qua quá trình đánh giá bảo mật.

## 6. Tích hợp AWS Continuum vào CI/CD

### 6.1. Cấu hình Penetration Test

Chuẩn bị tên miền ứng dụng được cấp phép kiểm thử, thông tin xác thực và phạm vi mạng phù hợp.

Kích hoạt chế độ tích hợp CI/CD cho bài kiểm thử đã được tạo, đồng thời xác định các thông tin:

- Agent Space ID.
- Penetration Test ID.

Repository chứa mã nguồn cũng cần được kết nối với dịch vụ.

### 6.2. Cấu hình IAM và xác thực OIDC

Tạo IAM Identity Provider và IAM Role với phạm vi quyền truy cập phù hợp cho quy trình triển khai.

Hai chính sách quan trọng bao gồm:

- **Trust Policy:** Xác định những danh tính Workflow được phép Assume Role.
- **Permissions Policy:** Xác định những thao tác AWS mà Workflow được phép thực hiện sau khi Assume Role.

AWS Security Token Service (AWS STS) cung cấp thông tin xác thực tạm thời cho Workflow đã được cấp quyền.

### 6.3. Tích hợp Security Gate vào Pipeline

Quy trình GitHub Actions có thể được tổ chức thành ba Job phụ thuộc lẫn nhau:

| Job | Chức năng |
| --- | --- |
| deploy | Triển khai ứng dụng lên môi trường Staging. |
| security-pentest | Khởi tạo và đánh giá kết quả kiểm thử bảo mật. |
| deploy-prod | Triển khai ứng dụng sau khi vượt qua giai đoạn kiểm tra. |

Job triển khai Production sử dụng thuộc tính `needs` để phụ thuộc vào Job kiểm thử bảo mật.

Trước khi áp dụng Security Gate vào thực tế, nên thực hiện Dry Run để kiểm tra cơ chế xác thực, AWS Region và cấu hình Repository mà không cần khởi tạo quá trình Penetration Testing.

## 7. Triển khai Security Gate: Report-only và Block Mode

Việc bổ sung một cơ chế kiểm soát bảo mật mới cần cân bằng giữa yêu cầu bảo mật và tính liên tục của quá trình phát triển phần mềm.

### 7.1. Report-only Mode

Thiết lập `severity-threshold` thành `NONE` để thu thập các phát hiện bảo mật mà không ngăn chặn quá trình triển khai dựa trên mức độ nghiêm trọng của chúng.

Phương pháp này giúp đội ngũ phát triển quan sát và đánh giá hoạt động của hệ thống trước khi áp dụng các chính sách bảo mật nghiêm ngặt hơn.

### 7.2. Block Mode

Khi đội ngũ đã sẵn sàng thực thi chính sách bảo mật, có thể cấu hình ngưỡng phù hợp, chẳng hạn như `HIGH`.

Ba thông số kiểm soát những kết quả khác nhau của Pipeline:

| Thông số | Chức năng |
| --- | --- |
| severity-threshold | Quyết định cách xử lý các phát hiện bảo mật. |
| on-scope-conflict | Quyết định cách xử lý những thay đổi ngoài phạm vi kiểm thử. |
| fail-on-infrastructure-error | Quyết định cách xử lý lỗi cơ sở hạ tầng hoặc lỗi vận hành. |

Ba thông số này hoạt động độc lập với nhau.

### 7.3. Lưu ý quan trọng về Commit Baseline

Những lần chạy Report-only thành công có thể cập nhật Commit Baseline được hệ thống ghi nhận.

Việc nâng ngưỡng bảo mật sau đó không tự động kiểm thử lại những thay đổi đã được chấp nhận trước đó.

Nếu cần đánh giá lại một phạm vi Commit cũ, đội ngũ phát triển có thể cấu hình cụ thể các thông số `base-commit-sha` và `head-commit-sha`.

## 8. Những lưu ý khi triển khai thực tế

Doanh nghiệp cần xác định rõ trách nhiệm trong việc đánh giá các phát hiện bảo mật và duy trì cấu hình của Deployment Pipeline.

Một số khuyến nghị quan trọng bao gồm:

- Triển khai các chính sách chặn theo từng giai đoạn.
- Sử dụng thông tin xác thực tạm thời và giới hạn quyền IAM.
- Điều tra những thay đổi vượt ngoài phạm vi kiểm thử được cấp phép.
- Yêu cầu kiểm tra thành công khi phê duyệt bảo mật là điều kiện bắt buộc.
- Hạn chế quyền chỉnh sửa cấu hình Workflow.
- Cố định phiên bản tích hợp đáng tin cậy.
- Không để thông tin xác thực nhạy cảm xuất hiện trong Pipeline Logs.

Những biện pháp này giúp bảo vệ chính quy trình kiểm tra bảo mật khỏi các rủi ro trong quá trình vận hành.

## 9. Kết luận

AWS Continuum cho thấy khả năng đưa hoạt động đánh giá bảo mật trở thành một phần trong quy trình triển khai phần mềm hằng ngày.

Thay vì chỉ xem kiểm thử xâm nhập là một hoạt động độc lập được thực hiện định kỳ, doanh nghiệp có thể tích hợp kiểm tra bảo mật dựa trên những thay đổi cụ thể vào quá trình phát hành ứng dụng.

Đây là một hướng tiếp cận phù hợp với DevSecOps, giúp kết nối trách nhiệm của đội ngũ phát triển, bảo mật và vận hành.

Tuy nhiên, kiểm thử xâm nhập liên tục nên đóng vai trò bổ sung cho các cơ chế bảo mật ứng dụng hiện có, những hoạt động đánh giá bảo mật chuyên sâu và sự giám sát của con người, thay vì thay thế hoàn toàn chúng.

## Tài liệu tham khảo

1. [AWS Security Blog – Penetration Testing Every Deployment with AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)
2. [AWS Documentation – Run Penetration Tests from Your CI/CD Pipeline](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html)
3. [AWS Documentation – GitHub Actions Integration Tutorial](https://docs.aws.amazon.com/securityagent/latest/userguide/sample-cicd-github.html)