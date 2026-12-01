---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:
- Làm chuỗi bài lab Serverless trên trang The First Cloud Journey để nắm cách các dịch vụ nối với nhau.
- Học dựng hạ tầng bằng mã với AWS SAM.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Làm bài lab front-end gọi API Gateway: host front-end trên S3; bảng DynamoDB có partition key, sort key và local secondary index; 3 hàm Lambda ghi, liệt kê, xóa dữ liệu; REST API với Lambda proxy integration; bật CORS; thử API bằng Postman rồi bằng front-end <br> - Làm bài lab triển khai bằng AWS SAM: <br> &emsp;+ template.yaml viết gọn, khi deploy SAM chuyển thành CloudFormation <br> &emsp;+ sam build, sam validate, sam deploy; khai báo S3, DynamoDB, Lambda, API Gateway bằng mã <br> &emsp;+ Hàm resize ảnh chạy theo sự kiện s3:ObjectCreated; Python trên máy phải cùng phiên bản với runtime khi sam build <br> - Làm bài lab SQS và SNS: hàng đợi Standard nhận đơn hàng, topic SNS gửi email cho admin, các hàm Lambda xử lý và quản lý đơn <br> - Làm bài lab giám sát ứng dụng serverless: đọc log CloudWatch để debug Lambda, metric có sẵn (số lần chạy, thời gian, lỗi, throttle), tạo custom metric, alarm gửi SNS, bật X-Ray để xem thời gian từng đoạn <br> - Ghi chú những phần dùng được cho dự án | 16/11/2026 | 20/11/2026 | <https://000079.awsfcaj.com/> <br> <https://000080.awsfcaj.com/> <br> <https://000083.awsfcaj.com/> <br> <https://000085.awsfcaj.com/> |

### Kết quả đạt được tuần 9:
- Nắm luồng đầy đủ của một web app serverless: trình duyệt → API Gateway → Lambda → DynamoDB, ảnh trên S3.
- Biết viết hạ tầng bằng SAM để dựng và xóa cả hệ thống bằng lệnh.
- Biết dùng hàng đợi SQS để tách việc xử lý khỏi request và SNS để gửi thông báo.
- Có ghi chú cho phần kiến trúc dự án (S3 → SQS → Lambda, CloudWatch alarm, SAM).
