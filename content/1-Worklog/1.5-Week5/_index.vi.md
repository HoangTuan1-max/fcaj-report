---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:
- Hiểu các gói hỗ trợ và cách gửi yêu cầu hỗ trợ cho AWS.
- Học AWS IAM để quản lý người dùng và quyền truy cập an toàn.
- Bắt đầu lên ý tưởng cho dự án.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | - Đọc bài lab AWS Support trên trang The First Cloud Journey: <br> &emsp;+ Các gói hỗ trợ từ thấp tới cao: Basic (miễn phí), Business Support+, Enterprise Support, Unified Operations; gói cao gồm quyền lợi của gói thấp <br> &emsp;+ 3 loại yêu cầu: tài khoản và thanh toán, tăng hạn mức dịch vụ, hỗ trợ kỹ thuật (gói Basic có hai loại đầu; hỗ trợ kỹ thuật cần gói trả phí) <br> &emsp;+ Chọn mức độ nghiêm trọng khi mở case và thời gian phản hồi tương ứng (ví dụ Business Support+: hệ thống production ngừng chạy thì dưới 1 giờ) <br> - Lên ý tưởng ban đầu cho dự án cuối khóa | 22/10/2026 | 22/10/2026 | <https://000009.awsfcaj.com/> |
| 6 | - Đọc bài lab quản lý quyền với IAM trên trang The First Cloud Journey: <br> &emsp;+ IAM User, IAM Group (gom user để gán quyền chung), IAM Policy (Effect, Action, Resource), IAM Role (quyền tạm thời, không có khóa dài hạn) <br> &emsp;+ Không dùng tài khoản root cho việc hằng ngày; bài lab hướng dẫn tạo Admin Group và Admin User, bật MFA <br> &emsp;+ Các bước tạo Admin Role, cho OperatorUser quyền assume role rồi Switch Role để lấy quyền admin tạm thời <br> &emsp;+ Bước dọn tài nguyên IAM sau khi thực hành | 23/10/2026 | 23/10/2026 | <https://000002.awsfcaj.com/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |

### Kết quả đạt được tuần 5:
- Biết khi nào cần gói hỗ trợ trả phí, cách mở case và chọn mức độ nghiêm trọng.
- Hiểu cách tổ chức user theo group, đọc được một policy và vì sao chỉ cấp quyền vừa đủ (least privilege).
- Hiểu vì sao dùng role cho quyền tạm thời thay vì cấp quyền thẳng cho user.
- Có danh sách ý tưởng ban đầu cho dự án.
