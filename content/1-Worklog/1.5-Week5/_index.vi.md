---
title: "Nhật ký công việc tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu về phân quyền Billing Console, AWS Service Quotas và quản lý chi phí sử dụng.
* Hiểu về EBS Data Lifecycle Manager, phát hiện bất thường trong sao lưu EBS và AWS Toolkit for VS Code.
* Hiểu về AWS Single Sign-On (IAM Identity Center) và IAM Permission Boundaries.
* Hiểu về IAM Policies, Conditions và AWS Security Hub.
* Hiểu về S3 VPC Endpoints và AWS WAF.

### Các công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu phân quyền Billing Console <br>&emsp; + Billing Permissions <br>&emsp; + Ủy quyền truy cập <br> - Kiểm tra quyền truy cập thông tin thanh toán <br> - Tìm hiểu AWS Service Quotas <br>&emsp; + Giới hạn mặc định <br>&emsp; + Yêu cầu điều chỉnh hạn mức <br> - Kiểm tra hạn mức dịch vụ và giới hạn sử dụng <br> - Tìm hiểu quản lý chi phí và mức sử dụng <br>&emsp; + Phân bổ chi phí <br>&emsp; + Báo cáo sử dụng <br> - Khám phá cơ cấu chi phí và xu hướng sử dụng | 12/10/2026 | 12/10/2026 | <https://000075.awsfcaj.com/> <br> <https://000063.awsfcaj.com/> <br> <https://000064.awsfcaj.com/> |
| 3 | - Tìm hiểu EBS Data Lifecycle Manager <br>&emsp; + Snapshot Policies <br>&emsp; + Lịch sao lưu <br>&emsp; + Thời gian lưu giữ <br> - Cấu hình chính sách vòng đời Snapshot trong môi trường thử nghiệm <br> - Tìm hiểu phát hiện bất thường trong sao lưu EBS <br>&emsp; + Các mẫu hoạt động sao lưu <br>&emsp; + Giám sát <br>&emsp; + Cảnh báo <br> - Tìm hiểu cách nhận diện hoạt động sao lưu bất thường <br> - Tìm hiểu AWS Toolkit for VS Code <br>&emsp; + Credentials <br>&emsp; + Resource Explorer <br>&emsp; + Công cụ phát triển <br> - Khám phá khả năng tích hợp AWS trong VS Code | 13/10/2026 | 13/10/2026 | <https://000088.awsfcaj.com/> <br> <https://000089.awsfcaj.com/> <br> <https://000087.awsfcaj.com/> |
| 4 | - Tìm hiểu AWS Single Sign-On (IAM Identity Center) <br>&emsp; + Users <br>&emsp; + Groups <br>&emsp; + Permission Sets <br> - Kiểm tra cơ chế truy cập tập trung và liên kết danh tính <br> - Tìm hiểu IAM Permission Boundaries <br>&emsp; + Identity Policies <br>&emsp; + Quyền tối đa <br> - So sánh quyền được cấp với các giới hạn Permission Boundary | 14/10/2026 | 14/10/2026 | <https://000012.awsfcaj.com/> <br> <https://000030.awsfcaj.com/> |
| 5 | - Tìm hiểu IAM Policies và Conditions <br>&emsp; + Policy Statements <br>&emsp; + Condition Keys <br>&emsp; + Đánh giá chính sách <br> - Thực hành kiểm tra quyết định cấp quyền truy cập <br> - Tìm hiểu AWS Security Hub <br>&emsp; + Security Findings <br>&emsp; + Tiêu chuẩn bảo mật <br>&emsp; + Security Controls <br> - Khám phá khả năng quản lý trạng thái bảo mật và Findings tập trung | 15/10/2026 | 15/10/2026 | <https://000044.awsfcaj.com/> <br> <https://000018.awsfcaj.com/> |
| 6 | - Tìm hiểu S3 VPC Endpoints <br>&emsp; + Endpoint Policies <br>&emsp; + Kết nối riêng tư <br> - Kiểm tra các đường truy cập riêng tư đến S3 <br> - Tìm hiểu AWS WAF <br>&emsp; + Web ACLs <br>&emsp; + Rules <br>&emsp; + Lọc Request <br> - Cấu hình Web ACL mẫu và kiểm tra hoạt động của Rules | 16/10/2026 | 16/10/2026 | <https://000111.awsfcaj.com/> <br> <https://000026.awsfcaj.com/> |

### Kết quả đạt được trong tuần 5:

* Hiểu về phân quyền Billing Console, AWS Service Quotas và quản lý chi phí sử dụng, bao gồm:
  * Billing Permissions
  * Ủy quyền truy cập
  * Giới hạn dịch vụ mặc định
  * Yêu cầu điều chỉnh hạn mức
  * Phân bổ chi phí
  * Báo cáo sử dụng

* Hiểu về EBS Data Lifecycle Manager, phát hiện bất thường trong sao lưu EBS và AWS Toolkit for VS Code, bao gồm:
  * Snapshot Policies
  * Lịch sao lưu
  * Thời gian lưu giữ
  * Các mẫu hoạt động sao lưu
  * Giám sát và cảnh báo
  * AWS Credentials
  * Resource Explorer
  * Công cụ phát triển

* Hiểu về AWS Single Sign-On (IAM Identity Center) và IAM Permission Boundaries, bao gồm:
  * Users
  * Groups
  * Permission Sets
  * Identity Policies
  * Quyền tối đa

* Hiểu về IAM Policies, Conditions và AWS Security Hub, bao gồm:
  * IAM Policy Statements
  * Condition Keys
  * Đánh giá chính sách
  * Security Findings
  * Tiêu chuẩn bảo mật
  * Security Controls

* Hiểu về S3 VPC Endpoints và AWS WAF, bao gồm:
  * Endpoint Policies
  * Kết nối riêng tư
  * Web ACLs
  * WAF Rules
  * Lọc Request