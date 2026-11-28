---
title: "Blog 3"
date: 2026-07-20
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# KHI AI TRỞ THÀNH ĐIỀU TRA VIÊN AN NINH MẠNG: TÌM HIỂU AMAZON GUARDDUTY INVESTIGATION AGENT

Phát hiện hoạt động đáng ngờ chỉ là bước khởi đầu của quá trình điều tra an ninh mạng. Việc xác định điều gì đã xảy ra, những tài nguyên nào bị ảnh hưởng và cần ứng phó như thế nào vẫn là một thách thức lớn đối với đội ngũ bảo mật.

Amazon GuardDuty Investigation Agent giới thiệu phương pháp điều tra với sự hỗ trợ của trí tuệ nhân tạo, giúp các chuyên viên an toàn thông tin đưa ra quyết định dựa trên những bằng chứng cụ thể.

![Amazon GuardDuty Investigation Agent](/images/3-BlogsPosted/blog3.png)

*Tổng quan về Amazon GuardDuty Investigation Agent.*

## 1. Một số khái niệm cần biết

### 1.1. Amazon GuardDuty

Dịch vụ bảo mật được AWS quản lý, hỗ trợ phát hiện các hoạt động đáng ngờ và có khả năng gây hại trong môi trường đám mây.

### 1.2. Security Finding

Cảnh báo bảo mật chứa thông tin về những hoạt động đáng ngờ hoặc có khả năng trái phép.

### 1.3. AI Agent

Hệ thống ứng dụng trí tuệ nhân tạo có khả năng hỗ trợ các tác vụ phân tích dựa trên thông tin được cung cấp.

### 1.4. MITRE ATT&CK

Framework kiến thức được sử dụng để phân loại và tìm hiểu các hành vi, kỹ thuật của đối tượng tấn công.

## 2. Những thách thức trong quá trình điều tra bảo mật truyền thống

Việc phát hiện một mối đe dọa không đồng nghĩa với việc hiểu rõ nguồn gốc và hậu quả của mối đe dọa đó.

Các chuyên viên an toàn thông tin cần trả lời nhiều câu hỏi:

- Hoạt động được phát hiện có thực sự độc hại hay không?
- Những tài nguyên nào có khả năng bị ảnh hưởng?
- Bằng chứng hiện có đã đủ để đưa ra kết luận chưa?
- Biện pháp ứng phó nào cần được ưu tiên thực hiện?

Đối với các doanh nghiệp vận hành nhiều hệ thống trên nền tảng đám mây, việc trả lời những câu hỏi này bằng phương pháp thủ công ngày càng trở nên phức tạp.

## 3. Giới thiệu Amazon GuardDuty Investigation Agent

Được giới thiệu vào ngày 20/07/2026, GuardDuty Investigation Agent cung cấp khả năng điều tra bảo mật theo yêu cầu với sự hỗ trợ của AI.

Tính năng này giúp liên kết các bằng chứng bảo mật có liên quan và tạo báo cáo đánh giá có cấu trúc nhằm hỗ trợ quá trình ứng phó sự cố.

Hệ thống hỗ trợ ba phạm vi điều tra:

| Phạm vi | Mục đích |
| --- | --- |
| Finding | Điều tra một cảnh báo bảo mật cụ thể |
| Account | Đánh giá một tài khoản AWS |
| Organization | Điều tra hoạt động bảo mật trên các tài khoản được cấp quyền trong tổ chức |

## 4. Investigation Agent hoạt động như thế nào?

Quá trình điều tra có thể được mô tả thông qua bốn giai đoạn chính.

### 4.1. Thu thập bằng chứng

Xem xét các Security Findings, thông tin tài nguyên và lịch sử hoạt động có liên quan.

### 4.2. Liên kết bằng chứng

Xác định mối liên hệ giữa các dấu hiệu và quan sát bảo mật.

### 4.3. Đánh giá mối đe dọa

Phân tích các bằng chứng hiện có và xác định những rủi ro tiềm ẩn.

### 4.4. Đề xuất biện pháp khắc phục

Cung cấp các đề xuất ứng phó để chuyên viên an toàn thông tin xem xét và xác định thứ tự ưu tiên.

Báo cáo điều tra bao gồm bản tóm tắt, tài nguyên bị ảnh hưởng, ánh xạ MITRE ATT&CK, mức độ rủi ro và mức độ tin cậy.

## 5. Risk Level không đồng nghĩa với Confidence

Đây là hai chỉ số giúp trả lời những câu hỏi khác nhau trong quá trình điều tra bảo mật.

### 5.1. Risk Level - Mức độ rủi ro

| Mức độ | Ý nghĩa |
| --- | --- |
| Info | Không xác định được rủi ro đáng kể |
| Low | Mối quan ngại bảo mật ở mức thấp |
| Medium | Cần xem xét và đánh giá thêm |
| High | Cần được ưu tiên xử lý |
| Critical | Cần được xem xét và xử lý khẩn cấp |

### 5.2. Confidence - Mức độ tin cậy

| Mức độ | Ý nghĩa |
| --- | --- |
| Unknown | Chưa đủ thông tin để đánh giá |
| Low | Bằng chứng hỗ trợ còn hạn chế |
| Medium | Có bằng chứng tương đối thuyết phục |
| High | Có bằng chứng hỗ trợ mạnh |

### 5.3. Tại sao cần phân biệt hai chỉ số?

Giả sử hệ thống phát hiện một cảnh báo liên quan đến hoạt động sử dụng thông tin xác thực bất thường.

Nếu Risk Level được đánh giá ở mức Critical nhưng Confidence ở mức Low, điều này cho thấy hậu quả tiềm ẩn có thể rất nghiêm trọng, tuy nhiên vẫn cần xác minh thêm bằng chứng.

Do đó, đội ngũ bảo mật cần xem xét đồng thời cả hai chỉ số thay vì chỉ dựa vào mức độ rủi ro để đưa ra quyết định.

## 6. Ví dụ về tình huống điều tra bảo mật

Giả sử một doanh nghiệp nhận được GuardDuty Finding liên quan đến hoạt động bất thường trên một tài nguyên AWS.

Chuyên viên an toàn thông tin cần xác định liệu hoạt động đó có hợp lệ hay không, có liên quan đến những tài nguyên khác hay không và có cần thực hiện biện pháp ứng phó hay không.

Quá trình đánh giá với sự hỗ trợ của AI có thể giúp tổ chức các bằng chứng hiện có và xác định thứ tự ưu tiên điều tra.

Tuy nhiên, chuyên viên an toàn thông tin vẫn chịu trách nhiệm xác minh kết quả trước khi thực hiện những hành động có khả năng ảnh hưởng đến môi trường Production.

## 7. Hướng dẫn trải nghiệm Investigation Agent

### 7.1. Điều kiện cần thiết

- Tài khoản AWS đã kích hoạt Amazon GuardDuty.
- AWS Region được hỗ trợ.
- Quyền truy cập IAM phù hợp.
- Tính năng GuardDuty Investigation đã được kích hoạt.

### 7.2. Khởi tạo quá trình điều tra

1. Truy cập Amazon GuardDuty Console.
2. Chọn Investigations.
3. Kích hoạt tính năng nếu chưa được bật.
4. Chọn Initiate Investigation.
5. Lựa chọn phạm vi điều tra phù hợp.
6. Gửi yêu cầu điều tra.

### 7.3. Xem và đánh giá kết quả

Quá trình điều tra được thực hiện theo cơ chế bất đồng bộ.

| Trạng thái | Ý nghĩa |
| --- | --- |
| RUNNING | Quá trình phân tích đang được thực hiện |
| COMPLETED | Kết quả điều tra đã sẵn sàng |
| FAILED | Xảy ra lỗi trong quá trình điều tra |

Sau khi quá trình điều tra hoàn thành, người dùng cần xem xét báo cáo và các bằng chứng hỗ trợ trước khi lựa chọn biện pháp khắc phục.

## 8. Tích hợp vào quy trình vận hành bảo mật

Investigation Agent hỗ trợ truy cập thông qua AWS CLI, API, SDK và AWS MCP Server.

Các thao tác API chính bao gồm:

- `CreateInvestigation`: Khởi tạo quá trình điều tra.
- `GetInvestigation`: Truy xuất kết quả điều tra.
- `ListInvestigations`: Xem danh sách các cuộc điều tra.

Một quy trình vận hành bảo mật minh họa có thể được xây dựng như sau:

GuardDuty Finding → Security Investigation → AI-Assisted Assessment → Analyst Review → Incident Response

Quy trình này minh họa cách AI có thể hỗ trợ các hoạt động điều tra bảo mật hiện có mà vẫn duy trì vai trò kiểm tra và phê duyệt của con người.

## 9. Những lưu ý về bảo mật và vận hành

### 9.1. Vai trò giám sát của con người

Các kết luận do AI tạo ra có thể chứa sai sót hoặc chưa đầy đủ.

Những quyết định bảo mật quan trọng vẫn cần được kiểm chứng bởi chuyên viên có chuyên môn.

### 9.2. Quyền truy cập IAM

Quyền truy cập cần được cấp theo nguyên tắc đặc quyền tối thiểu (Least Privilege), đồng thời tuân thủ mô hình phân quyền giữa tài khoản quản trị và tài khoản thành viên của GuardDuty.

### 9.3. Cross-Region Inference

Quá trình phân tích có thể được thực hiện tại một AWS Region khác trong phạm vi địa lý được hỗ trợ, trong khi dữ liệu lưu trữ vẫn được duy trì tại Region khởi tạo yêu cầu.

Doanh nghiệp cần đánh giá các yêu cầu về vị trí lưu trữ và xử lý dữ liệu trước khi sử dụng tính năng.

### 9.4. Tính khả dụng và giới hạn sử dụng

GuardDuty Investigation được giới thiệu dưới hình thức Public Preview.

Các AWS Region được hỗ trợ, hạn mức sử dụng và thông tin chi phí cần được kiểm tra trong tài liệu AWS chính thức trước khi triển khai thực tế.

## 10. Bài học rút ra và kết luận

Dưới góc nhìn của lĩnh vực An toàn thông tin, Amazon GuardDuty Investigation Agent cho thấy vai trò ngày càng quan trọng của trí tuệ nhân tạo trong các hoạt động bảo mật đám mây.

Giá trị của công nghệ này không chỉ nằm ở khả năng tự động hóa các tác vụ phân tích, mà còn ở việc hỗ trợ chuyên viên an toàn thông tin tổ chức bằng chứng và tập trung vào những quyết định bảo mật quan trọng.

Tuy nhiên, AI nên được sử dụng như một công cụ hỗ trợ thay vì thay thế hoàn toàn khả năng đánh giá chuyên môn của con người.

Việc kết hợp phát hiện mối đe dọa tự động, điều tra dựa trên bối cảnh và sự giám sát của con người mở ra nhiều cơ hội nâng cao hiệu quả ứng phó sự cố trong môi trường điện toán đám mây.

## 11. Tài liệu tham khảo

1. Holmes, A. (2026, July 20). *Introducing the Amazon GuardDuty investigation agent: On-demand AI-powered threat assessment.* AWS Security Blog.
   [Đọc bài viết gốc](https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/)

2. Amazon Web Services. *Amazon GuardDuty User Guide.*
   [GuardDuty Investigation (Preview)](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-investigation.html)
   | [Tổng quan về Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)