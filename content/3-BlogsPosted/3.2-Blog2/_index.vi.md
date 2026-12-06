---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Tải 9 ảnh lên cùng lúc mà mỗi ảnh xử lý mất vài giây: mình chia việc bằng S3, SQS và Lambda, và 6 chỗ dễ cấu hình sai

Hình dung người dùng chọn 9 ảnh và bấm tải lên một lúc. Mỗi ảnh cần gọi hai API và mất vài giây xử lý. Nếu API nhận ảnh rồi làm luôn trong cùng một request thì trình duyệt phải đứng chờ, một ảnh lỗi kéo cả lô lỗi theo, và nhiều người bấm cùng lúc thì số lệnh gọi (cũng là tiền) tăng theo.

Trong workshop FCAJ, mình chia việc thành ba bước: ảnh đi thẳng lên S3, S3 báo vào hàng đợi SQS, rồi Lambda lấy từng tin ra xử lý. Bài này đi qua 6 chỗ mình phải tự chọn khi dựng nó, kèm lý do theo tài liệu AWS. Các con số là cấu hình mình dùng ở Region Sydney (ap-southeast-2). Hai mốc 12 và 18 phút ở chỗ 3 là mình tính từ cấu hình, chưa đo.

![Sơ đồ tải ảnh thẳng lên S3, qua SQS tới Lambda, kèm 6 chỗ dễ cấu hình sai](/images/3-BlogsPosted/blog2-pipeline.png)

**Luồng đi (số khớp với sơ đồ ở ảnh)**

1. Trình duyệt xin backend một presigned POST, kèm token đăng nhập.
2. Trình duyệt tải ảnh thẳng lên S3, không qua API hay Lambda.
3. S3 gửi sự kiện ObjectCreated (lọc theo prefix) vào SQS.
4. Lambda worker lấy tin từ SQS, mỗi lần một tin, tối đa 2 bản chạy cùng lúc.
5. Worker đọc ảnh, gọi dịch vụ xử lý (ở workshop là Rekognition) và ghi kết quả vào DynamoDB.
6. Trình duyệt hỏi backend để lấy kết quả.
7. Tin nào lỗi quá số lần cho phép thì sang dead-letter queue (DLQ), alarm CloudWatch gửi email qua SNS.

**Chỗ 1: ảnh đi thẳng lên S3, không qua Lambda**

Cho ảnh đi qua Lambda nghe thì gọn, nhưng một lần gọi Lambda đồng bộ chỉ nhận tối đa 6 MB, trong khi ảnh 5 MB mã hóa base64 đã thành khoảng 7 MB. Nên mình dùng presigned POST: trình duyệt gửi thẳng cho S3 và mình gắn điều kiện vào policy. Dung lượng từ 1 byte đến 5 MB (content-length-range), đúng loại nội dung (JPEG hoặc PNG), một key duy nhất, hiệu lực 300 giây.

Key có dạng uploads/{userId}/{sessionId}/{imageId}.jpg, với userId lấy từ token đã xác thực để worker đối chiếu được chủ phiên. Điều kiện content-length-range là lý do mình chọn POST: hàm generate_presigned_post của boto3 nhận danh sách Conditions có dạng ["content-length-range", min, max].

**Chỗ 2: vì sao có SQS ở giữa**

Mình cần ba thứ mà hàng đợi có sẵn: bộ đệm khi nhiều ảnh đến cùng lúc, thử lại có đếm số lần kèm DLQ, và một nút giới hạn số worker chạy song song (MaximumConcurrency). Nối S3 với SQS thì có hai chỗ vướng.

Thứ nhất, khi lưu cấu hình thông báo, S3 gửi một tin thử (s3:TestEvent) vào hàng đợi. Worker phải bỏ qua tin này, nếu không nó bị coi là ảnh lỗi, thử lại nhiều lần rồi nằm trong DLQ.

Thứ hai, ngày 27/11 mình tạo thông báo S3 → SQS trên console thì gặp "Unknown Error". Làm lại cùng cấu hình bằng AWS CLI trong CloudShell thì được, nên mình đưa nó vào template AWS SAM. Queue policy chỉ cho đúng bucket của mình gửi tin (điều kiện aws:SourceArn và aws:SourceAccount).

**Chỗ 3: visibility timeout gấp 6 lần timeout của hàm**

Hình dung nhà hàng giữ bàn 15 phút: khách không tới thì bàn được nhường cho người khác. Visibility timeout cũng vậy. Khi worker lấy một tin, SQS giấu tin đó đi trong khoảng thời gian này. Nếu worker chưa xử lý xong mà hết giờ thì tin hiện lại và worker khác lấy mất, thế là ảnh bị xử lý hai lần.

Hàm của mình có timeout 60 giây nên visibility timeout đặt 360 giây. Tài liệu Lambda khuyên đặt gấp ít nhất 6 lần timeout của hàm, và timeout hàm không được lớn hơn visibility timeout.

Cái giá của con số lớn: tin lỗi mỗi lần chỉ quay lại hàng đợi sau 360 giây. Nếu tin được nhận tối đa n lần, một ảnh hỏng nằm trong hệ thống khoảng (n − 1) × 360 giây trước khi mình ghi trạng thái lỗi, và khoảng n × 360 giây trước khi sang DLQ. Với n = 3 là khoảng 12 và 18 phút; với n = 5 (mức tài liệu khuyên, xem chỗ 5) là khoảng 24 và 30 phút.

**Chỗ 4: batch size 1 và MaximumConcurrency 2**

Mỗi ảnh xử lý khá nặng (hàm 2048 MB), nên lấy một tin mỗi lần là hợp lý: một ảnh lỗi không kéo ảnh khác.

MaximumConcurrency giới hạn số bản hàm mà một hàng đợi được gọi cùng lúc, cho phép từ 2 đến 1.000 và không tính thêm tiền. Mình đặt mức thấp nhất là 2: khi ai đó tải dồn dập, tốc độ gọi API xử lý (và tốc độ tiêu tiền) có trần. Tài liệu có hai lưu ý: đừng đặt MaximumConcurrency cao hơn reserved concurrency của hàm, nếu không Lambda có thể throttle tin của bạn; và nếu đặt reserved concurrency thì nên tối thiểu 5 để giảm nguy cơ throttle.

**Chỗ 5: khi có lỗi**

Tài liệu Lambda khuyên đặt maxReceiveCount ít nhất 5, để Lambda có vài lần thử trước khi chuyển tin sang DLQ. Trong workshop mình dùng 3. Nếu hàm của bạn có thể bị throttle thì nên theo khuyến nghị 5.

Mình cho worker biết con số đó (qua biến môi trường MAX_RECEIVES) để ở lần nhận cuối nó ghi trạng thái lỗi vào DynamoDB rồi mới ném lỗi. Nhờ vậy giao diện không treo ở "đang xử lý" mãi.

DLQ nên giữ lâu hơn hàng đợi nguồn (ở mình là 14 ngày so với 1 ngày). Với hàng đợi Standard, hạn lưu tính từ lúc tin được gửi lần đầu và không được tính lại khi sang DLQ, nên tài liệu khuyên đặt hạn của DLQ dài hơn.

Mình cũng bật ReportBatchItemFailures: hàm trả về danh sách itemIdentifier của những tin lỗi để tin thành công không bị xử lý lại. Với batch size 1 thì chưa khác gì, nhưng sau này tăng batch là đã sẵn. Khi cả lô lỗi mình vẫn ném exception để chỉ số Errors của Lambda tăng và alarm kêu.

**Chỗ 6: chạy hai lần vẫn phải đúng**

Cả S3 lẫn SQS Standard chỉ hứa giao tin ít nhất một lần, nên một ảnh có thể bị xử lý hai lần. Mình xử lý ba chỗ:

- Ghi kết quả bằng PutItem có điều kiện: chỉ ghi khi chưa có bản ghi, hoặc bản cũ là lỗi, hoặc bản cũ đã hết hạn. Hai lượt trùng không đè kết quả của nhau.
- Tên file ảnh đã sửa chứa SHA-256 của nội dung, nên hai lượt chạy song song không ghi đè lên nhau.
- Cache kết quả của API tính tiền khóa theo hash của dữ liệu gửi đi, TTL 7 ngày. DynamoDB xóa item hết hạn trễ (theo tài liệu, thường trong vài ngày), nên code đọc coi item có ttl nhỏ hơn hoặc bằng hiện tại là không còn.

**Cách mình kiểm tra**

Sau mỗi lần triển khai, smoke test của mình có một ca tải cùng một ảnh hai lần để chắc rằng lần hai không gọi API.

Với đường lỗi, workshop có một lệnh riêng là test-retry. Lệnh này gửi vào hàng đợi một tin cố ý hỏng (thiếu trường Records) để worker báo lỗi ngay. Mình xem trong log các dòng báo lỗi ở lượt nhận 1, 2, 3, rồi chờ alarm của DLQ. Tài liệu của dự án ghi thường mất khoảng 18 phút, khớp với phép tính ở chỗ 3.

Mình chưa thử tải một file vượt dung lượng hoặc sai loại để xem S3 từ chối, bạn nào thử rồi cho mình biết kết quả nhé. Bài này cũng không có số đo khi nhiều người dùng cùng lúc, và timeout 60 giây là con số cấu hình mình đặt cho ảnh tối đa 5 MB, không phải thời gian xử lý đo được.

Ai có kinh nghiệm chỉnh các thông số này thì góp ý giúp mình nhé.

**Tài liệu mình đã đọc:**

- Bài lab The First Cloud Journey, Getting Started with AWS CloudShell: https://000049.awsfcaj.com/
- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (payload 6 MB): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (test message, at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

#AWS #AWSStudyGroup #FCAJ #AmazonSQS #AWSLambda #AmazonS3 #Serverless