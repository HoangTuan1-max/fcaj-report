---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tải 9 ảnh lên cùng lúc mà mỗi ảnh xử lý mất vài giây: chia việc bằng S3, SQS và Lambda, và 6 chỗ dễ cấu hình sai

*Bài đăng trên nhóm AWS Study Group VN:* https://www.facebook.com/groups/awsstudygroupfcj/posts/2365704274194531/

Hình dung người dùng chọn 9 ảnh và bấm tải lên một lúc, mỗi ảnh cần gọi hai API và mất vài giây. Nếu API nhận ảnh rồi làm luôn trong cùng một request thì trình duyệt phải đứng chờ, một ảnh lỗi kéo cả lô lỗi theo, và nhiều người bấm cùng lúc thì số lệnh gọi (cũng là tiền) tăng theo.

Cách chia việc hay gặp: ảnh đi thẳng lên S3, S3 báo vào hàng đợi SQS, rồi Lambda lấy từng tin ra xử lý. Bài này mình tổng hợp từ tài liệu AWS 6 chỗ dễ cấu hình sai khi dựng chuỗi đó. Các con số là cấu hình ví dụ ở Region Sydney (ap-southeast-2); hai mốc 12 và 18 phút ở chỗ 3 là mình tính từ cấu hình ví dụ, chưa đo.

![Sơ đồ tải ảnh thẳng lên S3, qua SQS tới Lambda, kèm 6 chỗ dễ cấu hình sai](/images/3-BlogsPosted/blog2-pipeline.png)

**Luồng đi (số khớp với sơ đồ ở ảnh)**

1. Trình duyệt xin backend một presigned POST, kèm token đăng nhập.
2. Trình duyệt tải ảnh thẳng lên S3, không qua API hay Lambda.
3. S3 gửi sự kiện ObjectCreated (lọc theo prefix) vào SQS.
4. Lambda lấy tin từ SQS, mỗi lần một tin, giới hạn số bản chạy cùng lúc.
5. Lambda đọc ảnh, gọi dịch vụ xử lý và ghi kết quả vào DynamoDB.
6. Trình duyệt hỏi backend để lấy kết quả.
7. Tin nào lỗi quá số lần cho phép thì sang dead-letter queue (DLQ), alarm CloudWatch gửi email qua SNS.

**Chỗ 1: ảnh đi thẳng lên S3, không qua Lambda**

Một lần gọi Lambda đồng bộ chỉ nhận tối đa 6 MB, trong khi ảnh 5 MB mã hóa base64 đã thành khoảng 7 MB. Dùng presigned POST thì trình duyệt gửi thẳng cho S3 và bạn gắn điều kiện vào policy: dung lượng từ 1 byte đến 5 MB (content-length-range), đúng loại nội dung, một key duy nhất, hiệu lực vài phút. Hàm generate_presigned_post của boto3 nhận danh sách Conditions có dạng ["content-length-range", min, max]. Nên đưa userId lấy từ token đã xác thực vào key (uploads/{userId}/...) để worker đối chiếu được chủ ảnh.

**Chỗ 2: vì sao có SQS ở giữa**

Hàng đợi có sẵn ba thứ: bộ đệm khi nhiều ảnh đến cùng lúc, thử lại có đếm số lần kèm DLQ, và một nút giới hạn số worker chạy song song (MaximumConcurrency). Nối S3 với SQS thì cần để ý một chỗ: khi lưu cấu hình thông báo, S3 gửi một tin thử (s3:TestEvent) vào hàng đợi. Worker phải bỏ qua tin này, nếu không nó bị coi là ảnh lỗi, thử lại nhiều lần rồi nằm trong DLQ. Queue policy chỉ nên cho đúng bucket của bạn gửi tin (điều kiện aws:SourceArn và aws:SourceAccount).

**Chỗ 3: visibility timeout gấp 6 lần timeout của hàm**

Hình dung nhà hàng giữ bàn 15 phút: khách không tới thì bàn được nhường cho người khác. Visibility timeout cũng vậy. Khi worker lấy một tin, SQS giấu tin đó đi trong khoảng thời gian này. Nếu worker chưa xử lý xong mà hết giờ thì tin hiện lại và worker khác lấy mất, thế là ảnh bị xử lý hai lần.

Ví dụ hàm có timeout 60 giây thì đặt visibility timeout 360 giây. Tài liệu Lambda khuyên đặt gấp ít nhất 6 lần timeout của hàm (cộng thêm MaximumBatchingWindowInSeconds nếu bạn dùng cửa sổ gom batch), và timeout hàm không được lớn hơn visibility timeout.

Cái giá của con số lớn: tin lỗi mỗi lần chỉ quay lại hàng đợi sau 360 giây. Nếu tin được nhận tối đa n lần, một ảnh hỏng nằm trong hệ thống khoảng (n − 1) × 360 giây trước khi bạn ghi trạng thái lỗi, và khoảng n × 360 giây trước khi sang DLQ. Với n = 3 là khoảng 12 và 18 phút; với n = 5 (mức tài liệu khuyên, xem chỗ 5) là khoảng 24 và 30 phút.

**Chỗ 4: batch size và MaximumConcurrency**

Mỗi ảnh xử lý nặng thì để batch size 1: một ảnh lỗi không kéo ảnh khác. MaximumConcurrency giới hạn số bản hàm mà một hàng đợi được gọi cùng lúc, cho phép từ 2 đến 1.000 và không tính thêm tiền; đặt thấp thì tốc độ gọi API xử lý (và tốc độ tiêu tiền) có trần. Tài liệu lưu ý: đừng đặt MaximumConcurrency cao hơn reserved concurrency của hàm, và khi đã đặt MaximumConcurrency thì reserved concurrency phải lớn hơn hoặc bằng tổng MaximumConcurrency của mọi nguồn SQS trên hàm, nếu không Lambda có thể throttle tin của bạn.

**Chỗ 5: khi có lỗi**

Tài liệu Lambda khuyên đặt maxReceiveCount ít nhất 5, để Lambda có vài lần thử trước khi chuyển tin sang DLQ. Worker có thể đọc thuộc tính ApproximateReceiveCount để biết đây là lần nhận cuối và ghi trạng thái lỗi trước khi ném lỗi, nhờ vậy giao diện không treo ở "đang xử lý" mãi.

DLQ nên giữ lâu hơn hàng đợi nguồn: với hàng đợi Standard, hạn lưu tính từ lúc tin được gửi lần đầu và không được tính lại khi sang DLQ. Nếu sau này tăng batch size lên hơn 1, bật thêm ReportBatchItemFailures để hàm trả về itemIdentifier của những tin lỗi và tin thành công không bị xử lý lại. Tài liệu khuyên lỗi một phần thì trả về batchItemFailures thay vì ném exception, vì exception làm cả lô bị coi là thất bại. Khi cả lô lỗi (với batch size 1 thì luôn như vậy) hãy ném exception để chỉ số Errors của Lambda tăng và alarm kêu.

**Chỗ 6: chạy hai lần vẫn phải đúng**

Cả S3 lẫn SQS Standard chỉ hứa giao tin ít nhất một lần, nên một ảnh có thể bị xử lý hai lần. Ba cách giữ cho kết quả vẫn đúng:

- Ghi kết quả bằng PutItem có điều kiện: chỉ ghi khi chưa có bản ghi, hoặc bản cũ là lỗi, hoặc bản cũ đã hết hạn.
- Đặt tên file đầu ra theo hash của chính nội dung file, nên hai lượt chạy song song không ghi đè mất kết quả của nhau.
- Cache kết quả của API tính tiền theo hash của dữ liệu gửi đi, kèm TTL. DynamoDB xóa item hết hạn trễ (theo tài liệu, thường trong vài ngày), nên code đọc coi item có ttl nhỏ hơn hoặc bằng hiện tại là không còn.

**Cách kiểm tra nên thử**

Tải cùng một ảnh hai lần để chắc rằng lần hai không gọi API. Gửi vào hàng đợi một tin cố ý hỏng để xem tin đi qua các lần nhận, trạng thái lỗi, DLQ và email cảnh báo. Tải một file vượt dung lượng hoặc sai loại để chắc rằng S3 từ chối. Bài này không có số đo khi nhiều người dùng cùng lúc, bạn nào chỉnh các thông số này rồi thì góp ý giúp mình nhé.

**Tài liệu tham khảo:**

- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (payload 6 MB): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- Amazon S3 event types and destinations (s3:TestEvent): https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html
- Granting permissions to publish event notifications to a destination (queue policy): https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- DynamoDB condition expressions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html

#AWS #AWSStudyGroup #FCAJ #AmazonSQS #AWSLambda #AmazonS3 #Serverless