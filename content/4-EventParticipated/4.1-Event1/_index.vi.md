---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner Vogels”

### Mục Đích Của Sự Kiện

- Nghe CTO kiêm Phó Chủ tịch Amazon chia sẻ về xu hướng cloud và AI trong buổi trò chuyện tại Việt Nam
- Hiểu cách lãnh đạo công nghệ của AWS nhìn về thiết kế hệ thống, chi phí và vai trò của lập trình viên trong thời đại AI

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** - CTO kiêm Phó Chủ tịch Amazon
- [CẦN ĐIỀN: người dẫn chương trình hoặc khách mời khác, nếu có]

### Nội Dung Nổi Bật

[CẦN KIỂM LẠI: các ý dưới đây là gợi ý lấy từ bản ghi hình công khai của buổi nói. Giữ ý nào em thật sự nhớ đã nghe, xóa ý nào không nhớ, và viết lại bằng lời của em.]

- **DynamoDB ra đời từ nhu cầu thực tế:** Amazon thấy phần lớn truy vấn chỉ là tra cứu theo khóa (key-value), nên làm ra một cơ sở dữ liệu đúng cho kiểu truy vấn đó
- **Game day:** chủ động cắt hẳn một trung tâm dữ liệu để thử khả năng chịu lỗi của hệ thống
- **Trả tiền theo mức dùng** thay vì trả trước một khoản lớn
- **Renaissance developer:** người làm kỹ thuật cần tò mò, tư duy hệ thống, biết giao tiếp, làm chủ sản phẩm và hiểu rộng
- **Dùng AI để sinh code:** người dùng vẫn chịu trách nhiệm cho kết quả, không giao hết cho AI
- **Chọn công nghệ theo bài toán:** ví dụ Amazon Rekognition rẻ mà đủ tốt cho nhận diện ảnh
- **Độ sẵn sàng đặt theo mức quan trọng** của từng chức năng

### Những Gì Học Được

[CẦN ĐIỀN: 3 đến 4 ý em rút ra cho bản thân, ví dụ về cách chọn dịch vụ theo bài toán, về trách nhiệm khi dùng AI, về thiết kế để chịu lỗi]

### Ứng Dụng Vào Công Việc

- **Chọn dịch vụ đủ dùng:** dự án Seller Photo QC dùng Amazon Rekognition để đọc chữ và kiểm duyệt ảnh sản phẩm
- **Thiết kế để chịu lỗi:** ảnh xử lý hỏng được đưa vào hàng đợi lỗi (DLQ) để không bị mất
- **Chi phí theo mức dùng:** hệ thống dùng Lambda, SQS và DynamoDB theo mô hình trả theo lượt dùng, không có tài nguyên chạy cố định

### Trải nghiệm trong event

[CẦN ĐIỀN: em tự viết 3 đến 5 câu về trải nghiệm thật của mình: đến lúc nào, ngồi ở đâu, buổi nói có gì làm em nhớ nhất, em đã hỏi hay ghi chép gì]

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh chụp chung toàn bộ người tham dự buổi Fireside Chat tại văn phòng AWS](/images/4-EventParticipated/event1-group.jpg)

*Ảnh chụp chung của buổi Fireside Chat.*

![Ảnh cận mặt của em trong ảnh chụp chung (em đứng hàng giữa, áo đen, đeo kính)](/images/4-EventParticipated/event1-me-crop.jpg)

*Em trong ảnh chụp chung (phóng to từ ảnh trên).*
