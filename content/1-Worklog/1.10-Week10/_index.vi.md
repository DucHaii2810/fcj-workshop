---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10 </b> "
---
### Mục tiêu tuần 10:

- Xây giao diện chat và kiểm thử end-to-end.
- Hoàn thiện tài liệu Workshop, Proposal và Worklog.
- Dọn toàn bộ tài nguyên và xác nhận không phát sinh chi phí.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Thiết kế giao diện chat đơn giản trong một file index.html (HTML, CSS, JS): ô nhập, khung hội thoại, lưu ý miễn trừ trách nhiệm. <br> - Viết hàm gọi API bằng fetch, hiển thị trạng thái “đang trả lời” và thông báo lỗi dễ hiểu khi API lỗi hoặc quá tải. | 16/11/2026 | 16/11/2026 | Tài liệu AWS – API Gateway Developer Guide |
| 3 | - Chạy thử cục bộ, gặp lỗi CORS và sửa cấu hình trên API Gateway. <br> - Tạo S3 bucket, bật static website hosting với bucket policy chỉ cho đọc, upload và kiểm thử end-to-end; thử trên điện thoại và nhiều trình duyệt. | 17/11/2026 | 17/11/2026 | Tài liệu AWS – S3 User Guide |
| 4 | - Quay video demo và chụp ảnh màn hình theo từng bước, che account ID, key và URL. <br> - Viết Workshop theo các bước có thể làm lại, kèm lý do chọn từng dịch vụ. | 18/11/2026 | 18/11/2026 | AWS Well-Architected Framework |
| 5 | - Đọc lại Proposal và Workshop, thống nhất tên resource, Region và số liệu chi phí. <br> - Hoàn thiện Worklog các tuần đã làm và xem trước yêu cầu nộp cuối kỳ. | 19/11/2026 | 19/11/2026 | https://hcm-rules.awsfcaj.com/ |
| 6 | - Dọn tài nguyên theo thứ tự phụ thuộc: S3, API Gateway, Lambda cùng log group, DynamoDB, role/policy, Groq API key. <br> - Kiểm tra Cost Explorer và Billing để xác nhận không phát sinh phí. | 20/11/2026 | 20/11/2026 | Tài liệu AWS – Billing và Cost Management |


### Kết quả đạt được tuần 10:

- Triển khai giao diện chat trên S3 và gọi được backend, đã sửa lỗi CORS.
- Hoàn thành kiểm thử end-to-end, có ảnh chụp và video demo.
- Hoàn thiện Workshop có thể làm lại theo từng bước, thống nhất với Proposal.
- Dọn sạch tài nguyên và xác nhận không còn chi phí phát sinh.
