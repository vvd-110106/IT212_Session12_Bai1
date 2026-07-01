# BÀI TẬP 01 - Kết quả phân tích nghiệp vụ mở tài khoản ngân hàng trực tuyến (eKYC)

## Kết quả Prompt 1: Phân tích hệ thống

Với vai trò là một **Senior Business Analyst** (FinTech & Digital Banking) có hơn **10 năm kinh nghiệm**, AI đã phân tích chi tiết quy trình số hóa mở tài khoản trực tuyến qua eKYC cho Ngân hàng số **ABC Bank**.

Nội dung phân tích bao gồm:

- **Actors** (Các tác nhân tham gia hệ thống).
- **Business Flow** (Luồng nghiệp vụ dưới dạng sơ đồ Mermaid và mô tả từng bước).
- **Functional Requirements** (Yêu cầu chức năng được phân chia theo từng module).
- **Non-Functional Requirements** (Yêu cầu phi chức năng về bảo mật, hiệu năng, độ sẵn sàng...).
- **Assumptions & Business Rules** (Các giả định và quy tắc nghiệp vụ theo quy định của Ngân hàng Nhà nước).

Toàn bộ nội dung được trình bày dưới dạng tài liệu **Business Requirement Document (BRD)** và lưu trong file:

`ekyc_business_analysis.md`

---

## Kết quả Prompt 2: User Story

AI đã xây dựng danh sách **User Stories** cho các chức năng chính của hệ thống eKYC và tích hợp trực tiếp vào tài liệu phân tích nghiệp vụ.

Các nhóm User Story gồm:

### Module Đăng ký & OTP

- US-01: Xác thực số điện thoại.
- US-02: Kiểm tra thông tin khách hàng đã tồn tại.

### Module Chụp ảnh & OCR

- US-03: Hỗ trợ chụp ảnh CCCD.
- US-04: Trích xuất thông tin bằng OCR.
- US-05: Cho phép chỉnh sửa các thông tin OCR nhận diện sai.

### Module Sinh trắc học

- US-06: Kiểm tra Liveness.
- US-07: Đối chiếu khuôn mặt với CCCD.

### Module Quản lý rủi ro

- US-08: Kiểm tra khách hàng trong danh sách AML/PEP.

### Module Phê duyệt

- US-09: Xử lý các hồ sơ cần kiểm tra thủ công.

### Module Cấp tài khoản

- US-10: Tự động cấp số tài khoản và gửi thông báo cho khách hàng.

Toàn bộ User Story được cập nhật trong tài liệu:

`ekyc_business_analysis.md`

---

## Kết quả Prompt 3: Use Case

AI đã xây dựng các **Use Case Specifications** theo đúng cấu trúc yêu cầu, bao gồm:

- Use Case Name
- Actor
- Mục đích
- Điều kiện trước
- Luồng chính
- Luồng thay thế
- Kết quả sau khi thực hiện

Các Use Case chính:

- **UC-01:** Xác thực OTP qua số điện thoại.
- **UC-02:** Xác thực giấy tờ tùy thân bằng OCR và phát hiện giấy tờ giả.
- **UC-03:** Xác thực sinh trắc học và đối chiếu khuôn mặt (Liveness Check & Face Match).
- **UC-04:** Phê duyệt hồ sơ eKYC thủ công.

Toàn bộ Use Case đã được cập nhật trong tài liệu:

`ekyc_business_analysis.md`