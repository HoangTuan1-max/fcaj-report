---
title: "Các bài blogs đã đăng"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong thời gian thực tập, em đã viết 3 bài blog để chia sẻ trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1](3.1-blog1/)
&emsp;**Tiêu đề:** 1 ẢNH TỐN 0,0024 USD CHO API AI TÍNH THEO LƯỢT GỌI: 5 CÁCH GIỮ HÓA ĐƠN SERVERLESS NHỎ VÀ CÁI BẪY CỦA AWS BUDGETS KHI TÀI KHOẢN CÓ CREDIT

&emsp;**Loại bài:** Chiến lược tối ưu chi phí trên AWS

&emsp;**Tóm tắt:** Chi phí của một API AI tính theo lượt gọi (ví dụ Rekognition): 10.000 ảnh tốn bao nhiêu, 5 cách giữ hóa đơn nhỏ (cache, không gửi lại bản sửa, đặt trần tốc độ, dữ liệu tự hết hạn, không tài nguyên chạy 24/7) và bẫy của AWS Budgets khi tài khoản có credit.

### [Blog 2](3.2-blog2/)
&emsp;**Tiêu đề:** NGƯỜI DÙNG TẢI ẢNH LÊN DỒN DẬP, MỖI ẢNH PHẢI XỬ LÝ NẶNG? TẢI THẲNG LÊN S3 BẰNG PRESIGNED POST, XỬ LÝ NỀN QUA SQS VÀ LAMBDA, VÀ 6 THÔNG SỐ DỄ CẤU HÌNH SAI

&emsp;**Loại bài:** Hướng dẫn giải quyết một vấn đề thực tế

&emsp;**Tóm tắt:** Tải file thẳng lên S3 bằng presigned POST, xử lý nền bằng SQS và Lambda: 6 thông số dễ cấu hình sai (giới hạn dung lượng, visibility timeout, MaximumConcurrency, DLQ, xử lý trùng).

### [Blog 3](3.3-blog3/)
&emsp;**Tiêu đề:** API GATEWAY CÓ PHÂN BIỆT ID TOKEN VÀ ACCESS TOKEN CỦA COGNITO KHÔNG? JWT AUTHORIZER CỦA HTTP API KIỂM GÌ VÀ AI CHẶN LOẠI TOKEN SAI

&emsp;**Loại bài:** Hướng dẫn giải quyết một vấn đề thực tế

&emsp;**Tóm tắt:** Cognito trả ID token và access token; JWT authorizer của HTTP API kiểm gì, có phân biệt hai loại token không, và 3 cách để API chỉ chấp nhận access token (scope trên route, kiểm token_use trong code).

