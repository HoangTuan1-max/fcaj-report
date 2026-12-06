---
title: "Blog 3"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# API GATEWAY CÓ PHÂN BIỆT ID TOKEN VÀ ACCESS TOKEN CỦA COGNITO KHÔNG? JWT AUTHORIZER CỦA HTTP API KIỂM GÌ VÀ AI CHẶN LOẠI TOKEN SAI

Bạn bảo vệ một HTTP API bằng Amazon Cognito và JWT authorizer của API Gateway, trình duyệt gửi token trong header Authorization. Nhưng gửi token nào? Cognito trả về cả ID token lẫn access token, cả hai đều là JWT cùng một issuer nên trông rất giống nhau. Bài này tổng hợp từ tài liệu chính thức của AWS hai loại token khác nhau ở đâu, JWT authorizer kiểm những gì, và có những cách nào để API chỉ chấp nhận access token.

Hầu hết bài dựa trên tài liệu. Chỗ nào mình chưa tự thử thì mình ghi rõ, và cuối bài có cách để bạn tự thử.

![Hai loại token của Cognito đi vào API Gateway và các cách chặn ID token](/images/3-BlogsPosted/blog3-tokens.png)

## [1] BỐI CẢNH: ĐĂNG NHẬP BẰNG AUTHORIZATION CODE VÀ PKCE

- Với ứng dụng chạy trên trình duyệt, nên dùng luồng authorization code kèm PKCE. App client không có client secret.
- Trình duyệt tạo code_verifier, băm SHA-256 thành code_challenge (phương thức S256), chuyển người dùng sang trang đăng nhập của Cognito, nhận code ở địa chỉ callback rồi đổi code cùng code_verifier lấy token tại token endpoint.
- Kết quả có hai token mà bài này quan tâm: ID token và access token.

## [2] HAI LOẠI TOKEN KHÁC NHAU Ở ĐÂU

- ID token dùng để biết người dùng là ai. Claim aud là ID của app client, token_use là id, và không có claim scope.
- Access token dùng để uỷ quyền gọi API. Claim client_id là ID của app client, token_use là access, và có claim scope. Scope phụ thuộc cách đăng nhập: đăng nhập qua trang đăng nhập của Cognito thì token mang các scope bạn yêu cầu và app client cho phép (ví dụ openid hoặc scope của resource server); đăng nhập bằng API của Cognito thì access token chỉ có scope aws.cognito.signin.user.admin.
- Tài liệu Cognito dặn: hãy kiểm token_use để biết mình đang cầm ID token hay access token.

## [3] JWT AUTHORIZER CỦA HTTP API KIỂM GÌ?

Theo tài liệu API Gateway, authorizer kiểm:

- iss phải khớp issuer đã cấu hình.
- aud hoặc client_id phải khớp một phần tử trong danh sách audience. Chỉ xét client_id khi token không có aud.
- exp còn hạn.
- scope hoặc scp: chỉ khi route cấu hình authorizationScopes, và token phải có ít nhất một scope đó.

Tài liệu nói thẳng là không có cách chuẩn nào để phân biệt access token với các loại JWT khác như ID token của OpenID Connect. Nếu bạn không định dùng ID token để uỷ quyền API thì tài liệu khuyên bắt buộc scope trên route, hoặc cấu hình issuer, audience mà nhà cung cấp danh tính chỉ dùng cho access token.

## [4] HỆ QUẢ

Với authorizer chỉ có issuer và danh sách audience là các app client: ID token có aud là ID app client, nằm trong danh sách, nên theo mô tả của tài liệu ID token cũng thỏa các điều kiện trên. Đây là suy ra từ tài liệu; mình chưa tách riêng lớp authorizer để thử (xem mục [6]).

## [5] CÁC CÁCH CHỈ CHẤP NHẬN ACCESS TOKEN

1. Đặt authorizationScopes cho route. ID token không có claim scope nên bị chặn ngay tại API Gateway, trước khi gọi backend. Hãy liệt kê đủ các scope hợp lệ của mọi cách đăng nhập bạn dùng, vì token chỉ cần có một scope trong danh sách. Cách này mình chưa thử.
2. Kiểm token_use trong backend. Với Lambda, đọc các claim mà authorizer đã xác thực (requestContext.authorizer.jwt.claims), chỉ chấp nhận khi token_use là access, nếu không trả 401. Đây là cách mình dùng trong workshop FCAJ: sau mỗi lần triển khai có test tự động gửi ID token và bắt buộc nhận 401.
3. Dùng issuer hoặc audience mà nhà cung cấp danh tính chỉ dùng cho access token, hướng mà tài liệu API Gateway nêu. Với Cognito mình chưa thấy cách tương ứng.

Nên kết hợp cách 1 và 2: một lớp chặn ở cổng, một lớp ở code.

## [6] CÁCH TỰ THỬ

- Giải mã hai token ngay trên máy của bạn (vài dòng code là đủ) để nhìn các claim aud, client_id, token_use và scope. Đừng dán token thật lên website lạ.
- Gọi API bằng ID token và so sánh nội dung phản hồi 401 với phản hồi 401 do code của bạn tự trả. Nếu khác nhau thì bạn biết lớp nào đã từ chối.
- Thêm authorizationScopes cho route rồi gọi lại bằng cả ID token và access token.

## [7] BÀI HỌC

- Hai loại token trông giống nhau, nên đừng mặc định authorizer phân biệt giúp.
- Chọn rõ chốt chặn: scope trên route, kiểm token_use trong code, hoặc cả hai.
- Viết test tự động gửi cả token sai lẫn token đúng. Đó là cách duy nhất để tin rằng cấu hình thật sự làm đúng điều bạn nghĩ.

Các bạn chặn ID token ở API bằng scope trên route, kiểm token_use trong code, hay cách khác? Mình muốn nghe thêm.

## [8] TÀI LIỆU THAM KHẢO

- Understanding the access token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html
- Understanding the ID token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html
- Authorization code grant with PKCE: https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html
- Control access to HTTP APIs with JWT authorizers: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonCognito #APIGateway #JWT #Serverless #Security