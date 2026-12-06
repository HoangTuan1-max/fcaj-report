---
title: "Các bài blogs đã đăng"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này liệt kê và giới thiệu 3 bài blog em viết để chia sẻ trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - Serverless rẻ đến đâu? Mỗi ảnh gọi Rekognition tốn 0,0024 USD, và cái bẫy của AWS Budgets khi tài khoản có credit](3.1-blog1/)
Bài về tối ưu chi phí trên AWS: với một API AI tính theo lượt gọi (ví dụ Rekognition), 10.000 ảnh mỗi tháng tốn bao nhiêu, 5 cách giữ hóa đơn nhỏ (cache theo hash, không gửi lại bản sửa, đặt trần tốc độ, dữ liệu và log tự hết hạn, không để tài nguyên chạy 24/7) và cái bẫy của AWS Budgets khi tài khoản có credit.

### [Blog 2 - Tải 9 ảnh lên cùng lúc mà mỗi ảnh xử lý mất vài giây: mình chia việc bằng S3, SQS và Lambda, và 6 chỗ dễ cấu hình sai](3.2-blog2/)
Bài hướng dẫn giải quyết một vấn đề thực tế: tải file thẳng lên S3 bằng presigned POST, xử lý nền bằng SQS và Lambda, và 6 chỗ dễ cấu hình sai (giới hạn dung lượng, thông báo S3 sang SQS, visibility timeout, MaximumConcurrency, DLQ, xử lý trùng).

### [Blog 3 - ID token hay access token? Cái 401 trong test của mình do API Gateway trả hay do code của mình trả?](3.3-blog3/)
Bài hướng dẫn giải quyết một vấn đề thực tế: Cognito trả ID token và access token, JWT authorizer của HTTP API kiểm những gì và có tự phân biệt hai loại token không, cùng 3 cách để API chỉ chấp nhận access token (scope trên route, kiểm token_use trong code) và cách tự thử.
