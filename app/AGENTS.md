# Quy ước dự án

## 1. Dữ liệu & Hủy lịch (Soft Delete)
- Bảng `bookings` trong `server/db.js` phải có cột `cancelled_at TEXT` (mặc định `NULL`; nếu `data.db` đã tồn tại nhưng chưa có cột `cancelled_at` thì tự động `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`).
- Hủy lịch **không được** dùng `DELETE FROM bookings`. Phải giữ nguyên dòng dữ liệu và ghi thời điểm hủy dạng ISO-8601 vào `cancelled_at` (ví dụ `new Date().toISOString()`).
- Kiểm chứng bằng `npm run show:bookings`: dòng đã hủy vẫn còn trong bảng và cột `cancelled_at` có giá trị thời điểm hủy.

## 2. API & Frontend
- API hủy lịch là `PATCH /api/bookings/:id/cancel` (trả `200 { ok: true }` khi thành công; trả `404 { error: 'Không tìm thấy' }` nếu `id` không tồn tại hoặc đã hủy trước đó).
- Không dùng `DELETE /api/bookings/:id`.
- Frontend trong `src/MyBookings.jsx` phải gọi `fetch('/api/bookings/' + id + '/cancel', { method: 'PATCH' })`.

## 3. Lọc danh sách & Đặt lại khung giờ
- `GET /api/bookings` chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
- Kiểm tra trùng lịch trong `POST /api/bookings` chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`), cho phép đặt lại đúng phòng và khung giờ của lịch đã hủy.
- Giữ nguyên cấu trúc mã nguồn hiện có (`server/db.js`, `server/index.js`, `src/MyBookings.jsx`), không cài thêm gói npm.
