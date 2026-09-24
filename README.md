# HsT Homestay Management

> **EN:** Business analysis for a management system for small homestay chains (1–3 properties, 4–6 rooms each). It covers the business model, end-to-end operating processes, stakeholders, business rules, system modules, a data model (ERD) and competitor research, as the groundwork for building the product.

Phân tích nghiệp vụ cho **hệ thống quản lý vận hành homestay quy mô nhỏ**: 1–3 căn, mỗi căn 4–6 phòng, không có lễ tân tại chỗ, CSKH trực online qua Zalo.

| | |
|---|---|
| **Vai trò** | Business Analyst |
| **Giai đoạn** | Phân tích domain ✅ → PRD → UX → Kiến trúc → Phát triển |
| **Phương pháp** | BABOK, Business Model Canvas, Lean Canvas, BMAD Method |
| **Công cụ** | Claude Code, Mermaid, Markdown, Git/GitHub |

📄 **Tài liệu chính:** [Phân tích domain vận hành homestay](docs/planning-artifacts/homestay-domain-analysis.md)

---

## Bài toán

Chủ homestay vận hành 1–3 căn **hoàn toàn thủ công**, bằng sổ sách, Excel và Zalo. Khi bắt đầu có nhiều căn, cách làm này gây ra:

- **Double booking** vì phòng được bán song song trên Zalo, website và OTA (Airbnb, Booking.com)
- **Thất thoát doanh thu** và khó đối soát thanh toán, công nợ OTA
- **Thông tin khách rải rác** nên khó chăm sóc lại và khó remarketing
- **Khách phải nhắn tin qua lại** mới biết phòng trống và giá

**Mục tiêu:** một hệ thống xây mới hoàn toàn, gồm
1. **Hệ thống vận hành nội bộ**: phòng, booking, khách, dọn phòng, thanh toán
2. **Kênh tự phục vụ cho khách**: tự xem phòng trống, giá và tự đặt phòng

## Nội dung phân tích

| # | Phần | Kết quả chính |
|---|---|---|
| 0 | Tổng quan domain | Đặc điểm ngành, bảng thuật ngữ, các nhóm phần mềm hiện có |
| 1 | Business Model Canvas | 9 khối, có công thức doanh thu và chi phí chi tiết |
| 2 | Lean Canvas | Vấn đề, giải pháp, lợi thế cạnh tranh |
| 3 | Quy trình End-to-End | 6 quy trình: đặt phòng trực tiếp, đặt qua OTA, check-in không lễ tân, lưu trú, check-out và dọn phòng, hậu mãi; kèm bảng rủi ro |
| 4 | Stakeholder | Sơ đồ stakeholder, ma trận vai trò và quyền hạn |
| 5 | Phân tích sâu quy trình | Input/Output/Actor từng bước, quy tắc nghiệp vụ, **công thức tính giá booking**, ngoại lệ |
| 6 | Ứng dụng và chức năng | Kiến trúc tổng quan, **11 module**, bảng chức năng chi tiết, ứng dụng AI |
| 7 | ERD | **19 entity**, quan hệ và ý nghĩa nghiệp vụ, lưu ý thiết kế |
| 8 | Đối thủ và thị trường | 7 đối thủ trực tiếp (ezCloudhotel, GoHost, oHotel…), đối thủ gián tiếp, **khoảng trống thị trường** |

Các quy trình và ERD được vẽ bằng **Mermaid**, GitHub hiển thị trực tiếp thành sơ đồ.

## Phạm vi hệ thống đề xuất

```mermaid
flowchart LR
    Guest([Khách hàng]) --> BE[Booking Engine]
    OTA([Airbnb / Booking.com]) --> SYNC[Đồng bộ booking OTA]
    BE --> INV[Tồn phòng & Giá]
    SYNC --> INV
    INV --> PMS[PMS - Vận hành]
    PMS --> CHK[Nhắc việc Check-in]
    PMS --> HK[Housekeeping]
    PMS --> CRM[CRM - Hồ sơ khách]
    PMS --> PAY[Thanh toán]
    PMS --> SVC[Dịch vụ tại chỗ]
    PMS --> NOTI[Thông báo tự động]
    PAY --> RPT[Báo cáo & Dashboard]
    CRM --> RPT
```

## Điểm khác biệt so với thị trường

Rút ra từ phần phân tích đối thủ:

- **Thiết kế cho mô hình "không lễ tân, CSKH trực online"**, một cách vận hành phổ biến ở homestay nhỏ nhưng chưa được phần mềm nào hỗ trợ riêng
- **Khung giờ lưu trú linh hoạt**: ban ngày, buổi tối, qua đêm
- **Xác minh giấy tờ tùy thân chạy song song**, không chặn luồng đặt phòng, giúp giảm ma sát khi chốt đơn
- **Chi phí và độ phức tạp vừa với quy mô 1–3 căn**: không thừa tính năng như hệ sinh thái lớn, nhưng sâu hơn app quản lý đơn giản

## Cấu trúc repo

```
├── docs/
│   ├── planning-artifacts/   # Phân tích domain, PRD, UX, kiến trúc
│   └── test-artifacts/       # Kế hoạch và kết quả kiểm thử
└── README.md
```

## Lộ trình

- [x] Phân tích domain
- [ ] PRD (Product Requirements Document)
- [ ] Thiết kế UX
- [ ] Kiến trúc hệ thống
- [ ] Epic và User Story
- [ ] Phát triển MVP: Booking Engine, PMS, Tồn phòng & Giá
