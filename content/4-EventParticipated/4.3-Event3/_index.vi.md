---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---
# Bài thu hoạch: “AWS Cloud Architecture, Software Factories, and Career Growth”

### Mục Đích Của Sự Kiện

- Giới thiệu kiến trúc Cloud hiện đại, tập trung vào serverless và xử lý bất đồng bộ, kèm kinh nghiệm xây "software factory" ở quy mô lớn.
- Là dịp trao đổi với người trong ngành về chuẩn bị nghề nghiệp, thực tập và đóng góp open-source.
### Speakers List

- **Thinh Nguyen** – SYL Solution
- **Henry Duc Bui** – CloudThinker
- **Hung Tran** – NAB
- **Dao Luong** – FCAJ
- **Khang Duong** – FCAJ
- **Tuan Tran** – FCAJ

### Nội Dung Nổi Bật

- **Software factory:** để phát triển phần mềm ở quy mô lớn cần quy trình chuẩn hóa, tự động hóa và bài học từ các đội đã làm thật.
- **Từ trường đến doanh nghiệp:** kiến thức học thuật cần đi cùng kỹ năng thực hành để theo kịp yêu cầu của nơi làm việc.
- **Lambda Web Functions:** hỗ trợ HTTP trực tiếp, xử lý đồng thời nhiều request (128), bỏ lớp adapter và tính phí theo thời gian CPU hoạt động. Có benchmark so sánh với Docker trên EC2/ECS.
- **Amazon SQS:** tách các dịch vụ bằng hàng đợi để xử lý bất đồng bộ và mở rộng linh hoạt, kèm một số mẫu thiết kế thường gặp.
- **Nghề nghiệp:** chia sẻ về kỳ thực tập AWS 3 tháng và cách bắt đầu, duy trì đóng góp open-source.

### Những Gì Học Được

- **Kỹ thuật:** Lambda đang tiến nhanh về hiệu năng và chi phí. SQS giúp hệ thống bớt nghẽn khi tải tăng.
- **Thiết kế:** mỗi tác vụ cần cân nhắc chạy đồng bộ hay đưa vào hàng đợi.
- **Nghề nghiệp:** thực tập và đóng góp open-source là hai cách tạo khác biệt rõ nhất cho người mới.

### Ứng Dụng Vào Dự Án FCAJ

Backend của nhóm có hàm `legal-ai-chat-lambda` nhận request qua API Gateway, và tài liệu pháp lý được lưu ở bucket `fcaj-raw-docs` trước khi chia nhỏ. Từ buổi này mình ghi lại hai hướng có thể xem xét: đo lại thời gian chạy và chi phí của Lambda khi có nhiều người hỏi cùng lúc, và đặt hàng đợi SQS giữa S3 và bước xử lý nếu sau này nạp nhiều văn bản luật cùng lúc. Đây là hướng cải tiến, chưa phải phần đã triển khai.

### Trải Nghiệm Trong Event

Nghe người đã làm hệ thống lớn giải thích vì sao và khi nào chọn một công nghệ, kèm số liệu đo trực tiếp, dễ hình dung hơn so với đọc tài liệu.

### Bài Học Quan Trọng Nhất

Hệ thống tốt cần chọn đúng cách xử lý (đồng bộ hay bất đồng bộ), và người làm cloud cần học liên tục qua dự án thật và cộng đồng.
#### Một số hình ảnh tại sự kiện
![alt text](Event3_FCAJComunityday_1.jpg) 
![alt text](Event3_FCAJComunityday_2.jpg) 
![alt text](Event3_FCAJComunityday_3.jpg) 
![alt text](Event3_FCAJComunityday_4.jpg)