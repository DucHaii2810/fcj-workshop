---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9 </b> "
---
### Mục tiêu tuần 9:

- Kiểm thử chất lượng câu trả lời và khả năng chống prompt injection.
- Tăng cường an toàn và thiết lập giám sát cho hệ thống.
- Ước tính chi phí vận hành và đề xuất cách tối ưu.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Chạy lại toàn bộ bộ câu hỏi kiểm thử trên API thật và lập bảng kết quả (đúng, sai, chưa rõ). <br> - Chạy nhóm câu prompt injection: yêu cầu bỏ qua hướng dẫn, tiết lộ system prompt, trả lời ngoài phạm vi; ghi lại những câu làm bot lung lay. | 09/11/2026 | 09/11/2026 | Tài liệu Groq (console và API) |
| 3 | - Chỉnh system prompt và bổ sung từ khóa dựa trên các lỗi tìm được, chạy lại để xác nhận đã khắc phục. <br> - Đối chiếu lần nữa nội dung các điều trong DynamoDB với văn bản chính thức. | 10/11/2026 | 10/11/2026 | https://hcm-rules.awsfcaj.com/ |
| 4 | - Cấu hình throttling (rate/burst) cho stage v1, bắn nhiều request liên tiếp để xác nhận API trả về 429. <br> - Xem lại CORS, chỉ cho phép origin cần thiết. | 11/11/2026 | 11/11/2026 | Tài liệu AWS – API Gateway Developer Guide |
| 5 | - Đặt thời gian lưu log, tạo alarm cho lỗi Lambda và thời gian chạy cao, gửi SNS email và gây lỗi thử để xác nhận email được gửi. <br> - Tìm hiểu Luật Bảo vệ dữ liệu cá nhân 2025 và ghi lại phần ảnh hưởng tới dữ liệu đang dùng. | 12/11/2026 | 12/11/2026 | Tài liệu AWS – CloudWatch User Guide |
| 6 | - Dùng AWS Pricing Calculator ước tính chi phí theo số request mỗi tháng, đọc kỹ đơn vị nhập liệu. <br> - Liệt kê biện pháp tối ưu: giới hạn token, giới hạn số điều đưa vào prompt, đặt thời gian lưu log ngắn. | 13/11/2026 | 13/11/2026 | AWS Pricing Calculator |


### Kết quả đạt được tuần 9:

- Có bảng kết quả kiểm thử và cải thiện prompt dựa trên các lỗi tìm được.
- Bot giữ đúng phạm vi hơn khi gặp câu prompt injection.
- Cấu hình throttling, xác nhận API trả 429 khi bị gọi quá nhanh.
- Thiết lập alarm và nhận cảnh báo email khi Lambda lỗi.
- Hoàn thành bản ước tính chi phí và danh sách biện pháp tối ưu.

