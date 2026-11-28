---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6 </b> "
---
### Mục tiêu tuần 6:

- Thiết kế system prompt và các quy tắc ngữ cảnh cho chatbot.
- Thiết kế schema dữ liệu cho cơ sở tri thức pháp lý.
- Chuẩn bị bộ câu hỏi kiểm thử để đánh giá chất lượng câu trả lời.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Đọc cấu trúc Nghị định 13/2023, đánh dấu các điều về dữ liệu cá nhân, dữ liệu nhạy cảm, sự đồng ý, quyền của chủ thể dữ liệu và xử lý vi phạm. <br> - Lập danh sách điều luật ưu tiên đưa vào chatbot, mỗi điều ghi chủ đề và những câu hỏi người dùng hay gặp. | 19/10/2026 | 19/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 3 | - Tạo tài khoản Groq, lấy API key, thử các model trong Playground và nhận xét độ trễ, chất lượng tiếng Việt. <br> - Soạn bản system prompt đầu tiên: vai trò, trả lời tiếng Việt, trích dẫn số điều, có lưu ý miễn trừ trách nhiệm. | 20/10/2026 | 20/10/2026 | Tài liệu Groq (console và API) |
| 4 | - Bổ sung quy tắc chỉ dùng thông tin trong ngữ cảnh và một câu từ chối chuẩn khi không có căn cứ pháp lý. <br> - Thử với câu hỏi ngoài phạm vi (thuế, lao động) và câu cố ép bot nói ngoài ngữ cảnh, ghi lại kết quả để chỉnh prompt. | 21/10/2026 | 21/10/2026 | Tài liệu Groq (console và API) |
| 5 | - Thiết kế bảng LegalArticles gồm id, law_name, article_number, content, keywords và nghĩ cách chọn từ khóa sao cho khớp cả câu hỏi viết tự nhiên. <br> - Quyết định cách ghép prompt và giới hạn số điều luật đưa vào mỗi lần gọi để kiểm soát độ dài và chi phí token. | 22/10/2026 | 22/10/2026 | Tài liệu AWS – DynamoDB Developer Guide |
| 6 | - Soạn bộ câu hỏi kiểm thử chia ba nhóm: trong phạm vi, ngoài phạm vi và tình huống thực tế; chạy thử trên Playground. <br> - Chỉnh prompt theo kết quả và lưu lại bản mẫu cuối cùng. | 23/10/2026 | 23/10/2026 | Tài liệu Groq (console và API) |


### Kết quả đạt được tuần 6:

- Nắm cấu trúc chính của Nghị định 13/2023 và chọn được các điều luật ưu tiên.
- Viết được system prompt có vai trò, quy tắc trích dẫn và câu từ chối khi thiếu căn cứ.
- Thiết kế xong schema LegalArticles và quy tắc ghép prompt có giới hạn độ dài.
- Có bộ câu hỏi kiểm thử ba nhóm để dùng lại ở các tuần sau.