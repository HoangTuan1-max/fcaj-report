---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Serverless rẻ đến đâu? Mỗi ảnh gọi Rekognition tốn 0,0024 USD, và cái bẫy của AWS Budgets khi tài khoản có credit

Nhiều bạn nghĩ serverless thì hóa đơn sẽ nhỏ vì "dùng bao nhiêu trả bấy nhiêu". Nhưng với một API AI tính theo lượt gọi, tiền nằm ở số lần gọi chứ không nằm ở Lambda hay S3. Bài này mình tổng hợp từ bảng giá và tài liệu AWS: một ảnh tốn bao nhiêu, 5 cách giữ hóa đơn nhỏ, và một cái bẫy của AWS Budgets khi tài khoản có credit.

Nói trước cho khỏi hiểu lầm: ví dụ bên dưới là giả định, các con số tính từ bảng giá (Amazon Rekognition ở Region Sydney, AWS Price List bản 11/09/2026), không phải hóa đơn thật. Giá có thể đổi, bạn đối chiếu lại trên trang giá nhé.

![Chi phí một API AI tính theo lượt gọi và 5 cách giữ hóa đơn nhỏ](/images/3-BlogsPosted/blog1-cost.png)

**Tiền đi đâu?**

Rekognition ở Sydney tính 0,0012 USD mỗi ảnh cho từng API (1 triệu ảnh đầu tiên mỗi tháng). Giả sử mỗi ảnh gọi hai API: DetectText để đọc chữ trong ảnh và DetectModerationLabels để kiểm duyệt nội dung. Vậy một ảnh tốn 0,0024 USD. Nghe nhỏ, nhưng 10.000 ảnh mỗi tháng là 20.000 lệnh, tức 24 USD.

Còn Lambda? Giả sử mỗi ảnh chạy 3 giây với 2 GB RAM, 10.000 ảnh là 60.000 GB-giây, mới bằng 15% free tier (400.000 GB-giây mỗi tháng). Nên việc đáng làm nhất là giảm số lệnh gọi API.

**5 cách giữ hóa đơn nhỏ**

**1. Một ảnh chỉ trả tiền một lần**

Băm SHA-256 đúng dữ liệu gửi cho API, lưu kết quả vào DynamoDB kèm TTL, lần sau gặp cùng hash thì lấy lại. Chạy lại 1.000 ảnh đã xử lý: không có cache tốn 1.000 × 2 × 0,0012 = 2,40 USD, có cache gần như 0. Giả sử cứ 10 ảnh có 3 ảnh trùng, 10.000 ảnh chỉ còn 70% × 24 = 16,80 USD.

**2. Đừng gửi lại bản đã sửa**

Nếu bạn cắt hoặc chỉnh ảnh rồi kiểm lại, chữ trong ảnh và nhãn kiểm duyệt vẫn là của ảnh gốc, nên dùng lại kết quả cũ. Gửi lại bản sửa cho API thì mỗi ảnh thành 4 lệnh: 10.000 ảnh là 48 USD thay vì 24 USD (trường hợp xấu nhất).

**3. Đặt trần cho tốc độ tiêu tiền**

Nếu ai cũng đăng ký được, hãy tính cả trường hợp có người (hoặc một vòng lặp lỗi) tải ảnh liên tục. Có vài lớp chặn: giới hạn số ảnh và dung lượng mỗi lần tải; API Gateway giới hạn tần suất (vượt thì trả lỗi 429); Lambda đọc SQS thì đặt MaximumConcurrency (từ 2 đến 1.000, không tính thêm tiền).

Ví dụ đặt 2 và mỗi ảnh mất 3 giây thì tối đa 2 × 3.600 / 3 = 2.400 ảnh mỗi giờ, tức khoảng 5,76 USD mỗi giờ dù bị tải dồn. Không đặt thì trần chỉ còn là hạn mức chạy đồng thời của tài khoản.

**4. Cho dữ liệu và log tự hết hạn**

Dùng S3 Lifecycle để xóa file tạm sau vài ngày, DynamoDB TTL để xóa kết quả cũ, và đặt thời hạn lưu cho CloudWatch Logs vì mặc định log được giữ vô thời hạn. Hai lưu ý từ tài liệu: S3 có thể xóa trễ hơn ngày hết hạn, và DynamoDB xóa item hết hạn thường trong vài ngày, nên code đọc phải coi item hết hạn là đã mất.

**5. Không để gì chạy khi không ai dùng**

Lambda, SQS và DynamoDB tính theo lượt dùng. Máy chủ chạy 24/7 thì tính theo giờ dù không ai gọi.

**Cái bẫy của AWS Budgets khi tài khoản có credit**

Giả sử tài khoản có 200 USD credit và bạn đặt AWS Budgets 10 USD mỗi tháng, gửi email ở 50%, 80% và 100%. Theo tài liệu AWS Budgets, cost budget có thể gồm hoặc loại trừ credit, và chi phí "net unblended" là chi phí sau khi áp mọi giảm giá và credit. Nếu credit được tính vào, con số Budgets đem so với ngưỡng là chi phí sau khi trừ credit. Khi credit còn, con số đó gần như bằng 0, nên ngưỡng 10 USD khó chạm tới và email cảnh báo có thể không đến cho tới khi credit hết, tức là lúc tiền thật bắt đầu bị trừ.

Cách xử lý: bỏ chọn Credits ở phần Charge types (tùy chọn nâng cao khi tạo budget) để budget theo dõi chi phí dùng thật, tính trước khi trừ credit.

**Nói thẳng về các con số**

Mọi con số ở đây là ví dụ giả định để so sánh (10.000 ảnh, 3 giây mỗi ảnh, 30% ảnh trùng, gửi lại bản sửa), mình chưa đối chiếu với hóa đơn thật. Bạn thấy số nào lệch, hoặc có cách giữ hóa đơn API AI nhỏ hơn, cho mình xin góp ý với nhé.

**Tài liệu mình đã đọc:**

- Bài lab The First Cloud Journey, Getting Started with AWS Budget: https://000007.awsfcaj.com/
- Amazon Rekognition pricing: https://aws.amazon.com/rekognition/pricing/
- AWS Price List (ap-southeast-2, bản 11/09/2026): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRekognition/current/ap-southeast-2/index.json
- AWS Lambda pricing (free tier): https://aws.amazon.com/lambda/pricing/
- Lambda, scaling và maximum concurrency cho SQS: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Throttle requests to your HTTP API: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html
- S3 Lifecycle, expiration và độ trễ: https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- CloudWatch Logs, thời gian giữ log: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html
- AWS Budgets, best practices (credit, net costs): https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html
- Creating a cost budget: https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html

#AWS #AWSStudyGroup #FCAJ #CostOptimization #AmazonRekognition #AWSBudgets