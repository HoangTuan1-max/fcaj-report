---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:
- Đọc tài liệu về giám sát bằng Amazon CloudWatch và đăng nhập bằng Amazon Cognito cho kiến trúc serverless của dự án.
- Tự học các dịch vụ cho kiến trúc serverless của dự án: Lambda, DynamoDB, CloudFront với S3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | - Serverless và AWS Lambda: <br> &emsp;+ Serverless: AWS lo hạ tầng, không vá hệ điều hành, không lo mở rộng; trả tiền theo lượt chạy <br> &emsp;+ Hàm Lambda tự chạy khi có ảnh mới tải lên S3, thu nhỏ ảnh và ghi sang bucket khác <br> &emsp;+ Gán quyền cho Lambda bằng IAM policy (GetObject, PutObject, DeleteObject) trên đúng bucket <br> &emsp;+ Lambda Python dùng boto3 ghi dữ liệu vào bảng DynamoDB <br> - Amazon DynamoDB: bảng, item, attribute; partition key và khóa ghép có sort key; secondary index; đọc eventually consistent và strongly consistent; chế độ on-demand và provisioned; query nhanh và rẻ hơn scan <br> - Amazon CloudFront với S3: bucket để private, bật Allow private S3 bucket access to CloudFront (Origin Access Control), đặt Default root object là index.html; trong bài, thời gian tải giảm từ 133 ms xuống 10 ms nhờ cache ở edge <br> - Đọc bài lab giám sát với Amazon CloudWatch trên trang The First Cloud Journey: metric (namespace, dimension), log group và log stream, Logs Insights, metric filter đếm dòng lỗi, alarm gửi email qua SNS, dashboard <br> - Đọc bài lab đăng nhập với Amazon Cognito: user pool, app client, các hàm Register, Confirm, Login gọi Cognito để đăng ký, xác nhận email và nhận JWT | 11/11/2026 | 16/11/2026 | <https://000078.awsfcaj.com/> <br> <https://000060.awsfcaj.com/> <br> <https://000094.awsfcaj.com/> <br> <https://000008.awsfcaj.com/> <br> <https://000081.awsfcaj.com/> |

### Kết quả đạt được tuần 8:
- Hiểu mô hình serverless hướng sự kiện: S3 phát sự kiện, Lambda xử lý, DynamoDB lưu kết quả.
- Biết thiết kế bảng DynamoDB theo khóa và chọn on-demand cho tải nhỏ, thất thường.
- Biết cách phục vụ web tĩnh qua CloudFront mà vẫn giữ bucket S3 private.
- Hiểu cách log, metric, alarm và email cảnh báo phối hợp với nhau; biết Cognito trả JWT để bảo vệ API.
- Thấy được các dịch vụ đã đọc ghép được thành kiến trúc cho dự án kiểm tra ảnh.
