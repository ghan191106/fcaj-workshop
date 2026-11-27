---
title: "Blog 2"
date: 2026-09-14
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# TÌM HIỂU PHP2SHELL: PHÁT HIỆN SỚM MỐI ĐE DỌA VÀ GIẢM THIỂU RỦI RO VỚI AWS WAF

PHP2Shell đề cập đến hai lỗ hổng thực thi mã từ xa (Remote Code Execution - RCE) nghiêm trọng trong PHP, liên quan đến quá trình xử lý các yêu cầu multipart/form-data.

Amazon Threat Intelligence đã ghi nhận các hoạt động khai thác thông qua hệ thống Honeypot MadPot trước khi những lỗ hổng này được công bố rộng rãi.

Điều này nhấn mạnh tầm quan trọng của việc chủ động giám sát bảo mật, cập nhật bản vá kịp thời và áp dụng chiến lược phòng thủ nhiều lớp.

### Những điểm nổi bật cần biết

* PHP2Shell liên quan đến hai lỗ hổng trong PHP: CVE-2026-109618 và CVE-2026-109619.
* Cả hai lỗ hổng đều liên quan đến quá trình xử lý yêu cầu multipart/form-data.
* Amazon MadPot đã ghi nhận các hoạt động khai thác trước thời điểm công bố lỗ hổng.
* AWS WAF hỗ trợ giảm thiểu rủi ro thông qua Managed Rules và cơ chế lọc yêu cầu.
* Giới hạn kích thước Request Body và giới hạn tần suất yêu cầu POST có thể giúp giảm nguy cơ bị khai thác.
* Các quy tắc bảo mật nên được đánh giá ở chế độ Count trước khi chuyển sang chế độ Block.
* AWS WAF cung cấp một lớp bảo vệ bổ sung nhưng không thể thay thế việc cập nhật bản vá bảo mật.

### Kiến thức rút ra

Kẻ tấn công có thể bắt đầu khai thác các lỗ hổng trước khi chúng được công bố rộng rãi. Doanh nghiệp cần ưu tiên cập nhật các bản vá bảo mật nghiêm trọng, liên tục giám sát những mối đe dọa mới và áp dụng nhiều lớp bảo vệ.

AWS WAF có thể giúp giảm nguy cơ bị khai thác trong quá trình khắc phục lỗ hổng. Tuy nhiên, việc nâng cấp PHP lên phiên bản đã được vá vẫn là yêu cầu thiết yếu.

### Hình ảnh minh họa

![Lỗ hổng PHP2Shell và giải pháp giảm thiểu bằng AWS WAF](/images/3-BlogsPosted/blog2.png)

*Hình 2. Lỗ hổng PHP2Shell và các biện pháp giảm thiểu rủi ro bằng AWS WAF.*

### Bài viết đã đăng

<!-- Chèn đường dẫn bài đăng Facebook tại đây -->

### Tài liệu tham khảo

* Amazon Threat Intelligence identifies PHP2Shell exploitation prior to public disclosure in MadPot.
* Using AWS WAF to apply mitigations for PHP2Shell RCE vulnerabilities.