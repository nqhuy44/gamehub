# GameHub — Product Overview

> Tài liệu này mô tả **GameHub như một sản phẩm** (cổng nền tảng). Tôn chỉ chung cho mọi game xem [`vision.md`](vision.md). GameHub **không** chứa logic game.

## 1. Một câu định nghĩa
GameHub là **cổng trung tâm** để một nhóm bạn/đồng nghiệp đăng nhập **một lần** rồi chơi nhiều mini-game Async, xem hồ sơ, thành tích và bảng xếp hạng chung — "Steam thu nhỏ" cho các game suy luận theo mùa.

## 2. Vấn đề & giá trị
| Vấn đề | GameHub giải quyết |
| :--- | :--- |
| Mỗi game một tài khoản, đăng nhập lại phiền | **SSO 1 lần** (Supabase), chơi mọi game |
| Chơi xong không có gì để "khoe"/"cà khịa" | **Hồ sơ, danh hiệu tổng hợp** xuyên game (BXH do từng game tự thiết kế & hiển thị) |
| Không biết có game gì, vào ở đâu | **Dashboard** liệt kê & mở nhanh từng game |
| Async nên hay quên tới lượt | **Push Notification** tập trung |

## 3. Người dùng (personas)
- **Người chơi (User):** thành viên nhóm bạn/đồng nghiệp. Vào ~5-15 phút/ngày, muốn xem tới lượt chưa, kết quả hôm qua, mình đang top mấy.
- **Chủ phòng (Host):** cũng là User nhưng tạo & cấu hình phòng chơi. *Lưu ý: quyền Host là khái niệm **trong từng game**, không phải vai trò cấp nền tảng.*
- **Quản trị (Admin):** vận hành nền tảng — quản lý danh mục game, người dùng, xem thống kê. Chi tiết [`roles-permissions.md`](roles-permissions.md).

## 4. Tính năng cốt lõi của Hub
1. **Auth/SSO** — đăng nhập qua social (Google...) một lần, giữ phiên lâu, xuyên subdomain (xem [`auth-flows.md`](auth-flows.md)).
2. **Dashboard game** — lưới các game (icon, tên, mô tả, trạng thái), mở game bằng 1 chạm (điều hướng sang subdomain game).
3. **Hồ sơ cá nhân** — avatar, tên hiển thị, tiểu sử; thống kê tổng hợp (tỉ lệ thắng, số mùa đã chơi).
4. **Hall of Fame & Danh hiệu** — danh hiệu vui tổng hợp từ các game ("Kẻ lừa gạt vĩ đại", "Thánh nhọ"), "Kẻ thù truyền kiếp"/"Cạ cứng".
5. **Tìm kiếm & mời người chơi** — tra cứu theo `user_id`/nickname (xem [`user-identity.md`](user-identity.md)), dùng khi game cần mời người vào room.
6. **Thông báo** — trung tâm thông báo + push (đến lượt, biến động lớn, kết thúc mùa).
7. **Admin console** — quản lý registry game, người dùng, vai trò, thống kê.

> **Bảng xếp hạng (BXH) không phải tính năng của Hub** — mỗi game tự thiết kế & hiển thị BXH riêng (quyết định 2026-07-05, xem `architecture.md` mục 4). Hub chỉ nhận kết quả mùa giải để phục vụ Hall of Fame/danh hiệu (mục 4).

## 5. Phạm vi

### 5.1. Trong phạm vi MVP
- SSO (Supabase) + phiên lâu + đăng xuất toàn cục.
- Dashboard + registry game (đọc từ DB, admin cấu hình).
- Hồ sơ cơ bản (nickname, tên hiển thị, avatar, bio) + trang hồ sơ công khai.
- Tìm kiếm người dùng theo `user_id`/nickname (phục vụ mời vào room ở game).
- Hub Internal API: nhận kết quả mùa (lịch sử/danh hiệu), yêu cầu push, đọc hồ sơ hàng loạt.
- Web (Next) trước; React Native app song song hoặc ngay sau.
- Admin console tối thiểu: CRUD game registry, gán vai trò.

### 5.2. Ngoài phạm vi (ở Hub)
- **Bất kỳ luật/trạng thái game nào** — thuộc repo game.
- **Bảng xếp hạng (BXH)** — mỗi game tự tính & hiển thị BXH của mình; Hub không tổng hợp điểm xuyên game (các game có bản chất "điểm" khác nhau, gộp lại không công bằng).
- Thanh toán/tiền ảo (nền tảng "tự thỏa thuận phần thưởng", không tiền tệ).
- Chat realtime toàn nền tảng (bàn luận diễn ra ở group chat ngoài đời — chủ đích thiết kế).
- Matchmaking tự động và quản lý room/invite (phòng do người chơi tự tạo & mời **trong game**; Hub chỉ cung cấp API tìm kiếm người dùng, không quản lý room).

## 6. Chỉ số thành công (gợi ý)
- Tỉ lệ quay lại hằng ngày trong mùa giải (DAU/mùa).
- % người dùng bật push & tỉ lệ mở từ push.
- Thời gian từ mở app → vào được game (đo "frictionless").
- Số game cắm vào nền tảng theo thời gian (đo khả năng mở rộng của hợp đồng tích hợp).

## 7. Nguyên tắc sản phẩm (rút từ [`vision.md`](vision.md))
Frictionless (đăng nhập nhanh, không rào cản) · Không áp lực thời gian (Async, 5-15'/ngày) · Tối giản (lướt qua là hiểu) · Mobile-first · Thông báo là mạch máu của trải nghiệm Async.
