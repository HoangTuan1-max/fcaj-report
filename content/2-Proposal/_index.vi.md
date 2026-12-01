---
title: "Bản đề xuất"
date: 2026-11-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Seller Photo QC
## Kiểm tra ảnh sản phẩm theo quy định đăng bán của Shopee bằng AWS Serverless

### 1. Tóm tắt điều hành
Seller Photo QC là web app giúp người bán cá nhân và shop nhỏ trên Shopee kiểm tra ảnh sản phẩm trước khi đăng. Người bán tải lên tối đa 9 ảnh, hệ thống đo từng ảnh theo 13 mục gồm hướng dẫn của Shopee, giới hạn kỹ thuật và kiểm tra quyền riêng tư, đọc chữ trong ảnh để bắt số điện thoại và đường link, rồi trả bảng Đạt / Cảnh báo / Lỗi kèm lý do và nguồn quy định. Các lỗi cơ học như sai tỉ lệ, sản phẩm quá nhỏ hay còn tọa độ GPS được sửa tự động (cắt quanh sản phẩm, đệm viền hoặc xóa GPS) rồi kiểm lại bản sửa; người bán xem ảnh trước và sau, rồi tải bản đã sửa. Người bán cũng có thể đổi tên lô, đổi tên hoặc xóa từng ảnh và mở lại các lô đã kiểm. Hệ thống chạy hoàn toàn serverless trên AWS ở Region Sydney. Dự án do một người thực hiện (nhóm một người).

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*
Shopee có quy định bắt buộc và hướng dẫn chất lượng cho hình ảnh, nhưng chúng nằm rải rác ở nhiều trang và có con số khác nhau (ví dụ sản phẩm chiếm từ 40% diện tích ảnh theo quy định bắt buộc, còn hướng dẫn ảnh bìa khuyên từ 70%). Người bán cần đối chiếu từng ảnh và so sánh cả lô để phát hiện ảnh trùng.

*Giải pháp*
Web app kiểm ảnh hàng loạt theo bộ quy tắc có nguồn. Ảnh đi thẳng từ trình duyệt lên Amazon S3 bằng presigned URL, S3 đẩy sự kiện vào Amazon SQS, AWS Lambda kiểm tra từng ảnh, gọi Amazon Rekognition để đọc chữ và kiểm duyệt nội dung, lưu ảnh đã sửa vào S3 và kết quả vào Amazon DynamoDB. AI (Rekognition) chỉ đọc chữ và kiểm duyệt; luật và phép đo quyết định ảnh có lỗi hay không. Bản sửa chỉ là đề xuất để người bán tự chọn dùng.

*Lợi ích*
- Người bán biết ảnh sai ở đâu và theo quy định nào, thay vì tự đoán.
- Kết quả có số đo (độ phân giải, tỉ lệ, độ nét, phần trăm diện tích sản phẩm) nên lặp lại được.
- Ảnh nằm trong tài khoản AWS của dự án, tự xóa sau 1 đến 7 ngày, và tọa độ GPS bị xóa ở bản sửa.
- Chi phí vận hành thấp nhờ mô hình trả theo lượt dùng (xem mục 6).

### 3. Kiến trúc giải pháp
Hệ thống theo kiến trúc serverless hướng sự kiện, trong một Region (ap-southeast-2, Sydney).

![Kiến trúc Seller Photo QC](/images/architecture.png)

*Dịch vụ AWS sử dụng*
- *Amazon CloudFront và Amazon S3*: phục vụ web tĩnh, bucket để private và chỉ CloudFront đọc được qua Origin Access Control. CloudFront gắn các tiêu đề bảo mật (Content-Security-Policy chặt, chặn nhúng khung, không gửi referrer); cả hai bucket chặn truy cập công khai, mã hóa AES256 và từ chối kết nối không dùng HTTPS.
- *Amazon Cognito*: đăng nhập bằng email theo luồng PKCE, người dùng tự tạo tài khoản.
- *Amazon API Gateway (HTTP API)*: tạo phiên, đọc kết quả, đổi tên lô, đổi tên và xóa từng ảnh; kiểm tra JWT của Cognito.
- *AWS Lambda*: ba hàm là tạo phiên, đọc kết quả (kèm đổi tên, xóa ảnh, tạo link tải bản sửa) và kiểm tra ảnh (đo, sửa, kiểm lại bản sửa).
- *Amazon S3 (ảnh)*: lưu ảnh gốc (giữ 1 ngày), ảnh đã sửa và ảnh nhỏ xem trước (giữ 7 ngày).
- *Amazon SQS và hàng đợi lỗi (DLQ)*: tách việc xử lý khỏi yêu cầu của người dùng; một tin được nhận tối đa 3 lần rồi vào DLQ (giữ 14 ngày) nên ảnh xử lý hỏng không bị mất. Worker chạy tối đa 2 bản song song.
- *Amazon DynamoDB*: một bảng chế độ on-demand, có TTL để tự xóa dữ liệu cũ.
- *Amazon Rekognition*: DetectText để đọc chữ, DetectModerationLabels để kiểm duyệt nội dung; kết quả được lưu đệm 7 ngày theo mã băm SHA-256 của ảnh để không gọi lại cho ảnh trùng.
- *Amazon CloudWatch và Amazon SNS*: log, metric, 4 alarm (lỗi worker, hàng đợi lỗi có tin, lỗi 5xx của API, thời gian chạy p95 trên 20 giây), một dashboard và email cảnh báo. Dự án còn có metric riêng: số ảnh đã chấm, số kết quả Đạt / Cảnh báo / Lỗi, số lần gọi Rekognition và số lần trúng cache.
- *AWS CloudTrail, AWS IAM, AWS Budgets*: ghi vết thao tác, phân quyền vừa đủ, cảnh báo chi phí.
- *AWS SAM và AWS CloudFormation*: dựng và xóa toàn bộ hạ tầng bằng mã.

*Luồng chính*
1. Người bán đăng nhập qua Cognito, chọn ảnh và gửi yêu cầu tạo lô.
2. Trình duyệt tải ảnh thẳng lên S3 bằng presigned URL.
3. S3 gửi sự kiện vào SQS. Lambda đọc ảnh, xoay đúng chiều và tạo JPEG để phân tích. Khi chưa có kết quả trong bộ nhớ đệm, Lambda gọi Rekognition để đọc chữ và kiểm duyệt.
4. Lambda dùng kết quả Rekognition để kiểm ảnh. Khi có phương án phù hợp, Lambda cắt ảnh, đệm viền hoặc xóa GPS và lưu JPEG riêng. Bản cắt được đo lại. Bản đệm tính lại kích thước, tỉ lệ và giữ các cảnh báo về nội dung gốc.
5. Kết quả lưu vào DynamoDB, web đọc kết quả qua API và hiển thị bảng Đạt / Cảnh báo / Lỗi.

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*
1. *Tìm hiểu và chọn đề tài*: học các dịch vụ nền tảng qua bài lab của FCJ, chốt đề tài và đọc quy định hình ảnh của Shopee.
2. *Lập kế hoạch và thiết kế*: bộ 13 quy tắc có nguồn, kiến trúc, ước tính chi phí.
3. *Kiểm tra tài khoản và dịch vụ*: thử Rekognition, cấu hình S3 gửi sự kiện vào SQS, thử deploy bằng SAM.
4. *Xây dựng và triển khai*: viết hạ tầng và Lambda bằng AWS SAM, deploy từ AWS CloudShell, chạy thử đầu cuối.
5. *Hoàn thiện*: giám sát bằng CloudWatch, vẽ sơ đồ, tính chi phí, quay video demo, viết báo cáo.

*Yêu cầu kỹ thuật*
- Lambda dùng Python 3.13, thư viện numpy và Pillow đóng gói thành Lambda layer.
- Web viết bằng HTML và JavaScript thuần.
- Bộ quy tắc lưu trong file `rules_shopee.json` (mã, ngưỡng, mức, nguồn) để đổi ngưỡng không phải sửa code.
- Tài khoản chỉ dùng được Region Sydney (ap-southeast-2) do chính sách của tài khoản.
- Không dùng key truy cập dài hạn trong code; phân quyền bằng IAM theo nguyên tắc vừa đủ.

### 5. Lộ trình và mốc triển khai
- *22/09 đến cuối 10/2026*: làm quen chương trình, tạo tài khoản AWS, học các dịch vụ nền tảng, chốt đề tài (30/10).
- *Đầu đến giữa 11/2026*: tự học Lambda, DynamoDB, CloudFront với S3, CloudWatch, Cognito; làm chuỗi bài lab Serverless và AWS SAM.
- *24/11 đến 26/11*: lập kế hoạch, bộ quy tắc và kiến trúc.
- *27/11 đến 29/11*: kiểm tài khoản, viết code phần đầu, vẽ sơ đồ.
- *30/11*: dựng hệ thống, hoàn thiện báo cáo và nộp bài.

### 6. Ước tính ngân sách
Các con số của tháng demo dưới đây tính từ bảng giá công khai của AWS cho Region Sydney. Chi phí khi dùng thật được ước tính bằng AWS Pricing Calculator: [bản ước tính Seller Photo QC](https://calculator.aws/#/estimate?id=e4e7b3e5de267c5990312b2901e8dc262bc5e02f).


*Giả định khối lượng demo*: khoảng 30 phiên × 9 ảnh cộng khoảng 210 ảnh đánh giá, tức khoảng 500 ảnh, mỗi ảnh gọi Rekognition hai lần, khoảng 10 người dùng.

| Dịch vụ | Ước tính mỗi tháng |
| --- | --- |
| Amazon Rekognition (khoảng 1.000 lần gọi) | khoảng 1 USD |
| AWS Lambda | khoảng 0 USD (trong mức miễn phí) |
| Amazon API Gateway (HTTP API) | dưới 0,01 USD |
| Amazon S3 | dưới 0,1 USD |
| DynamoDB, SQS, CloudFront, SNS, Cognito | khoảng 0 USD |
| CloudWatch | 0 đến 1 USD |
| **Tổng (tháng demo)** | **khoảng 1 đến 3 USD** |

*Khi dùng thật* (AWS Pricing Calculator): với 200 shop, mỗi shop 50 ảnh mỗi tháng (10.000 ảnh), chi phí khoảng 28 USD mỗi tháng (336,60 USD cho 12 tháng), tức khoảng 0,003 USD mỗi ảnh: Rekognition 24 USD, CloudWatch 3,47 USD, các dịch vụ còn lại đều dưới 1 USD. Calculator chưa trừ mức miễn phí của CloudWatch (10 metric, 10 alarm), nên chi phí thật gần 25 USD hơn.

Tài khoản có 200 USD credit dùng trong 3 tháng, đủ cho dự án. AWS Budgets đặt ở 10 USD mỗi tháng với cảnh báo email ở 50%, 80%, 100%.

### 7. Đánh giá rủi ro
*Ma trận rủi ro*
- Rekognition bị chặn hoặc giới hạn: ảnh hưởng cao, xác suất thấp.
- Báo nhầm hoặc bỏ sót lỗi ảnh: ảnh hưởng trung bình, xác suất trung bình.
- Hết credit hoặc phát sinh chi phí: ảnh hưởng trung bình, xác suất thấp.
- Thiếu thời gian vì làm một mình: ảnh hưởng cao, xác suất trung bình.
- Mở đăng ký cho mọi người nên có thể bị lạm dụng và tốn phí Rekognition: ảnh hưởng trung bình, xác suất thấp.

*Chiến lược giảm thiểu*
- Rekognition: dự phòng đọc chữ bằng Tesseract.js trong trình duyệt.
- Báo nhầm: ngưỡng đặt trong file cấu hình, hiệu chỉnh bằng bộ ảnh thử có kiểm soát, mỗi kết quả kèm nguồn quy định; ghi rõ các điều không kiểm trong phiên bản 1.
- Chi phí: AWS Budgets, dữ liệu tự xóa, chỉ dựng khi cần và xóa bằng `sam delete`.
- Thời gian: làm gọn, chạy được trước rồi mới hoàn thiện.
- Lạm dụng: mỗi lô tối đa 9 ảnh và mỗi ảnh tối đa 5 MB, đăng nhập bắt buộc, API giới hạn 10 yêu cầu mỗi giây (đợt tối đa 20), kết quả Rekognition được lưu đệm, AWS Budgets cảnh báo chi phí; nếu cần có thể chuyển lại sang chế độ chỉ quản trị viên tạo tài khoản.
- Ngưỡng đo: ngưỡng độ nét (R05) được hiệu chỉnh bằng 9 ảnh thật thay vì dùng ngưỡng khởi điểm, và cả 182 bài kiểm thử của gói 6m (bản đang chạy) đều qua trên Windows.

*Kế hoạch dự phòng*
- Dùng AWS SAM để dựng lại cả hệ thống từ mã khi cần.
- Nếu web không chạy được lúc chấm, [video demo](https://youtu.be/C3fE2VKItGI) cho thấy toàn bộ luồng.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*: một web app chạy thật trên AWS, kiểm một lô ảnh trong vài giây (trong video demo, lô 6 ảnh có kết quả khoảng 15 giây sau khi bấm Kiểm tra ảnh), có log, metric, alarm và email cảnh báo, dựng và xóa hoàn toàn bằng lệnh.
*Giá trị dài hạn*: bộ quy tắc lưu dạng dữ liệu có thể mở rộng cho sàn khác (TikTok Shop, Lazada) khi có nguồn quy định chính thức.
