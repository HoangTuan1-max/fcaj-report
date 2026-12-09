---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Mở cổng rồi mà vẫn không vào được EC2? Security Group và Network ACL khác nhau ở đâu, và cách tìm lớp nào đang chặn

*Bài đăng trên nhóm AWS Study Group VN:* https://www.facebook.com/groups/awsstudygroupfcj/posts/2365008700930755/

Bạn mở port 80 trong Security Group nhưng truy cập vẫn bị timeout. Hoặc mở cả chiều vào rồi mà phản hồi không quay lại. Nhiều khi thủ phạm không phải Security Group mà là một lớp khác nằm ngay bên cạnh: Network ACL. Bài này mình tổng hợp từ tài liệu VPC của AWS: hai lớp này khác nhau thế nào, ba bẫy hay gặp, và cách tìm xem lớp nào đang chặn.

Mình dựa vào tài liệu, chưa tự thử từng trường hợp, nên phần cách kiểm tra bên dưới là gợi ý để bạn thử.

![Security Group và Network ACL trên đường đi của traffic vào instance, ba bẫy hay gặp và cách tìm lớp đang chặn](/images/3-BlogsPosted/blog1-network.png)

**Hai lớp lọc traffic**

Security Group (SG) gắn vào từng instance, còn Network ACL (NACL) gắn vào cả subnet. Traffic từ Internet vào instance phải được cả hai lớp cho phép.

- Security Group là stateful: phản hồi của traffic đã được phép tự đi qua mà không cần luật chiều ngược lại. SG chỉ có luật allow, không có luật deny. SG mới tạo chưa cho phép chiều vào nào, và cho phép mọi chiều ra.
- Network ACL là stateless: phản hồi phải có luật riêng. NACL có cả allow và deny, luật đánh số từ 1 đến 32766, xét từ số nhỏ đến lớn và dừng ở luật khớp đầu tiên. Cuối danh sách luôn có luật * chặn mọi thứ chưa khớp. NACL mặc định của VPC cho phép tất cả.

**Bẫy 1: quên cổng tạm ở chiều về**

Vì NACL là stateless nên mở cổng 443 chiều vào là chưa đủ. Client chọn một cổng tạm (ephemeral port) để gửi request, và phản hồi quay về đúng cổng đó. Dải cổng tùy hệ điều hành của client: nhiều nhân Linux (kể cả Amazon Linux) dùng 32768 đến 61000, Windows Server 2008 trở lên dùng 49152 đến 65535, còn request từ Elastic Load Balancing dùng 1024 đến 65535. Luật ra của NACL cần cho phép dải đó. Tài liệu gợi ý muốn bao phủ mọi loại client thì mở 1024 đến 65535, rồi thêm luật deny cho những cổng bạn không muốn trong dải này.

**Bẫy 2: thứ tự số luật của NACL**

NACL dừng ở luật khớp đầu tiên. Nếu có luật deny số 90 và luật allow số 100 cho cùng một nguồn thì traffic vẫn bị chặn, dù luật allow nằm ngay sau. Tài liệu khuyên đánh số theo bước 10 hoặc 100 để sau này còn chèn thêm luật.

**Bẫy 3: không phải lúc nào cũng do luật**

Trước khi sửa luật, kiểm tra đường đi: subnet có route tới Internet Gateway không, và instance có public IPv4 hoặc Elastic IP không. Thiếu một trong hai thì SG và NACL mở hết vẫn không vào được từ Internet.

**Tìm xem lớp nào đang chặn**

VPC Reachability Analyzer là công cụ phân tích cấu hình: bạn chọn nguồn và đích, nếu không tới được thì nó chỉ ra thành phần chặn, ví dụ security group, network ACL, route table hoặc load balancer.

VPC Flow Logs ghi từng luồng là ACCEPT hay REJECT. Vì SG là stateful còn NACL là stateless, nếu thấy chiều vào ACCEPT mà phản hồi chiều ra REJECT thì nghi ngờ NACL. Tài liệu có ví dụ với ping: NACL cho phép ICMP vào nhưng không cho ra, flow log hiện một bản ghi ACCEPT cho gói ping đi vào và một bản ghi REJECT cho gói phản hồi.

Một lưu ý nhỏ: khi mở cổng 22 (SSH) hoặc 3389 (RDP), tài liệu khuyên chỉ cho phép các dải IP cụ thể. Đặt 0.0.0.0/0 nghĩa là ai cũng truy cập được vào instance qua cổng đó.

**Thứ tự kiểm tra mình gợi ý**

1. Ứng dụng có đang chạy và lắng nghe đúng cổng không.
2. Route tới Internet Gateway và public IP.
3. Security Group: có luật vào cho đúng cổng và đúng nguồn.
4. Network ACL: luật vào, luật ra (cổng tạm) và thứ tự số luật.
5. Vẫn chưa rõ thì chạy Reachability Analyzer hoặc xem Flow Logs.

Bạn hay gặp trường hợp nào: quên cổng tạm trong NACL, thiếu route, hay deny số nhỏ chặn nhầm? Cho mình biết nhé.

**Tài liệu tham khảo:**

- Control traffic to your AWS resources using security groups: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- Security group rules: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
- Control subnet traffic with network access control lists: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
- Custom network ACLs (ephemeral ports): https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html
- Default network ACL: https://docs.aws.amazon.com/vpc/latest/userguide/default-network-acl.html
- Enable internet access using an internet gateway: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- Flow log record examples (security group and network ACL rules): https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-records-examples.html
- What is Reachability Analyzer?: https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html

#AWS #AWSStudyGroup #FCAJ #AmazonVPC #SecurityGroup #NetworkACL