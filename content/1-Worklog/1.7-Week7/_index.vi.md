---
title: "Worklog Tuần 7"
date: 2026-10-27
weight: 7
chapter: false
pre: " <b> 1.7 </b> "
---
### Mục tiêu tuần 7:

- Chuẩn bị nội dung pháp lý chính xác cho cơ sở tri thức.
- Xây dựng bảng DynamoDB và nạp dữ liệu bằng script.
- Cấu hình IAM đặc quyền tối thiểu cho Lambda và kiểm chứng quyền.


### Các công việc thực hiện trong tuần:

| Ngày | Công việc | Bắt đầu | Hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------- | ---------- | ------------------ |
| 2 | - Rà soát Budget và mức dùng Free Tier, thống nhất Region chung của nhóm. <br> - Soạn nội dung các điều luật: tóm tắt ngắn gọn, giữ đúng ý và tách theo từng điều; đối chiếu với văn bản gốc. | 26/10/2026 | 26/10/2026 | Tài liệu AWS – DynamoDB Developer Guide |
| 3 | - Gắn từ khóa cho từng điều, gồm cả cách nói đời thường như “đồng ý”, “quảng cáo”, “lộ dữ liệu”. <br> - Tạo bảng LegalArticles ở chế độ on-demand để tránh trả phí dự phòng không cần thiết. | 27/10/2026 | 27/10/2026 | Tài liệu AWS – DynamoDB Developer Guide |
| 4 | - Viết script Python dùng boto3 nạp dữ liệu từ file JSON vào bảng, chạy và kiểm tra bằng Explore table items. <br> - Chạy lại script lần hai để chắc chắn dữ liệu ghi đè đúng và không bị trùng. | 28/10/2026 | 28/10/2026 | Tài liệu AWS – DynamoDB Developer Guide |
| 5 | - Thiết kế policy cho Lambda: chỉ GetItem, Query, Scan trên bảng LegalArticles và quyền ghi log CloudWatch. <br> - Tạo role legal-ai-chat-role, gắn policy và kiểm tra bằng IAM Policy Simulator. | 29/10/2026 | 29/10/2026 | Tài liệu AWS – IAM User Guide |
| 6 | - Dùng AWS CLI để đọc bảng; thử thao tác ghi, xóa và xác nhận bị từ chối. <br> - Bỏ các quyền thừa, ghi lại tên resource chuẩn để cả nhóm dùng thống nhất. | 30/10/2026 | 30/10/2026 | Tài liệu AWS – IAM User Guide |


### Kết quả đạt được tuần 7:

- Soạn và đối chiếu xong nội dung các điều luật với văn bản gốc.
- Tạo bảng LegalArticles (on-demand) và nạp dữ liệu bằng script có thể chạy lại an toàn.
- Tạo IAM policy và role đặc quyền tối thiểu cho Lambda.
- Xác nhận bằng thực nghiệm rằng Lambda chỉ đọc được dữ liệu, thao tác ghi bị từ chối.
