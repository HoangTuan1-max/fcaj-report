---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Serverless rẻ đến đâu? Mỗi ảnh gọi Rekognition tốn 0,0024 USD, và cái bẫy của AWS Budgets khi tài khoản có credit

Trước khi chạy thật workshop FCAJ, mình tính chi phí trên AWS Pricing Calculator. Kịch bản mình đặt ra: 200 shop, mỗi shop kiểm 50 ảnh một tháng, tức 10.000 ảnh. Kết quả khoảng 28 USD mỗi tháng, trong đó Rekognition chiếm 24 USD, CloudWatch 3,47 USD, còn Lambda, S3, DynamoDB, SQS đều dưới 1 USD.

Hai chuyện trong tuần chuẩn bị quyết định cách mình tính. Ngày 23/11 mình thử Amazon Bedrock Playground và bị ThrottlingException (quota của tài khoản bằng 0), nên chọn Rekognition để đọc chữ và kiểm duyệt ảnh. Đến 27/11 mình mới biết tài khoản chỉ dùng được Region Sydney (các Region khác bị chặn bằng chính sách dịch vụ), nên các con số bên dưới là giá Sydney.

Nghĩa là với kiểu hệ thống này, tiền không nằm ở phần "serverless" mà nằm ở API AI tính theo lượt gọi. Bài này ghi lại 5 việc mình làm để số lượt gọi không phình ra, và một cái bẫy của AWS Budgets mà ai dùng tài khoản có credit nên biết.

Nói trước cho khỏi hiểu lầm: kịch bản là giả định, các con số là ước tính từ bảng giá (giá Rekognition mình đối chiếu với AWS Price List của Region Sydney, bản ngày 11/09/2026), không phải hóa đơn thật. Giá có thể đổi, mọi người đối chiếu lại trên trang giá trước khi tính cho dự án của mình nhé.

![Chi phí một API AI tính theo lượt gọi và 5 cách giữ hóa đơn nhỏ](/images/3-BlogsPosted/blog1-cost.png)

**Tiền đi đâu?**

Rekognition ở Sydney tính 0,0012 USD mỗi ảnh cho từng API (1 triệu ảnh đầu tiên mỗi tháng). Mỗi ảnh mới mình gọi hai API: DetectText để đọc chữ trong ảnh và DetectModerationLabels để kiểm duyệt nội dung. Vậy một ảnh tốn 0,0024 USD. Nghe nhỏ, nhưng 10.000 ảnh là 20.000 lệnh, tức 24 USD.

Còn Lambda? Giả sử mỗi ảnh chạy 3 giây với 2 GB RAM, 10.000 ảnh là 60.000 GB-giây, mới bằng 15% free tier (400.000 GB-giây mỗi tháng). Nên mình chỉ cần dồn sức vào một chuyện: giảm số lệnh gọi API.

**5 việc mình làm để hóa đơn không phình ra**

**1. Một ảnh chỉ trả tiền một lần**

Người dùng tải lại đúng bức ảnh hôm qua là chuyện hay gặp. Mình băm SHA-256 đúng dữ liệu gửi cho Rekognition, lưu kết quả vào DynamoDB kèm TTL 7 ngày, lần sau gặp cùng hash thì lấy lại.

Chạy lại 1.000 ảnh đã xử lý: không có cache tốn 1.000 × 2 × 0,0012 = 2,40 USD, có cache thì gần như 0. Giả sử cứ 10 ảnh có 3 ảnh trùng, 10.000 ảnh chỉ còn tốn 70% × 24 = 16,80 USD.

Test tự động của mình có một ca cho việc này: tải cùng một ảnh hai lần, lần hai không được gọi API.

**2. Đừng gửi lại bản đã sửa**

Hệ thống của mình có sửa ảnh (cắt, thêm viền, xóa tọa độ GPS) rồi kiểm lại. Chữ trong ảnh và nhãn kiểm duyệt vẫn là của ảnh gốc, nên mình dùng lại kết quả cũ, còn bản sửa thì kiểm bằng các phép đo chạy ngay trong Lambda.

Nếu gửi lại cho Rekognition thì mỗi ảnh thành 4 lệnh: 10.000 ảnh sẽ là 48 USD thay vì 24 USD (trường hợp xấu nhất, khi ảnh nào cũng được sửa).

**3. Đặt trần cho tốc độ tiêu tiền**

Đăng ký tài khoản trên web của mình mở cho mọi người, nên phải tính cả trường hợp có ai đó (hoặc một vòng lặp bị lỗi) tải ảnh liên tục. Mình chặn ở vài lớp: tối đa 9 ảnh mỗi lần và 5 MB mỗi ảnh; API Gateway giới hạn 10 request mỗi giây (burst 20), vượt thì client nhận lỗi 429; Lambda đọc SQS chỉ chạy tối đa 2 bản cùng lúc (MaximumConcurrency 2).

Tính nhanh: nếu mỗi ảnh mất 3 giây thì 2 worker xử lý tối đa 2 × 3.600 / 3 = 2.400 ảnh mỗi giờ, tức khoảng 5,76 USD tiền Rekognition mỗi giờ, dù bị tải dồn. Nếu không đặt MaximumConcurrency thì trần chỉ còn là hạn mức chạy đồng thời của tài khoản (của mình là 400), tốc độ tiêu tiền cao hơn rất nhiều với cùng phép tính.

**4. Cho dữ liệu và log tự hết hạn**

File gốc trên S3 mình xóa sau 1 ngày, bản sửa và ảnh thu nhỏ sau 7 ngày (S3 Lifecycle). DynamoDB đặt TTL 7 ngày. CloudWatch Logs thì mặc định giữ log vô thời hạn, nên mình đặt 7 ngày cho cả 3 log group ngay trong template.

Hai lưu ý từ tài liệu: S3 có thể xóa trễ hơn ngày hết hạn, và DynamoDB xóa item hết hạn thường trong vài ngày. Vì vậy code đọc phải coi item hết hạn là đã mất, đừng chờ nó biến mất rồi mới tin.

**5. Không để gì chạy khi không ai dùng**

Hệ thống không có VPC, NAT Gateway hay máy chủ chạy 24/7, nên lúc vắng người gần như không tốn gì.

**Cái bẫy của AWS Budgets khi tài khoản có credit**

Mình học AWS Budgets từ bài lab của The First Cloud Journey hồi tháng 10 (tạo budget từ mẫu Monthly cost budget, đặt ngưỡng cảnh báo và email). Đến 27/11 mình đặt budget 10 USD mỗi tháng cho dự án, gửi email ở 50%, 80% và 100%. Tài khoản của mình có 200 USD credit (100 USD khi đăng ký, thêm 100 USD khi làm 5 nhiệm vụ trong bài lab tạo tài khoản), và đây là chỗ cần để ý.

Theo tài liệu AWS Budgets, cost budget có thể gồm hoặc loại trừ credit, và chi phí "net unblended" là chi phí sau khi áp mọi giảm giá và credit. Nếu credit được tính vào, con số Budgets đem so với ngưỡng là chi phí sau khi trừ credit. Khi credit còn, con số đó gần như bằng 0, nên ngưỡng 10 USD khó chạm tới và email cảnh báo có thể không đến cho tới khi credit hết, tức là lúc tiền thật bắt đầu bị trừ.

Mình bỏ chọn Credits ở phần Charge types (tùy chọn nâng cao khi tạo budget), để budget theo dõi chi phí dùng thật, tính trước khi trừ credit. Ai dùng tài khoản có credit nên xem lại mục này khi đặt budget.

**Nói thẳng về các con số**

Kịch bản 10.000 ảnh và 3 giây mỗi ảnh là giả định của mình. Calculator cũng chưa trừ free tier của CloudWatch nên hóa đơn thật có thể gần 25 USD hơn. Mình chưa có hóa đơn thật của một tháng chạy để đối chiếu với Cost Explorer, còn mức "30% ảnh trùng" và "gửi lại bản sửa" chỉ là ví dụ để so sánh.

Mọi người thấy số nào lệch, hoặc có cách giữ hóa đơn Rekognition nhỏ hơn, cho mình xin góp ý với nhé.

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