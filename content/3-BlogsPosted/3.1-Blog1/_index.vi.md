---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# 1 ẢNH TỐN 0,0024 USD CHO API AI TÍNH THEO LƯỢT GỌI: 5 CÁCH GIỮ HÓA ĐƠN SERVERLESS NHỎ VÀ CÁI BẪY CỦA AWS BUDGETS KHI TÀI KHOẢN CÓ CREDIT

Giả sử bạn làm một ứng dụng cho người dùng tải ảnh lên, và mỗi ảnh gọi Amazon Rekognition hai lần (DetectText để đọc chữ, DetectModerationLabels để kiểm nội dung). Hạ tầng serverless gần như miễn phí khi vắng người, còn API AI tính theo lượt gọi mới là khoản lớn. Bài này tính thử chi phí, chỉ ra 5 cách giữ hóa đơn nhỏ và một cái bẫy của AWS Budgets mà ai dùng credit cũng dễ dính.

Lưu ý ngay từ đầu: kịch bản là giả định của mình, và mọi con số là ước tính từ bảng giá AWS (Region Sydney, ap-southeast-2, AWS Price List ngày 11/09/2026), không phải hóa đơn thật. Giá có thể đổi, bạn nên đối chiếu lại trên trang giá trước khi dự toán thật.

![Chi phí một API AI tính theo lượt gọi và 5 cách giữ hóa đơn nhỏ](/images/3-BlogsPosted/blog1-cost.png)

## [1] TIỀN ĐI ĐÂU?

- Ở Sydney, Rekognition tính 0,0012 USD cho mỗi ảnh (1 triệu ảnh đầu tiên mỗi tháng), với cả DetectText lẫn DetectModerationLabels. Mỗi ảnh mới gọi 2 API nên tốn 0,0024 USD.
- 10.000 ảnh mỗi tháng là 20.000 lệnh gọi, tức 20.000 × 0,0012 = 24 USD.
- Phần tính toán rẻ hơn nhiều. Nếu mỗi ảnh chạy Lambda 3 giây với 2 GB RAM thì 10.000 ảnh là 10.000 × 3 × 2 = 60.000 GB-giây, bằng 15% free tier 400.000 GB-giây mỗi tháng (free tier còn có 1 triệu lượt gọi mỗi tháng).

Kết luận: phần lớn hóa đơn nằm ở số lệnh gọi API AI, nên giảm số lệnh gọi là việc làm đầu tiên.

## [2] 5 CÁCH GIỮ HÓA ĐƠN NHỎ

### Cách 1: một ảnh chỉ trả tiền một lần (cache theo hash)

Băm SHA-256 đúng dữ liệu gửi cho API, lưu kết quả vào DynamoDB kèm TTL, lần sau gặp cùng hash thì dùng lại. Chạy lại 1.000 ảnh đã xử lý: không có cache tốn 1.000 × 2 × 0,0012 = 2,40 USD, có cache thì gần như 0. Nhớ viết test: tải cùng một ảnh hai lần và kiểm tra lần hai không gọi API.

### Cách 2: không gửi lại bản đã sửa

Nếu ứng dụng sửa ảnh (cắt, thêm viền, xóa metadata) rồi kiểm lại, đừng gửi bản sửa cho API tính tiền khi kết quả của ảnh gốc vẫn dùng được, như chữ trong ảnh và nhãn kiểm duyệt. Hãy kiểm bản sửa bằng các phép đo chạy cục bộ. Nếu gửi lại, mỗi ảnh tốn 4 lệnh thay vì 2: 10.000 ảnh là 48 USD thay vì 24 USD (trường hợp xấu nhất, khi mọi ảnh đều được sửa).

### Cách 3: đặt trần cho tốc độ tiêu tiền

Nếu đăng ký mở cho mọi người, hãy chặn ở nhiều lớp:
- Giới hạn số ảnh mỗi lần và dung lượng mỗi ảnh.
- API Gateway giới hạn request bằng thuật toán token bucket (rate và burst). Vượt giới hạn thì client nhận lỗi 429 Too Many Requests. Có thể đặt theo stage hoặc theo route.
- MaximumConcurrency của Lambda đọc SQS: giá trị từ 2 đến 1.000 và không tính thêm tiền.

Tính nhanh: nếu mỗi ảnh mất t giây thì n worker xử lý tối đa n × 3.600 / t ảnh mỗi giờ. Với t = 3 giây (giả định) và n = 2, đó là 2.400 ảnh mỗi giờ, tối đa khoảng 2.400 × 0,0024 ≈ 5,76 USD tiền API mỗi giờ, dù bị tải dồn. Nếu không đặt MaximumConcurrency, trần chỉ còn là hạn mức chạy đồng thời của tài khoản (xem trong Service Quotas), tức tốc độ tiêu tiền cao hơn nhiều lần với cùng phép tính.

### Cách 4: dữ liệu và log tự hết hạn

- S3 Lifecycle xóa file tạm sau vài ngày. Tài liệu lưu ý có thể có độ trễ giữa ngày hết hạn và lúc S3 xóa object.
- DynamoDB TTL xóa item hết hạn trễ, thường trong vài ngày. Vì vậy code đọc nên coi item có ttl nhỏ hơn hoặc bằng hiện tại là đã mất.
- CloudWatch Logs mặc định giữ log vô thời hạn. Hãy đặt thời gian giữ cho từng log group, và khai báo log group trong template để Lambda không tự tạo log group không bao giờ hết hạn.

### Cách 5: không để gì chạy khi không ai dùng

Chọn dịch vụ trả theo lượt dùng (Lambda, SQS, DynamoDB on-demand) và tránh tài nguyên tính theo giờ như NAT Gateway hay máy chủ chạy 24/7 cho tải nhỏ. Không có khoản nào tính tiền khi vắng người thì hóa đơn tháng thấp tự nhiên giảm theo.

## [3] CÁI BẪY CỦA AWS BUDGETS KHI TÀI KHOẢN CÓ CREDIT

Giả sử tài khoản của bạn có 200 USD credit và bạn đặt AWS Budgets 10 USD mỗi tháng, gửi email ở 50%, 80% và 100%.

Theo tài liệu AWS Budgets, cost budget có thể gồm hoặc loại trừ các loại như credit, hoàn tiền, thuế, phí hỗ trợ; và chi phí "net unblended" là chi phí thực sau khi áp mọi giảm giá và credit. Nếu credit nằm trong phần được tính, số mà Budgets đem so với ngưỡng là chi phí sau khi trừ credit. Khi credit còn, con số đó gần như bằng 0, nên ngưỡng 10 USD khó chạm tới và email cảnh báo có thể không đến cho tới khi credit hết, tức là lúc tiền thật bắt đầu bị trừ.

Cách xử lý là bỏ chọn Credits ở phần Charge types (tùy chọn nâng cao khi tạo budget) để budget theo dõi chi phí dùng thật, tính trước khi trừ credit. Ai dùng tài khoản có credit nên xem lại mục này khi đặt budget.

## [4] CÁCH ĐỌC CÁC CON SỐ TRONG BÀI

- Kịch bản 10.000 ảnh mỗi tháng và 3 giây mỗi ảnh là giả định của mình, chưa đo trên hệ thống thật.
- Đây là ước tính từ bảng giá, chưa đối chiếu với Cost Explorer của một tháng chạy thật.
- Giá lấy ở Region Sydney, bản AWS Price List ngày 11/09/2026. Cần đối chiếu lại trước khi dự toán.
- Các mức tiết kiệm (cache 30% ảnh trùng, gửi lại bản sửa) là ví dụ để so sánh, không phải số liệu đo.

## [5] KẾT LUẬN

Với kiến trúc serverless, hóa đơn nhỏ không đến từ việc chọn dịch vụ rẻ, mà từ việc không gọi thừa (cache, không gửi lại bản sửa), đặt trần cho tốc độ (MaximumConcurrency, giới hạn API), để dữ liệu tự hết hạn và không giữ tài nguyên chạy khi không dùng. Còn khi có credit, đừng quên cấu hình cảnh báo sao cho nó thật sự tính chi phí dùng thật.

Các bạn đang đặt cảnh báo chi phí như thế nào, nhất là khi tài khoản còn credit? Mình muốn học thêm.

## [6] TÀI LIỆU THAM KHẢO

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

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #CostOptimization #AmazonRekognition #AWSBudgets #Serverless