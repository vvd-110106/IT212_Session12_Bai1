# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ (BUSINESS REQUIREMENT DOCUMENT - BRD)
## DỰ ÁN: SỐ HÓA HOÀN TOÀN QUY TRÌNH MỞ TÀI KHOẢN TRỰC TUYẾN QUA eKYC (ABC BANK)

---

### GIỚI THIỆU CHUNG
Tài liệu này được xây dựng bởi **Senior Business Analyst (FinTech & Digital Banking)** nhằm mô tả chi tiết yêu cầu nghiệp vụ và kỹ thuật cho quy trình mở tài khoản trực tuyến 100% bằng giải pháp eKYC (Electronic Know Your Customer) tại Ngân hàng số ABC Bank. Mục tiêu tối thượng của dự án là tối ưu hóa tỷ lệ chuyển đổi khách hàng (Conversion Rate), giảm thiểu tỷ lệ bỏ cuộc (Drop-off Rate) xuống dưới 15%, đồng thời bảo đảm tuân thủ nghiêm ngặt các quy định của Ngân hàng Nhà nước Việt Nam (Thông tư 16/2020/TT-NHNN) và các tiêu chuẩn bảo mật an toàn thông tin cao nhất.

---

### 1. ACTORS (CÁC TÁC NHÂN THAM GIA HỆ THỐNG)

Dưới đây là danh sách và vai trò của các tác nhân (Actors) tham gia trực tiếp hoặc gián tiếp vào quy trình eKYC:

| Tác nhân | Loại tác nhân | Mô tả vai trò và trách nhiệm trong quy trình |
| :--- | :--- | :--- |
| **Khách hàng cá nhân (End-Customer)** | Người dùng (User) | Người trực tiếp sử dụng ứng dụng di động (Mobile App) để thực hiện đăng ký thông tin, chụp ảnh CCCD, quét sinh trắc học khuôn mặt nhằm mở tài khoản ngân hàng. |
| **Hệ thống eKYC Engine** | Hệ thống (System) | Hệ thống lõi xử lý AI/ML bao gồm:<br>- **OCR Engine**: Trích xuất dữ liệu từ ảnh chụp CCCD.<br>- **Liveness Check**: Xác định người thực hiện quét mặt là thực thể sống (người thật đang thao tác trực tiếp, chống tấn công giả mạo dạng ảnh in, video phát lại hoặc mặt nạ 3D).<br>- **Face Match**: So sánh ảnh chụp khuôn mặt trực tiếp với ảnh chân dung trên CCCD. |
| **Hệ thống Core Banking** | Hệ thống (System) | Hệ thống ngân hàng lõi chịu trách nhiệm kiểm tra trùng lặp thông tin khách hàng, tạo mã định danh khách hàng (CIF - Customer Information File), cấp số tài khoản và kích hoạt tài khoản trên hệ thống. |
| **Hệ thống AML & Risk Engine** | Hệ thống (System) | Hệ thống phòng chống rửa tiền (Anti-Money Laundering) và chấm điểm rủi ro. Thực hiện quét danh sách đen (Blacklist), danh sách người có ảnh hưởng chính trị (PEP), và chấm điểm gian lận hành vi (Fraud Score). |
| **BCA API (C06) / NFC Module** | Hệ thống (System) | Cổng kết nối xác thực thông tin căn cước công dân gắn chip với Cơ sở dữ liệu quốc gia về dân cư của Bộ Công An (nếu triển khai mức độ xác thực mức độ cao qua chip NFC). |
| **Nhân viên Kiểm soát (Ops / Compliance Officer)** | Người dùng (Internal) | Nhân viên thuộc phòng Vận hành/Tuân thủ của ABC Bank, sử dụng hệ thống Backoffice để kiểm tra và phê duyệt thủ công (Manual Review) đối với các hồ sơ nằm trong "vùng xám" (Grey Zone - nghi ngờ gian lận hoặc chất lượng hình ảnh kém). |
| **Hệ thống SMS/Email Gateway** | Hệ thống (System) | Dịch vụ gửi mã OTP xác thực và thông báo thông tin tài khoản thành công/thất bại cho khách hàng qua số điện thoại hoặc email. |

---

### 2. BUSINESS FLOW (LUỒNG NGHIỆP VỤ TỪNG BƯỚC)

#### 2.1. Sơ đồ Luồng nghiệp vụ tổng quát (Workflow Diagram)

```mermaid
graph TD
    Start([Khách hàng mở App ABC Bank]) --> Step1[Nhập SĐT & Xác thực OTP]
    Step1 --> Step2[Chụp ảnh 2 mặt CCCD]
    Step2 --> Step3{Hệ thống kiểm tra CCCD <br> OCR & Anti-Spoofing}
    
    Step3 -- Thất bại / Nghi ngờ giả mạo --> Reject[Thông báo lỗi / Yêu cầu chụp lại]
    Step3 -- Hợp lệ --> Step4[Quét khuôn mặt <br> Liveness Check]
    
    Step4 --> Step5{Đối chiếu khuôn mặt <br> Face Match & Liveness}
    
    Step5 -- Thất bại / Không khớp --> ReviewCheck{Thuộc vùng Grey Zone?}
    ReviewCheck -- Không / Rủi ro cao --> Reject
    ReviewCheck -- Có --> StepOps[Chuyển luồng Phê duyệt thủ công - Ops Portal]
    
    Step5 -- Hợp lệ hoàn toàn --> Step6[Khách hàng xác nhận & Bổ sung thông tin]
    Step6 --> Step7[Quét danh sách AML/PEP/Fraud]
    
    Step7 -- Trùng danh sách đen --> Reject
    Step7 -- Hợp lệ --> Step8[Core Banking: Tạo CIF & Số tài khoản]
    
    StepOps --> StepOpsVerify{Nhân viên duyệt?}
    StepOpsVerify -- Từ chối --> Reject
    StepOpsVerify -- Phê duyệt --> Step8
    
    Step8 --> Step9[Gửi SMS/Email thông báo thông tin tài khoản]
    Step9 --> End([Hoàn tất mở tài khoản])

    style Reject fill:#ffcccc,stroke:#ff0000,stroke-width:2px;
    style Step8 fill:#ccffcc,stroke:#00aa00,stroke-width:2px;
    style StepOps fill:#fff2cc,stroke:#d6b656,stroke-width:2px;
```

#### 2.2. Mô tả chi tiết các bước thực hiện (Happy Path)

1. **Bước 1: Khởi động & Xác thực số điện thoại**
   - Khách hàng chọn chức năng "Mở tài khoản bằng eKYC" trên ứng dụng ABC Bank.
   - Khách hàng nhập Số điện thoại cá nhân.
   - Hệ thống gửi mã OTP (6 chữ số) qua SMS. Khách hàng nhập chính xác mã OTP để xác thực số điện thoại chính chủ đang sở hữu.

2. **Bước 2: Cung cấp giấy tờ tùy thân (CCCD)**
   - Ứng dụng hướng dẫn khách hàng đưa CCCD vào khung camera.
   - Khách hàng chụp lần lượt **mặt trước** và **mặt sau** của CCCD.
   - Hệ thống chạy giải thuật phân tích ảnh để đảm bảo giấy tờ là thật (không bị lóa, mất góc, chụp từ màn hình thiết bị khác).

3. **Bước 3: Trích xuất thông tin tự động (OCR)**
   - Hệ thống eKYC Engine tự động quét và trích xuất dữ liệu: Họ và tên, Số CCCD, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Ngày hết hạn.
   - Kiểm tra thời hạn hiệu lực của giấy tờ.

4. **Bước 4: Quét khuôn mặt sinh trắc học (Liveness Check)**
   - Ứng dụng kích hoạt camera trước, hướng dẫn khách hàng đưa khuôn mặt vào hình oval.
   - Khách hàng thực hiện các chuyển động sinh học theo yêu cầu ngẫu nhiên từ hệ thống (ví dụ: quay trái, quay phải, nhìn thẳng, nháy mắt, mỉm cười).
   - Hệ thống ghi nhận luồng video ngắn để xác nhận thực thể sống (Liveness Detection).

5. **Bước 5: Đối chiếu sinh trắc học (Face Match)**
   - Hệ thống so khớp khuôn mặt vừa chụp ở bước 4 với ảnh chân dung trên CCCD được quét ở bước 2.
   - Trả ra tỷ lệ phần trăm khớp (Matching Score).

6. **Bước 6: Khách hàng xác nhận thông tin & Chọn dịch vụ**
   - Khách hàng xem lại các thông tin cá nhân đã được trích xuất qua OCR (cho phép chỉnh sửa các trường thông tin sai lệch do chất lượng ảnh).
   - Bổ sung thông tin theo yêu cầu pháp lý: Địa chỉ Email, Nghề nghiệp/Chức vụ, Chi nhánh mở tài khoản mong muốn.
   - Chọn loại tài khoản (Tài khoản số đẹp, tài khoản thường).

7. **Bước 7: Kiểm tra an ninh & Rủi ro (AML/Fraud Check)**
   - Hệ thống tự động gửi thông tin khách hàng sang dịch vụ AML để kiểm tra danh sách đen (Blacklist), danh sách rửa tiền, danh sách cấm vận toàn cầu hoặc danh sách cảnh báo nội bộ của ABC Bank.

8. **Bước 8: Cấp tài khoản tự động**
   - Core Banking thực hiện tạo mã CIF khách hàng.
   - Tạo số tài khoản thanh toán theo định dạng quy chuẩn của ABC Bank.
   - Đăng ký dịch vụ Digital Banking gắn liền với số điện thoại đăng ký.

9. **Bước 9: Thông báo và Bàn giao**
   - Ứng dụng hiển thị màn hình mở tài khoản thành công kèm theo Số tài khoản mới.
   - Hệ thống SMS/Email gửi thông tin xác nhận và hướng dẫn kích hoạt mật khẩu đăng nhập ứng dụng lần đầu.

---

### 3. FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG)

Yêu cầu chức năng được phân loại theo các module chính trong giải pháp:

#### 3.1. Module Đăng ký & Xác thực OTP (Onboarding & OTP Module)
- **FR-01.1**: Hệ thống cho phép người dùng nhập Số điện thoại và gửi mã OTP dạng SMS qua cổng SMS Brandname của ngân hàng.
- **FR-01.2**: Cho phép cấu hình thời gian hiệu lực của mã OTP (mặc định 120 giây) và số lần nhập sai tối đa (tối đa 3 lần).
- **FR-01.3**: Hệ thống phải tự động kiểm tra số điện thoại đăng ký đã tồn tại mã CIF hoạt động trên Core Banking hay chưa. Nếu đã tồn tại, hiển thị thông báo chuyển hướng sang luồng lấy lại mật khẩu hoặc liên hệ chi nhánh.

#### 3.2. Module Chụp ảnh & OCR CCCD (Document Verification & OCR)
- **FR-02.1**: Hệ thống phải cung cấp khung định hình camera (Overlay Grid) trên màn hình chụp ảnh để hướng dẫn người dùng đặt CCCD đúng khoảng cách.
- **FR-02.2**: Tự động nhận diện chất lượng ảnh chụp (đủ ánh sáng, không mờ, không lóa, không bị che khuất góc). Nếu ảnh không đạt, hiển thị cảnh báo ngay trên giao diện chụp để người dùng chụp lại trước khi gửi lên máy chủ.
- **FR-02.3**: OCR trích xuất chính xác tiếng Việt có dấu các trường dữ liệu bắt buộc trên CCCD: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày cấp, Ngày hết hạn.
- **FR-02.4**: Tự động phát hiện các loại giấy tờ không hợp lệ: Giấy tờ giả mạo (in lại, chụp từ màn hình điện thoại/máy tính khác, giấy tờ photo không công chứng), giấy tờ bị chỉnh sửa thông tin vật lý (cắt dán đè ảnh/chữ).

#### 3.3. Module Sinh trắc học khuôn mặt (Liveness & Face Match)
- **FR-03.1**: Thực hiện Liveness Check dạng Passive (không yêu cầu hành động) hoặc Active (yêu cầu khách hàng quay mặt trái/phải, gật đầu, nháy mắt) tùy thuộc cấu hình rủi ro thời gian thực.
- **FR-03.2**: Thực hiện so sánh ảnh chân dung trên CCCD và ảnh quét mặt trực tiếp. Trả về điểm số tin cậy (Confidence Score - %).
- **FR-03.3**: Ngăn chặn tuyệt đối các hình thức tấn công giả mạo (Presentation Attacks) bằng cách sử dụng ảnh chân dung in giấy, video ghi hình sẵn của người khác hoặc mặt nạ silicon/3D.

#### 3.4. Module Tích hợp & Kiểm tra điều kiện mở tài khoản (Integration & Risk Validation)
- **FR-04.1**: Tích hợp thời gian thực (Real-time API) với Core Banking để thực hiện truy vấn dữ liệu khách hàng.
- **FR-04.2**: Kết nối với hệ thống AML/PEP để tự động tra cứu xem họ tên và ngày sinh của khách hàng có nằm trong danh sách cấm vận/rửa tiền hay không.
- **FR-04.3**: Cho phép tích hợp NFC (đọc dữ liệu chip của CCCD thông qua cảm biến NFC của điện thoại thông minh) nhằm tăng mức độ xác thực khi ngân hàng yêu cầu.

#### 3.5. Module Quản trị & Duyệt thủ công (Ops Dashboard / Backoffice Portal)
- **FR-05.1**: Cung cấp giao diện Web dành cho bộ phận Kiểm soát viên (Operations Team) để rà soát các hồ sơ cần xử lý thủ công (Maker-Checker).
- **FR-05.2**: Hiển thị chi tiết hồ sơ eKYC bị chuyển luồng kiểm duyệt: ảnh chụp CCCD, ảnh selfie, các điểm nghi ngờ do AI phát hiện, điểm số khớp khuôn mặt (Face Match Score) và lý do hồ sơ bị chuyển luồng.
- **FR-05.3**: Cho phép Kiểm soát viên phê duyệt (Approve) hoặc Từ chối (Reject) kèm lý do cụ thể. Khi thực hiện hành động, hệ thống tự động đồng bộ trạng thái về Core Banking để tạo/hủy tài khoản và gửi thông báo cho khách hàng.

---

### 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Để đảm bảo hệ thống vận hành an toàn, tin cậy trong môi trường tài chính, các yêu cầu phi chức năng sau cần được đáp ứng:

#### 4.1. Security & Compliance (Bảo mật & Tuân thủ pháp lý)
- **NFR-SEC.1**: Toàn bộ dữ liệu truyền tải giữa Mobile App, Server eKYC và Core Banking phải được mã hóa bằng giao thức HTTPS với chứng chỉ TLS tối thiểu phiên bản 1.3.
- **NFR-SEC.2**: Dữ liệu nhạy cảm cá nhân lưu trữ dưới cơ sở dữ liệu (PII - Personally Identifiable Information như Số CCCD, Ảnh chân dung, SĐT, Email) phải được mã hóa bằng thuật toán AES-256.
- **NFR-SEC.3**: Tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân tại Việt Nam. Không lưu giữ hình ảnh sinh trắc học và giấy tờ tùy thân của khách hàng trên thiết bị di động sau khi luồng đăng ký hoàn tất.
- **NFR-SEC.4**: Ứng dụng Mobile App phải tích hợp cơ chế chống gỡ lỗi (Anti-debugging), chống dịch ngược (Anti-tampering) và phát hiện thiết bị đã bị Root/Jailbreak. Nếu phát hiện thiết bị không an toàn, lập tức từ chối ứng dụng hoạt động.

#### 4.2. Performance (Hiệu năng hệ thống)
- **NFR-PER.1**: Thời gian xử lý OCR trích xuất dữ liệu không quá 2.0 giây cho một giao dịch trong điều kiện mạng thông thường.
- **NFR-PER.2**: Thời gian xử lý Face Matching và Liveness Check tối đa không quá 3.0 giây.
- **NFR-PER.3**: Khả năng chịu tải của hệ thống (Throughput) tối thiểu đạt 500 yêu cầu eKYC đồng thời (TPS - Transactions Per Second) vào giờ cao điểm mà không xảy ra hiện tượng trễ hoặc treo hệ thống.
- **NFR-PER.4**: Tỷ lệ bỏ cuộc kỹ thuật (tải trang chậm, lỗi kết nối API giữa app và server) phải dưới 2%.

#### 4.3. Reliability & Availability (Độ tin cậy & Độ sẵn sàng)
- **NFR-REL.1**: Độ sẵn sàng của hệ thống eKYC (System Availability) phải đạt tối thiểu 99.9% (Uptime 24/7/365). Thời gian downtime tối đa trong năm không quá 8.76 giờ.
- **NFR-REL.2**: Khả năng phục hồi sau thảm họa (Disaster Recovery): Hệ thống hoạt động theo mô hình Active-Active tại 2 trung tâm dữ liệu độc lập (DC và DR). Thời gian chuyển mạch tự động khi 1 DC gặp sự cố (RTO - Recovery Time Objective) phải nhỏ hơn 5 phút. Tỷ lệ mất mát dữ liệu (RPO - Recovery Point Objective) bằng 0.

#### 4.4. Usability & Accessibility (Trải nghiệm & Khả năng tiếp cận)
- **NFR-USA.1**: Ứng dụng phải tự động phát hiện ngôn ngữ thiết bị và hỗ trợ tối thiểu 2 ngôn ngữ: Tiếng Việt và Tiếng Anh.
- **NFR-USA.2**: Quy trình eKYC phải được thiết kế tối giản, tối đa không quá 5 màn hình tương tác từ lúc bắt đầu chụp CCCD đến khi hoàn tất nhận số tài khoản.
- **NFR-USA.3**: Có hiển thị thanh tiến trình (Progress Bar) trực quan để khách hàng biết họ đang ở bước nào trong quy trình.

---

### 5. ASSUMPTIONS & BUSINESS RULES (GIẢ ĐỊNH & QUY TẮC NGHIỆP VỤ)

#### 5.1. Giả định nghiệp vụ (Assumptions)
- **ASM-01**: Khách hàng sử dụng điện thoại thông minh (Smartphone) có camera hoạt động tốt với độ phân giải tối thiểu từ 5 Megapixel trở lên và hệ điều hành được hỗ trợ (iOS phiên bản 14+ hoặc Android phiên bản 9+).
- **ASM-02**: Thiết bị của khách hàng có kết nối mạng Internet ổn định (3G/4G/5G hoặc Wifi tốc độ tối thiểu 5 Mbps) trong suốt quá trình thực hiện eKYC.
- **ASM-03**: Hệ thống API của bên thứ ba (Cổng thông tin Bộ Công An hoặc nhà mạng viễn thông cung cấp dịch vụ tra cứu thông tin) hoạt động ổn định và có thời gian phản hồi (Response Time) dưới 1.5 giây.

#### 5.2. Quy tắc nghiệp vụ (Business Rules)

| Mã quy tắc | Tên quy tắc nghiệp vụ | Chi tiết quy định áp dụng |
| :--- | :--- | :--- |
| **BR-01** | **Giới hạn độ tuổi** | Khách hàng đăng ký mở tài khoản trực tuyến tự động qua eKYC phải từ đủ 15 tuổi trở lên (dựa trên ngày sinh trắc học trích xuất từ CCCD so với ngày hiện tại). Khách hàng dưới 15 tuổi hoặc mất năng lực hành vi dân sự bắt buộc phải đến quầy giao dịch cùng người giám hộ hợp pháp. |
| **BR-02** | **Loại giấy tờ hợp lệ** | Hệ thống chỉ chấp nhận Căn cước công dân (CCCD) còn hiệu lực sử dụng tại thời điểm đăng ký. Không chấp nhận Chứng minh nhân dân cũ (9 số, 12 số không gắn chip), Hộ chiếu (Passport) hoặc Bằng lái xe cho luồng mở tài khoản trực tuyến tự động này. |
| **BR-03** | **Độ trùng khớp sinh trắc học** | Ngưỡng tin cậy chấp nhận (Acceptance Threshold) đối với Face Match tối thiểu phải đạt **85%**. <br>- **Matching Score >= 85%**: Tự động phê duyệt (Auto-approve) nếu các bước khác đều hợp lệ.<br>- **Matching Score từ 70% đến < 85%**: Chuyển luồng Phê duyệt thủ công (Manual Review).<br>- **Matching Score < 70%**: Từ chối trực tiếp (Auto-reject). |
| **BR-04** | **Tính duy nhất thông tin** | Mỗi số CCCD và mỗi Số điện thoại chỉ được đăng ký duy nhất một mã Khách hàng (CIF) tại ABC Bank. Nếu phát hiện CCCD hoặc SĐT đã tồn tại, hệ thống phải dừng quy trình và thông báo lỗi. |
| **BR-05** | **Hạn mức tài khoản eKYC** | Tài khoản thanh toán mở qua hình thức eKYC (chưa xác minh trực tiếp tại quầy giao dịch) sẽ được áp dụng hạn mức giao dịch mặc định theo đúng Thông tư 16/2020/TT-NHNN:<br>- **Hạn mức giao dịch ghi nợ tối đa (Debit Limit)**: Không quá **100 triệu VNĐ/tháng/khách hàng**.<br>- Khách hàng muốn nâng hạn mức giao dịch bắt buộc phải thực hiện định danh bổ sung bằng NFC (xác thực chip CCCD với BCA) hoặc đến trực tiếp Chi nhánh/Phòng giao dịch của ABC Bank để xác minh chữ ký và thông tin trực tiếp. |
| **BR-06** | **Thời gian chờ phê duyệt thủ công** | Đối với các hồ sơ rơi vào luồng Duyệt thủ công (Manual Review), thời gian xử lý của Kiểm soát viên cam kết tối đa là **15 phút** trong giờ làm việc hành chính (8h00 - 17h00 từ Thứ Hai đến Thứ Sáu). Quá thời gian này, hệ thống sẽ gửi cảnh báo nội bộ (SLA Breach Alert) tới Trưởng bộ phận Vận hành. |

---

### 6. USER STORIES (DANH SÁCH USER STORY CHO CÁC CHỨC NĂNG CHÍNH)

Dưới đây là danh sách các User Story chuẩn hóa dành cho đội ngũ phát triển (Developers) và kiểm thử (QA/QC), được phân loại theo từng cấu phần chính của hệ thống eKYC:

#### 6.1. Module Đăng ký & Xác thực OTP
*   **US-01: Xác thực số điện thoại**
    *   **As a** Khách hàng cá nhân,
    *   **I want** nhập số điện thoại và nhận mã xác thực OTP qua SMS,
    *   **So that** tôi có thể xác minh quyền sở hữu số điện thoại của mình và bảo mật quy trình mở tài khoản.
*   **US-02: Kiểm tra trùng lặp thông tin**
    *   **As a** Khách hàng cá nhân,
    *   **I want** hệ thống tự động kiểm tra xem thông tin số điện thoại của tôi đã đăng ký tài khoản tại ABC Bank chưa,
    *   **So that** tôi tránh được việc đăng ký trùng lặp và có thể nhận hướng dẫn đăng nhập ngay nếu đã có tài khoản.

#### 6.2. Module Chụp ảnh & Trích xuất OCR
*   **US-03: Chụp ảnh giấy tờ tùy thân**
    *   **As a** Khách hàng cá nhân,
    *   **I want** ứng dụng hiển thị khung định hình trực quan và tự động kiểm tra chất lượng ảnh chụp CCCD (độ sáng, góc chụp),
    *   **So that** tôi có thể cung cấp hình ảnh giấy tờ đạt chuẩn ngay từ lần đầu tiên, giảm thiểu số lần phải chụp lại.
*   **US-04: Tự động trích xuất thông tin (OCR)**
    *   **As a** Khách hàng cá nhân,
    *   **I want** hệ thống tự động nhận diện và điền đầy đủ các thông tin cá nhân từ CCCD vào biểu mẫu đăng ký,
    *   **So that** tôi không phải nhập liệu thủ công bằng tay, giúp tiết kiệm thời gian và hạn chế sai sót.
*   **US-05: Chỉnh sửa thông tin OCR bị nhận diện sai**
    *   **As a** Khách hàng cá nhân,
    *   **I want** có thể chỉnh sửa lại các trường thông tin không nhạy cảm (như địa chỉ liên lạc, email) khi OCR nhận diện chưa chuẩn xác,
    *   **So that** thông tin đăng ký của tôi trên hệ thống ngân hàng là hoàn toàn chính xác.

#### 6.3. Module Sinh trắc học & Đối chiếu khuôn mặt
*   **US-06: Xác thực khuôn mặt người thật (Liveness Check)**
    *   **As a** Khách hàng cá nhân,
    *   **I want** ứng dụng hướng dẫn tôi thực hiện các cử động khuôn mặt đơn giản trước camera,
    *   **So that** hệ thống xác nhận tôi là thực thể sống đang thực hiện giao dịch, ngăn chặn kẻ xấu sử dụng ảnh hoặc video giả mạo tôi.
*   **US-07: Đối chiếu khuôn mặt (Face Matching)**
    *   **As a** Khách hàng cá nhân,
    *   **I want** hệ thống đối chiếu ngay lập tức khuôn mặt của tôi với ảnh chân dung trên CCCD,
    *   **So that** danh tính của tôi được xác thực chính xác và tôi có thể tiếp tục tiến trình mở tài khoản một cách an toàn.

#### 6.4. Module Quản lý rủi ro & Phòng chống gian lận
*   **US-08: Quét danh sách đen (AML/PEP Screening)**
    *   **As a** Nhân viên Quản lý Rủi ro (Risk Officer),
    *   **I want** hệ thống tự động tra cứu dữ liệu khách hàng mới trên các danh sách AML và PEP toàn cầu trong thời gian thực,
    *   **So that** ngân hàng ngăn chặn kịp thời các đối tượng rủi ro cao mở tài khoản và tuân thủ đúng quy định phòng chống rửa tiền.

#### 6.5. Module Duyệt thủ công (Manual Review)
*   **US-09: Xử lý hồ sơ nghi ngờ trên Dashboard**
    *   **As a** Kiểm soát viên vận hành (Ops Officer),
    *   **I want** truy cập một trang quản trị tập trung hiển thị các hồ sơ eKYC bị cảnh báo lỗi hoặc có điểm đối chiếu khuôn mặt thấp,
    *   **So that** tôi có thể kiểm tra trực quan hình ảnh và đưa ra quyết định phê duyệt hoặc từ chối một cách nhanh chóng.

#### 6.6. Module Kích hoạt & Cấp số tài khoản
*   **US-10: Tự động cấp số tài khoản và thông báo**
    *   **As a** Khách hàng cá nhân,
    *   **I want** nhận ngay số tài khoản mới cùng thông tin đăng nhập dịch vụ ngân hàng số qua SMS/Email sau khi hồ sơ eKYC được duyệt thành công,
    *   **So that** tôi có thể bắt đầu nạp tiền và thực hiện các giao dịch thanh toán trực tuyến ngay lập tức.

---

### 7. USE CASES SPECIFICATION (ĐẶC TẢ USE CASE HỆ THỐNG)

Dưới đây là đặc tả các Use Case chính trong quy trình mở tài khoản trực tuyến qua eKYC được trình bày dưới dạng bảng chi tiết để phục vụ phân tích kỹ thuật:

#### 7.1. UC-01: Xác thực OTP qua Số điện thoại
| Thuộc tính | Chi tiết mô tả |
| :--- | :--- |
| **Use Case Name** | **UC-01: Xác thực OTP qua Số điện thoại** |
| **Actor** | Khách hàng cá nhân, SMS Gateway |
| **Mục đích** | Xác minh khách hàng sở hữu hợp pháp số điện thoại đăng ký và tạo phiên làm việc (Session) bảo mật. |
| **Điều kiện trước** | Khách hàng đã mở ứng dụng ABC Bank thành công và chọn "Mở tài khoản trực tuyến". |
| **Luồng chính (Main Flow)** | 1. Khách hàng nhập Số điện thoại và nhấn "Tiếp tục".<br>2. Hệ thống kiểm tra điều kiện đăng ký của Số điện thoại.<br>3. Hệ thống tạo mã OTP (6 chữ số) và yêu cầu SMS Gateway gửi tới SĐT khách hàng.<br>4. Khách hàng nhận OTP và nhập mã lên màn hình ứng dụng.<br>5. Hệ thống xác thực mã trùng khớp và còn hiệu lực.<br>6. Hệ thống chuyển khách hàng sang màn hình chụp giấy tờ tùy thân. |
| **Luồng thay thế (Alternative Flow)** | - **Alt 1.1 (SĐT đã đăng ký tài khoản)**: Tại bước 2, nếu phát hiện SĐT đã liên kết với CIF hoạt động, hệ thống hiển thị thông báo: *"Số điện thoại đã được đăng ký. Vui lòng đăng nhập hoặc chọn Quên mật khẩu"* và kết thúc luồng.<br>- **Alt 1.2 (Nhập sai OTP)**: Tại bước 4, nếu khách hàng nhập sai OTP, hệ thống báo lỗi và cho phép nhập lại. Nếu sai quá 3 lần liên tiếp, khóa phiên đăng ký của SĐT này trong 24 giờ.<br>- **Alt 1.3 (OTP quá hạn)**: Nếu quá 120 giây khách hàng chưa nhập, OTP hết hạn. Khách hàng nhấn "Gửi lại OTP" để hệ thống tạo mã mới. |
| **Kết quả sau thực hiện** | Số điện thoại được xác thực thành công. Giao dịch được cấp một Session ID để theo dõi trạng thái eKYC. |

---

#### 7.2. UC-02: Xác thực Giấy tờ tùy thân (OCR & Fake Document Detection)
| Thuộc tính | Chi tiết mô tả |
| :--- | :--- |
| **Use Case Name** | **UC-02: Xác thực Giấy tờ tùy thân (OCR & Fake Document Detection)** |
| **Actor** | Khách hàng cá nhân, eKYC Engine (OCR & Anti-Spoofing Subsystem) |
| **Mục đích** | Thu thập hình ảnh CCCD, trích xuất dữ liệu tự động và phát hiện các dấu hiệu giả mạo giấy tờ tùy thân. |
| **Điều kiện trước** | Khách hàng đã hoàn thành xác thực OTP (UC-01) thành công. |
| **Luồng chính (Main Flow)** | 1. Khách hàng chụp ảnh mặt trước của CCCD.<br>2. Khách hàng chụp ảnh mặt sau của CCCD.<br>3. Hệ thống gửi 2 ảnh chụp lên eKYC Engine để phân tích độ rõ nét và tính toàn vẹn (không mất góc, không lóa).<br>4. OCR Engine trích xuất dữ liệu ký tự và điền vào biểu mẫu thông tin khách hàng.<br>5. Hệ thống hiển thị kết quả trích xuất để khách hàng rà soát.<br>6. Khách hàng xác nhận thông tin chính xác và nhấn "Tiếp tục". |
| **Luồng thay thế (Alternative Flow)** | - **Alt 2.1 (Ảnh chụp không đạt chất lượng)**: Tại bước 3, nếu hệ thống phát hiện ảnh bị mờ, lóa hoặc mất góc, ứng dụng sẽ báo lỗi cụ thể (ví dụ: *"Ảnh bị lóa sáng, vui lòng chụp lại"*) và yêu cầu chụp lại mặt đó.<br>- **Alt 2.2 (Phát hiện giấy tờ giả mạo/không hợp lệ)**: Tại bước 3, nếu eKYC Engine phát hiện ảnh chụp là giấy tờ giả (giấy tờ photo, chụp lại qua màn hình, hoặc bị tẩy xóa chỉnh sửa vật lý), hệ thống ghi nhận mã lỗi "Fraud Document Detected", hiển thị thông báo từ chối dịch vụ và kết thúc luồng. |
| **Kết quả sau thực hiện** | Dữ liệu cá nhân của khách hàng được trích xuất hoàn toàn và lưu trữ tạm thời trong Session đăng ký. |

---

#### 7.3. UC-03: Xác thực Sinh trắc học & Đối chiếu khuôn mặt (Liveness Check & Face Match)
| Thuộc tính | Chi tiết mô tả |
| :--- | :--- |
| **Use Case Name** | **UC-03: Xác thực Sinh trắc học & Đối chiếu khuôn mặt (Liveness Check & Face Match)** |
| **Actor** | Khách hàng cá nhân, eKYC Engine (Liveness & Face Match Subsystem) |
| **Mục đích** | Đảm bảo người đang thao tác là chủ nhân thực sự của giấy tờ tùy thân đã chụp, phòng ngừa gian lận giả mạo danh tính. |
| **Điều kiện trước** | Khách hàng đã hoàn tất việc trích xuất và xác nhận thông tin giấy tờ tùy thân (UC-02). |
| **Luồng chính (Main Flow)** | 1. Hệ thống yêu cầu quyền truy cập camera trước của thiết bị.<br>2. Khách hàng đưa khuôn mặt vào khu vực định vị và thực hiện các động tác sinh học ngẫu nhiên (chớp mắt, quay đầu, mỉm cười) theo hướng dẫn trên màn hình.<br>3. eKYC Engine kiểm tra thực thể sống (Liveness Check) dựa trên luồng dữ liệu video thu được.<br>4. Hệ thống thực hiện đối chiếu (Face Match) khuôn mặt chụp trực tiếp với ảnh chân dung trích xuất từ CCCD.<br>5. Kết quả trả về điểm số khớp (Matching Score) đạt trên ngưỡng cấu hình tối thiểu (>=85%).<br>6. Hệ thống thông báo xác thực thành công và chuyển sang bước đăng ký thông tin bổ sung. |
| **Luồng thay thế (Alternative Flow)** | - **Alt 3.1 (Liveness Check thất bại)**: Tại bước 3, nếu hệ thống phát hiện hành vi giả mạo (sử dụng ảnh in sẵn, video phát lại hoặc mặt nạ giả lập), hệ thống hiển thị thông báo từ chối đăng ký và lưu log gian lận.<br>- **Alt 3.2 (Face Match Score nằm trong vùng nghi ngờ - Grey Zone từ 70% đến <85%)**: Tại bước 5, nếu điểm khớp không đạt ngưỡng tự động duyệt nhưng vẫn đạt mức tối thiểu cho phép rà soát, hệ thống ghi nhận trạng thái hồ sơ là "Chờ duyệt thủ công" (Pending Ops) và tiếp tục cho phép khách hàng hoàn thành các thông tin bổ sung trước khi đẩy vào hàng đợi duyệt.<br>- **Alt 3.3 (Face Match Score quá thấp <70%)**: Hệ thống từ chối mở tài khoản trực tiếp và hướng dẫn khách hàng ra quầy giao dịch để định danh trực tiếp. |
| **Kết quả sau thực hiện** | Nhận dạng khuôn mặt của khách hàng được xác thực thành công và đối chiếu đồng bộ với giấy tờ. |

---

#### 7.4. UC-04: Phê duyệt hồ sơ eKYC thủ công (Manual Review / Fallback Flow)
| Thuộc tính | Chi tiết mô tả |
| :--- | :--- |
| **Use Case Name** | **UC-04: Phê duyệt hồ sơ eKYC thủ công (Manual Review / Fallback Flow)** |
| **Actor** | Kiểm soát viên vận hành (Ops Officer), Hệ thống Backoffice Portal |
| **Mục đích** | Rà soát và đưa ra phán quyết cuối cùng đối với các hồ sơ eKYC không tự động vượt qua vòng đối chiếu tự động nhưng nằm trong khoảng rủi ro cho phép kiểm duyệt thủ công. |
| **Điều kiện trước** | Hồ sơ của khách hàng hoàn tất đăng ký thông tin bổ sung nhưng bị đánh dấu trạng thái "Chờ duyệt thủ công" do điểm Face Match thấp (70% - 85%) hoặc lỗi chất lượng OCR. |
| **Luồng chính (Main Flow)** | 1. Kiểm soát viên đăng nhập vào hệ thống Backoffice Portal và truy cập danh sách hàng đợi hồ sơ eKYC đang chờ xử lý.<br>2. Kiểm soát viên chọn xem chi tiết một hồ sơ.<br>3. Hệ thống hiển thị song song ảnh chân dung trên CCCD, ảnh selfie quét trực tiếp, điểm khớp khuôn mặt và các cảnh báo chi tiết từ AI.<br>4. Kiểm soát viên kiểm tra đối chiếu trực quan bằng mắt thường.<br>5. Kiểm soát viên xác định thông tin trùng khớp hoàn toàn, chọn hành động "Phê duyệt" (Approve).<br>6. Hệ thống cập nhật trạng thái hồ sơ thành "Thành công" và kích hoạt tiến trình tạo tài khoản tự động trên Core Banking. |
| **Luồng thay thế (Alternative Flow)** | - **Alt 4.1 (Kiểm soát viên từ chối hồ sơ)**: Tại bước 5, nếu phát hiện khuôn mặt thực tế khác biệt rõ rệt so với CCCD hoặc thông tin OCR bị sai lệch nghiêm trọng không thể sửa chữa, Kiểm soát viên chọn hành động "Từ chối" (Reject), chọn lý do lỗi tương ứng (ví dụ: *"Ảnh chân dung không khớp giấy tờ"*). Hệ thống gửi thông báo từ chối mở tài khoản cho khách hàng. |
| **Kết quả sau thực hiện** | Trạng thái hồ sơ eKYC được quyết định rõ ràng (Thành công hoặc Bị Từ chối), hệ thống tự động kích hoạt các tiến trình nghiệp vụ tiếp theo. |

---

**Tài liệu kết thúc.**  
*Người lập: Senior Business Analyst (FinTech / Digital Onboarding Team - ABC Bank)*  
*Ngày lập: 01/07/2026*
