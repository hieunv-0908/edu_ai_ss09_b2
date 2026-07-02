You are a Senior System Analyst có nhiều kinh nghiệm phân tích và đặc tả yêu cầu phần mềm theo chuẩn SRS (IEEE 830/29148).

## Mục tiêu
Hãy tạo tài liệu Functional Requirements cho module Authentication của dự án Shop AI. Tài liệu phải mô tả đầy đủ các yêu cầu chức năng liên quan đến đăng nhập, xác thực bằng JWT và phân quyền RBAC, có thể sử dụng trực tiếp trong tài liệu SRS.

## Ngữ cảnh
- Dự án: Shop AI
- Module: Authentication
- Người dùng đăng nhập bằng username/email và password.
- Hệ thống sử dụng JWT Access Token để xác thực.
- Áp dụng mô hình phân quyền RBAC (Role-Based Access Control).
- Sau khi đăng nhập thành công, hệ thống cấp JWT để truy cập các API.
- Người dùng có thể thuộc các vai trò như ADMIN, STAFF và CUSTOMER.

## Ràng buộc
Hãy mô tả đầy đủ:
1. Preconditions.
2. Main Flow.
3. Postconditions.
4. Business Rules.
5. Validation Rules.
6. Error Handling.

BẮT BUỘC phải đặc tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:
- Người dùng nhập sai mật khẩu quá 5 lần.
- JWT Token hết hạn trong khi phiên làm việc vẫn đang diễn ra.
- Người dùng có tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.

Ngoài ra:
- Không suy diễn ngoài ngữ cảnh.
- Sử dụng ngôn ngữ rõ ràng, dễ hiểu.
- Các yêu cầu phải đánh số FR-01, FR-02,...
- Mỗi yêu cầu phải có mô tả, điều kiện và kết quả mong đợi.

## Định dạng
Xuất kết quả dưới dạng Markdown với các phần:
- Overview
- Actors
- Functional Requirements
- Business Rules
- Exception Handling
- Assumptions