---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:
- Có lại tài khoản AWS để tiếp tục thực hành.
- Tự học các dịch vụ cho kiến trúc serverless của dự án: Lambda, DynamoDB, CloudFront với S3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Mất tài khoản AWS do bị hệ thống AI của Amazon quét và khóa <br> &emsp;+ Lấy lại tài khoản cũ phải làm việc lâu hơn tạo tài khoản mới, nên quyết định tạo tài khoản AWS mới | 03/11/2026 | 03/11/2026 | – |
| CN | - Tạo lại tài khoản AWS mới | 08/11/2026 | 08/11/2026 | <https://000001.awsfcaj.com/> |
| 4 | - Serverless và AWS Lambda: <br> &emsp;+ Serverless: AWS lo hạ tầng, không vá hệ điều hành, không lo mở rộng; trả tiền theo lượt chạy <br> &emsp;+ Hàm Lambda tự chạy khi có ảnh mới tải lên S3, thu nhỏ ảnh và ghi sang bucket khác <br> &emsp;+ Gán quyền cho Lambda bằng IAM policy (GetObject, PutObject, DeleteObject) trên đúng bucket <br> &emsp;+ Lambda Python dùng boto3 ghi dữ liệu vào bảng DynamoDB <br> - Amazon DynamoDB: bảng, item, attribute; partition key và khóa ghép có sort key; secondary index; đọc eventually consistent và strongly consistent; chế độ on-demand và provisioned; query nhanh và rẻ hơn scan <br> - Amazon CloudFront với S3: bucket để private, bật Allow private S3 bucket access to CloudFront (Origin Access Control), đặt Default root object là index.html; trong bài, thời gian tải giảm từ 133 ms xuống 10 ms nhờ cache ở edge | 11/11/2026 | 16/11/2026 | <https://000078.awsfcaj.com/> <br> <https://000060.awsfcaj.com/> <br> <https://000094.awsfcaj.com/> |

### Kết quả đạt được tuần 7:
- Có tài khoản AWS mới để tiếp tục thực hành.
- Hiểu mô hình serverless hướng sự kiện: S3 phát sự kiện, Lambda xử lý, DynamoDB lưu kết quả.
- Biết thiết kế bảng DynamoDB theo khóa và chọn on-demand cho tải nhỏ, thất thường.
- Biết cách phục vụ web tĩnh qua CloudFront mà vẫn giữ bucket S3 private.
