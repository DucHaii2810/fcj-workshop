---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4 </b> "
---
### Mục tiêu tuần 4:

- Nắm chắc cách Lambda, API Gateway, DynamoDB và CloudWatch phối hợp với nhau.
- Tự xây một API serverless nhỏ chạy được từ đầu đến cuối.
- Hiểu cách giám sát và nhận cảnh báo khi hệ thống gặp lỗi.
- So sánh serverless với cách mở rộng truyền thống bằng load balancer.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Tìm hiểu Lambda: handler, event/context, runtime Python, biến môi trường, memory, timeout và hiện tượng cold start. <br> - Viết hàm nhận dữ liệu JSON và trả kết quả; thử thay đổi memory và timeout để xem ảnh hưởng đến thời gian chạy. | 05/10/2026 | 05/10/2026 | Tài liệu AWS – Lambda Developer Guide |
| 3 | - Tạo bảng DynamoDB nhỏ, thao tác put, get, query, scan trên console và bằng boto3. <br> - Tìm hiểu vì sao scan tốn kém hơn query và cách chọn partition key hợp lý. <br> - Tạo IAM role cho Lambda chỉ có quyền trên đúng bảng này. | 06/10/2026 | 06/10/2026 | Tài liệu AWS – DynamoDB Developer Guide |
| 4 | - So sánh REST API và HTTP API về tính năng và giá, chọn HTTP API cho bài lab. <br> - Tạo route tích hợp Lambda, deploy stage; hiểu CORS và vì sao trình duyệt chặn một số request. <br> - Gọi thử route bằng curl và đối chiếu kết quả. | 07/10/2026 | 07/10/2026 | Tài liệu AWS – API Gateway Developer Guide |
| 5 | - Xem log group của Lambda, đặt thời gian lưu log và đọc các metric Invocations, Errors, Duration, Throttles. <br> - Tạo alarm theo số lỗi Lambda, gửi thông báo qua SNS email; chủ động gây lỗi để kiểm tra cảnh báo hoạt động. | 08/10/2026 | 08/10/2026 | Tài liệu AWS – CloudWatch User Guide |
| 6 | - Ghép Lambda, API Gateway và DynamoDB thành một lab hoàn chỉnh: POST để lưu dữ liệu, GET để đọc lại. <br> - Đọc tài liệu về Elastic Load Balancing và EC2 Auto Scaling để hiểu cách mở rộng truyền thống, so sánh với serverless. <br> - Dọn toàn bộ tài nguyên của tuần. | 09/10/2026 | 09/10/2026 | Tài liệu AWS – Elastic Load Balancing |


### Kết quả đạt được tuần 4:

- Hiểu cách cấu hình Lambda (memory, timeout, biến môi trường) và ảnh hưởng của chúng.
- Tạo được HTTP API tích hợp Lambda, hiểu route, stage và CORS.
- Đọc/ghi DynamoDB bằng boto3 với quyền tối thiểu, biết khác biệt giữa query và scan.
- Thiết lập alarm CloudWatch và nhận được cảnh báo qua email khi có lỗi.
- Hoàn thành lab API serverless và hiểu khi nào serverless phù hợp hơn load balancer + EC2.