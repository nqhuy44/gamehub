# GameHub — Screens

Danh mục màn hình của Hub (web Next + React Native dùng chung IA). Mỗi màn hình: mục đích · thành phần chính · trạng thái/đường đi. Nguyên tắc UX: [`ui-ux.md`](ui-ux.md).

Ký hiệu quyền: 🌐 công khai · 🔑 cần đăng nhập · 🛡️ admin.

## 1. Auth

### S1. Login 🌐
- **Mục đích:** đăng nhập SSO.
- **Thành phần:** logo, nút "Đăng nhập với Google" (+ provider khác), điều khoản.
- **Đi tiếp:** thành công → `redirect` param (Dashboard hoặc game gọi tới). Xem [`auth-flows.md`](auth-flows.md) Flow A.

### S2. Auth Callback 🌐
- Màn hình chuyển tiếp (spinner) xử lý `code` → set phiên → redirect. Không có nội dung tương tác.

## 2. Trải nghiệm chính

### S3. Dashboard (Trang chủ) 🔑
- **Mục đích:** điểm khởi hành; chọn game.
- **Thành phần:** lời chào + avatar; **"Đang chơi"** (các mùa/phòng đang diễn ra, badge "tới lượt bạn"); **lưới Game** (icon, tên, mô tả ngắn, trạng thái `active/maintenance`); banner thông báo lớn nếu có.
- **Trạng thái:** empty (chưa chơi game nào → CTA khám phá); maintenance (game mờ, nhãn "bảo trì").
- **Đi tiếp:** chạm game → điều hướng subdomain game (SSO sẵn).

### S4. Game Detail (tùy chọn) 🔑
- **Mục đích:** giới thiệu ngắn 1 game trước khi vào.
- **Thành phần:** mô tả, ảnh, nút "Chơi ngay" (→ subdomain), BXH của riêng game.

### S5. Hồ sơ của tôi 🔑
- **Mục đích:** xem thành tích cá nhân.
- **Thành phần:** avatar/nickname/tên hiển thị/bio (nút sửa); thống kê (tỉ lệ thắng, số mùa, theo game — nếu game cung cấp); **Danh hiệu/Hall of Fame**; **Kẻ thù truyền kiếp / Cạ cứng**; lịch sử kết quả gần đây.
- **Không hiển thị BXH ở đây** — BXH thuộc từng game (link "Chơi ngay" ở S4 dẫn vào game, nơi có BXH riêng).

### S6. Chỉnh sửa hồ sơ 🔑
- Form: `nickname` (kiểm unique/format real-time), `display_name`, `avatar` (upload/URL), `bio`. Lưu → `PATCH /me`. Xem quy tắc nickname: [`user-identity.md`](user-identity.md) mục 2.

### S7. Hồ sơ công khai 🌐/🔑
- Bản rút gọn của S5 cho người khác (ẩn field riêng tư). Vào từ tìm kiếm/lịch sử đối đầu.

### S8. Trung tâm Thông báo 🔑
- **Thành phần:** danh sách thông báo (đến lượt / biến động / kết thúc mùa / hệ thống), đánh dấu đã đọc, deep link.
- Liên kết tới **Cài đặt push**.

### S9. Cài đặt 🔑
- **Tài khoản:** thông tin, liên kết social.
- **Thông báo:** bật/tắt theo loại, quản lý thiết bị/kênh (`push_tokens`).
- **Phiên:** đăng xuất (thiết bị này) / đăng xuất tất cả (global sign-out, [`auth-flows.md`](auth-flows.md) Flow E).
- **Giao diện:** light/dark/hệ thống.

## 3. Admin 🛡️

### S10. Admin — Games
- Bảng registry: thêm/sửa/ẩn game (`name`, `url`, `icon`, `status`, `sort_order`). CRUD → Admin API mục 3.

### S11. Admin — Users
- Tìm người dùng (theo `user_id`/nickname); xem hồ sơ; **gán/thu hồi `admin`**; (tùy chọn) khóa tài khoản. Admin vẫn là user bình thường ở mọi game — xem [`roles-permissions.md`](roles-permissions.md) mục 7.

### S12. Admin — Stats & Audit
- Thống kê (MAU, game active, số mùa/kết quả nhận về); xem `audit_logs`.

## 4. Trạng thái hệ thống (chung)
- **S0. Splash/Loading** — khởi tạo phiên (đọc cookie/SecureStore).
- **404 / lỗi** — trang lỗi thân thiện + về Dashboard.
- **Maintenance nền tảng** — thông báo bảo trì toàn hub.

## 5. Bản đồ điều hướng (rút gọn)
```mermaid
flowchart LR
  Login["S1 Login"] --> Callback["S2 Callback"] --> Dashboard["S3 Dashboard"]
  Dashboard -->|mở game| Game["(subdomain game — BXH riêng ở đây)"]
  Dashboard --> MyProfile["S5 Hồ sơ của tôi"] --> EditProfile["S6 Sửa hồ sơ"]
  MyProfile --> PubProfile["S7 Hồ sơ công khai"]
  Dashboard --> Notif["S8 Thông báo"] --> PushSettings["S9 Cài đặt push"]
  Dashboard --> Settings["S9 Cài đặt"]
  Dashboard --> Admin["S10-12 Admin 🛡️<br/>Games · Users · Stats"]
```
