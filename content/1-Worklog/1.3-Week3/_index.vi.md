---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3 </b> "
---
### Mục tiêu tuần 3:

- Hiểu cách dựng mạng riêng trên AWS bằng Amazon VPC.
- So sánh được cơ sở dữ liệu quan hệ (RDS) với NoSQL (DynamoDB) để chọn đúng loại cho bài toán.
- Chạy hàm AWS Lambda đầu tiên và làm quen với tư duy serverless.
- Tham gia các sự kiện cộng đồng AWS và học hỏi từ diễn giả.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Học các thành phần VPC: CIDR, subnet public/private, route table, Internet Gateway; tự vẽ lại sơ đồ mạng để ghi nhớ. <br> - Tạo VPC tùy chỉnh gồm hai subnet ở hai Availability Zone, gắn Internet Gateway và cấu hình route cho subnet public. <br> - Đặt thử một instance vào subnet public và kiểm tra kết nối từ bên ngoài. | 28/09/2026 | 28/09/2026 | Tài liệu AWS – VPC User Guide |
| 3 | - Tham dự AWS Cloud Day và AI Day Hanoi – Watch Party (08:00, tầng 26, Bitexco Tower, TP.HCM). <br> - Ghi chú các phiên về AI và serverless, chọn ra vài ý có thể dùng cho chatbot như RAG và cách kiểm soát chi phí. | 29/09/2026 | 29/09/2026 | Sự kiện: AWS Cloud Day và AI Day Hanoi – Watch Party |
| 4 | - So sánh security group (stateful) với network ACL (stateless) qua ví dụ cho từng loại. <br> - Tìm hiểu NAT Gateway cho private subnet và lưu ý chi phí tính theo giờ nên chỉ dựng thử ngắn; dùng Reachability Analyzer để kiểm tra đường đi giữa hai resource. <br> - Xóa VPC và các thành phần liên quan sau khi thực hành xong. | 30/09/2026 | 30/09/2026 | Tài liệu AWS – VPC User Guide |
| 5 | - Đọc về RDS (engine, Multi-AZ, backup tự động) và so sánh với DynamoDB về mô hình dữ liệu, cách tính tiền và khả năng mở rộng. <br> - Học các khái niệm DynamoDB: partition key, item, chế độ on-demand và provisioned. <br> - Rút ra kết luận sơ bộ: bài toán tra cứu điều luật theo khóa phù hợp với DynamoDB. | 01/10/2026 | 01/10/2026 | Tài liệu AWS – RDS User Guide |
| 6 | - Tham dự Fireside Chat với Dr. Werner (08:30, tầng 26, Bitexco Tower, TP.HCM), ghi lại các ý về cách thiết kế hệ thống: đơn giản, chịu lỗi và chú trọng vận hành. <br> - Buổi chiều: tạo hàm Lambda đầu tiên bằng Python, chạy bằng test event, xem log trong CloudWatch và đọc execution role mặc định. | 02/10/2026 | 02/10/2026 | Tài liệu AWS – Lambda Developer Guide |


### Kết quả đạt được tuần 3:

- Tự dựng được VPC cơ bản với subnet, route table và Internet Gateway, hiểu khác biệt giữa subnet public và private.
- Phân biệt security group và network ACL, hiểu vai trò và chi phí của NAT Gateway.
- Biết chọn RDS hay DynamoDB tùy theo bài toán, và nghiêng về DynamoDB cho dự án của nhóm.
- Chạy thành công hàm Lambda đầu tiên và biết đọc log của nó.
- Tham dự AWS Cloud Day – AI Day Hanoi Watch Party và Fireside Chat với Dr. Werner.