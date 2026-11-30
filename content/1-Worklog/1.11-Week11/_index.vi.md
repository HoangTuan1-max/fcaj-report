---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:
- Dựng và chạy thử hệ thống trên AWS.
- Hoàn thiện báo cáo và nộp bài.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Deploy hệ thống lên AWS bằng AWS SAM trong CloudShell (stack spqc, Region Sydney), cập nhật nhiều bản liên tiếp trong ngày: <br> &emsp;+ Hạ tầng gồm CloudFront với S3, Cognito, API Gateway, 3 hàm Lambda, SQS và DLQ, DynamoDB, Rekognition, CloudWatch và SNS <br> &emsp;+ Chạy bài kiểm tra tự động sau khi deploy (smoke test) <br> - Chạy thử trên web thật: kiểm ảnh theo 13 quy tắc, sửa ảnh và tải bản sửa, đổi tên lô, đổi tên và xóa ảnh, lịch sử các lô đã kiểm, giao diện điện thoại <br> - Viết các mục của báo cáo: Proposal, Sự kiện, Tự đánh giá, Chia sẻ và góp ý | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> <br> <https://hcm-rules.awsfcaj.com/instructions/workshop> |

### Kết quả đạt được tuần 11:
- Hệ thống Seller Photo QC chạy được trên AWS ở Region Sydney, dựng và xóa bằng lệnh.
- Web kiểm ảnh, sửa ảnh, đổi tên, xóa và xem lại lịch sử hoạt động đúng trong các lô thử.
- Có giám sát bằng CloudWatch (4 alarm, một dashboard) và email cảnh báo qua SNS.
- Có các mục Proposal, Sự kiện, Tự đánh giá và Chia sẻ trong báo cáo.
