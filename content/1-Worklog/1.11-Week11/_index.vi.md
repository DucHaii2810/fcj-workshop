---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
### Mục tiêu tuần 11:

- Hoàn thiện Proposal và Workshop với sơ đồ kiến trúc, lý do chọn dịch vụ và bản ước tính chi phí.
- Tìm hiểu các hướng cải tiến về bảo mật, truy xuất dữ liệu và giám sát cho hệ thống.
- Rà soát lần cuối và hoàn tất các sản phẩm của kỳ thực tập.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Cập nhật Proposal: bổ sung sơ đồ kiến trúc mới nhất, bảng dịch vụ kèm lý do chọn và bảng rủi ro chi tiết hơn. <br> - Thêm bản ước tính từ AWS Pricing Calculator và chỉnh lại các câu nói về chi phí cho khớp với số liệu. | 23/11/2026 | 23/11/2026 | AWS Pricing Calculator |
| 3 | - Cập nhật Workshop: thêm phần đối chiếu Well-Architected và tối ưu chi phí, đính kèm ảnh log, metric, alarm CloudWatch làm bằng chứng. <br> - Làm lại các bước từ đầu để chắc chắn người khác tái hiện được, sửa chỗ chưa thống nhất như Region và tên resource. | 24/11/2026 | 24/11/2026 | AWS Well-Architected Framework |
| 4 | - Tìm hiểu Amazon Bedrock Knowledge Bases so với cách truy xuất theo từ khóa đang dùng: ưu nhược điểm và chi phí. <br> - Tìm hiểu VPC endpoint cho DynamoDB và CloudWatch dashboard gom các metric chính; viết mục hướng phát triển cho Workshop. | 25/11/2026 | 25/11/2026 | Tài liệu AWS – Amazon Bedrock |
| 5 | - Tìm hiểu cách lưu Groq API key an toàn hơn biến môi trường bằng Systems Manager Parameter Store (SecureString) hoặc Secrets Manager. <br> - Tìm hiểu API key, usage plan của API Gateway và cách siết CORS theo domain website; ghi các điểm này vào phần bảo mật của Workshop. | 26/11/2026 | 26/11/2026 | Tài liệu AWS – Systems Manager Parameter Store |
| 6 | - Đối chiếu checklist cuối kỳ: điểm danh, ảnh check-in các sự kiện và worklog đủ các tuần. <br> - Kiểm tra Billing và Free Tier để xác nhận không còn tài nguyên đang chạy. | 27/11/2026 | 27/11/2026 | Tài liệu AWS – Billing và Cost Management |


### Kết quả đạt được tuần 11:

- Hoàn thiện Proposal với sơ đồ, lý do chọn dịch vụ, bảng rủi ro và ước tính chi phí.
- Hoàn thiện Workshop có đối chiếu Well-Architected, tối ưu chi phí và bằng chứng CloudWatch, các bước tái hiện được.
- Nắm các hướng cải tiến: lưu secret an toàn, giới hạn truy cập API, truy xuất bằng Knowledge Bases, giám sát bằng dashboard.
- Xác nhận không còn tài nguyên chạy và không phát sinh chi phí.