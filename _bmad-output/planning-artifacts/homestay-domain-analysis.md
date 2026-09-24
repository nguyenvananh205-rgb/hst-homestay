# Phân Tích Domain: Vận Hành Homestay (Multi-property, 1-3 căn, 4-6 phòng/căn)

## 0. Tổng quan Domain

### 0.1. Giới thiệu domain

**Vận hành Homestay (Homestay Operations)** là lĩnh vực kinh doanh lưu trú quy mô nhỏ, mang tính cá nhân hóa cao hơn khách sạn, thường tận dụng nhà ở/biệt thự/villa được cải tạo thành các phòng cho thuê ngắn hạn. Trong bối cảnh bài toán của bạn — chủ sở hữu vận hành **1-3 căn homestay, mỗi căn 4-6 phòng** — đây là mô hình "micro hospitality chain": quy mô nhỏ nhưng đã bắt đầu phát sinh vấn đề **đa điểm (multi-property)**, khiến việc quản lý thủ công qua sổ sách/Excel/Zalo trở nên rủi ro cao (double booking, thất thoát doanh thu, khó kiểm soát dòng tiền, khó chăm sóc khách vì thông tin nằm rải rác nhiều nơi).

Đặc điểm nổi bật của domain:
- **Kênh phân phối đa dạng**: khách có thể đặt qua OTA (Booking.com, Agoda, Airbnb), qua Fanpage/Zalo trực tiếp, qua giới thiệu (walk-in, referral), hoặc qua website riêng — đòi hỏi đồng bộ tồn phòng (inventory) giữa các kênh để tránh **overbooking**.
- **Vòng đời booking phức tạp**: từ khách xem phòng → giữ chỗ → đặt cọc → xác nhận → check-in → lưu trú → check-out → đánh giá/hậu mãi.
- **Vận hành thực địa (housekeeping)**: dọn phòng, giặt ủi, bảo trì thiết bị, quản lý vật tư tiêu hao (dầu gội, nước uống, khăn...).
- **Tính thời vụ cao**: giá phòng biến động theo mùa cao điểm/thấp điểm, cuối tuần, lễ Tết → cần cơ chế định giá linh hoạt (dynamic pricing).
- **Yếu tố pháp lý địa phương**: đăng ký lưu trú với công an khu vực (bắt buộc tại VN), thuế khoán hộ kinh doanh cá thể.
- **Tương tác khách hàng chủ động**: khách hàng ngày nay kỳ vọng có thể tự tra cứu thông tin phòng, giá, tình trạng trống và **tự đặt phòng (self-service booking)** mà không cần chat qua lại với chủ nhà — đây chính là nhu cầu cốt lõi bạn đang muốn giải quyết.

### 0.2. Bảng thuật ngữ quan trọng

| # | Thuật ngữ | Giải thích |
|---|-----------|------------|
| 1 | **Property** | Một căn homestay cụ thể (địa chỉ, số phòng, tiện ích riêng) |
| 2 | **Room/Unit** | Một phòng cho thuê trong property (có mã phòng, loại phòng, sức chứa) |
| 3 | **Room Type** | Loại phòng (Standard, Deluxe, Family...) với giá và tiện ích khác nhau |
| 4 | **Rate Plan / Bảng giá** | Chính sách giá theo loại phòng, theo mùa, theo ngày trong tuần |
| 5 | **Availability / Tồn phòng** | Trạng thái phòng còn trống hay đã được đặt tại một thời điểm |
| 6 | **Booking** | Bản ghi đặt phòng đã có trong hệ thống, gắn với trạng thái cụ thể (Pending/Confirmed/...). *Phân biệt với Reservation: Reservation là hành vi/ý định giữ chỗ mang tính tạm thời; Booking là bản ghi giao dịch cụ thể. Tài liệu này dùng "Booking" xuyên suốt.* |
| 7 | **Booking Status** | Trạng thái đơn: Pending (chờ xác nhận), Confirmed, Checked-in, Checked-out, Cancelled, No-show |
| 8 | **Channel Manager** | Công cụ đồng bộ tồn phòng & giá giữa nhiều kênh OTA để tránh overbooking |
| 9 | **OTA (Online Travel Agency)** | Kênh phân phối trực tuyến: Booking.com, Agoda, Airbnb, Traveloka... |
| 10 | **PMS (Property Management System)** | Phần mềm quản lý vận hành property: booking, phòng, khách, thanh toán |
| 11 | **Overbooking** | Nhận đặt phòng vượt quá số phòng thực có do không đồng bộ tồn phòng |
| 12 | **Check-in / Check-out** | Thời điểm khách nhận phòng / trả phòng |
| 13 | **Khung giờ lưu trú (Stay Slot)** | Loại hình lưu trú theo khung giờ cố định, áp dụng thay cho "đêm" truyền thống: **Ban ngày** (10:00–19:00), **Buổi tối** (14:00–23:00), **Qua đêm** (14:00–12:00 hôm sau) |
| 14 | **Cancellation Policy** | Chính sách hủy phòng, hoàn/không hoàn theo thời điểm hủy |
| 15 | **Housekeeping** | Công việc dọn dẹp, chuẩn bị phòng giữa các lượt khách |
| 16 | **Occupancy Rate / Công suất phòng** | Tỷ lệ phòng đã bán trên tổng số phòng khả dụng trong kỳ |
| 17 | **ADR (Average Daily Rate)** | Giá phòng bình quân mỗi đêm **đã bán** = Tổng doanh thu phòng ÷ Số phòng đã bán |
| 18 | **RevPAR (Revenue per Available Room)** | Doanh thu bình quân trên **mỗi phòng khả dụng** (kể cả phòng trống) = ADR × Occupancy Rate. *Phân biệt với ADR: ADR chỉ tính trên phòng có khách, RevPAR phản ánh cả hiệu quả lấp đầy* |
| 19 | **Dynamic Pricing** | Điều chỉnh giá phòng linh hoạt theo nhu cầu, mùa vụ, ngày lễ |
| 20 | **Guest Profile / Hồ sơ khách** | Thông tin khách hàng: lịch sử lưu trú, sở thích, giấy tờ tùy thân (GTTT) |
| 21 | **Đăng ký tạm trú** | Thủ tục bắt buộc khai báo lưu trú với công an địa phương tại VN |
| 22 | **Xác minh danh tính song song (Non-blocking Verification)** | Việc kiểm tra GTTT diễn ra **song song, không chặn** quy trình xác nhận booking — booking được Confirmed ngay khi thanh toán thành công, việc xác minh GTTT xử lý độc lập sau đó |
| 23 | **Minimum Length of Stay (MinLOS)** | Số đêm tối thiểu bắt buộc khi đặt phòng (thường áp dụng cuối tuần/lễ) |

### 0.3. Các nhóm phần mềm quản lý vận hành homestay phổ biến

| Nhóm phần mềm | Chức năng chính | Ví dụ tại VN/quốc tế |
|---|---|---|
| **PMS (Property Management System)** | Quản lý booking, phòng, khách, hóa đơn, báo cáo | ezCloudhotel, Hotelrunner, Little Hotelier, Cloudbeds |
| **Channel Manager** | Đồng bộ giá & tồn phòng giữa các OTA | SiteMinder, Hotelrunner, ezCloud Channel Manager |
| **Booking Engine** | Widget/website cho khách tự đặt phòng trực tiếp | Cloudbeds Booking Engine, tích hợp riêng trên website |
| **CRM du lịch** | Quản lý hồ sơ khách, chăm sóc, marketing lại | HubSpot, Zalo OA, các CRM tích hợp trong PMS |
| **Kế toán/thuế** | Quản lý thu chi, xuất hóa đơn, khai thuế hộ kinh doanh | MISA, Excel tùy chỉnh |
| **Chatbot/Zalo OA tự động** | Trả lời tự động thông tin phòng, giá, đặt chỗ qua chat | Zalo OA + chatbot, Botify, Fchat |

### 0.4. Câu hỏi xác nhận

Bạn xác nhận hiện đang **vận hành hoàn toàn thủ công** (sổ sách, Excel, Zalo) — nghĩa là **chưa có bất kỳ phần mềm PMS/Channel Manager nào**, đúng không? Nếu đúng, mình sẽ định hướng phân tích và thiết kế giải pháp theo hướng **xây mới từ đầu** (greenfield), ưu tiên 2 nhu cầu chính bạn nêu ra:
1. **Hệ thống vận hành nội bộ** (quản lý phòng, booking, khách, dọn phòng... cho 1-3 property)
2. **Cổng thông tin/kênh tự phục vụ cho khách** (xem phòng trống, giá, chủ động đặt phòng mà không cần nhắn tin qua lại)

---
✅ **Đã hoàn thành Bước 0.** Bạn có muốn mình tiếp tục sang **Bước 1: Business Model Canvas** không, hay cần bổ sung/điều chỉnh gì ở Bước 0 trước?

## 1. Business Model Canvas

> Bối cảnh: Chủ vận hành 1-3 homestay, mỗi căn 4-6 phòng, hiện thủ công qua sổ sách/Excel/Zalo. Mapping từng yếu tố sang nhu cầu phần mềm.

### 1.1. Customer Segments (Phân khúc khách hàng)
- Khách du lịch cá nhân/nhóm bạn (leisure, đặt ngắn ngày 1-3 đêm)
- Gia đình đi nghỉ dưỡng cuối tuần (cần phòng gia đình, 4-6 khách)
- Khách công tác ngắn ngày (business, đặt gấp, ít mặc cả)
- Khách đặt theo nhóm lớn (team building, đặt nguyên căn/nhiều phòng)
- Khách nước ngoài đặt qua OTA (Booking.com, Airbnb, Agoda)

**→ Phần mềm cần:** phân loại nguồn khách (kênh đến), lưu hồ sơ khách (guest profile) để cá nhân hóa & remarketing.

### 1.2. Value Propositions (Giá trị cốt lõi)
- Không gian riêng tư, ấm cúng hơn khách sạn, giá hợp lý cho nhóm/gia đình
- Vị trí đặc trưng (view đẹp, gần điểm du lịch)
- Trải nghiệm cá nhân hóa: chủ nhà tư vấn trực tiếp, linh hoạt giờ giấc
- **Đặt phòng nhanh, minh bạch**: khách xem được phòng trống thực tế, giá rõ ràng, chủ động đặt không cần chờ phản hồi

**→ Phần mềm cần:** cổng tự phục vụ (self-service portal) hiển thị đúng tồn phòng thời gian thực, giá minh bạch theo ngày.

### 1.3. Channels (Kênh tiếp cận & phân phối)

> **Cập nhật theo thực tế vận hành:** Kênh chính là **bán trực tiếp**, kênh OTA có tồn tại nhưng **tỷ trọng thấp** (phụ, không phải chủ lực):
- **Zalo (cá nhân/OA)**: khách nhắn hỏi thông tin, được tư vấn và chốt đặt phòng — *kênh chính*
- **Website riêng**: khách xem thông tin phòng/giá, có thể đặt trực tiếp — *kênh chính, mục tiêu tự phục vụ*
- **Facebook & TikTok**: kênh *tiếp cận/quảng bá* (inbox, comment) — khách được **hướng dẫn chuyển sang Zalo hoặc Website để đặt phòng chính thức**
- **OTA (Airbnb, Booking.com)**: có sử dụng nhưng **số lượng booking ít**, đóng vai trò kênh phụ/dự phòng, không phải nguồn khách chính
- Truyền miệng/giới thiệu (referral)

**Phễu kênh (funnel):**
```
Facebook / TikTok (nội dung, quảng cáo)
        ↓ (inbox/comment hỏi thông tin)
   Hướng dẫn đặt phòng
        ↓
   Zalo (tư vấn, chốt đơn)  hoặc  Website (tự tra cứu & đặt)
        ↓
   Booking được tạo trong hệ thống  ←──  OTA (Airbnb/Booking.com — kênh phụ, ít booking)
```

**Lưu ý rủi ro quan trọng:** Dù OTA chiếm tỷ trọng nhỏ, hệ thống **vẫn cần cơ chế đồng bộ tồn phòng** giữa OTA và kênh trực tiếp — vì chỉ cần 1 booking từ Airbnb trùng với 1 booking từ Website/Zalo cùng ngày là đã xảy ra **double booking**, gây mất uy tín. Với quy mô nhỏ (1-3 property), có thể xử lý bằng 1 trong 2 cách:
- **(a)** Đồng bộ thủ công có kiểm soát: khi có booking từ OTA, admin cập nhật ngay vào hệ thống nội bộ để "khóa" ngày đó khỏi Website/Zalo
- **(b)** Tích hợp Channel Manager ở giai đoạn sau (khi OTA tăng trưởng) để tự động hóa 2 chiều

**→ Phần mềm cần:**
- **Booking Engine trên Website**: cho khách tự xem phòng trống, giá, và đặt phòng chủ động — mục tiêu cốt lõi
- **Tích hợp/hỗ trợ Zalo**: đặt qua tư vấn viên vẫn ghi nhận vào cùng hệ thống tồn phòng
- **Module nhập booking thủ công từ OTA** (giai đoạn đầu): cho phép admin nhập nhanh 1 booking từ Airbnb/Booking.com vào hệ thống để khóa lịch, tránh trùng
- Thiết kế kiến trúc **mở**, sẵn sàng tích hợp Channel Manager/API OTA khi kênh này phát triển hơn

### 1.4. Customer Relationships (Quan hệ khách hàng)
- Tư vấn trực tiếp qua Zalo/điện thoại trước khi đặt
- Chăm sóc trong lúc lưu trú (hỗ trợ tại chỗ, dịch vụ thêm)
- Follow-up sau lưu trú: xin đánh giá, ưu đãi quay lại (loyalty)

**→ Phần mềm cần:** CRM nhẹ lưu lịch sử khách, tự động gửi tin nhắn xác nhận/nhắc lịch/cảm ơn, chương trình khách quen (giảm giá lần sau).

### 1.5. Revenue Streams (Dòng doanh thu) — *chi tiết công thức*
- **Doanh thu phòng** = Σ (Số đêm bán) × (Giá phòng/đêm theo rate plan áp dụng)
  - Giá phòng/đêm thay đổi theo: loại phòng, mùa (cao điểm/thấp điểm), ngày trong tuần (cuối tuần +X%), số lượng khách vượt tiêu chuẩn (phụ thu)
- **Doanh thu dịch vụ tại chỗ** = Σ (Số lượng món/dịch vụ) × (Đơn giá) — thực tế chỉ gồm: **menu đồ ăn** (khách gọi trong lúc lưu trú) và **khăn tắm thêm ngoài định mức phòng**. Đây **không phải upsell trong luồng đặt phòng online** — khách phát sinh nhu cầu và thanh toán trực tiếp tại homestay (chuyển khoản hoặc tiền mặt) ngay khi nhận đồ, không cộng vào tổng tiền booking ban đầu
- **Phí phạt/phụ thu** = phí hủy trễ (theo % cancellation policy) + chi phí vật tư phát sinh nếu khách làm hư hỏng tài sản (được ghi nhận vào chi phí vật tư, không phải một dòng doanh thu riêng)
- Doanh thu ròng sau hoa hồng OTA = Doanh thu phòng qua OTA × (1 - % hoa hồng OTA, thường 15-20%)

**→ Phần mềm cần:** engine tính giá phòng theo rate plan/mùa (không gộp dịch vụ tại chỗ vào giá booking), module ghi nhận thanh toán tại chỗ riêng biệt (menu đồ ăn, khăn tắm thêm), báo cáo doanh thu theo kênh (để biết kênh nào lời nhất sau hoa hồng).

### 1.6. Key Resources (Nguồn lực chính)
- Bất động sản (1-3 căn nhà/villa đã cải tạo)
- Nội thất, tiện nghi trong phòng
- Nhân sự: lễ tân/quản lý, nhân viên dọn phòng, bảo trì
- Vốn lưu động (đặt cọc nhà cung cấp, chi phí vận hành)
- Dữ liệu khách hàng & lịch sử booking

### 1.7. Key Activities (Hoạt động chính) — *chi tiết từng hoạt động*
| Hoạt động | Chi tiết | Mapping phần mềm |
|---|---|---|
| Quản lý tồn phòng & giá | Cập nhật phòng trống, điều chỉnh giá theo mùa trên tất cả kênh | Channel Manager, Rate Management |
| Tiếp nhận & xử lý booking | Nhận yêu cầu, xác nhận, thu cọc, gửi thông tin check-in | Booking Engine, PMS |
| Check-in/check-out | Xác minh giấy tờ, giao/nhận phòng, đăng ký tạm trú | Module Check-in, tích hợp khai báo tạm trú |
| Housekeeping | Lên lịch dọn phòng giữa các lượt khách, kiểm tra vật tư | Module Housekeeping/Task |
| Chăm sóc khách trong lưu trú | Hỗ trợ yêu cầu phát sinh, cung cấp menu đồ ăn/khăn tắm thêm — thanh toán ngay tại chỗ | Module CSKH/ticket nội bộ, module ghi nhận thanh toán tại chỗ |
| Thu chi & báo cáo | Ghi nhận thanh toán, đối soát OTA, báo cáo doanh thu | Module Kế toán/Báo cáo |
| Marketing & remarketing | Đăng bài, trả lời tin nhắn, gửi ưu đãi khách cũ | CRM, tích hợp Zalo OA/Fanpage |

### 1.8. Key Partners (Đối tác chính) — *quy trình phối hợp*
| Đối tác | Vai trò | Quy trình phối hợp |
|---|---|---|
| OTA (Booking.com, Agoda, Airbnb) | Kênh phân phối, mang khách | Đồng bộ tồn phòng 2 chiều qua Channel Manager, đối soát hoa hồng định kỳ |
| Đơn vị giặt ủi ngoài (không cố định) | Giặt đồ khó sạch, tổng vệ sinh định kỳ | Chỉ phát sinh **~1 lần/tháng** khi cần; việc giặt ga/khăn hàng ngày do Housekeeper tự xử lý bằng máy giặt/sấy có sẵn tại từng homestay, không qua đối tác ngoài |
| Nhân viên dọn phòng (part-time/cộng tác) | Vệ sinh phòng | Nhận task qua app/Zalo, xác nhận hoàn thành có ảnh |
| Đơn vị vận chuyển/tour local | Dịch vụ đưa đón, tour | Nhận yêu cầu từ khách, chuyển đối tác, tính hoa hồng nếu có |
| Công an khu vực | Quản lý tạm trú | Khai báo tạm trú online/offline theo quy định |
| Ngân hàng/ví điện tử | Thu tiền đặt cọc, thanh toán | Đối soát giao dịch chuyển khoản, QR code |

### 1.9. Cost Structure (Cơ cấu chi phí) — *công thức chi tiết*
- **Chi phí cố định** = Tiền thuê/khấu hao bất động sản + Lương nhân viên cố định + Chi phí điện nước cơ bản + Phí phần mềm (nếu có)
- **Chi phí biến đổi theo booking** = (Chi phí dọn phòng/lượt × số lượt khách) + (Chi phí vật tư tiêu hao/lượt × số lượt khách) + (Hoa hồng OTA × doanh thu qua OTA) + (Phí giao dịch thanh toán × giá trị giao dịch)
- **Chi phí bảo trì & sửa chữa** = định kỳ + phát sinh (hư hỏng do khách)
- **Chi phí marketing** = quảng cáo Facebook/Zalo + hoa hồng cộng tác viên (nếu có)

**→ Phần mềm cần:** module theo dõi chi phí theo property/phòng, tính lợi nhuận ròng từng booking sau khi trừ chi phí biến đổi.

---
✅ **Đã hoàn thành Bước 1.** Bạn muốn tiếp tục sang **Bước 2: Lean Canvas** không, hay cần điều chỉnh gì ở Bước 1?

## 2. Lean Canvas

> Lean Canvas tập trung vào vấn đề - giải pháp - khách hàng, giúp làm rõ bài toán cốt lõi cần giải quyết bằng phần mềm. Mỗi mục có cột "Chức năng phần mềm cần có".

| Mục Lean Canvas | Nội dung | Chức năng phần mềm cần có |
|---|---|---|
| **1. Problem (Vấn đề)** | 1. Quản lý thủ công qua Excel/sổ sách/Zalo dễ nhầm lẫn, sai sót khi có 1-3 property (nhiều file, nhiều nguồn dữ liệu)<br>2. Rủi ro **trùng lịch đặt phòng (double booking)** khi booking đến từ nhiều kênh (Zalo, Web) mà không có 1 nguồn dữ liệu tồn phòng duy nhất<br>3. Khách hàng phải **chờ nhắn tin qua lại** mới biết phòng còn trống hay không, mất thời gian cả 2 bên, dễ mất khách vì phản hồi chậm (đặc biệt ngoài giờ hành chính)<br>4. Khó theo dõi công nợ, đặt cọc, doanh thu theo từng property một cách tổng hợp<br>5. Khó lên lịch dọn phòng (housekeeping) đồng bộ, dễ sót phòng chưa dọn kịp giờ khách mới đến<br>6. Không lưu được lịch sử/hồ sơ khách để chăm sóc lại (khách cũ quay lại phải hỏi lại từ đầu) | — |
| **2. Existing Alternatives (Giải pháp hiện tại)** | Excel để ghi lịch phòng thủ công, sổ tay ghi chép, Zalo để trao đổi và xác nhận đặt phòng, chuyển khoản ngân hàng để xác nhận đặt cọc | — |
| **3. Solution (Giải pháp)** | 1. Hệ thống quản lý tồn phòng tập trung (1 nguồn dữ liệu duy nhất) cho tất cả property & phòng<br>2. Cổng tự phục vụ (Website) cho khách **tự xem phòng trống + giá theo thời gian thực và tự đặt phòng chủ động**, không cần chờ chat<br>3. Module xác nhận & quản lý booking (kể cả booking chốt qua Zalo) đổ chung vào 1 hệ thống<br>4. Module lịch dọn phòng tự động sinh task theo lịch check-out/check-in<br>5. Module lưu hồ sơ & lịch sử khách hàng để chăm sóc lại | Booking Engine (Web), Room/Inventory Management, Booking Management, Housekeeping Task Management, Guest CRM |
| **4. Key Metrics (Chỉ số đo lường)** | - Tỷ lệ lấp đầy phòng (Occupancy Rate) theo từng property<br>- Doanh thu/phòng/tháng (RevPAR)<br>- Số booking tạo qua Website tự phục vụ so với qua Zalo (đo hiệu quả self-service)<br>- Tỷ lệ hủy phòng, tỷ lệ khách quay lại (repeat guest rate)<br>- Thời gian phản hồi trung bình khi khách hỏi (nếu vẫn qua Zalo)<br>- Số lượng/tỷ lệ lỗi trùng lịch (double booking) | Dashboard báo cáo, module thống kê theo property/kênh |
| **5. Unique Value Proposition (Giá trị khác biệt)** | "Đặt phòng chủ động, minh bạch, không cần chờ" — khách tự tra cứu và chốt phòng ngay trên Website mọi lúc (kể cả ngoài giờ), trong khi chủ vẫn giữ được kênh tư vấn qua Zalo cho khách cần hỗ trợ thêm. Đồng thời chủ homestay có 1 hệ thống duy nhất quản lý toàn bộ 1-3 property thay vì rải rác nhiều file | Website Booking Engine + Backend PMS đồng bộ real-time |
| **6. Channels (Kênh tiếp cận)** | Facebook & TikTok (quảng bá, dẫn khách) → Zalo (tư vấn) / Website (tự đặt) → Hệ thống booking nội bộ | Tích hợp link đặt phòng trên Website vào bio/content FB-TikTok, chatbot/Zalo OA hỗ trợ dẫn link đặt phòng |
| **7. Customer Segments (Phân khúc khách hàng)** | Khách lẻ/nhóm bạn đi chơi ngắn ngày, gia đình cuối tuần, khách công tác, nhóm lớn (team building) — chủ yếu khách trong nước tiếp cận qua mạng xã hội | Phân loại nguồn khách trong hệ thống để đo hiệu quả kênh |
| **8. Cost Structure** | Chi phí xây dựng & vận hành hệ thống (hosting, phát triển), chi phí vận hành thực địa (dọn phòng, vật tư), chi phí quảng cáo FB/TikTok, không phát sinh hoa hồng OTA (do bán trực tiếp) | Module theo dõi chi phí vận hành & marketing |
| **9. Revenue Streams** | Doanh thu phòng (100% giữ lại, không mất hoa hồng OTA — thanh toán đủ trước check-in), doanh thu dịch vụ tại chỗ (menu đồ ăn, khăn tắm thêm — thanh toán ngay khi nhận) | Module tính giá tự động theo rate plan; module ghi nhận thanh toán tại chỗ riêng biệt, không gộp vào booking |

### Nhận xét quan trọng
So với mô hình có OTA, việc bán trực tiếp qua Zalo/Web giúp chủ **giữ lại 100% doanh thu** (không mất 15-20% hoa hồng), nhưng đổi lại **gánh toàn bộ trách nhiệm marketing & vận hành hệ thống đặt phòng** — đây chính là lý do một **Booking Engine tự phục vụ tốt trên Website** trở thành yếu tố sống còn của mô hình này, vì nó thay thế vai trò "hạ tầng đặt phòng" mà OTA vốn cung cấp sẵn.

---
✅ **Đã hoàn thành Bước 2.** Bạn muốn tiếp tục sang **Bước 3: Quy trình End-to-End** không?

## 3. Quy trình End-to-End (E2E)

> Mô tả các quy trình vận hành chính từ đầu đến cuối, làm cơ sở xác định chức năng hệ thống và các điểm rủi ro cần kiểm soát.

### 3.1. Quy trình đặt phòng qua kênh trực tiếp (Zalo / Website) — *Quy trình chính*

> **Cập nhật mô hình vận hành (quan trọng):** Khác với thiết kế trước, quy trình đặt phòng qua Website được đơn giản hóa để **tối ưu tốc độ chuyển đổi (conversion)**: sau khi khách nhập thông tin cá nhân bắt buộc (họ tên, SĐT, thông tin GTTT), luồng đi **thẳng sang bước thanh toán**. **Thanh toán thành công → booking Confirmed ngay lập tức** — việc xác minh GTTT (kiểm tra ảnh đã có/hợp lệ chưa) diễn ra **song song, không phải bước bắt buộc phải "pass" trong quy trình đặt phòng**. CSKH sẽ xử lý xác minh sau đó (liên hệ Zalo nếu thiếu ảnh) hoặc đối chiếu khi khách đến nhận phòng.

```mermaid
flowchart TD
    A[Khách xem nội dung trên FB/TikTok] --> B{Kênh chuyển đổi}
    B -->|Inbox/Comment| C[Được hướng dẫn qua Zalo hoặc Website]
    C --> D1[Zalo: Nhắn tin hỏi phòng trống]
    C --> D2[Website: Tự tra cứu phòng trống trên Booking Engine]
    D1 --> E1[CSKH kiểm tra tồn phòng trong hệ thống]
    D2 --> E2[Hệ thống hiển thị real-time phòng trống + giá]
    E1 --> F[Khách chọn phòng, khung giờ/ngày ở, số khách]
    E2 --> F
    F --> G[Hệ thống/CSKH tạo booking - trạng thái Pending, áp dụng soft-hold]
    G --> H[Khách nhập thông tin cá nhân bắt buộc: Họ tên, SĐT, thông tin GTTT]
    H --> I{Khách đã có Guest Profile từ trước?}
    I -->|Có, tái sử dụng| J[Hệ thống tự điền lại thông tin đã lưu]
    I -->|Chưa có| K[Ghi nhận thông tin mới vào Guest Profile]
    J --> L[Chuyển thẳng sang bước Thanh toán]
    K --> L
    L --> M{Khách thanh toán đủ 100%?}
    M -->|Thành công, trong hạn| N[Booking chuyển Confirmed NGAY - khóa phòng trong hệ thống]
    M -->|Không thanh toán, quá hạn| O[Hủy booking - Cancelled, nhả phòng]
    N --> P[(Song song - không chặn luồng) CSKH nhận booking mới, kiểm tra đã có ảnh GTTT chưa?]
    P -->|Đã có, còn hiệu lực| Q[Đánh dấu Đã xác minh]
    P -->|Chưa có/thiếu ảnh| R[CSKH liên hệ khách qua Zalo để xin ảnh GTTT, lưu vào Guest Profile]
    R --> Q
    N --> S[Gửi hướng dẫn check-in cho khách - dặn liên hệ Zalo CSKH để nhận mật khẩu khi gần đến giờ nhận phòng]
    S --> T[Chờ đến ngày check-in]
```

**Điểm rủi ro cần kiểm soát:**
- Giữa bước F (chọn phòng) và G (tạo booking): nếu 2 khách cùng thao tác gần như đồng thời trên 2 kênh khác nhau → cần cơ chế **khóa tạm thời (soft-hold)** khi booking đang `Pending`.
- **Vì xác minh GTTT không còn là điều kiện bắt buộc để Confirmed**, rủi ro nhận khách không đúng danh tính tăng lên so với thiết kế trước — cần bù đắp bằng: (a) CSKH chủ động rà soát booking mới thiếu ảnh GTTT và liên hệ sớm, và (b) tận dụng thời điểm khách liên hệ Zalo xin mật khẩu lúc đến nơi như một **điểm đối chiếu cuối** nếu vẫn chưa xác minh xong trước đó.
- Cần cơ chế **cảnh báo/nhắc việc cho CSKH** khi có booking `Confirmed` mà vẫn chưa có ảnh GTTT và đã gần đến giờ check-in, để tránh bỏ sót đến sát giờ khách đến.

### 3.2. Quy trình đặt phòng qua OTA (Airbnb/Booking.com) — *Quy trình phụ, tỷ trọng thấp*

> **Lưu ý về thanh toán:** Khác với kênh trực tiếp, với booking qua OTA, **OTA đóng vai trò bên thứ 3 chịu trách nhiệm thu tiền khách và đảm bảo thanh toán** — chủ homestay không thu tiền trực tiếp từ khách mà nhận tiền từ OTA **vào cuối kỳ đối soát, sau khi đã khấu trừ hoa hồng và các khoản phí theo quy định của OTA**. Vì vậy booking từ OTA được coi là "đã đảm bảo thanh toán" ngay khi ghi nhận.
>
> **Lưu ý về đồng bộ dữ liệu:** Có 2 chế độ, tùy khả năng kỹ thuật đạt được ở giai đoạn triển khai (xem giải thích ở phần trả lời câu hỏi): **(a) Tự động qua API/Channel Manager** (khuyến nghị, ưu tiên khi khả thi) hoặc **(b) Thủ công** (fallback khi chưa có tích hợp API). Nên thiết kế hệ thống hỗ trợ cả 2 chế độ song song.

```mermaid
flowchart TD
    A[Khách đặt phòng trên Airbnb/Booking.com] --> B{Có tích hợp API/Channel Manager?}
    B -->|Có| C1[Hệ thống tự động nhận webhook/API từ OTA]
    C1 --> D1[Tự động đồng bộ booking vào hệ thống quản lý - Manage Booking]
    D1 --> E1[Gửi thông báo đẩy cho Admin/Staff được phân quyền để rà soát]
    B -->|Chưa có, fallback thủ công| C2[Admin/Staff nhận thông báo qua email/app OTA]
    C2 --> D2[Admin/Staff tự nhập booking vào hệ thống nội bộ]
    E1 --> F[Hệ thống khóa phòng/ngày tương ứng]
    D2 --> F
    F --> G{Trùng với booking đã có từ kênh trực tiếp?}
    G -->|Trùng - Double booking| H[Admin xử lý: đổi phòng/liên hệ khách thương lượng]
    G -->|Không trùng| I[Booking OTA được xác nhận - Confirmed, đánh dấu Thanh toán do OTA đảm bảo]
    I --> J[Gửi hướng dẫn check-in cho khách qua kênh liên hệ của OTA/Zalo nếu có - dặn liên hệ CSKH gần giờ nhận phòng]
    J --> K[Chờ đến ngày check-in]
    K --> L[Cuối kỳ: Đối soát công nợ với OTA - đối chiếu doanh thu đã khấu trừ hoa hồng/phí]
```

**Điểm rủi ro cần kiểm soát:**
- Ở chế độ thủ công: độ trễ giữa lúc khách đặt trên OTA (bước A) và lúc Admin/Staff nhập vào hệ thống nội bộ là **cửa sổ rủi ro double-booking** — cần nhập nhanh nhất có thể. Ở chế độ tự động (API), rủi ro này giảm đáng kể vì đồng bộ gần như tức thời.
- Cần **phân quyền rõ ai được nhận thông báo booking OTA mới** (Admin/Staff cụ thể) để tránh bỏ sót khi không có ai theo dõi email/app OTA thường xuyên — đây là lý do chế độ tự động có thông báo đẩy trực tiếp vào hệ thống quan trọng hơn so với chỉ dựa vào email.
- Cần theo dõi công nợ với OTA riêng biệt (khoản phải thu, chưa thực nhận) để không nhầm lẫn với doanh thu đã thực nhận từ kênh trực tiếp trong báo cáo dòng tiền.

### 3.3. Quy trình Check-in (Không có lễ tân tại chỗ)

> **Cập nhật quan trọng về cơ chế mật khẩu:** Mật khẩu/mã cửa **không do hệ thống tự động sinh và gửi**. Đây là **thông số cài đặt vật lý riêng cho từng homestay/phòng, do CSKH/Staff tự cấu hình trên thiết bị khóa** (không qua API tự động). Trong hướng dẫn check-in gửi cho khách, hệ thống chỉ hướng dẫn: **khách chủ động liên hệ số Zalo CSKH khi gần đến giờ nhận phòng (hoặc khi đã đến nơi) để nhận mật khẩu**. Hệ thống chỉ đóng vai trò **nhắc việc nội bộ cho CSKH** (trước giờ check-in dự kiến khoảng **20-60 phút**, cấu hình được), để CSKH chủ động sẵn sàng phản hồi khi khách liên hệ — không tự động đẩy mật khẩu ra ngoài.

```mermaid
flowchart TD
    A[Booking đã Confirmed] --> B[Hệ thống gửi hướng dẫn check-in cho khách ngay khi Confirmed]
    B --> C["Nội dung hướng dẫn: Liên hệ Zalo CSKH [số Zalo] khi gần đến giờ nhận phòng để nhận mật khẩu"]
    C --> D[Hệ thống lên lịch nhắc việc nội bộ cho CSKH - trước giờ check-in 20-60 phút, cấu hình được]
    D --> E[Đến thời điểm nhắc việc, CSKH nhận thông báo trong hệ thống]
    E --> F{Booking đã đủ điều kiện an tâm chưa - đã xác minh GTTT?}
    F -->|Chưa| G[CSKH tranh thủ xác minh/xin ảnh GTTT qua Zalo trước khi khách đến]
    F -->|Đã có| H[CSKH sẵn sàng chờ khách liên hệ]
    G --> H
    H --> I[Khách liên hệ Zalo CSKH khi gần đến/đã đến nơi]
    I --> J[CSKH xác nhận thông tin booking, đối chiếu GTTT nếu chưa xác minh trước đó]
    J --> K[CSKH gửi mật khẩu đã cài đặt sẵn cho phòng đó qua Zalo]
    K --> L[Khách tự mở cửa bằng mật khẩu]
    L --> M{Khách gặp vấn đề khi vào phòng?}
    M -->|Có| N[CSKH điều phối Housekeeper tại chỗ hỗ trợ]
    M -->|Không| O[Khách vào phòng thành công]
    N --> O
    O --> P[CSKH cập nhật trạng thái booking: Checked-in]
    P --> Q{Cần khai báo tạm trú?}
    Q -->|Có| R[CSKH khai báo tạm trú với công an khu vực từ thông tin Guest Profile]
    Q -->|Không áp dụng| S[Bỏ qua]
```

**Điểm rủi ro cần kiểm soát:**
| Rủi ro | Mô tả | Đề xuất kiểm soát |
|---|---|---|
| Khách không chủ động liên hệ Zalo đúng lúc | Khách đến nơi mà quên/không biết phải chủ động nhắn Zalo để lấy mật khẩu | Hướng dẫn check-in cần rõ ràng, dễ thấy; cân nhắc gửi thêm 1 tin nhắc nhở tự động cho khách (không phải mật khẩu) trong khung 20-60 phút trước giờ nhận phòng |
| CSKH không phản hồi kịp khi khách liên hệ | Khách chờ lâu vì CSKH bận xử lý nhiều booking cùng lúc (cuối tuần đông khách) | Cảnh báo nhắc việc nội bộ giúp CSKH chủ động trước; cần quy trình phân công/trực ca rõ ràng nếu nhiều booking trùng khung giờ |
| GTTT chưa xác minh xong khi khách đã đến | Vì xác minh GTTT không chặn Confirmed, có thể khách đến nơi mà CSKH vẫn chưa xác minh | Bước J (đối chiếu GTTT) là **điểm chốt cuối cùng** trước khi gửi mật khẩu — CSKH cần đối chiếu nhanh tại đây nếu chưa làm trước đó |
| Sự cố khóa cửa điện tử/cơ học | Khách không mở được cửa dù có đúng mật khẩu | CSKH điều phối Housekeeper tại chỗ hỗ trợ trực tiếp |
| Mật khẩu cài đặt thủ công dễ sai sót/không đồng bộ giữa các phòng | Vì mật khẩu không sinh tự động qua hệ thống mà do Staff tự cấu hình trên thiết bị, dễ nhầm phòng/mật khẩu cũ chưa đổi | Cần một nơi lưu trạng thái mật khẩu hiện tại của từng phòng (dù không tự động, vẫn nên có bảng tra cứu nội bộ để CSKH không nhầm) |

**So sánh với thiết kế trước đó:** Thiết kế ban đầu giả định hệ thống **tự động sinh & gửi mật khẩu qua API khóa điện tử** — đây là mô hình "full automation". Thực tế vận hành hiện tại là **"staff-in-the-loop"**: hệ thống chỉ hỗ trợ nhắc việc và quản lý thông tin, còn việc cấp mật khẩu vẫn cần con người (CSKH) thực hiện thủ công theo yêu cầu của khách. Đây là điểm quan trọng ảnh hưởng tới kiến trúc kỹ thuật ở Bước 6 — **không cần đầu tư API khóa điện tử tự động ở giai đoạn này**, có thể để ngỏ như hướng mở rộng sau.

### 3.4. Quy trình lưu trú & chăm sóc khách

> **Lưu ý:** Trong phòng chỉ trang bị sẵn nước uống (không có add-on đồ ăn/dịch vụ nào khác tính phí sẵn). Các dịch vụ phát sinh trong lưu trú chỉ gồm **2 loại**: (1) gọi món theo **menu đồ ăn**, (2) mua thêm **khăn tắm** ngoài định mức phòng. Khách nhận dịch vụ và **thanh toán ngay tại homestay** bằng chuyển khoản hoặc tiền mặt — không cộng dồn vào hóa đơn booking.

```mermaid
flowchart TD
    A[Khách lưu trú] --> B{Phát sinh yêu cầu?}
    B -->|Gọi món theo menu đồ ăn / mua thêm khăn tắm| C[Khách nhắn Zalo cho CSKH đặt dịch vụ]
    C --> D[CSKH điều phối Housekeeper tại cơ sở chuẩn bị/giao đồ]
    D --> E[Khách nhận đồ, thanh toán ngay - chuyển khoản hoặc tiền mặt]
    E --> F[CSKH/Housekeeper ghi nhận giao dịch vào hệ thống]
    B -->|Vấn đề khác - sự cố thiết bị, hỗ trợ chung| G[CSKH xử lý từ xa hoặc điều phối Housekeeper tại chỗ, không phát sinh phí]
    B -->|Không| H[Khách tự do sử dụng tiện ích có sẵn - chỉ có nước uống]
```

**Điểm cần lưu ý khi thiết kế:** Vì không có upsell trong luồng đặt phòng, hệ thống cần một **sổ ghi nhận giao dịch tại chỗ** độc lập với Booking — đơn giản, đủ để CSKH/Housekeeper ghi nhanh (món gì, số lượng, số tiền, hình thức thanh toán) ngay khi giao dịch xảy ra, phục vụ cho báo cáo doanh thu dịch vụ riêng.

### 3.5. Quy trình Check-out & Housekeeping

```mermaid
flowchart TD
    A[Đến giờ check-out] --> B[Khách tự trả phòng - rời đi theo giờ quy định]
    B --> C[Housekeeper đến kiểm tra tình trạng phòng, tài sản]
    C --> D{Có hư hỏng/thiếu đồ do khách?}
    D -->|Có| E[Housekeeper báo CSKH qua Zalo, ghi nhận vào chi phí vật tư phát sinh]
    D -->|Không| F[Xác nhận hoàn tất]
    E --> F
    F --> G[Cập nhật trạng thái booking: Checked-out]
    G --> H[Tự động tạo task Housekeeping cho phòng]
    H --> I[Housekeeper nhận task]
    I --> J[Dọn dẹp, kiểm tra vật tư tiêu hao, thay ga giường]
    J --> K[Xác nhận hoàn thành - có thể kèm ảnh]
    K --> L[Cập nhật trạng thái phòng: Sẵn sàng đón khách mới]
```

**Điểm rủi ro cần kiểm soát:** Nếu phòng có lịch khách mới nhận trong ngày (same-day turnover), cần đảm bảo **task housekeeping được ưu tiên và có deadline rõ ràng** trước giờ check-in tiếp theo, tránh tình trạng khách mới đến mà phòng chưa dọn xong.

### 3.6. Quy trình sau lưu trú (Hậu mãi)

```mermaid
flowchart TD
    A[Khách check-out] --> B[Gửi lời cảm ơn + xin đánh giá]
    B --> C{Khách để lại đánh giá?}
    C -->|Có| D[Lưu đánh giá vào hồ sơ khách]
    C -->|Không| E[Bỏ qua, vẫn lưu lịch sử lưu trú]
    D --> F[Cập nhật Guest Profile: lịch sử, sở thích]
    E --> F
    F --> G[Đưa vào danh sách remarketing]
    G --> H[Gửi ưu đãi/nhắc lịch dịp lễ, sinh nhật để khách quay lại]
```

### 3.7. Tổng hợp các điểm rủi ro xuyên suốt quy trình

| # | Điểm rủi ro | Quy trình liên quan | Đề xuất kiểm soát |
|---|---|---|---|
| 1 | Double-booking giữa Zalo & Website (đặt đồng thời) | 3.1 | Cơ chế soft-hold khi booking đang Pending |
| 2 | Double-booking giữa OTA & kênh trực tiếp | 3.2 | Ưu tiên tích hợp API/Channel Manager để đồng bộ gần tức thời; nếu thủ công, cần nhập nhanh + thông báo đẩy đúng người phụ trách |
| 3 | Xác minh danh tính không còn là điều kiện bắt buộc trước Confirmed | 3.1, 3.3 | CSKH chủ động rà soát booking thiếu ảnh GTTT; đối chiếu lần cuối khi khách liên hệ Zalo lấy mật khẩu lúc đến nơi |
| 4 | Khách không biết phải chủ động liên hệ Zalo để lấy mật khẩu, hoặc CSKH không phản hồi kịp | 3.3 | Hướng dẫn check-in rõ ràng; hệ thống nhắc việc nội bộ cho CSKH 20-60 phút trước giờ check-in để chủ động sẵn sàng |
| 5 | Sự cố khóa cửa điện tử/cơ học, không có lễ tân xử lý tại chỗ | 3.3 | CSKH điều phối Housekeeper tại cơ sở hỗ trợ trực tiếp |
| 6 | Phòng chưa dọn kịp khi có khách mới trong ngày (turnover) | 3.5 | Task housekeeping có deadline, cảnh báo ưu tiên |
| 7 | CSKH trực online quá tải khi nhiều booking check-in/phát sinh cùng khung giờ | 3.3, 3.4 | Quy trình điều phối rõ giữa CSKH (xử lý từ xa) và Housekeeper (hỗ trợ tại chỗ) |
| 8 | Mất dữ liệu lịch sử khách khi quản lý rải rác nhiều kênh | 3.6 | Guest Profile tập trung trong 1 hệ thống, lưu cả giấy tờ tùy thân + hạn hiệu lực |
| 9 | Mật khẩu cài đặt thủ công trên thiết bị dễ nhầm lẫn giữa các phòng/homestay | 3.3 | Duy trì bảng tra cứu nội bộ trạng thái mật khẩu hiện tại từng phòng để CSKH đối chiếu, dù không tự động hóa |

---
✅ **Đã hoàn thành Bước 3.** Bạn muốn tiếp tục sang **Bước 4: Stakeholder & Vai trò** không?

## 4. Stakeholder & Vai trò

> Xác định đầy đủ các bên liên quan, vai trò, quyền lợi/mối quan tâm và mức độ tương tác với hệ thống — làm cơ sở thiết kế phân quyền (roles/permissions) sau này.

### 4.1. Sơ đồ tổng quan Stakeholder

> **Cập nhật mô hình vận hành:** Mỗi cơ sở **không có lễ tân tại chỗ**. Nhân sự tại chỗ chỉ có **Housekeeper**. Vai trò tương tác/hỗ trợ khách trước đây của "lễ tân" được thay bằng **Bộ phận Chăm sóc khách hàng (CSKH)** — trực **online qua Zalo**, không cố định tại 1 cơ sở, có thể phụ trách nhiều property cùng lúc và điều phối Housekeeper khi cần xử lý tại chỗ.

```mermaid
flowchart TD
    subgraph Internal["Nội bộ vận hành"]
        Owner[Chủ sở hữu/Quản lý]
        CS[CSKH - trực online qua Zalo]
        Housekeeper[Housekeeper - tại từng cơ sở]
    end

    subgraph External["Bên ngoài"]
        Guest[Khách hàng]
        OTAP[OTA - Airbnb/Booking.com]
        Laundry[Đối tác giặt ủi]
        Tour[Đối tác tour/vận chuyển]
        Police[Công an khu vực]
        Bank[Ngân hàng/Ví điện tử]
        Marketing[Nền tảng FB/TikTok]
    end

    System((Hệ thống Quản lý Homestay))

    Owner --> System
    CS --> System
    Housekeeper --> System
    Guest --> System
    System --> OTAP
    System --> Police
    CS --> Laundry
    CS --> Tour
    CS -.điều phối khi có sự cố.-> Housekeeper
    System --> Bank
    Guest --> Marketing
```

### 4.2. Bảng chi tiết Stakeholder

| # | Stakeholder | Loại | Vai trò chính | Mối quan tâm/Kỳ vọng | Tương tác với hệ thống |
|---|---|---|---|---|---|
| 1 | **Chủ sở hữu/Quản lý** | Nội bộ - Chủ chốt | Ra quyết định giá, chiến lược, giám sát toàn bộ 1-3 property | Doanh thu, lợi nhuận, kiểm soát rủi ro double-booking, báo cáo tổng hợp | Cao — dùng dashboard tổng quan, báo cáo, cấu hình giá/rate plan, xem toàn bộ property |
| 2 | **CSKH (Chăm sóc khách hàng)** | Nội bộ | Trực online qua Zalo, tiếp nhận & tư vấn booking, xác minh giấy tờ khách, xác nhận thanh toán, xử lý phát sinh trong lưu trú, điều phối Housekeeper khi cần | Thao tác nhanh, tra cứu booking/Guest Profile tức thời, không nhầm lẫn phòng/ngày, cảnh báo kịp thời khi booking sắp đến giờ check-in mà chưa đủ điều kiện | Cao — dùng hàng ngày để tạo/sửa booking, xác minh giấy tờ, xác nhận thanh toán, theo dõi trạng thái check-in tự động, xử lý ticket hỗ trợ |
| 3 | **Housekeeper (nhân sự duy nhất tại chỗ)** | Nội bộ | Dọn phòng, kiểm tra tình trạng phòng sau check-out, hỗ trợ xử lý sự cố tại chỗ (khóa cửa, thiết bị) khi được CSKH điều phối | Biết rõ lịch dọn, deadline, tình trạng vật tư; nhận điều phối rõ ràng khi có sự cố cần hỗ trợ khách | Trung bình — nhận task qua app/Zalo, xác nhận hoàn thành (giao diện đơn giản trên điện thoại), nhận yêu cầu hỗ trợ khẩn từ CSKH |
| 4 | **Khách hàng** | Bên ngoài - Chủ chốt | Tìm phòng, đặt phòng, tự check-in bằng mật khẩu, lưu trú, đánh giá | Đặt phòng nhanh, minh bạch, không cần chờ; nhận mật khẩu đúng giờ; hỗ trợ kịp thời khi có sự cố dù không có ai tại chỗ | Cao (qua kênh tự phục vụ) — dùng Booking Engine trên Website để tra cứu & đặt phòng chủ động, nhận mật khẩu/hướng dẫn qua Zalo |
| 5 | **OTA (Airbnb, Booking.com)** | Bên ngoài - Kênh phụ | Mang khách, thu tiền khách hộ, thanh toán về cho chủ homestay cuối kỳ sau khấu trừ | Đồng bộ tồn phòng đúng, tránh overbooking gây review xấu | Thấp/gián tiếp — hiện tại nhập thủ công vào hệ thống, tương lai có thể tích hợp API |
| 6 | **Đối tác giặt ủi (không cố định)** | Bên ngoài | Giặt đồ khó sạch/tổng vệ sinh — chỉ ~1 lần/tháng; việc giặt hàng ngày Housekeeper tự xử lý bằng máy giặt/sấy tại từng homestay | Lịch giao nhận rõ ràng khi cần, thanh toán theo lần phát sinh | Rất thấp — chỉ liên hệ qua Zalo khi có nhu cầu, không cần truy cập hệ thống |
| 7 | **Đối tác tour/vận chuyển** | Bên ngoài | Cung cấp dịch vụ đưa đón, tour cho khách (upsell) | Nhận yêu cầu kịp thời, hoa hồng rõ ràng | Thấp — nhận yêu cầu qua CSKH chuyển tiếp |
| 8 | **Công an khu vực** | Bên ngoài - Quản lý nhà nước | Quản lý an ninh trật tự, tiếp nhận khai báo tạm trú | Khai báo đầy đủ, đúng hạn theo quy định | Thấp/gián tiếp — hệ thống hỗ trợ xuất thông tin khách để khai báo (online/offline) |
| 9 | **Ngân hàng/Ví điện tử** | Bên ngoài | Xử lý giao dịch thanh toán trước check-in | Giao dịch chính xác, dễ đối soát | Thấp — hệ thống ghi nhận giao dịch, có thể đối soát thủ công hoặc qua webhook nếu tích hợp |
| 10 | **Nền tảng FB/TikTok** | Bên ngoài - Kênh marketing | Kênh quảng bá, tiếp cận khách hàng mới | Dẫn traffic hiệu quả về Zalo/Website | Không trực tiếp — hệ thống chỉ cần đo lường được nguồn khách đến từ đâu (UTM/tracking) |

### 4.3. Ma trận vai trò & quyền hạn trên hệ thống (đề xuất sơ bộ)

| Chức năng | Chủ sở hữu | CSKH | Housekeeper | Khách hàng |
|---|---|---|---|---|
| Xem dashboard tổng quan (mọi property) | ✅ | ❌ | ❌ | ❌ |
| Cấu hình giá/rate plan | ✅ | ❌ (chỉ xem) | ❌ | ❌ |
| Tạo/sửa/hủy booking | ✅ | ✅ | ❌ | ✅ (tự đặt qua Booking Engine) |
| Xem lịch phòng (calendar) | ✅ | ✅ | ❌ (chỉ xem task của mình) | ❌ |
| Xác minh giấy tờ tùy thân & thanh toán trước check-in | ✅ | ✅ | ❌ | ✅ (tự gửi giấy tờ/thanh toán) |
| Xem trạng thái check-in tự động (mật khẩu đã gửi/chưa) | ✅ | ✅ | ❌ (chỉ xem khi được điều phối) | ❌ |
| Quản lý task housekeeping | ✅ | ✅ (giao task) | ✅ (nhận & cập nhật task) | ❌ |
| Xem báo cáo doanh thu | ✅ | ❌ (giới hạn) | ❌ | ❌ |
| Xem/tự tra cứu phòng trống & giá | ✅ | ✅ | ❌ | ✅ |
| Quản lý hồ sơ khách (Guest Profile, gồm giấy tờ tùy thân) | ✅ | ✅ (giới hạn, không xóa) | ❌ | ✅ (chỉ xem/sửa hồ sơ của chính mình) |

**Ghi chú:** Với quy mô 1-3 property, vai trò "Chủ sở hữu" và "CSKH" có thể là cùng 1 người trong giai đoạn đầu — nhưng nên **thiết kế phân quyền sẵn theo role** để dễ mở rộng khi thuê thêm nhân sự CSKH riêng hoặc mở rộng thêm property sau này.

---
✅ **Đã hoàn thành Bước 4.** Bạn muốn tiếp tục sang **Bước 5: Phân tích sâu quy trình** không?

## 5. Phân tích sâu quy trình cụ thể

> Chọn quy trình **"Đặt phòng" (Booking Process)** để phân tích sâu — vì đây là quy trình lõi, quyết định trực tiếp đến mục tiêu "khách chủ động xem thông tin và đặt phòng" và cũng là nơi tập trung rủi ro double-booking đã xác định ở Bước 3.

### 5.1. Phạm vi quy trình
Từ lúc khách bắt đầu tra cứu phòng (qua Website tự phục vụ, Zalo, hoặc phát sinh từ OTA) → đến khi booking được xác nhận (Confirmed) hoặc bị hủy (Cancelled/Expired).

### 5.2. Các bước chi tiết, Input/Output, Actor

| Bước | Actor | Input | Hoạt động | Output | Trạng thái Booking |
|---|---|---|---|---|---|
| 1. Tra cứu tồn phòng | Khách (Website) / CSKH (Zalo) | Khung giờ/ngày nhận-trả phòng, số khách, property mong muốn | Hệ thống truy vấn Availability theo Room + khung giờ | Danh sách phòng còn trống kèm giá | — |
| 2. Chọn phòng & khởi tạo booking | Khách hoặc CSKH | Room đã chọn, khung giờ lưu trú (Ban ngày/Buổi tối/Qua đêm) | Hệ thống tạo booking mới, **áp dụng soft-hold** khóa tạm phòng/khung giờ | Booking record mới | `Pending` |
| 3. Tính giá | Hệ thống | Room type, rate plan theo mùa/khung giờ, số khách | Áp dụng công thức tính giá (xem 5.4) | Tổng tiền phòng + phụ thu (nếu có) | `Pending` |
| 4. Nhập thông tin cá nhân bắt buộc | Khách (Website) hoặc CSKH nhập hộ (Zalo) | Họ tên, SĐT, thông tin GTTT | Ghi nhận vào booking + Guest Profile (tái sử dụng nếu khách cũ) | Thông tin khách đã lưu | `Pending` |
| 5. Thanh toán đủ | Khách | Tổng tiền booking | Khách thanh toán **100% giá trị booking** qua QR/chuyển khoản | Xác nhận giao dịch | `Pending` |
| 6. Xác nhận Confirmed | Hệ thống (tự động khi nhận thanh toán) | Thanh toán thành công | Hệ thống chuyển booking sang `Confirmed` **ngay lập tức** — không chờ xác minh GTTT | Booking khóa phòng chính thức | `Confirmed` |
| 7. Hết hạn giữ chỗ (nếu không thanh toán) | Hệ thống (tự động) | Deadline đã quá hạn | Hệ thống tự động hủy booking, nhả phòng khỏi soft-hold | Booking bị hủy tự động | `Cancelled (Expired)` |
| 8. *(Song song, không chặn)* Xác minh GTTT | CSKH | Guest Profile (ảnh GTTT nếu có sẵn) | CSKH kiểm tra booking mới có ảnh GTTT chưa; nếu chưa, liên hệ Zalo xin ảnh | Trạng thái xác minh: Đạt/Chưa đạt (không ảnh hưởng trạng thái Booking) | `Confirmed` (không đổi) |
| 9. Đồng bộ booking từ OTA | Hệ thống (tự động qua API) hoặc Admin (nhập thủ công, fallback) | Thông tin booking từ OTA | Tạo booking, đánh dấu nguồn = OTA, đánh dấu **Thanh toán do OTA đảm bảo** | Booking record, khóa phòng tương ứng | `Confirmed` |
| 10. Gửi hướng dẫn check-in | Hệ thống (tự động, qua Zalo) | Booking vừa `Confirmed` | Gửi hướng dẫn: liên hệ Zalo CSKH khi gần đến giờ nhận phòng để lấy mật khẩu | Thông báo đã gửi | `Confirmed` |
| 11. Nhắc việc nội bộ cho CSKH | Hệ thống (tự động) | Booking `Confirmed`, giờ check-in dự kiến | Cảnh báo nội bộ trước giờ check-in **20-60 phút** (cấu hình được) để CSKH sẵn sàng | Thông báo nội bộ | `Confirmed` |

**Lưu ý quan trọng (thay đổi so với thiết kế trước):** Booking chuyển `Confirmed` chỉ phụ thuộc **duy nhất vào thanh toán đủ 100%** — xác minh GTTT **không phải điều kiện chặn**. Việc xác minh diễn ra song song, xử lý bởi CSKH ngay sau khi nhận booking mới, hoặc chốt lại lúc khách liên hệ Zalo lấy mật khẩu khi đến nơi.

### 5.3. Quy tắc nghiệp vụ (Business Rules)

| # | Quy tắc | Mô tả chi tiết |
|---|---|---|
| BR-1 | **Soft-hold khi Pending** | Khi 1 booking ở trạng thái `Pending`, phòng/khung giờ tương ứng **không hiển thị** là "còn trống" cho các booking khác (dù qua Website hay Zalo) trong suốt thời gian giữ chỗ |
| BR-2 | **Thời gian giữ chỗ tối đa** | Booking ở trạng thái `Pending` chỉ được giữ tối đa **X giờ/phút** trước khi tự động chuyển `Cancelled (Expired)` nếu chưa thanh toán |
| BR-3 | **Một phòng - một booking Confirmed / khung thời gian** | Không cho phép 2 booking `Confirmed` trùng Room + khung giờ/ngày, bất kể nguồn (Website, Zalo, OTA) — hệ thống phải chặn cứng (hard validation) ở bước xác nhận |
| BR-4 | **Ưu tiên xử lý khi phát hiện trùng OTA** | Nếu phát hiện booking OTA trùng với booking `Confirmed` đã có từ kênh trực tiếp → hệ thống cảnh báo ngay cho Admin/Staff phụ trách để xử lý thủ công — **không tự động hủy** vì cần con người quyết định |
| BR-5 | **Thanh toán đủ = điều kiện DUY NHẤT để Confirmed (kênh trực tiếp)** | Booking chuyển `Confirmed` **ngay khi** khách thanh toán đủ 100% giá trị booking — không chờ xác minh GTTT hoàn tất |
| BR-6 | **Thanh toán do OTA đảm bảo (kênh OTA)** | Với booking qua OTA, hệ thống coi là **đã đảm bảo thanh toán** ngay khi ghi nhận — chủ homestay nhận tiền từ OTA vào cuối kỳ đối soát sau khi trừ hoa hồng/phí theo quy định OTA |
| BR-7 | **Xác minh GTTT là quy trình song song, KHÔNG chặn Confirmed** | Việc kiểm tra/xác minh GTTT do CSKH thực hiện độc lập, sau khi booking đã `Confirmed` — không phải điều kiện để chuyển trạng thái. CSKH chủ động liên hệ khách nếu thiếu ảnh, hoặc đối chiếu khi khách liên hệ lấy mật khẩu lúc đến nơi |
| BR-8 | **Tái sử dụng GTTT từ Guest Profile** | Nếu khách đã có booking trước đó và GTTT lưu trong Guest Profile **còn hiệu lực**, hệ thống tự điền lại thông tin — khách không cần nhập/gửi lại; CSKH chỉ kiểm tra nhanh |
| BR-9 | **Mật khẩu check-in KHÔNG do hệ thống tự sinh/tự gửi** | Mật khẩu là thông số cấu hình vật lý riêng từng homestay, do CSKH/Staff tự cài đặt và gửi thủ công qua Zalo khi khách chủ động liên hệ — hệ thống chỉ hỗ trợ **nhắc việc nội bộ cho CSKH** trước giờ check-in dự kiến **20-60 phút** (cấu hình được theo property) |
| BR-10 | **Chính sách hủy (Cancellation Policy)** | Hủy trước X ngày: hoàn Y% tiền đã thanh toán; hủy trong vòng X ngày: không hoàn/hoàn một phần — cấu hình được theo property |
| BR-11 | **Phụ thu khách vượt tiêu chuẩn** | Nếu số khách > sức chứa tiêu chuẩn của room type, tự động cộng phụ thu/khách/khung giờ |
| BR-12 | **MinLOS (số đêm tối thiểu)** | Có thể áp dụng số đêm tối thiểu vào cuối tuần/lễ Tết cho khung "Qua đêm" — hệ thống chặn nếu khách chọn ít hơn |
| BR-13 | **Khung giờ lưu trú cố định (Stay Slot)** | Hệ thống áp dụng 3 khung giờ mặc định: **Ban ngày** (10:00–19:00), **Buổi tối** (14:00–23:00), **Qua đêm** (14:00–12:00 hôm sau). Mỗi Room có thể cấu hình rate plan khác nhau theo từng khung; hệ thống cần kiểm tra chồng lấn (overlap) giữa các khung khi tính Availability, vì "Buổi tối" và "Qua đêm" có phần giờ trùng nhau (14:00-19:00 chung, cần logic chặn đặt trùng khung nếu phòng đã có booking khung khác chồng giờ) |

### 5.4. Công thức tính giá booking (chi tiết)

```
Giá phòng theo Khung giờ lưu trú (base) = Rate Plan áp dụng theo:
    - Room Type
    - Khung giờ lưu trú: Ban ngày (10:00-19:00) / Buổi tối (14:00-23:00) / Qua đêm (14:00-12:00 hôm sau)
    - Ngày cụ thể (mùa cao điểm/thấp điểm, cuối tuần, lễ Tết)

Tổng tiền phòng (booking 1 khung giờ) = Giá phòng theo khung giờ đã chọn
Tổng tiền phòng (booking nhiều đêm liên tục, khung Qua đêm) = Σ (Giá phòng/đêm[i] cho mỗi đêm i trong khoảng lưu trú)

Phụ thu khách vượt chuẩn = (Số khách - Sức chứa tiêu chuẩn) × Đơn giá phụ thu/khách/khung giờ (hoặc /đêm nếu khung Qua đêm nhiều đêm)
    [chỉ áp dụng nếu Số khách > Sức chứa tiêu chuẩn]

TỔNG TIỀN BOOKING = Tổng tiền phòng + Phụ thu khách vượt chuẩn
    [KHÔNG gồm dịch vụ tại chỗ — menu đồ ăn và khăn tắm thêm được thanh toán riêng, ngay tại homestay, không nằm trong tổng tiền booking]

Số tiền cần thanh toán trước check-in (kênh trực tiếp) = TỔNG TIỀN BOOKING × 100%
    [không áp dụng khái niệm đặt cọc một phần — phải thanh toán đủ để nhận mật khẩu]

Số tiền OTA chuyển về (kênh OTA, cuối kỳ) = TỔNG TIỀN BOOKING × (1 - % hoa hồng OTA - phí khác theo quy định OTA)

--- Tính riêng, ngoài Booking ---
Tổng tiền dịch vụ tại chỗ (1 giao dịch) = Số lượng món/khăn tắm × Đơn giá
    [ghi nhận độc lập vào "Sổ giao dịch tại chỗ", thanh toán ngay bằng chuyển khoản/tiền mặt khi khách nhận đồ]
```

### 5.5. Ngoại lệ cần xử lý

| Tình huống ngoại lệ | Cách xử lý đề xuất |
|---|---|
| 2 booking Pending cùng lúc cho cùng phòng/khung giờ (từ Zalo & Website) | Booking tạo trước (theo timestamp) được giữ soft-hold; booking sau bị từ chối ngay với thông báo "phòng đang được giữ, vui lòng chọn phòng/khung giờ khác" |
| Booking OTA trùng với booking Confirmed có sẵn | Cảnh báo Admin/Staff phụ trách ngay lập tức (notification), không tự xử lý — cần con người quyết định |
| Khách thanh toán thiếu (chưa đủ 100%) | Hệ thống không chuyển Confirmed, nhắc khách bổ sung, vẫn giữ Pending trong thời gian còn lại |
| Khách cũ quay lại nhưng GTTT đã hết hạn hiệu lực | Hệ thống vẫn cho Confirmed bình thường nếu đã thanh toán đủ (không chặn); CSKH ghi nhận cần xin lại GTTT mới khi liên hệ khách |
| Booking đã Confirmed nhưng CSKH chưa kịp xác minh GTTT khi gần đến giờ check-in | Hệ thống nhắc việc CSKH trong khung 20-60 phút trước giờ check-in; nếu vẫn chưa xác minh, CSKH đối chiếu ngay khi khách liên hệ Zalo lấy mật khẩu — đây là điểm chốt cuối |
| Khách hủy sau khi đã Confirmed | Áp dụng Cancellation Policy tính số tiền hoàn lại, cập nhật trạng thái `Cancelled`, nhả phòng khỏi lịch; CSKH lưu ý không cung cấp mật khẩu nếu khách vẫn liên hệ nhầm |
| Booking từ Zalo do CSKH tạo hộ nhưng khách đổi ý khung giờ/ngày ở | Cho phép sửa booking khi còn `Pending`; nếu đã `Confirmed` phải qua quy trình đổi lịch riêng (kiểm tra tồn phòng khung giờ mới) |
| Sự cố khóa cửa khi khách đến (không mở được dù đúng mật khẩu) | Khách liên hệ CSKH qua Zalo → CSKH điều phối Housekeeper tại cơ sở hỗ trợ mở cửa/xử lý sự cố |
| Khách chọn khung "Buổi tối" nhưng phòng đã có booking khung "Qua đêm" chồng giờ (14:00-19:00 trùng) | Hệ thống chặn không cho đặt trùng khung giờ chồng lấn trên cùng 1 phòng, dù tên khung khác nhau |

### 5.6. Mapping sang cách phần mềm vận hành

- **Bảng Availability real-time**: là "nguồn sự thật duy nhất" (single source of truth), mọi kênh (Website, Zalo, OTA) đều đọc/ghi vào cùng 1 bảng này; cần tính đến **chồng lấn giữa các khung giờ lưu trú** (Ban ngày/Buổi tối/Qua đêm) khi kiểm tra trống
- **Cơ chế soft-hold**: implement bằng cách đặt trạng thái `Pending` + trường `hold_expires_at`, kèm background job tự động chuyển `Cancelled (Expired)` khi hết hạn
- **Hard validation ở tầng backend**: khi chuyển booking sang `Confirmed`, hệ thống phải kiểm tra lại (double-check) không có booking `Confirmed` nào khác trùng Room + khung giờ (kể cả chồng lấn) trước khi cho phép — tránh race condition
- **Điều kiện Confirmed đơn giản hóa**: chỉ cần validate 1 cờ trạng thái — `payment_status = full_paid` — hệ thống **không** chờ `identity_verified` trước khi chuyển `Pending` → `Confirmed`
- **Guest Profile lưu giấy tờ tùy thân có hạn hiệu lực**: cần trường `id_document_expiry` để CSKH tra cứu nhanh, nhưng đây là dữ liệu tham khảo, **không phải điều kiện chặn** trạng thái booking
- **Cờ xác minh độc lập**: cần trường `identity_verified` tách biệt khỏi `booking_status`, để CSKH đánh dấu tiến độ xác minh mà không ảnh hưởng luồng booking
- **Không tích hợp API khóa điện tử tự động ở giai đoạn này**: mật khẩu do CSKH cấu hình thủ công trên thiết bị và gửi tay qua Zalo — hệ thống chỉ cần 1 module nhắc việc (reminder), không cần API sinh mã tự động
- **Background job nhắc việc CSKH**: chạy định kỳ, quét các booking `Confirmed` có giờ check-in trong khung 20-60 phút tới (cấu hình được theo property) để đẩy thông báo nội bộ cho CSKH
- **Đồng bộ OTA 2 chế độ**: kiến trúc cần trừu tượng hóa (abstract) module đồng bộ OTA để hỗ trợ cả webhook/API tự động (khi khả thi) và giao diện nhập tay (fallback), tránh phải viết lại khi nâng cấp lên tích hợp tự động

---
✅ **Đã hoàn thành Bước 5.** Bạn muốn tiếp tục sang **Bước 6: Ứng dụng & Chức năng** không?

## 6. Ứng dụng & Chức năng

> Từ các bước phân tích trên (BMC, Lean Canvas, E2E, Stakeholder, Deep-dive Booking), tổng hợp thành kiến trúc hệ thống phần mềm cụ thể: các module, giao diện, và chức năng cốt lõi.

### 6.1. Tổng quan kiến trúc hệ thống

```mermaid
flowchart TB
    subgraph Frontend["Giao diện người dùng"]
        WebPortal[Website - Cổng tự phục vụ khách hàng]
        AdminApp[Web Admin - Ứng dụng quản lý nội bộ]
        StaffMobile[Giao diện Mobile - Housekeeper]
    end

    subgraph Backend["Hệ thống Backend"]
        BookingEngine[Module Booking Engine]
        Inventory[Module Quản lý Tồn phòng & Giá]
        PMS[Module PMS - Vận hành Property]
        CheckinReminder[Module Nhắc việc Check-in]
        Housekeeping[Module Housekeeping]
        CRM[Module CRM - Hồ sơ khách]
        Payment[Module Thanh toán]
        OnsiteService[Module Dịch vụ tại chỗ]
        Report[Module Báo cáo & Dashboard]
        Notify[Module Thông báo tự động]
    end

    subgraph External["Tích hợp bên ngoài"]
        ZaloAPI[Zalo OA/ZNS]
        BankAPI[Cổng thanh toán/Ngân hàng]
        OTASync[API/Channel Manager OTA - nếu khả thi]
    end

    WebPortal --> BookingEngine
    AdminApp --> BookingEngine
    AdminApp --> Inventory
    AdminApp --> PMS
    AdminApp --> CheckinReminder
    AdminApp --> OnsiteService
    AdminApp --> Report
    StaffMobile --> Housekeeping
    StaffMobile --> OnsiteService
    StaffMobile --> CheckinReminder

    BookingEngine --> Inventory
    BookingEngine --> Payment
    BookingEngine --> CRM
    BookingEngine --> Notify
    PMS --> CheckinReminder
    PMS --> Housekeeping
    PMS --> CRM
    PMS --> Inventory
    CheckinReminder --> Notify
    OnsiteService --> Report
    Payment --> BankAPI
    Notify --> ZaloAPI
    OTASync --> Inventory
    OTASync --> Payment
    OTASync --> Notify
```

### 6.2. Danh sách Module chính

| # | Module | Mục đích | Người dùng chính |
|---|---|---|---|
| 1 | **Booking Engine** | Cho khách tra cứu phòng trống, giá, tự đặt phòng trực tuyến | Khách hàng |
| 2 | **Quản lý Tồn phòng & Giá (Inventory & Rate)** | Nguồn dữ liệu trung tâm về phòng trống, rate plan theo mùa | Chủ sở hữu, CSKH |
| 3 | **PMS - Vận hành Property** | Quản lý booking, thông tin khách, property/room | CSKH, Chủ sở hữu |
| 4 | **Nhắc việc Check-in** | Nhắc CSKH trước giờ check-in 20-60 phút; theo dõi trạng thái xác minh GTTT song song | CSKH, Hệ thống tự động |
| 5 | **Housekeeping** | Sinh task dọn phòng tự động, theo dõi tiến độ, hỗ trợ sự cố tại chỗ | Housekeeper, CSKH |
| 6 | **CRM - Hồ sơ khách** | Lưu lịch sử lưu trú, giấy tờ tùy thân, thông tin liên hệ, chăm sóc & remarketing | Chủ sở hữu, CSKH |
| 7 | **Thanh toán** | Ghi nhận, đối soát giao dịch thanh toán đủ trước check-in, công nợ OTA | CSKH, Chủ sở hữu |
| 8 | **Báo cáo & Dashboard** | Tổng hợp doanh thu, công suất phòng, hiệu quả kênh | Chủ sở hữu |
| 9 | **Thông báo tự động** | Gửi xác nhận booking, mật khẩu, nhắc lịch, cảm ơn qua Zalo | Hệ thống tự động → Khách |
| 10 | **Đồng bộ booking OTA** | Tự động qua API/Channel Manager (khi khả thi) hoặc nhập thủ công (fallback) | Admin/CSKH được phân quyền |
| 11 | **Dịch vụ tại chỗ** | Ghi nhận giao dịch menu đồ ăn/khăn tắm thêm, thanh toán ngay tại homestay | CSKH, Housekeeper |

### 6.3. Giao diện (Interfaces)

| Giao diện | Nền tảng | Đối tượng sử dụng | Chức năng chính hiển thị |
|---|---|---|---|
| **Website Booking Portal** | Web (responsive, ưu tiên mobile) | Khách hàng | Xem property/phòng, lịch trống dạng calendar, giá theo ngày, đặt phòng, gửi giấy tờ tùy thân, thanh toán online |
| **Web Admin Dashboard** | Web (desktop-first) | Chủ sở hữu, CSKH | Lịch phòng tổng hợp (multi-property calendar), quản lý booking, xác minh giấy tờ/thanh toán, giám sát trạng thái self check-in, cấu hình giá, báo cáo |
| **Mobile/Zalo Mini App cho Housekeeper** | Mobile-friendly | Housekeeper | Danh sách task dọn phòng, xác nhận hoàn thành, nhận yêu cầu hỗ trợ khẩn từ CSKH |
| **Zalo OA (chatbot + CSKH)** | Zalo | Khách hàng | Nhận tư vấn, gửi giấy tờ tùy thân, nhận mật khẩu check-in, được dẫn link đặt phòng trên Website, báo sự cố khi lưu trú |

### 6.4. Bảng chức năng chi tiết theo Module

#### Module 1: Booking Engine (Cổng tự phục vụ)
| Chức năng | Mô tả |
|---|---|
| Tra cứu phòng trống theo khung giờ/ngày | Khách chọn khung giờ lưu trú (Ban ngày/Buổi tối/Qua đêm) hoặc ngày, số khách → hệ thống trả về danh sách phòng còn trống kèm giá |
| Xem chi tiết phòng | Hình ảnh, mô tả, tiện ích, sức chứa, chính sách hủy |
| Nhập thông tin cá nhân bắt buộc | Họ tên, SĐT, thông tin GTTT — khách cũ được hệ thống tự điền lại nếu đã có Guest Profile |
| Thanh toán trực tuyến (đủ 100%) | Tích hợp QR/chuyển khoản, hoặc xác nhận thủ công qua ảnh biên lai — đi thẳng từ nhập thông tin sang thanh toán, **không chờ xác minh GTTT hoàn tất** |
| Xác nhận booking ngay khi thanh toán thành công | Booking chuyển `Confirmed` tức thời, hiển thị hướng dẫn check-in cho khách |
| Theo dõi trạng thái booking | Khách xem lại booking đã đặt và trạng thái hiện tại |

> **Lưu ý:** Booking Engine **không có bước đặt thêm dịch vụ (upsell)** trong luồng đặt phòng online. Thực tế chỉ có 2 loại dịch vụ tại chỗ (menu đồ ăn, khăn tắm thêm) — khách gọi và thanh toán trực tiếp tại homestay khi lưu trú (xem Module 11 - Dịch vụ tại chỗ), không đặt trước qua Website. Việc xác minh GTTT cũng **không chặn luồng đặt phòng** — xử lý song song bởi CSKH sau khi Confirmed (xem Module 4 - Nhắc việc Check-in).

#### Module 2: Quản lý Tồn phòng & Giá
| Chức năng | Mô tả |
|---|---|
| Bảng lịch phòng (Calendar view) đa property | Nhìn tổng quan tồn phòng tất cả property theo dạng lịch/gantt |
| Cấu hình Rate Plan theo mùa | Thiết lập giá theo Room Type, theo khoảng ngày (cao điểm/thấp điểm) |
| Cấu hình phụ thu/MinLOS | Thiết lập phụ thu khách vượt chuẩn, số đêm tối thiểu theo giai đoạn |
| Khóa/mở phòng thủ công | Admin có thể chủ động khóa phòng (bảo trì, giữ chỗ riêng) |

#### Module 3: PMS - Vận hành Property
| Chức năng | Mô tả |
|---|---|
| Quản lý Property & Room | Thêm/sửa property, room, room type, tiện ích |
| Quản lý Booking | Tạo/sửa/hủy booking (kể cả tạo hộ từ Zalo) |
| Xác minh giấy tờ tùy thân (song song) | CSKH kiểm tra/xin ảnh GTTT sau khi booking đã Confirmed — không chặn quy trình đặt phòng |
| Cập nhật trạng thái Checked-in/Checked-out | CSKH xác nhận thủ công khi khách đã nhận/trả phòng thành công (không có API khóa cửa tự động báo về) |
| Hỗ trợ khai báo tạm trú | Xuất thông tin khách theo mẫu khai báo công an |
| Lịch sử booking theo property | Truy vấn nhanh booking theo property/phòng/khoảng thời gian |

#### Module 4: Nhắc việc Check-in
| Chức năng | Mô tả |
|---|---|
| Gửi hướng dẫn check-in tự động | Ngay khi booking `Confirmed`, gửi hướng dẫn cho khách: liên hệ Zalo CSKH khi gần đến giờ nhận phòng để lấy mật khẩu |
| Nhắc việc nội bộ cho CSKH | Cảnh báo trước giờ check-in dự kiến **20-60 phút** (cấu hình được theo property), để CSKH chủ động sẵn sàng |
| Theo dõi trạng thái xác minh GTTT (song song, không chặn) | Đánh dấu cờ `identity_verified` độc lập với trạng thái booking; nhắc CSKH nếu booking sắp đến giờ check-in mà vẫn chưa xác minh |
| Bảng tra cứu mật khẩu nội bộ | Lưu trạng thái mật khẩu hiện tại của từng phòng (do CSKH tự cập nhật thủ công) để tránh nhầm lẫn khi gửi cho khách |
| Cập nhật trạng thái Checked-in | CSKH xác nhận thủ công trên hệ thống sau khi khách đã nhận phòng thành công |

> **Lưu ý:** Module này **không tích hợp API khóa điện tử tự động** — việc cài đặt và gửi mật khẩu vẫn do CSKH thực hiện thủ công qua Zalo. Đây là hướng mở rộng có thể cân nhắc sau này nếu quy mô lớn hơn.

#### Module 5: Housekeeping
| Chức năng | Mô tả |
|---|---|
| Tự động sinh task dọn phòng | Khi booking chuyển `Checked-out`, hệ thống tự tạo task cho phòng đó |
| Phân công nhân viên | Gán task cho Housekeeper cụ thể |
| Cảnh báo ưu tiên (same-day turnover) | Đánh dấu task khẩn nếu có khách mới nhận phòng trong ngày |
| Xác nhận hoàn thành (kèm ảnh) | Housekeeper báo cáo hoàn tất, có thể đính kèm ảnh phòng |
| Theo dõi vật tư tiêu hao | Ghi nhận vật tư cần bổ sung (dầu gội, nước uống...) |
| Nhận điều phối hỗ trợ sự cố tại chỗ | Nhận yêu cầu khẩn từ CSKH khi khách gặp sự cố (khóa cửa, thiết bị) cần xử lý trực tiếp |

#### Module 6: CRM - Hồ sơ khách
| Chức năng | Mô tả |
|---|---|
| Hồ sơ khách hàng (Guest Profile) | Lưu thông tin liên hệ, lịch sử lưu trú, ghi chú sở thích |
| Lưu giấy tờ tùy thân & hạn hiệu lực | Lưu ảnh/thông tin giấy tờ tùy thân kèm ngày hết hạn, để tái sử dụng cho lần đặt sau mà không cần xác minh lại từ đầu |
| Lịch sử tương tác | Theo dõi nguồn khách đến từ kênh nào (FB/TikTok/Zalo/Web/OTA) |
| Remarketing tự động | Gửi ưu đãi/nhắc lịch cho khách cũ dịp lễ, sinh nhật |
| Quản lý đánh giá | Lưu và hiển thị đánh giá của khách sau lưu trú |

#### Module 7: Thanh toán
| Chức năng | Mô tả |
|---|---|
| Ghi nhận thanh toán đủ (kênh trực tiếp) | Ghi nhận số tiền, thời gian, phương thức thanh toán — yêu cầu đủ 100% trước khi Confirmed |
| Ghi nhận công nợ phải thu từ OTA | Với booking OTA, ghi nhận là khoản phải thu (chưa thực nhận), chờ đối soát cuối kỳ |
| Đối soát giao dịch | So khớp giao dịch ngân hàng với booking tương ứng; đối soát định kỳ với OTA sau khấu trừ hoa hồng/phí |
| Quản lý hoàn tiền | Tính và ghi nhận hoàn tiền theo Cancellation Policy |
| Xuất hóa đơn/biên lai | Tạo biên lai thanh toán cho khách |

#### Module 8: Báo cáo & Dashboard
| Chức năng | Mô tả |
|---|---|
| Dashboard doanh thu | Doanh thu theo property/phòng/kênh, theo ngày/tháng |
| Báo cáo công suất phòng | Occupancy Rate, ADR, RevPAR theo property |
| Báo cáo hiệu quả kênh | So sánh số booking & doanh thu giữa Website/Zalo/OTA |
| Báo cáo chi phí vận hành | Tổng hợp chi phí dọn phòng, vật tư, hoa hồng theo kỳ |
| Báo cáo công nợ OTA | Theo dõi khoản phải thu từ OTA chưa đối soát |

#### Module 9: Thông báo tự động
| Chức năng | Mô tả |
|---|---|
| Xác nhận booking | Gửi tự động khi booking chuyển `Confirmed` |
| Gửi mật khẩu check-in | Gửi tự động qua Zalo đúng T-30 phút trước giờ check-in |
| Nhắc hạn thanh toán | Nhắc khách trước khi booking `Pending` hết hạn |
| Cảm ơn & xin đánh giá | Gửi sau check-out |
| Cảnh báo nội bộ cho CSKH | Thông báo khi phát hiện trùng lịch OTA, khi booking sắp đến giờ check-in mà chưa đủ điều kiện Confirmed, khi giấy tờ khách sắp hết hạn |

#### Module 10: Đồng bộ booking OTA (Tự động qua API / Thủ công)
| Chức năng | Mô tả |
|---|---|
| Đồng bộ tự động qua API/Channel Manager (khi khả thi) | Nhận webhook/API từ OTA hoặc từ Channel Manager trung gian, tự động tạo booking, đẩy thông báo cho Admin/Staff phụ trách rà soát |
| Nhập nhanh thủ công (fallback) | Form nhập tối giản: property, phòng, ngày, tên khách, giá — dùng khi chưa có tích hợp API |
| Cảnh báo trùng lịch tức thời | Kiểm tra ngay khi đồng bộ/nhập, cảnh báo nếu trùng booking Confirmed khác |
| Gắn nhãn nguồn = OTA, đánh dấu thanh toán do OTA đảm bảo | Đánh dấu để phân biệt trong báo cáo hiệu quả kênh và xử lý luồng thanh toán khác với kênh trực tiếp |
| Phân quyền nhận thông báo booking OTA | Chỉ Admin/Staff được phân quyền cụ thể mới nhận thông báo booking OTA mới, tránh bỏ sót khi không ai theo dõi |

#### Module 11: Dịch vụ tại chỗ
| Chức năng | Mô tả |
|---|---|
| Danh mục menu đồ ăn & khăn tắm thêm | Quản lý danh sách món/vật phẩm và đơn giá, cấu hình bởi Chủ sở hữu |
| Ghi nhận giao dịch tại chỗ | CSKH/Housekeeper ghi nhanh: món/số lượng, số tiền, hình thức thanh toán (chuyển khoản/tiền mặt), gắn với booking đang lưu trú để tiện tra cứu |
| Ghi nhận chi phí vật tư do hư hỏng | Khi khách làm hư hỏng tài sản, ghi nhận khoản chi phí này vào mục vật tư phát sinh, tách biệt với doanh thu dịch vụ tại chỗ |
| Báo cáo doanh thu dịch vụ tại chỗ | Tổng hợp riêng doanh thu menu đồ ăn/khăn tắm theo property/kỳ, độc lập với doanh thu phòng |

### 6.5. AI trong giải pháp — Hỗ trợ vận hành, thay đổi mô hình kinh doanh, và xu hướng ngành

> Với mô hình đã phân tích (1-3 property, không lễ tân, CSKH trực Zalo, xác minh song song), AI có thể đóng vai trò lớn hơn "tính năng phụ" — dữ liệu ngành cho thấy đây đã là xu hướng chủ đạo, không còn là thử nghiệm.

#### 6.5.1. AI hỗ trợ như thế nào — mapping cụ thể vào mô hình của bạn

| Điểm nghẽn hiện tại (từ Bước 3, 5) | AI có thể hỗ trợ ra sao |
|---|---|
| CSKH trực Zalo quá tải khi nhiều booking check-in cùng khung giờ (rủi ro #7, Bước 3.7) | **Chatbot AI trả lời sơ bộ 24/7**: xử lý câu hỏi lặp lại (giá phòng, còn trống không, hướng dẫn chung), chỉ chuyển cho CSKH thật khi cần xử lý mật khẩu/tình huống phức tạp — giảm tải đáng kể mà vẫn giữ "staff-in-the-loop" cho khâu nhạy cảm (cấp mật khẩu) |
| Xác minh GTTT thủ công, CSKH phải tự nhìn ảnh đối chiếu (BR-7, BR-8) | **AI OCR + face-match**: tự động đọc thông tin từ ảnh GTTT, đối chiếu với ảnh chân dung khách gửi kèm (nếu có), giảm thời gian CSKH kiểm tra thủ công và giảm rủi ro bỏ sót |
| Định giá theo mùa/khung giờ hiện làm thủ công (Rate Plan, BR-13) | **Dynamic Pricing AI**: gợi ý điều chỉnh giá theo nhu cầu thực tế, ngày lễ, dữ liệu lịch sử — quan trọng hơn khi có tới 3 khung giờ lưu trú (Ban ngày/Buổi tối/Qua đêm) làm bài toán định giá phức tạp hơn khách sạn thông thường |
| Kiểm tra tình trạng phòng/hư hỏng dựa vào housekeeper báo cáo cảm tính (3.5) | **AI Damage Detection qua ảnh**: housekeeper chụp ảnh phòng sau checkout, AI so sánh với ảnh chuẩn để phát hiện hư hỏng/thiếu đồ, hỗ trợ ghi nhận vào SUPPLY_COST_RECORD khách quan hơn |
| Không có cách nào dự đoán trước công suất phòng để chủ động marketing | **Dự đoán Occupancy**: dự báo theo mùa/sự kiện địa phương, giúp chủ động campaign trước giai đoạn thấp điểm |
| CSKH phải nhớ ai là khách quen để remarketing | **Phân loại khách hàng bằng AI**: dựa trên Guest Profile + lịch sử booking, gợi ý nhóm khách nào nên ưu tiên remarketing, khách nào có xu hướng quay lại |

#### 6.5.2. Gợi ý cách AI có thể thay đổi mô hình kinh doanh (Business Model)

Đây là góc nhìn xa hơn "thêm tính năng" — AI có thể dịch chuyển cách bạn tạo ra giá trị và thu tiền:

- **Từ "bán phòng theo khung giờ cố định" → "bán phòng theo giá động cá nhân hóa"**: thay vì rate plan tĩnh theo mùa, AI dynamic pricing cho phép tối ưu giá theo từng thời điểm thực tế (real-time demand), tăng RevPAR mà không cần con người theo dõi liên tục — đây là hướng đã được áp dụng rộng rãi trong ngành STR quốc tế.
- **Từ "CSKH là chi phí cố định" → "CSKH là nguồn lực co giãn được"**: khi chatbot AI xử lý được phần lớn câu hỏi lặp lại, bạn có thể mở rộng số lượng property mà không cần tăng tuyến tính số CSKH — thay đổi cấu trúc chi phí biến đổi trong Bước 1 (Cost Structure), giúp mô hình 1-3 property dễ scale lên hơn.
- **Từ "quản lý thủ công dữ liệu khách" → "kênh doanh thu mới từ dữ liệu khách hàng"**: Guest Profile + lịch sử AI phân tích có thể mở ra dòng doanh thu remarketing/loyalty tinh vi hơn — biến CRM từ "sổ lưu trữ" thành "công cụ tạo doanh thu lặp lại" (repeat revenue), giảm phụ thuộc vào việc phải liên tục tìm khách mới qua FB/TikTok.
- **Từ "một mình vận hành nhiều property" → "khả năng mở rộng không cần tăng nhân sự tương ứng"**: nếu chatbot + xác minh AI + dynamic pricing đều hoạt động tốt, mô hình "staff-in-the-loop tối thiểu" (chỉ 1 CSKH + Housekeeper mỗi cơ sở) mà bạn đang thiết kế có thể mở rộng từ 3 lên 6-10 property mà tỷ lệ nhân sự/doanh thu không tăng tương ứng — đây chính là đòn bẩy AI mang lại cho mô hình kinh doanh nhỏ lẻ.

#### 6.5.3. Xu hướng công nghệ AI trong ngành lưu trú ngắn hạn (Short-term Rental/Homestay)

Dữ liệu ngành gần đây (STR quốc tế, có thể tham khảo dù thị trường VN đi sau) cho thấy vài xu hướng đáng chú ý:

- **AI đã trở thành hạ tầng vận hành cơ bản, không còn là thử nghiệm**: khảo sát ngành ghi nhận tỷ lệ sử dụng AI ở các đơn vị vận hành cho thuê ngắn hạn tăng mạnh, phần lớn tập trung vào giao tiếp khách hàng (guest communication) là nơi thấy hiệu quả rõ nhất — phản hồi nhanh hơn, nhất quán hơn, giảm đáng kể thời gian xử lý tin nhắn thủ công của chủ/CSKH.
- **"AI Stack" đang hình thành theo lớp chuyên biệt** thay vì 1 công cụ làm tất cả: (1) PMS, (2) công cụ định giá động, (3) AI giao tiếp khách hàng/chatbot, (4) nền tảng điều phối dọn phòng/turnover, (5) AI phát hiện hư hỏng qua ảnh — mô hình 1-3 property nhỏ như bạn phù hợp với một "stack gọn" (PMS tích hợp sẵn AI cơ bản + 1 công cụ định giá), chưa cần đầu tư dàn trải cả 5 lớp.
- **Booking trực tiếp đang được thúc đẩy bằng AI Search**: nhiều đơn vị nhận thấy tỷ trọng booking trực tiếp vẫn còn thấp dù đã có website riêng — AI (tối ưu hiển thị trên các công cụ tìm kiếm AI, chatbot tư vấn ngay trên site) được xem là xu hướng có tác động lớn nhất tới việc tăng booking trực tiếp trong thời gian tới, rất phù hợp với chiến lược "kênh trực tiếp là chính" mà bạn đang theo đuổi.
- **Lưu ý về giới hạn thực tế**: các báo cáo ngành cũng cảnh báo rằng nhiều dự án AI doanh nghiệp nói chung thất bại vì không đo được ROI rõ ràng, và AI **chưa thể thay thế phán đoán con người trong các tình huống nhạy cảm** (tranh chấp với khách, tình huống ngoại lệ) — điều này củng cố đúng hướng thiết kế "staff-in-the-loop" đã chọn ở Bước 3: AI hỗ trợ các việc lặp lại, con người (CSKH) vẫn giữ quyền quyết định cuối ở các điểm nhạy cảm như xác minh danh tính và cấp mật khẩu.

**Khuyến nghị triển khai theo giai đoạn (Progressive):**
1. **Giai đoạn đầu (MVP)**: chưa cần AI, tập trung hệ thống nền tảng vững (Booking Engine, PMS, Nhắc việc Check-in) như đã thiết kế ở Bước 6.1-6.4
2. **Giai đoạn 2**: bổ sung chatbot AI trả lời câu hỏi cơ bản trên Zalo/Website, giảm tải CSKH
3. **Giai đoạn 3**: thêm Dynamic Pricing AI và dự đoán Occupancy khi đã có đủ dữ liệu lịch sử booking (thường cần tối thiểu vài tháng đến 1 năm dữ liệu để mô hình học có ý nghĩa)
4. **Giai đoạn 4 (khi mở rộng quy mô)**: cân nhắc AI OCR xác minh GTTT và AI Damage Detection khi số lượng property tăng đủ lớn để việc tự động hóa các bước thủ công này mang lại lợi ích rõ rệt so với chi phí đầu tư

---
✅ **Đã hoàn thành Bước 6.** Bạn muốn tiếp tục sang **Bước 7: ERD (Entity Relationship Diagram)** không?

## 7. ERD (Entity Relationship Diagram)

> Thiết kế mô hình dữ liệu dựa trên toàn bộ phân tích Bước 0-6: thuật ngữ, quy trình E2E, business rules, và các module đã xác định. ERD này là bản thiết kế mức khái niệm (conceptual/logical), làm cơ sở cho đội kỹ thuật thiết kế database schema chi tiết.

### 7.1. Sơ đồ ERD tổng thể

```mermaid
erDiagram
    PROPERTY ||--o{ ROOM : "có nhiều"
    ROOM }o--|| ROOM_TYPE : "thuộc loại"
    ROOM_TYPE ||--o{ RATE_PLAN : "có nhiều bảng giá"
    RATE_PLAN }o--|| STAY_SLOT : "áp dụng cho khung giờ"

    ROOM ||--o{ BOOKING : "được đặt trong"
    BOOKING }o--|| STAY_SLOT : "chọn khung giờ"
    BOOKING }o--|| GUEST : "đặt bởi"
    BOOKING }o--|| BOOKING_SOURCE : "đến từ kênh"
    BOOKING ||--o| PAYMENT : "có thanh toán"
    BOOKING ||--o{ BOOKING_STATUS_LOG : "có lịch sử trạng thái"

    GUEST ||--o{ ID_DOCUMENT : "có giấy tờ tùy thân"
    GUEST ||--o{ BOOKING : "đã từng đặt"

    BOOKING ||--o| CHECKIN_RECORD : "có bản ghi check-in"
    CHECKIN_RECORD }o--|| STAFF : "được CSKH xử lý bởi"

    ROOM ||--o{ HOUSEKEEPING_TASK : "phát sinh task dọn"
    HOUSEKEEPING_TASK }o--|| STAFF : "được giao cho Housekeeper"
    BOOKING ||--o| HOUSEKEEPING_TASK : "kích hoạt task sau checkout"

    BOOKING ||--o{ ONSITE_SERVICE_TRANSACTION : "phát sinh giao dịch tại chỗ"
    ONSITE_SERVICE_TRANSACTION }o--|| SERVICE_ITEM : "gồm món/dịch vụ"

    PROPERTY ||--o{ STAFF : "có nhân sự phụ trách"
    STAFF }o--|| ROLE : "có vai trò"

    BOOKING ||--o| SUPPLY_COST_RECORD : "có thể phát sinh chi phí vật tư"
    ROOM ||--o{ SUPPLY_COST_RECORD : "ghi nhận tại phòng"

    GUEST ||--o{ TEMP_RESIDENCE_DECLARATION : "có khai báo tạm trú"
    BOOKING ||--o| TEMP_RESIDENCE_DECLARATION : "gắn với booking"
```

### 7.2. Danh sách Entity & Thuộc tính chính

| Entity | Mô tả | Thuộc tính chính |
|---|---|---|
| **PROPERTY** | Một căn homestay cụ thể | `property_id`, `name`, `address`, `total_rooms` |
| **ROOM** | Một phòng cụ thể trong property | `room_id`, `property_id` (FK), `room_type_id` (FK), `room_code`, `standard_capacity` |
| **ROOM_TYPE** | Loại phòng | `room_type_id`, `name` (Standard/Deluxe/Family), `description`, `standard_capacity` |
| **STAY_SLOT** | Khung giờ lưu trú | `stay_slot_id`, `name` (Ban ngày/Buổi tối/Qua đêm), `start_time`, `end_time`, `spans_next_day` (bool) |
| **RATE_PLAN** | Bảng giá theo Room Type + Khung giờ + thời điểm | `rate_plan_id`, `room_type_id` (FK), `stay_slot_id` (FK), `date_range_start`, `date_range_end`, `base_price`, `extra_guest_fee`, `min_los` |
| **GUEST** | Hồ sơ khách hàng (Guest Profile) | `guest_id`, `full_name`, `phone`, `source_channel_first_seen`, `created_at` |
| **ID_DOCUMENT** | Giấy tờ tùy thân của khách | `id_document_id`, `guest_id` (FK), `document_image_url`, `document_number`, `expiry_date`, `verified_status` (Chưa có/Chờ xác minh/Đã xác minh/Hết hạn), `verified_by_staff_id` (FK), `verified_at` |
| **BOOKING** | Bản ghi đặt phòng | `booking_id`, `room_id` (FK), `guest_id` (FK), `stay_slot_id` (FK), `booking_source_id` (FK), `check_in_datetime`, `check_out_datetime`, `num_guests`, `total_amount`, `booking_status` (Pending/Confirmed/Checked-in/Checked-out/Cancelled/Expired), `hold_expires_at`, `created_at` |
| **BOOKING_SOURCE** | Nguồn/kênh của booking | `booking_source_id`, `channel_name` (Website/Zalo/Airbnb/Booking.com), `channel_type` (Trực tiếp/OTA), `sync_mode` (API/Manual — chỉ áp dụng OTA) |
| **BOOKING_STATUS_LOG** | Lịch sử thay đổi trạng thái booking | `log_id`, `booking_id` (FK), `old_status`, `new_status`, `changed_at`, `changed_by` (Hệ thống/Staff) |
| **PAYMENT** | Giao dịch thanh toán booking | `payment_id`, `booking_id` (FK), `amount`, `payment_method` (Chuyển khoản/Tiền mặt/QR), `payment_status` (Chưa thanh toán/Đã thanh toán đủ), `paid_at`, `is_ota_guaranteed` (bool) |
| **CHECKIN_RECORD** | Bản ghi quá trình check-in thực tế | `checkin_record_id`, `booking_id` (FK), `guest_contacted_at` (thời điểm khách liên hệ Zalo), `password_sent_at`, `handled_by_staff_id` (FK), `actual_checkin_at`, `notes` |
| **STAFF** | Nhân sự nội bộ | `staff_id`, `full_name`, `phone`, `role_id` (FK), `assigned_property_ids` |
| **ROLE** | Vai trò nhân sự | `role_id`, `role_name` (Chủ sở hữu/CSKH/Housekeeper) |
| **HOUSEKEEPING_TASK** | Task dọn phòng | `task_id`, `room_id` (FK), `booking_id` (FK, nullable), `assigned_staff_id` (FK), `task_type` (Dọn thường/Tổng vệ sinh), `priority` (Thường/Khẩn - same-day turnover), `status` (Chưa làm/Đang làm/Hoàn thành), `completed_at`, `photo_url` |
| **SERVICE_ITEM** | Danh mục món/dịch vụ tại chỗ | `service_item_id`, `name` (món ăn/khăn tắm), `category` (Menu đồ ăn/Khăn tắm), `unit_price` |
| **ONSITE_SERVICE_TRANSACTION** | Giao dịch dịch vụ tại chỗ | `transaction_id`, `booking_id` (FK), `service_item_id` (FK), `quantity`, `total_price`, `payment_method`, `recorded_by_staff_id` (FK), `recorded_at` |
| **SUPPLY_COST_RECORD** | Chi phí vật tư phát sinh (bao gồm hư hỏng) | `supply_cost_id`, `room_id` (FK), `booking_id` (FK, nullable), `reason` (Vật tư định kỳ/Hư hỏng do khách), `amount`, `recorded_by_staff_id` (FK), `recorded_at` |
| **TEMP_RESIDENCE_DECLARATION** | Khai báo tạm trú | `declaration_id`, `guest_id` (FK), `booking_id` (FK), `declared_at`, `declared_by_staff_id` (FK), `status` (Đã khai báo/Chưa khai báo) |

### 7.3. Giải thích quan hệ quan trọng (Cardinality & Business Meaning)

| Quan hệ | Cardinality | Ý nghĩa nghiệp vụ |
|---|---|---|
| PROPERTY → ROOM | 1-N | Mỗi property có 4-6 phòng (theo mô tả thực tế) |
| ROOM_TYPE → RATE_PLAN → STAY_SLOT | N-N qua RATE_PLAN | Mỗi Room Type có thể có giá khác nhau theo từng Khung giờ lưu trú và theo mùa — đây là điểm mấu chốt từ BR-13 |
| GUEST → ID_DOCUMENT | 1-N | Một khách có thể có nhiều bản ghi GTTT theo thời gian (giấy tờ cũ hết hạn, cập nhật giấy tờ mới) — hệ thống nên lấy bản ghi `verified_status = Đã xác minh` mới nhất còn hiệu lực khi tái sử dụng (BR-8) |
| BOOKING → PAYMENT | 1-1 (tùy chọn) | Với kênh trực tiếp, booking chỉ Confirmed khi có Payment với `payment_status = Đã thanh toán đủ`; với OTA, `is_ota_guaranteed = true` thay thế yêu cầu Payment thực tế (BR-6) |
| BOOKING → ID_DOCUMENT | Gián tiếp qua GUEST | **Quan trọng:** không có ràng buộc bắt buộc (non-blocking) giữa Booking và ID_DOCUMENT đã xác minh — đúng theo BR-7, đây là lý do ERD tách `verified_status` là thuộc tính độc lập trên ID_DOCUMENT, không phải điều kiện khóa trên BOOKING |
| BOOKING → CHECKIN_RECORD | 1-1 (tùy chọn, tạo khi khách liên hệ CSKH) | Ghi nhận thời điểm khách chủ động liên hệ Zalo và CSKH gửi mật khẩu — phục vụ đối chiếu vận hành, không phải cơ chế tự động |
| BOOKING → HOUSEKEEPING_TASK | 1-1 (tự động khi Checked-out) | Đúng theo quy trình 3.5 — mỗi booking khi chuyển Checked-out tự sinh 1 task tương ứng |
| BOOKING → ONSITE_SERVICE_TRANSACTION | 1-N | Một booking (1 lượt lưu trú) có thể phát sinh nhiều giao dịch dịch vụ tại chỗ (nhiều lần gọi món/xin thêm khăn) |
| STAFF → ROLE | N-1 | Một staff có 1 vai trò (Chủ sở hữu/CSKH/Housekeeper) — dùng để áp ma trận phân quyền đã xác định ở Bước 4.3 |

### 7.4. Lưu ý thiết kế quan trọng (rút ra từ các bước phân tích trước)

- **`ID_DOCUMENT` tách khỏi `BOOKING`, gắn với `GUEST`**: phản ánh đúng nghiệp vụ — GTTT là thuộc tính của khách hàng (tái sử dụng được qua nhiều booking), không phải của từng đơn đặt phòng
- **`BOOKING_STATUS_LOG` là bảng lịch sử riêng**, không chỉ 1 trường status trên BOOKING: cần thiết vì có nhiều quy tắc phụ thuộc vào *thời điểm chuyển trạng thái* (ví dụ BR-2: soft-hold hết hạn theo `hold_expires_at`, cần biết chính xác Pending bắt đầu khi nào)
- **`RATE_PLAN` là bảng trung gian 3 chiều** (Room Type × Stay Slot × khoảng thời gian): đây là điểm phức tạp nhất trong ERD, cần đội kỹ thuật đặc biệt lưu ý khi tính Availability để tránh xung đột giữa các khung giờ chồng lấn (đã nêu ở BR-13)
- **`SUPPLY_COST_RECORD` tách biệt khỏi `ONSITE_SERVICE_TRANSACTION`**: đúng theo yêu cầu — doanh thu dịch vụ tại chỗ (khách chủ động mua) và chi phí vật tư (bao gồm hư hỏng) là 2 luồng dữ liệu khác nhau, phục vụ báo cáo tài chính riêng biệt
- **`BOOKING_SOURCE` có trường `sync_mode`**: hỗ trợ thiết kế "2 chế độ" đã thống nhất ở Bước 3.2 — cho phép từng nguồn OTA khai báo đang đồng bộ tự động (API) hay thủ công, để hệ thống biết luồng xử lý phù hợp

---
✅ **Đã hoàn thành Bước 7.** Bạn muốn tiếp tục sang **Bước 8: Phân tích đối thủ & thị trường** không?

## 8. Phân tích đối thủ & thị trường

> Khảo sát các giải pháp phần mềm quản lý homestay/khách sạn nhỏ đang có mặt tại thị trường Việt Nam, để xác định vị trí cạnh tranh và điểm khác biệt hóa cho giải pháp đang thiết kế.

### 8.1. Bảng phân tích đối thủ trực tiếp

| Đối thủ | Mô hình | Điểm mạnh | Điểm hạn chế (so với nhu cầu của bạn) |
|---|---|---|---|
| **ezCloudhotel** (ezCloud) | PMS + Channel Manager (ezCms) + Booking Engine (ezBe) — hệ sinh thái đầy đủ, thị phần lớn nhất VN, kết nối 40-200+ kênh OTA | Rất mạnh về đồng bộ OTA tự động, đã có Booking Engine tích hợp website/fanpage, thương hiệu uy tín, hỗ trợ nhiều mô hình (homestay, hostel, khách sạn); quảng cáo tốc độ check-in rất nhanh và kết nối số lượng lớn kênh OTA, giúp tăng đáng kể công suất phòng | Thiết kế hướng tới **mô hình có lễ tân/vận hành truyền thống**, không có sẵn tính năng "check-in tự động qua CSKH trực Zalo" hay quản lý mật khẩu cửa theo khung giờ linh hoạt như nhu cầu cụ thể của bạn; chi phí trọn gói hệ sinh thái có thể cao so với quy mô 1-3 property |
| **GoHost** | App di động quản lý homestay quy mô nhỏ-vừa, tiếng Việt hoàn toàn | Thiết kế riêng cho chủ nhà quy mô nhỏ-vừa, chạy trên điện thoại, giao diện đơn giản không cần rành công nghệ, tự động tổng hợp doanh thu từ các kênh OTA lẫn đặt trực tiếp | Tập trung vào **quản lý nội bộ + tổng hợp đa kênh**, chưa thấy nhấn mạnh vào cổng tự phục vụ cho khách hàng tự đặt phòng chủ động (self-service booking) — đây là khoảng trống bạn có thể khai thác |
| **oHotel** (OXU Việt Nam) | PMS cho cơ sở lưu trú nhỏ-vừa | Cập nhật trạng thái phòng theo thời gian thực, hỗ trợ tính giá linh hoạt theo giờ/qua đêm/theo gói, có khả năng kết nối thiết bị phần cứng như khóa từ và hệ thống điện thông minh | Đây là đối thủ **gần nhất về mặt tính năng khung giờ linh hoạt** (giờ/qua đêm/gói) — cần tìm hiểu sâu hơn nếu cạnh tranh trực tiếp trong phân khúc này; tuy nhiên tích hợp khóa từ là "cứng" (phần cứng đồng bộ), khác với mô hình "staff-in-the-loop" đơn giản của bạn |
| **SMILE PMS** | PMS chuyên sâu, phát triển từ 2002, target homestay/khách sạn/resort | Kinh nghiệm lâu năm, đa dạng phân khúc | Sản phẩm lâu đời, định hướng khách sạn truyền thống hơn homestay tự vận hành không lễ tân |
| **ACMan Hotel** | PMS + phần mềm nhà hàng tích hợp | Có thêm module quản lý dịch vụ ăn uống (gần với nhu cầu "menu đồ ăn" của bạn) | Định hướng khách sạn/nhà hàng kết hợp, không chuyên biệt cho mô hình homestay tự vận hành |
| **KhachSanSo.vn** | Nền tảng đơn giản, thực dụng, hướng nhà nghỉ/homestay/khách sạn mini | Triết lý sản phẩm chủ trương không làm phức tạp hóa, không bắt chủ cơ sở thay đổi toàn bộ quy trình ngay từ đầu, tập trung vào các việc quan trọng nhất trong vận hành hằng ngày | Triết lý sản phẩm gần với nhu cầu thực tế của bạn (đơn giản, thực dụng), nhưng chưa rõ có tính năng CSKH-trực-Zalo hay khung giờ lưu trú linh hoạt hay không — cần khảo sát demo trực tiếp nếu muốn so sánh sâu |
| **TCSOFT Hotel / FPT.iHotel** | PMS doanh nghiệp lớn | Bộ tính năng phong phú, hạ tầng doanh nghiệp | Phù hợp nhất với khách sạn/chuỗi/resort quy mô vừa và lớn — **quá cỡ (overkill)** so với quy mô 1-3 property/4-6 phòng của bạn |

### 8.2. Đối thủ gián tiếp (không phải phần mềm PMS chuyên biệt)

| Loại | Ví dụ | Vai trò cạnh tranh |
|---|---|---|
| Quản lý thủ công (chính bạn hiện tại) | Excel, sổ tay, Zalo | "Đối thủ" gần nhất về chi phí (gần như 0đ) nhưng đánh đổi bằng rủi ro double-booking và thiếu chuyên nghiệp — đây là baseline để đo hiệu quả đầu tư phần mềm mới |
| OTA tự thân (Airbnb, Booking.com) | Airbnb có tính năng nhắn tin, hướng dẫn check-in tự động sẵn có | Với booking qua OTA, chủ nhà có thể tận dụng công cụ có sẵn của OTA thay vì phải tự xây — nhưng chỉ áp dụng cho phần nhỏ booking qua kênh này (đã xác định là tỷ trọng thấp) |
| Nền tảng đặt lịch/CRM đa năng (không chuyên homestay) | Các công cụ lịch hẹn, chatbot Zalo OA tổng quát | Có thể lắp ghép tạm thời cho một phần nhu cầu (VD: chatbot trả lời tự động) nhưng không có model dữ liệu chuyên biệt cho Room/Booking/Rate Plan như PMS chuyên ngành |

### 8.3. Khoảng trống thị trường (Market Gap) — Cơ hội khác biệt hóa

Dựa trên khảo sát trên, hầu hết đối thủ tập trung vào 1 trong 2 hướng: **(a)** hệ sinh thái đầy đủ nhưng phức tạp/tốn kém (ezCloudhotel), hoặc **(b)** app quản lý nội bộ đơn giản nhưng thiếu chiều sâu ở cổng tự phục vụ khách hàng (GoHost và tương tự). Giải pháp của bạn có thể định vị vào khoảng trống:

1. **Chuyên biệt hóa cho mô hình "không lễ tân, CSKH trực online"**: Đây là mô hình vận hành khá đặc thù (đã phân tích kỹ ở Bước 3) mà chưa thấy đối thủ nào quảng bá rõ ràng — hầu hết PMS trên thị trường vẫn giả định có nhân sự tại chỗ xử lý check-in.
2. **Khung giờ lưu trú linh hoạt (Ban ngày/Buổi tối/Qua đêm)**: oHotel có tính năng gần giống (theo giờ/qua đêm/gói) — cần khảo sát sâu hơn nếu muốn làm nổi bật khác biệt, nhưng đây không phải chỗ trống hoàn toàn.
3. **Quy trình xác minh GTTT song song, không chặn luồng đặt phòng**: Một thiết kế UX tối ưu tốc độ chuyển đổi (giảm ma sát khi đặt phòng) — đối thủ lớn hướng khách sạn truyền thống thường không tối ưu cho luồng này vì họ có lễ tân xác minh tại chỗ.
4. **Chi phí/độ phức tạp phù hợp quy mô 1-3 property**: Không cần trả cho bộ tính năng dư thừa của hệ sinh thái lớn (ezCloud), nhưng vẫn đủ chuyên sâu hơn app quản lý cơ bản.

### 8.4. Rủi ro cạnh tranh cần lưu ý

- **Rào cản gia nhập thấp về mặt kỹ thuật**: Các đối thủ lớn (đặc biệt ezCloud) hoàn toàn có thể bổ sung tính năng "check-in không lễ tân" nếu thấy nhu cầu thị trường đủ lớn — lợi thế khác biệt hóa của bạn có thể không bền vững lâu dài nếu chỉ dừng ở tính năng, cần xây thêm lợi thế về trải nghiệm/vận hành thực tế.
- **OTA ngày càng tự động hóa quy trình check-in riêng** (ví dụ Airbnb đã có sẵn cơ chế hướng dẫn tự check-in) — nếu tỷ trọng OTA của bạn tăng trong tương lai, cần theo dõi để không bị OTA "lấy mất" vai trò điều phối check-in.
- **Thông tin trên đây dựa trên khảo sát nhanh qua tìm kiếm web** (thời điểm phân tích), tính năng và giá cả của các đối thủ có thể đã thay đổi — khuyến nghị **demo trực tiếp 2-3 đối thủ gần nhất (GoHost, oHotel, KhachSanSo.vn)** trước khi chốt quyết định xây dựng riêng hay mua giải pháp có sẵn.

---
✅ **Đã hoàn thành Bước 8 — hoàn tất toàn bộ 8 bước phân tích domain.** Bạn muốn mình tổng hợp lại bản tóm tắt điều hành (Executive Summary) cho toàn bộ tài liệu, hay có điều chỉnh nào ở Bước 8 trước?
