---
title: "Blog 3"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# ID token hay access token? Cái 401 trong test của mình do API Gateway trả hay do code của mình trả?

Bộ smoke test của workshop FCAJ có một đoạn gửi ID token của Cognito vào API (cả POST /sessions lẫn GET /sessions/{id}) và đòi nhận 401. Test chỉ kiểm mã 401, nên nó không cho mình biết cái 401 đó do API Gateway trả hay do code Lambda của mình trả. Mình đọc lại tài liệu để tìm câu trả lời và ghi lại ở đây. Phần lớn bài dựa trên tài liệu, chỗ nào mình chưa tự thử thì nói rõ, và cuối bài có cách để bạn tự thử.

Để dễ nhớ: ID token giống thẻ sinh viên, cho biết bạn là ai. Access token giống vé vào cổng, cho biết bạn được vào đâu.

![Hai loại token của Cognito đi vào API Gateway và các cách chặn ID token](/images/3-BlogsPosted/blog3-tokens.png)

**Đăng nhập: authorization code và PKCE**

Với ứng dụng chạy trên trình duyệt, nên dùng luồng authorization code kèm PKCE, và app client không có client secret (trình duyệt không giữ được bí mật). Workshop của mình dùng PKCE với phương thức S256: trình duyệt tạo code_verifier, băm SHA-256 thành code_challenge, chuyển người dùng sang trang đăng nhập của Cognito, nhận code ở địa chỉ callback rồi đổi code cùng code_verifier lấy token.

Kết quả có hai token mà bài này quan tâm: ID token và access token.

**Hai token khác nhau ở đâu**

- ID token: claim aud là ID của app client, token_use là id, và không có claim scope.
- Access token: claim client_id là ID của app client, token_use là access, và có claim scope.

Scope của access token phụ thuộc cách đăng nhập. Đăng nhập qua trang đăng nhập của Cognito thì token mang các scope bạn yêu cầu và app client cho phép (ví dụ openid hoặc scope của resource server). Đăng nhập bằng API của Cognito thì access token chỉ có scope aws.cognito.signin.user.admin. Tài liệu Cognito cũng dặn: hãy kiểm token_use để biết mình đang cầm ID token hay access token.

**JWT authorizer của HTTP API kiểm gì?**

Theo tài liệu API Gateway, authorizer kiểm bốn thứ:

- iss phải khớp issuer đã cấu hình.
- aud hoặc client_id phải khớp một phần tử trong danh sách audience (chỉ xét client_id khi token không có aud).
- exp còn hạn.
- scope hoặc scp: chỉ kiểm khi route có cấu hình authorizationScopes, và token phải có ít nhất một scope đó.

Chỗ này mình để ý một câu: tài liệu nói thẳng là không có cách chuẩn nào để phân biệt access token với các loại JWT khác, ví dụ ID token của OpenID Connect. Nếu bạn không định dùng ID token để ủy quyền API thì tài liệu khuyên bắt buộc scope trên route, hoặc cấu hình issuer, audience mà nhà cung cấp danh tính chỉ dùng cho access token.

**Vậy ID token có qua cổng không?**

Authorizer của mình chỉ có issuer và danh sách audience là các app client. ID token có aud chính là ID của app client, nằm trong danh sách, nên theo mô tả của tài liệu thì ID token cũng thỏa các điều kiện trên và đi qua được cổng. Đây là mình suy ra từ tài liệu, chưa tách riêng lớp authorizer để thử (cách thử ở cuối bài).

**Ba cách để API chỉ nhận access token**

Cách 1: đặt authorizationScopes cho route. ID token không có claim scope nên bị chặn ngay tại API Gateway, trước khi gọi backend. Nhớ liệt kê đủ các scope hợp lệ của mọi cách đăng nhập bạn dùng, vì token chỉ cần có một scope trong danh sách. Cách này tài liệu khuyên. Workshop của mình chưa đặt scope cho route, vì luồng đăng nhập bằng API của Cognito mà smoke test dùng không cấp scope openid (mình ghi chú ngay trong template), nên mình chưa thử cách này.

Cách 2: kiểm token_use trong backend. Với Lambda, đọc các claim mà authorizer đã xác thực (requestContext.authorizer.jwt.claims), chỉ nhận khi token_use là access, nếu không trả 401. Đây là cách mình dùng trong workshop, và cái test ở đầu bài là để bắt buộc đúng điều này.

Cách 3: dùng issuer hoặc audience mà nhà cung cấp danh tính chỉ dùng cho access token, hướng mà tài liệu API Gateway nêu. Với Cognito mình chưa thấy cách tương ứng.

Mình thấy nên kết hợp cách 1 và 2: một lớp chặn ở cổng, một lớp ở code.

**Cách tự thử (khoảng vài phút)**

- Giải mã hai token ngay trên máy của bạn (vài dòng code là đủ) để nhìn các claim aud, client_id, token_use và scope. Đừng dán token thật lên website lạ.
- Gọi API bằng ID token và so sánh nội dung phản hồi 401 với phản hồi 401 do code của bạn tự trả. Nếu khác nhau thì bạn biết lớp nào đã từ chối.
- Thêm authorizationScopes cho route rồi gọi lại bằng cả ID token và access token.

Các bạn đang chặn ID token ở API bằng scope trên route, kiểm token_use trong code, hay cách khác? Mình muốn nghe thêm.

**Tài liệu mình đã đọc:**

- Understanding the access token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html
- Understanding the ID token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html
- Authorization code grant with PKCE: https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html
- Control access to HTTP APIs with JWT authorizers: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html

#AWS #AWSStudyGroup #FCAJ #AmazonCognito #APIGateway #JWT