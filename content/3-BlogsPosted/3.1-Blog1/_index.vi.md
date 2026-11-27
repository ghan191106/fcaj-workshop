---
title: "Blog 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# TÌM HIỂU AWS CONTINUUM: ĐƯA PENTEST VÀO TỪNG LẦN TRIỂN KHAI CI/CD

Kiểm thử xâm nhập (Penetration Testing) truyền thống thường được thực hiện định kỳ, có thể tạo ra những khoảng trống bảo mật giữa các lần phát hành phần mềm.

AWS Continuum for Penetration Testing giới thiệu phương pháp tự động hóa quá trình kiểm thử bảo mật bằng cách tích hợp trực tiếp vào quy trình CI/CD.

### Những điểm nổi bật cần biết

* Tự động hóa quá trình kiểm thử xâm nhập bằng các AI Agent.
* Tích hợp Security Gate vào CI/CD Pipeline nhằm ngăn chặn mã nguồn chứa lỗ hổng được triển khai lên môi trường Production.
* Áp dụng Scoped Penetration Testing để tập trung kiểm thử những thay đổi giữa Commit hiện tại và Commit đã được phê duyệt trước đó.
* Phân loại phạm vi kiểm thử thành In Scope, Scoped Out và Scope Conflict.
* Hỗ trợ xác thực OIDC nhằm tránh lưu trữ AWS Access Keys dài hạn.
* Hỗ trợ hai chế độ Report-only và Block để từng bước áp dụng các yêu cầu bảo mật.
* Giúp phân biệt các dấu hiệu tiềm ẩn lỗ hổng với những lỗ hổng đã được xác nhận có khả năng khai thác.

### Kiến thức rút ra

Kiểm thử bảo mật cần được tích hợp xuyên suốt vòng đời phát triển phần mềm thay vì chỉ thực hiện trước những lần phát hành lớn.

Scoped Penetration Testing giúp cân bằng giữa yêu cầu bảo mật và hiệu quả phát triển phần mềm. Đồng thời, việc sử dụng thông tin xác thực tạm thời và cơ chế kiểm soát truy cập phù hợp giúp nâng cao tính bảo mật của CI/CD Pipeline.

### Hình ảnh minh họa

![Kiến trúc AWS Continuum Pipeline Gate](/images/3-BlogsPosted/blog1.png)

*Hình 1. Kiến trúc AWS Continuum Pipeline Gate.*

### Bài viết đã đăng

<!-- Chèn đường dẫn bài đăng Facebook tại đây -->

### Tài liệu tham khảo

* AWS Security Blog - AWS Continuum for Penetration Testing.
* AWS Documentation - Performing Penetration Testing.