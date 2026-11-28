---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2 </b> "
---
### Mục tiêu tuần 2:

- Nắm vững mô hình phân quyền của AWS IAM và biết áp dụng nguyên tắc cấp quyền tối thiểu cho từng đối tượng.
- Tự tay khởi tạo, kết nối và hủy một máy chủ EC2 trong giới hạn Free Tier.
- Làm quen với Amazon S3 qua thao tác thực tế: bucket, object và versioning.
- Hình thành thói quen dọn tài nguyên sau mỗi buổi lab và kiểm tra lại chi phí.
- Tham dự talkshow và rút ra ý tưởng cho đề tài chatbot của nhóm.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Đọc tài liệu IAM, phân biệt user, group, role, policy và cách AWS đánh giá một yêu cầu truy cập (Allow/Deny). <br> - Rà soát khuyến nghị bảo mật cho root account: bật MFA và không dùng root cho công việc hằng ngày. <br> - Ghi chú sự khác nhau giữa AWS managed policy và customer managed policy. | 21/09/2026 | 21/09/2026 | Tài liệu AWS – IAM User Guide |
| 3 | - Tạo group và user thử nghiệm, gắn policy chỉ cho phép xem S3, sau đó đăng nhập bằng user đó để kiểm tra những thao tác bị chặn. <br> - Viết một policy JSON riêng giới hạn theo resource cụ thể và dùng IAM Policy Simulator để kiểm tra trước khi áp dụng. <br> - Bật MFA cho user thử nghiệm. | 22/09/2026 | 22/09/2026 | Tài liệu AWS – IAM User Guide |
| 4 | - Tìm hiểu IAM role và thông tin xác thực tạm thời, so sánh với Access Key dài hạn. <br> - Cấu hình profile AWS CLI cho IAM user, chạy các lệnh chỉ đọc (liệt kê bucket) để xác nhận quyền. <br> - Ghi lại lưu ý khi dùng key: không đưa lên Git, nên xoay vòng định kỳ. | 23/09/2026 | 23/09/2026 | Tài liệu AWS – IAM User Guide |
| 5 | - Học các khái niệm EC2: instance type, AMI, key pair, security group, EBS volume. <br> - Tạo một instance Free Tier, chỉ mở cổng SSH cho IP của mình và kết nối thành công. <br> - Tạo snapshot EBS rồi terminate instance, xóa volume và key pair không còn dùng. | 24/09/2026 | 24/09/2026 | Tài liệu AWS – EC2 User Guide |
| 6 | - Tạo S3 bucket, upload file, bật versioning và thử ghi đè để xem lại các phiên bản cũ. <br> - Kiểm tra Block Public Access và đọc thử một bucket policy mẫu. <br> - Xem Free Tier và cảnh báo Budget, rà soát rồi xóa toàn bộ tài nguyên đã tạo trong tuần. | 25/09/2026 | 25/09/2026 | Tài liệu AWS – S3 User Guide |
| 7 | - Tham dự talkshow “The Thinking Behind Building The Bot” (09:00, tầng 26, Bitexco Tower, TP.HCM). <br> - Ghi chú cách các diễn giả xác định bài toán và giới hạn của bot trước khi chọn công nghệ, đối chiếu với ý tưởng chatbot của nhóm. | 26/09/2026 | 26/09/2026 | Sự kiện: Talkshow “The Thinking Behind Building The Bot” |



### Kết quả đạt được tuần 2:

- Hiểu rõ cách IAM phân quyền, tự viết và kiểm tra được policy bằng Policy Simulator.
- Biết bảo vệ tài khoản bằng MFA và quản lý Access Key đúng cách khi dùng AWS CLI.
- Khởi tạo, kết nối SSH, tạo snapshot và hủy EC2 an toàn, không để lại tài nguyên thừa.
- Tạo được S3 bucket, bật versioning và hiểu cách phục hồi phiên bản cũ của object.
- Tham dự talkshow và ghi lại những ý có thể áp dụng cho chatbot của nhóm.