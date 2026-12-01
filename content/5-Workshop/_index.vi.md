---
title: "Workshop"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Seller Photo QC

Seller Photo QC là web app serverless trên AWS, kiểm tra ảnh sản phẩm theo quy định đăng bán của Shopee, sửa các lỗi cơ học (tỉ lệ, kích thước sản phẩm, GPS) rồi kiểm lại bản sửa.

**Demo trực tiếp:** <https://d3fe1ykemmnhkq.cloudfront.net/> (cần đăng nhập; người dùng mới có thể tạo tài khoản miễn phí ở trang đăng nhập).

**Mã nguồn:** <https://github.com/HoangTuan1-max/seller-photo-qc> (gói đang chạy, kèm bộ kiểm thử và hướng dẫn vận hành).

[Video demo](https://youtu.be/C3fE2VKItGI)

### 1. Điều kiện tiên quyết
- Một tài khoản AWS gói Free; tài khoản này chỉ dùng được Region Sydney (ap-southeast-2).
- AWS CloudShell ở Sydney (đã có sẵn AWS SAM CLI và Python 3.13).
- Một địa chỉ email để nhận cảnh báo CloudWatch qua SNS.
- Git để lấy mã nguồn công khai. Commit `fd7eccae` chứa gói 6m, bản đang chạy trên web demo.

### 2. Kiến trúc và luồng dữ liệu
![Kiến trúc Seller Photo QC](/images/architecture.png)

Dịch vụ: CloudFront và S3 (web), Cognito, API Gateway (HTTP API), ba hàm Lambda, S3 (ảnh), SQS cùng hàng đợi lỗi, DynamoDB, Rekognition, CloudWatch với SNS, lịch sử sự kiện CloudTrail, IAM, Budgets, và AWS SAM với CloudFormation để triển khai.

1. Người bán mở web app qua CloudFront và đăng nhập bằng Cognito (authorization code + PKCE).
2. Web app gọi `POST /sessions`; `create_session` lưu phiên vào DynamoDB và trả một presigned POST cho mỗi ảnh.
3. Trình duyệt tải từng ảnh thẳng lên S3 `uploads/` (JPEG hoặc PNG, tối đa 5 MB, link có hiệu lực 5 phút).
4. S3 gửi sự kiện vào SQS; SQS gọi `check_image` (mỗi lần một tin, tối đa 2 bản chạy song song; sau 3 lần nhận thất bại, tin chuyển vào hàng đợi lỗi).
5. Worker đọc ảnh và lấy kết quả Rekognition từ bộ nhớ đệm hoặc gọi dịch vụ khi cần. Worker kiểm từng ảnh, tạo bản sửa khi có phương án phù hợp và lưu kết quả vào DynamoDB. API kiểm ảnh trùng khi cả lô đã xử lý xong.
6. Web app gọi `GET /sessions/{id}` và hiện bảng Đạt / Cảnh báo / Lỗi; `get_session` cũng ký link tải có hiệu lực 5 phút. Người bán đổi tên lô, đổi tên hoặc xóa ảnh bằng `PATCH` và `DELETE`.
7. Log, metric và bốn alarm của CloudWatch báo vấn đề qua email bằng SNS; AWS Budgets cảnh báo khi chi phí vượt ngưỡng.

### 3. Các bước triển khai
1. Mở AWS CloudShell ở Sydney.
2. Lấy mã nguồn, chọn đúng bản workshop rồi chạy script triển khai:

```bash
git clone https://github.com/HoangTuan1-max/seller-photo-qc.git && cd seller-photo-qc && git checkout --detach fd7eccae && bash tools/run-sydney.sh
```

3. Nhập email nhận cảnh báo khi script hỏi và xác nhận triển khai. Script cập nhật stack `spqc`, đăng các tệp web, in `WebUrl` và `UserPoolId`, rồi chạy bài kiểm tra nhanh với một tài khoản Cognito tạm.
4. Triển khai xong khi script in dòng `PASS xử lý ảnh`.
5. Mở thư xác nhận từ SNS (`spqc-alerts`) và bấm Confirm subscription.
6. Mở `WebUrl`, chọn **Tạo tài khoản miễn phí**, nhập mã xác minh email rồi đăng nhập.

### 4. Kiểm thử và đo lường
- Tạo một lô có ảnh sai tỉ lệ (ví dụ `tools/sample.jpg`, 900×400). Kết quả hiện quy tắc bị vi phạm và nguồn quy định; **Xem ảnh đã sửa** mở khung so sánh trước và sau cùng nút tải.
- Mở dashboard CloudWatch `spqc-ap-southeast-2`: trạng thái alarm, số ảnh đã xử lý, tỉ lệ Đạt / Cảnh báo / Lỗi, thời gian chạy, hàng đợi và bộ đệm.
- Kiểm cấu hình giám sát và email cảnh báo từ CloudShell: `python3 tools/smoke-sydney.py monitor inspect spqc` và `python3 tools/smoke-sydney.py monitor test-email spqc`.
- Thử đường thử lại: `python3 tools/smoke-sydney.py monitor test-retry spqc` gửi một tin tổng hợp; log cho thấy lượt nhận 1, 2, 3 rồi tin vào hàng đợi lỗi.

### 5. Dọn dẹp tài nguyên
Sau khi demo, làm rỗng hai bucket và xóa stack, rồi xóa bucket đóng gói và các phiên bản Lambda layer cũ nếu không còn cần.

```bash
# Read the bucket names from the stack outputs, empty both buckets, then delete the stack
out() { aws cloudformation describe-stacks --stack-name spqc --region ap-southeast-2 --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text; }
aws s3 rm "s3://$(out WebBucketName)" --recursive
aws s3 rm "s3://$(out ImagesBucketName)" --recursive
sam delete --stack-name spqc --region ap-southeast-2
```

### 6. Sự cố gặp phải và bài học
- Amazon Bedrock báo lỗi giới hạn (quota 0) trong tài khoản này, nên việc đọc chữ và kiểm duyệt dùng Amazon Rekognition.
- Tài khoản chỉ dùng được Region Sydney (các Region khác bị chặn bằng chính sách dịch vụ), nên toàn bộ thiết kế chạy ở ap-southeast-2.
- Cấu hình sự kiện S3 gửi vào SQS báo lỗi không rõ trên console; cùng cấu hình đó chạy được bằng AWS CLI và nay nằm trong template SAM.
- Quy tắc đo độ nét ban đầu báo nhầm áo trắng nét là mờ; ngưỡng được hiệu chỉnh bằng 9 ảnh thật.
