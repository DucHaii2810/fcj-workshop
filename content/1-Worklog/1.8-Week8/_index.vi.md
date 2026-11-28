---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8 </b> "
---
### Mục tiêu tuần 8:

- Xây dựng và kiểm thử backend gồm Lambda, Groq API và API Gateway.
- Chuẩn hóa xử lý lỗi và rà soát bảo mật cho backend.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Dựng khung trước: tạo Lambda legal-ai-chat-lambda (Python 3.12), timeout 30 giây, gắn role; cho trả phản hồi giả để kiểm tra đường đi. <br> - Tạo HTTP API LegalChatAPI với route POST /chat, bật CORS, deploy stage v1 và gọi thử bằng curl. | 02/11/2026 | 02/11/2026 | Tài liệu AWS – API Gateway Developer Guide |
| 3 | - Viết hàm retrieve_legal_context: tách từ khóa từ câu hỏi, chấm điểm độ khớp với keywords trong bảng và chọn các điều có điểm cao nhất. <br> - Thử nhiều cách đặt câu hỏi để chỉnh cách chấm điểm. | 03/11/2026 | 03/11/2026 | Tài liệu AWS – Lambda Developer Guide |
| 4 | - Viết phần ghép prompt (system + ngữ cảnh + câu hỏi) và gọi Groq API với GROQ_API_KEY lấy từ biến môi trường. <br> - Xử lý timeout và lỗi từ Groq, trả thông báo thân thiện cho người dùng. | 04/11/2026 | 04/11/2026 | Tài liệu Groq (console và API) |
| 5 | - Thêm kiểm tra đầu vào (câu hỏi rỗng, quá dài) và chuẩn hóa mã lỗi 400, 429, 502, 504, 500 kèm thông báo rõ ràng. <br> - Test bằng curl các tình huống: câu hợp lệ, câu rỗng, câu ngoài phạm vi và giả lập key sai. | 05/11/2026 | 05/11/2026 | Tài liệu AWS – Lambda Developer Guide |
| 6 | - Đọc log CloudWatch, tìm và sửa lỗi phát sinh, quan sát thời gian phản hồi. <br> - Rà soát bảo mật: không ghi nội dung câu hỏi vào log, không lộ API key, giữ quyền tối thiểu; ghi lại các cải tiến cho giai đoạn sau. | 06/11/2026 | 06/11/2026 | AWS Well-Architected Framework |


### Kết quả đạt được tuần 8:

- Dựng được đường đi hoàn chỉnh từ API Gateway đến Lambda và Groq.
- Viết xong logic truy xuất điều luật theo từ khóa và ghép prompt.
- Xử lý và chuẩn hóa được các mã lỗi chính, kiểm chứng bằng curl.
- Rà soát bảo mật: không log dữ liệu người dùng, bảo vệ API key, quyền tối thiểu.