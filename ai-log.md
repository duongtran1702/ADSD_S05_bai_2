# Nhật ký giao việc — S05 Bài 02

- Họ tên: Trần Trí Dương
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Bảng đối chiếu quy ước trong `AGENTS.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch | `AGENTS.md` chỉ ghi chung chung "Dữ liệu phải an toàn, không làm mất thông tin quan trọng"; code dùng `DELETE FROM bookings WHERE id = ?` làm mất hẳn dòng | Không xóa dòng, giữ nguyên dữ liệu và ghi thời điểm hủy vào cột `cancelled_at` | `npm run show:bookings` sau khi sửa: dòng `id = 1` vẫn còn với `cancelled_at = '2026-12-11T02:57:22.689Z'` |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi "API viết theo chuẩn REST"; code dùng `DELETE /api/bookings/:id` | API hủy phải là `PATCH /api/bookings/:id/cancel`, cả backend và `src/MyBookings.jsx` gọi đúng endpoint này | `PATCH /api/bookings/1/cancel` trả `200 {"ok":true}` |
| 3 | Lọc danh sách & đặt lại khung giờ | `AGENTS.md` chưa có quy ước lọc lịch đã hủy | `GET /api/bookings` chỉ trả lịch có `cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm trùng với lịch có `cancelled_at IS NULL` | `GET /api/bookings?owner=Nam` chỉ trả `id = 2`; `POST /api/bookings` đặt lại phòng 1 ngày `2026-12-14` `09:00-10:00` trả `201 {"ok":true}` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Viết lại `AGENTS.md` với các quy ước kiểm được cho chức năng hủy lịch (cột `cancelled_at`, API `PATCH /api/bookings/:id/cancel`, lọc danh sách và cho phép đặt lại khung giờ). | Đã cập nhật `AGENTS.md` thành 3 nhóm quy ước cụ thể, đo kiểm được. | Đọc lại `AGENTS.md`, đối chiếu đủ 3 quy tắc nghiệp vụ. |
| 2 | Sửa chức năng hủy lịch trong `app/` theo đúng `AGENTS.md`. | Đã sửa `server/db.js`, `server/index.js`, `src/MyBookings.jsx` và chạy `npm run build` thành công. | Chạy `PATCH /api/bookings/1/cancel`, `GET /api/bookings?owner=Nam`, `POST /api/bookings` đặt lại khung giờ, và `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch.
- Phát hiện bằng cách nào: Kiểm chứng đủ 3 quy tắc nghiệp vụ: (1) `npm run show:bookings` xác nhận dòng `id = 1` còn nguyên với `cancelled_at`; (2) `PATCH /api/bookings/1/cancel` trả `{"ok":true}`; (3) `GET /api/bookings?owner=Nam` ẩn lịch đã hủy và `POST /api/bookings` đặt lại được khung giờ `09:00-10:00` ngày `2026-12-14` ở phòng 1.
- Đã xử lý và kiểm lại ra sao: Chạy `npm run build` (pass, 0 lỗi) và lưu kết quả kiểm chứng.
