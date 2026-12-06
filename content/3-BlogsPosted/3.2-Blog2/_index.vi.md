---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# NGƯỜI DÙNG TẢI ẢNH LÊN DỒN DẬP, MỖI ẢNH PHẢI XỬ LÝ NẶNG? TẢI THẲNG LÊN S3 BẰNG PRESIGNED POST, XỬ LÝ NỀN QUA SQS VÀ LAMBDA, VÀ 6 THÔNG SỐ DỄ CẤU HÌNH SAI

Nhiều ứng dụng cho người dùng tải ảnh hoặc tài liệu lên rồi mới xử lý: nén, tạo thumbnail, quét nội dung, gọi một API AI tính tiền theo lượt gọi. Có ba cách làm quen thuộc mà dễ hỏng: cho file đi qua API hoặc Lambda, xử lý luôn trong lúc người dùng chờ, và để mọi thứ chạy song song không giới hạn.

Bài này tổng hợp từ tài liệu chính thức của AWS mô hình "tải thẳng lên S3, S3 báo vào SQS, Lambda xử lý" cùng 6 thông số dễ cấu hình sai. Các con số ví dụ là cấu hình mình dùng trong workshop FCAJ trên Region Sydney (ap-southeast-2). Hai mốc thời gian 12 và 18 phút ở Quyết định 3 là mình tính từ cấu hình, chưa đo.

![Sơ đồ tải ảnh thẳng lên S3, qua SQS tới Lambda, kèm 6 thông số cấu hình](/images/3-BlogsPosted/blog2-pipeline.png)

## [1] LUỒNG XỬ LÝ (số khớp với sơ đồ ở ảnh)

1. Trình duyệt xin backend (API Gateway và Lambda) một presigned POST, kèm token đăng nhập. Backend tạo phiên và trả URL cùng các trường biểu mẫu.
2. Trình duyệt tải thẳng file lên S3. File không đi qua API hay Lambda.
3. S3 gửi sự kiện ObjectCreated (lọc theo prefix) vào hàng đợi SQS.
4. Lambda worker nhận tin từ SQS qua event source mapping, với batch size và số bản chạy song song đã giới hạn.
5. Worker đọc file từ S3, gọi dịch vụ xử lý (ví dụ một API AI tính tiền theo lượt gọi) và ghi kết quả vào DynamoDB.
6. Trình duyệt hỏi backend để lấy kết quả.
7. Tin lỗi quá số lần nhận tối đa thì sang dead-letter queue (DLQ); alarm CloudWatch gửi email qua SNS.

## [2] 6 THÔNG SỐ

### Quyết định 1: tải thẳng lên S3 bằng presigned POST

Cho file đi qua Lambda là không ổn: một lần gọi Lambda đồng bộ chỉ nhận tối đa 6 MB, trong khi ảnh 5 MB mã hoá base64 đã thành khoảng 7 MB. Với presigned POST, trình duyệt gửi thẳng cho S3 và bạn gắn điều kiện vào policy:

- Dải dung lượng, ví dụ từ 1 byte đến 5 MB (content-length-range).
- Loại nội dung (JPEG hoặc PNG).
- Một key duy nhất, hiệu lực ngắn (ví dụ 300 giây).
- Key theo dạng uploads/{userId}/{sessionId}/{fileId}.jpg, với userId lấy từ token đã xác thực, để worker đối chiếu được chủ phiên.

Điều kiện content-length-range là lý do nên chọn POST. Hàm generate_presigned_post của boto3 nhận danh sách Conditions, trong đó có dạng ["content-length-range", min, max].

### Quyết định 2: S3 → SQS → Lambda, không phải S3 → Lambda

Hàng đợi cho sẵn 3 thứ: bộ đệm khi nhiều file đến cùng lúc; thử lại có đếm số lần, kèm DLQ; và một nút giới hạn số worker chạy song song (MaximumConcurrency của event source mapping).

Nối S3 với SQS có hai chỗ vướng:

- Khi lưu cấu hình thông báo, S3 gửi một tin thử (s3:TestEvent) vào hàng đợi. Worker phải bỏ qua tin này, nếu không nó bị coi là file lỗi, thử lại nhiều lần rồi nằm trong DLQ.
- Queue policy nên chỉ cho đúng bucket của bạn gửi tin (điều kiện aws:SourceArn và aws:SourceAccount). Mình từng tạo thông báo S3 → SQS trên console và gặp "unknown error"; cùng cấu hình đó chạy được bằng AWS CLI nên mình đưa vào template IaC.

### Quyết định 3: visibility timeout bằng 6 lần timeout của hàm

Ví dụ hàm có timeout 60 giây thì hàng đợi đặt visibility timeout 360 giây. Tài liệu Lambda khuyên đặt visibility timeout gấp ít nhất 6 lần timeout của hàm, và timeout hàm không được lớn hơn visibility timeout. Nếu ngắn hơn, tin hiện lại khi hàm còn đang xử lý và file bị xử lý hai lần.

Cái giá của con số lớn: tin lỗi mỗi lần chỉ quay lại hàng đợi sau 360 giây. Nếu tin được nhận tối đa n lần, một file hỏng nằm trong hệ thống khoảng (n − 1) × 360 giây trước khi bạn ghi trạng thái lỗi, và khoảng n × 360 giây trước khi sang DLQ. Với n = 3 là khoảng 12 và 18 phút; với n = 5 (mức tài liệu khuyên, xem Quyết định 5) là khoảng 24 và 30 phút.

### Quyết định 4: batch size và MaximumConcurrency

Nếu mỗi file xử lý nặng, dùng batch size 1 để một file lỗi không kéo theo file khác.

MaximumConcurrency giới hạn số bản hàm mà một hàng đợi được gọi cùng lúc. Giá trị cho phép từ 2 đến 1.000 và không tính thêm tiền. Đặt mức thấp là cách đặt trần cho cả tải lẫn tiền: khi ai đó tải dồn dập, tốc độ gọi API xử lý (và tốc độ tiêu tiền nếu API tính theo lượt) không vượt trần đó. Hai lưu ý trong tài liệu: đừng đặt MaximumConcurrency cao hơn reserved concurrency của hàm, nếu không Lambda có thể throttle tin của bạn; và nếu đặt reserved concurrency thì nên tối thiểu 5 để giảm nguy cơ throttle.

### Quyết định 5: đường lỗi

- maxReceiveCount cùng DLQ. Tài liệu Lambda khuyên đặt ít nhất 5, để Lambda có vài lần thử trước khi chuyển tin sang DLQ. Trong workshop của mình, mình dùng 3; nếu hàm của bạn có thể bị throttle thì nên theo khuyến nghị 5. Cho worker biết con số đó (ví dụ qua biến môi trường MAX_RECEIVES) để ở lần nhận cuối nó ghi trạng thái lỗi vào DynamoDB rồi mới ném lỗi. Nhờ vậy giao diện không treo ở "đang xử lý" mãi.
- DLQ giữ lâu hơn hàng đợi nguồn (ví dụ 14 ngày so với 1 ngày). Với hàng đợi Standard, hạn lưu tính từ lúc tin được gửi lần đầu và không được tính lại khi sang DLQ; tài liệu khuyên đặt hạn của DLQ dài hơn hàng đợi nguồn.
- Bật ReportBatchItemFailures: hàm trả về danh sách itemIdentifier của những tin lỗi để tin thành công không bị xử lý lại. Với batch size 1 thì chưa khác gì, nhưng sau này tăng batch là đã sẵn. Khi cả lô lỗi, vẫn ném exception để chỉ số Errors của Lambda tăng và alarm kêu.
- Đặt alarm cho "DLQ có tin" và "hàm lỗi".

### Quyết định 6: chịu được xử lý trùng

Cả S3 lẫn SQS Standard chỉ hứa giao tin ít nhất một lần, nên một file có thể bị xử lý hai lần.

- Ghi kết quả bằng PutItem có điều kiện: chỉ ghi khi chưa có bản ghi, hoặc bản cũ là lỗi, hoặc bản cũ đã hết hạn. Hai lượt trùng không đè kết quả của nhau.
- Đặt tên file đầu ra theo hash nội dung, để hai lượt chạy song song không ghi đè lên nhau.
- Cache kết quả của API tính tiền theo hash của dữ liệu gửi đi, kèm TTL. DynamoDB xoá item hết hạn trễ (theo tài liệu, thường trong vài ngày), nên code đọc phải coi item có ttl nhỏ hơn hoặc bằng thời điểm hiện tại là không còn.

## [3] CÁCH KIỂM TRA MÌNH KHUYÊN

- Tải cùng một file hai lần và xem có ghi trùng hay gọi API tính tiền hai lần không.
- Cố ý làm worker lỗi để xem tin đi qua các lần nhận, trạng thái lỗi, DLQ và email cảnh báo.
- Thử tải file vượt giới hạn dung lượng hoặc sai loại để chắc rằng S3 từ chối.
- Đo thời gian xử lý thật của từng file rồi chỉnh lại timeout của hàm; đừng giữ mãi con số "đoán dư rộng".

Các bạn đang đặt visibility timeout và MaximumConcurrency cho hàng đợi của mình bao nhiêu, và dựa vào đâu? Mình muốn nghe thêm để chỉnh lại.

## [4] TÀI LIỆU THAM KHẢO

- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (payload 6 MB): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (test message, at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonSQS #AWSLambda #AmazonS3 #Serverless #EventDriven