# HsT Homestay Management

Hệ thống quản lý vận hành homestay quy mô nhỏ: **1–3 căn, mỗi căn 4–6 phòng**. Mục tiêu là thay sổ sách, Excel và Zalo bằng một nơi quản lý tập trung, và cho khách **tự tra cứu và tự đặt phòng**.

> Trạng thái: **giai đoạn phân tích nghiệp vụ**, chưa có code.

## Phạm vi dự kiến

- **Đặt phòng**: khách tự xem phòng trống, giá và đặt online; quản lý vòng đời booking từ giữ chỗ, đặt cọc, xác nhận, check-in đến check-out
- **Đa kênh**: đồng bộ tồn phòng giữa OTA (Booking.com, Agoda, Airbnb), Fanpage/Zalo và đặt trực tiếp để tránh overbooking
- **Vận hành**: dọn phòng, bảo trì, vật tư tiêu hao; nhắc việc cho CSKH khi khách sắp check-in
- **Giá**: giá theo mùa, cuối tuần, lễ Tết
- **Pháp lý**: hỗ trợ đăng ký lưu trú, xác minh giấy tờ tùy thân của khách

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [Phân tích domain](_bmad-output/planning-artifacts/homestay-domain-analysis.md) | Tổng quan domain, thuật ngữ, quy trình E2E, stakeholder, mô hình dữ liệu, đối thủ |

## Cấu trúc thư mục

```
├── _bmad-output/
│   ├── planning-artifacts/  # Tài liệu phân tích, PRD, kiến trúc
│   └── test-artifacts/      # Kế hoạch và kết quả kiểm thử
├── _bmad/                   # Cấu hình phương pháp BMAD
└── .claude/skills/          # Skill BMAD cho Claude Code
```

## Quy trình làm việc

Dự án dùng [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) với Claude Code:
phân tích domain → PRD → UX → kiến trúc → epic/story → phát triển → kiểm thử.
