---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:
- Chọn dịch vụ AI cho việc đọc chữ và kiểm duyệt ảnh.
- Lập kế hoạch, bộ quy tắc và kiến trúc cho dự án.
- Kiểm tài khoản AWS trước khi dựng hệ thống.
- Bắt đầu viết code.
- Tìm hiểu template báo cáo.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham khảo sơ đồ kiến trúc của các dự án cùng khóa được mentor nhận xét tốt <br> - Thử Amazon Bedrock Playground bị ThrottlingException (quota bằng 0), quyết định không dùng Bedrock mà dùng Amazon Rekognition để đọc chữ và kiểm duyệt ảnh | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> |
| 3 | - Lập kế hoạch dự án: bài toán, phạm vi, kiến trúc serverless, ước tính chi phí, lịch làm việc <br> - Đọc quy định đăng bán và các bài Shopee Uni về hình ảnh, rút ra 13 quy tắc kiểm tra có ghi nguồn (độ phân giải, tỉ lệ, độ nét, nền, diện tích sản phẩm, số điện thoại và link trong ảnh…) <br> - Đọc quy định nộp bài và barem chấm của FCAJ | 24/11/2026 | 26/11/2026 | <https://help.shopee.vn/portal/4/article/77246> <br> <https://banhang.shopee.vn/edu/article/238> <br> <https://hcm-rules.awsfcaj.com/> |
| 6 | - Kiểm tài khoản AWS: <br> &emsp;+ Chạy thử Rekognition (DetectText, DetectModerationLabels) trên console <br> &emsp;+ Cấu hình sự kiện S3 → SQS: console báo Unknown Error, làm lại bằng AWS CLI trong CloudShell thì được <br> &emsp;+ Deploy thử một stack AWS SAM nhỏ, đặt AWS Budgets 10 USD/tháng <br> - Phát hiện tài khoản chỉ dùng được Region Sydney (ap-southeast-2) do SCP, chuyển toàn bộ thiết kế sang Sydney <br> - Rà soát thuật toán đo ảnh (độ nét, nền, diện tích sản phẩm, ảnh trùng) bằng Python trên ảnh tổng hợp | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html> <br> <https://000049.awsfcaj.com/> <br> <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> |
| 7 | - Vẽ sơ đồ kiến trúc tham khảo bằng draw.io với AWS Architecture Icons, đối chiếu sơ đồ các nhóm được khen và 5 trụ Well-Architected <br> - Cập nhật kế hoạch dự án lên bản 1.10 | 28/11/2026 | 28/11/2026 | <https://aws.amazon.com/architecture/icons/> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| CN | - Viết code phần đầu của hệ thống bằng AWS SAM: bucket ảnh, SQS và DLQ, Lambda layer numpy và Pillow, hàm check_image gọi DetectText <br> - Tìm hiểu template báo cáo Hugo và GitHub Pages, viết worklog | 29/11/2026 | 29/11/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> <br> <https://github.com/thienluhoan/fcj-workshop-template> |

### Kết quả đạt được tuần 10:
- Chọn Amazon Rekognition thay cho Bedrock để đọc chữ và kiểm duyệt ảnh.
- Có kế hoạch dự án, bộ 13 quy tắc có nguồn và sơ đồ kiến trúc tham khảo.
- Đã kiểm các dịch vụ cần dùng trên tài khoản và biết tài khoản chỉ dùng được Region Sydney.
- Có code phần đầu của hệ thống.
- Đã tìm hiểu template báo cáo Hugo và GitHub Pages.
