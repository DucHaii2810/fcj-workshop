---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5 </b> "
---
### Mục tiêu tuần 5:

- Chốt đề tài và phạm vi của dự án workshop cùng nhóm.
- Chọn kiến trúc và dịch vụ AWS phù hợp với ngân sách Free Tier, có lý do rõ ràng.
- Hoàn thành bản nháp đầu tiên của Proposal.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Họp nhóm chốt ý tưởng: chatbot tra cứu Nghị định 13/2023/NĐ-CP, đối tượng dùng là doanh nghiệp nhỏ và người phụ trách dữ liệu. <br> - Xác định phạm vi: chỉ trả lời trong các điều đã chọn và không thay thế tư vấn pháp lý. <br> - Liệt kê yêu cầu chức năng và phi chức năng như chi phí thấp, phản hồi nhanh, an toàn. | 12/10/2026 | 12/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 3 | - Tìm hiểu RAG: các bước truy xuất rồi sinh câu trả lời và rủi ro mô hình “bịa” điều luật. <br> - So sánh các lựa chọn LLM (Bedrock và Groq) về giá, độ trễ và hạn mức miễn phí. <br> - Cân nhắc truy xuất theo từ khóa và vector search, chọn từ khóa vì dữ liệu nhỏ và không cần thêm dịch vụ tốn phí. | 13/10/2026 | 13/10/2026 | Tài liệu Groq (console và API) |
| 4 | - Đặt hai phương án kiến trúc cạnh nhau: EC2 + RDS + ALB và serverless (API Gateway, Lambda, DynamoDB); lập bảng so sánh chi phí, vận hành, khả năng mở rộng và công sức bảo trì. <br> - Chọn serverless và ghi lý do cho từng dịch vụ sẽ dùng. | 14/10/2026 | 14/10/2026 | AWS Well-Architected Framework |
| 5 | - Vẽ sơ đồ kiến trúc và đánh số luồng dữ liệu từ lúc người dùng gửi câu hỏi đến khi nhận câu trả lời. <br> - Viết phần Executive Summary và Problem Statement của Proposal. | 15/10/2026 | 15/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 6 | - Viết các phần Technical Implementation, Timeline, Budget, Risks và Expected Outcomes. <br> - Gửi bản nháp cho mentor và bạn trong nhóm xem, ghi lại các góp ý cần chỉnh. | 16/10/2026 | 16/10/2026 | https://hcm-rules.awsfcaj.com/ |


### Kết quả đạt được tuần 5:

- Chốt được đề tài chatbot Nghị định 13/2023 cùng phạm vi và đối tượng người dùng.
- Chọn hướng RAG theo từ khóa và Groq làm LLM, có so sánh với các lựa chọn khác.
- Lập được bảng so sánh EC2 + RDS + ALB với serverless và giải thích vì sao chọn serverless.
- Hoàn thành sơ đồ kiến trúc, luồng dữ liệu và bản nháp Proposal đầu tiên.