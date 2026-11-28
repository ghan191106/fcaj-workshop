---
title: "Blog 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# TÌM HIỂU AWS CONTINUUM: ĐƯA PENTEST VÀO TỪNG LẦN TRIỂN KHAI CI/CD

## 1. Giới thiệu

Việc phát hành phần mềm thường xuyên đòi hỏi quá trình kiểm tra bảo mật liên tục. AWS Continuum tích hợp kiểm thử xâm nhập vào quy trình triển khai ứng dụng.

![Kiến trúc AWS Continuum](/images/3-BlogsPosted/blog1.jpg)

*Kiến trúc AWS Continuum Pipeline Gate.*

## 2. Tìm hiểu các khái niệm bảo mật

### 2.1. SAST, DAST và SCA

- **SAST:** Phân tích tĩnh mã nguồn ứng dụng.
- **DAST:** Kiểm thử bảo mật ứng dụng đang hoạt động.
- **SCA:** Đánh giá bảo mật các thư viện phụ thuộc.

### 2.2. Penetration Testing

Kiểm thử trong phạm vi được cấp phép nhằm đánh giá khả năng khai thác các điểm yếu bảo mật.

### 2.3. CI/CD Pipeline

Tự động hóa quá trình tích hợp, kiểm thử và triển khai phần mềm.

### 2.4. OpenID Connect (OIDC)

Cung cấp thông tin xác thực AWS tạm thời thông qua liên kết danh tính.

## 3. Hạn chế của kiểm thử bảo mật truyền thống

Kiểm thử định kỳ có thể bỏ sót các lỗ hổng mới xuất hiện giữa những lần phát hành.

## 4. Quy trình hoạt động của AWS Continuum

Các thay đổi được triển khai lên Staging, kiểm thử và đánh giá trước khi đưa lên Production.

### 4.1. Security Gate

Ngưỡng mức độ nghiêm trọng quyết định liệu phát hiện bảo mật có ngăn chặn việc triển khai hay không.

### 4.2. Kết quả Pipeline

Cần phân biệt kết quả kiểm thử, xung đột phạm vi và lỗi cơ sở hạ tầng.

## 5. Xác định phạm vi dựa trên thay đổi

| Quyết định | Ý nghĩa |
| --- | --- |
| In scope | Thay đổi liên quan đến bảo mật cần được kiểm thử. |
| Scoped out | Không có thay đổi liên quan đến bề mặt tấn công. |
| Scope conflict | Thay đổi nằm ngoài phạm vi đã cấu hình. |

## 6. Tích hợp vào CI/CD

### 6.1. Cấu hình Penetration Test

Xác định mục tiêu được cấp phép và phạm vi kiểm thử.

### 6.2. Cấu hình IAM và OIDC

Thiết lập Trust Policy và Permissions Policy phù hợp.

### 6.3. Thêm Security Gate

Yêu cầu hoàn thành kiểm tra bảo mật trước khi triển khai Production.

## 7. Các chế độ triển khai

### 7.1. Report-only Mode

Thu thập kết quả mà không chặn triển khai.

### 7.2. Block Mode

Ngăn chặn triển khai theo ngưỡng bảo mật đã cấu hình.

### 7.3. Lưu ý về Baseline

Kiểm tra Commit Baseline khi chuyển đổi giữa các chế độ.

## 8. Những lưu ý về bảo mật

- Áp dụng nguyên tắc đặc quyền tối thiểu.
- Kiểm tra các thay đổi chưa được kiểm thử.
- Bảo vệ cấu hình Pipeline.

## 9. Kết luận

Kiểm thử xâm nhập liên tục là phương pháp bổ sung cho các hoạt động bảo mật ứng dụng hiện có.

## Tài liệu tham khảo

## Tài liệu tham khảo

1. [AWS Security Blog – Kiểm thử xâm nhập trong mỗi lần triển khai với AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)
2. [Tài liệu AWS – Thực hiện kiểm thử xâm nhập từ CI/CD Pipeline](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html)
3. [Tài liệu AWS – Hướng dẫn tích hợp GitHub Actions](https://docs.aws.amazon.com/securityagent/latest/userguide/sample-cicd-github.html)