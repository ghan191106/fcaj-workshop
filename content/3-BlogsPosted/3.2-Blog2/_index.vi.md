---
title: "Blog 2"
date: 2026-10-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# TÌM HIỂU LỖ HỔNG PHP2SHELL: TỪ PHÁT HIỆN SỚM CỦA AMAZON ĐẾN GIẢM THIỂU RỦI RO VỚI AWS WAF

PHP2Shell cho thấy tầm quan trọng của việc chủ động quản lý lỗ hổng, giám sát mối đe dọa liên tục và áp dụng chiến lược phòng thủ nhiều lớp trong môi trường điện toán đám mây hiện đại.

![PHP2Shell và AWS WAF](/images/3-BlogsPosted/blog2.png)

*Tổng quan về lỗ hổng PHP2Shell và các biện pháp giảm thiểu rủi ro bằng AWS WAF.*

## 1. Tổng quan về lỗ hổng PHP2Shell

PHP2Shell là tên gọi chung của hai lỗ hổng thực thi mã từ xa (Remote Code Execution - RCE) nghiêm trọng ảnh hưởng đến PHP Runtime.

| Lỗ hổng | Loại lỗ hổng | CVSS v4.0 |
| --- | --- | --- |
| CVE-2026-109618 | Remote Code Execution | 9.2 - Critical |
| CVE-2026-109619 | Remote Code Execution | 9.2 - Critical |

Cả hai lỗ hổng đều liên quan đến quá trình xử lý Multipart Request và có thể cho phép thực thi mã trái phép trên các máy chủ bị ảnh hưởng.

## 2. Quá trình phát hiện sớm của Amazon Threat Intelligence

Amazon đã phát hiện các hoạt động đáng ngờ thông qua mạng lưới Honeypot MadPot trước khi những lỗ hổng này được công bố rộng rãi.

### 2.1. Diễn biến sự kiện

| Thời gian | Sự kiện |
| --- | --- |
| 17/10/2026 | Ghi nhận hoạt động khai thác sớm nhất |
| 21/10/2026 | Công bố lỗ hổng và phát hành bản vá khẩn cấp cho PHP |
| 22/10/2026 | Bổ sung quy tắc bảo vệ trên AWS WAF |
| 23/10/2026 | Cập nhật Managed Rules hỗ trợ bảo vệ trước cả hai lỗ hổng |
| 29/10/2026 | Cập nhật hướng dẫn cho các phiên bản PHP đã hết vòng đời hỗ trợ |

Việc ghi nhận các hoạt động khai thác không đồng nghĩa với việc xác nhận những hệ thống thực tế đã bị xâm nhập thành công.

## 3. Tại sao PHP2Shell đáng quan tâm?

Sự kiện PHP2Shell đặt ra nhiều vấn đề đối với phương pháp quản lý lỗ hổng bảo mật truyền thống:

- Các hoạt động khai thác có thể xuất hiện trước thời điểm công bố lỗ hổng.
- Đội ngũ bảo mật không thể chỉ phụ thuộc vào các chữ ký phát hiện dành riêng cho từng CVE.
- Việc ứng dụng AI trong nghiên cứu lỗ hổng có thể rút ngắn thời gian phát triển mã khai thác.

Do đó, doanh nghiệp cần chủ động đánh giá mức độ phơi nhiễm của hệ thống thay vì chỉ chờ đợi các thông báo bảo mật chính thức.

## 4. Giảm thiểu rủi ro với AWS WAF

### 4.1. Cập nhật bản vá PHP

Nâng cấp PHP vẫn là biện pháp khắc phục cần được ưu tiên hàng đầu.

Các phiên bản được vá trong đợt phát hành ngày 21/10/2026 bao gồm:

- PHP 8.5.12
- PHP 8.4.27
- PHP 8.3.36
- PHP 8.2.35

### 4.2. AWS WAF Managed Rules

AWS cung cấp nhóm quy tắc bảo mật dành cho ứng dụng PHP có tên `AWSManagedRulesPHPRuleSet`.

| Quy tắc | Lỗ hổng được hỗ trợ giảm thiểu | Phiên bản |
| --- | --- | --- |
| PHP2Shell_BODY | CVE-2026-109619 | 2.3 trở lên |
| PHP2Shell_BODY_Extended | CVE-2026-109618 | 2.4 trở lên |

### 4.3. Các biện pháp bảo vệ bổ sung

Doanh nghiệp có thể tăng cường khả năng bảo vệ ứng dụng web thông qua:

- Hạn chế các Multipart Request không cần thiết.
- Áp dụng giới hạn kích thước Request Body phù hợp.
- Giới hạn tần suất các yêu cầu POST đáng ngờ.
- Kiểm tra AWS WAF Logs và đánh giá quy tắc ở chế độ Count trước khi chuyển sang Block.

AWS WAF không thể kiểm tra toàn bộ hành vi xử lý bên trong PHP Runtime. Vì vậy, những biện pháp này chỉ đóng vai trò bổ sung và không thể thay thế việc cập nhật bản vá bảo mật.

## 5. Quy trình ứng phó sự cố được đề xuất

Đội ngũ bảo mật cần thực hiện:

- Xác định các ứng dụng và hệ thống PHP bị ảnh hưởng.
- Ưu tiên cập nhật bản vá cho các ứng dụng tiếp xúc trực tiếp với Internet.
- Kiểm tra lại Logs từ ít nhất ngày 17/10/2026.
- Điều tra các hoạt động bất thường và nguy cơ hệ thống đã bị xâm nhập.
- Đánh giá lại hiệu quả của các biện pháp bảo mật sau khi khắc phục.

## 6. Bài học rút ra

Dưới góc nhìn của lĩnh vực An toàn thông tin, PHP2Shell cho thấy việc quản lý lỗ hổng hiệu quả đòi hỏi sự phối hợp giữa Threat Intelligence, Application Security, quản lý cơ sở hạ tầng và Incident Response.

Đội ngũ bảo mật cần xây dựng khả năng giám sát và phát hiện các hành vi bất thường ngay cả khi lỗ hổng chưa được công bố chính thức.

## 7. Kết luận

Sự kiện PHP2Shell nhấn mạnh tầm quan trọng của việc kết hợp phát hiện mối đe dọa sớm, khắc phục lỗ hổng kịp thời và triển khai các biện pháp phòng thủ nhiều lớp.

Amazon MadPot mang đến khả năng quan sát những mối đe dọa mới, trong khi AWS WAF hỗ trợ giảm thiểu mức độ phơi nhiễm của ứng dụng trong quá trình khắc phục lỗ hổng.

Một chiến lược bảo mật chủ động cần kết hợp các khả năng này với hoạt động giám sát liên tục và quản lý bản vá hiệu quả.

## Tài liệu tham khảo

1. Amazon Web Services. (2026, October 21). *Amazon Threat Intelligence identifies PHP2Shell exploitation prior to public disclosure in MadPot.*
   [Đọc bài viết gốc](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/)

2. Amazon Web Services. (2026, October 21; updated October 29, 2026). *Using AWS WAF to apply mitigations for PHP2Shell RCE vulnerabilities CVE-2026-109618 and CVE-2026-109619.*
   [Đọc bài viết gốc](https://aws.amazon.com/blogs/security/using-aws-waf-to-apply-mitigations-for-php2shell-rce-vulnerabilities-cve-2026-109618-and-cve-2026-109619/)