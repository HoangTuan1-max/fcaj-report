---
title: "Các bài blogs đã đăng"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này liệt kê và giới thiệu 3 bài blog em viết để chia sẻ trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - Mở cổng rồi mà vẫn không vào được EC2? Security Group và Network ACL khác nhau ở đâu, và cách tìm lớp nào đang chặn](3.1-blog1/)
Bài hướng dẫn giải quyết một vấn đề thực tế: mở cổng trong Security Group rồi mà vẫn không vào được instance. Security Group (stateful, chỉ có luật allow) khác Network ACL (stateless, có allow và deny, xét theo số thứ tự) thế nào, ba bẫy hay gặp (cổng tạm ở chiều về, thứ tự số luật, thiếu route hoặc public IP) và cách tìm lớp đang chặn bằng Reachability Analyzer và VPC Flow Logs.

### [Blog 2 - Tải 9 ảnh lên cùng lúc mà mỗi ảnh xử lý mất vài giây: chia việc bằng S3, SQS và Lambda, và 6 chỗ dễ cấu hình sai](3.2-blog2/)
Bài hướng dẫn giải quyết một vấn đề thực tế: tải file thẳng lên S3 bằng presigned POST, xử lý nền bằng SQS và Lambda, và 6 chỗ dễ cấu hình sai (giới hạn dung lượng, thông báo S3 sang SQS, visibility timeout, MaximumConcurrency, DLQ, xử lý trùng).

### [Blog 3 - ID token hay access token? API Gateway có tự phân biệt hai loại token của Cognito không?](3.3-blog3/)
Bài hướng dẫn giải quyết một vấn đề thực tế: Cognito trả ID token và access token, JWT authorizer của HTTP API kiểm những gì và có tự phân biệt hai loại token không, cùng 3 cách để API chỉ chấp nhận access token (scope trên route, kiểm token_use trong code) và cách tự thử.
