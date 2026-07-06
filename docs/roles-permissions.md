# GameHub — Roles & Permissions

Vai trò cấp **nền tảng** và cách phân quyền. Vai trò trong-game (VD "Host" của một phòng, "Sói"/"Dân" trong Ma Sói) **không** thuộc đây — đó là chuyện của từng game.

## 1. Hai vai trò cấp nền tảng

| Vai trò | Ai | Quyền chính |
| :--- | :--- | :--- |
| **user** | Mọi người dùng đã đăng nhập (mặc định) | Quản lý hồ sơ của mình, chơi game, tìm kiếm/xem hồ sơ công khai, quản lý thông báo |
| **admin** | Người vận hành nền tảng | Toàn quyền user + quản lý registry game, người dùng, gán vai trò, xem thống kê |

> Không có vai trò "Host" cấp nền tảng: bất kỳ **user** nào cũng có thể tạo/cấu hình phòng **bên trong một game**; quyền đó do game tự quản.

## 2. Nguồn chân lý của `role`
- `role` lưu trong **Supabase `app_metadata`** của user (không phải `user_metadata` — `app_metadata` người dùng không tự sửa được).
- Một **Custom Access Token Hook** của Supabase copy `app_metadata.role` vào **claim `role`** của JWT.
- Backend (Hub & game) đọc `role` từ JWT đã verify (xem [`auth-flows.md`](auth-flows.md) mục 5). Mặc định thiếu claim ⇒ coi là `user`.
- Chỉ **admin** (qua Hub backend dùng `service_role`) mới đổi được `role` của người khác.

## 3. Ma trận quyền (Hub)

| Hành động | user | admin |
| :--- | :---: | :---: |
| Xem/sửa hồ sơ **của mình** | ✅ | ✅ |
| Xem hồ sơ công khai người khác | ✅ | ✅ |
| Tìm kiếm người dùng theo `user_id`/nickname | ✅ | ✅ |
| Đăng ký/quản lý push token của mình | ✅ | ✅ |
| Mở game từ dashboard | ✅ | ✅ |
| Sửa hồ sơ **người khác** | ❌ | ✅ |
| CRUD **registry game** (thêm/ẩn/sửa game) | ❌ | ✅ |
| Gán/thu hồi vai trò `admin` | ❌ | ✅ |
| Xem thống kê vận hành, nhật ký admin | ❌ | ✅ |
| Bật/tắt hiển thị một game (maintenance) | ❌ | ✅ |

## 4. Thực thi quyền (enforcement)
- **Backend là nơi thực thi thật.** Mọi endpoint admin (`/api/v1/admin/*`) kiểm `role === 'admin'` sau khi verify JWT; thiếu quyền → **403**.
- **Frontend chỉ ẩn/hiện UI** cho gọn (VD ẩn menu Admin), **không** được coi là bảo mật.
- **Hub Internal API** (`/internal/v1/*`) không dùng `role` người dùng — xác thực bằng **client-credentials của service** (game ↔ hub), tách biệt hoàn toàn (xem [`api-routes.md`](api-routes.md) mục 4).

## 5. Bootstrap admin đầu tiên
- Chưa có admin nào ⇒ gán thủ công qua Supabase dashboard/SQL: set `app_metadata.role = 'admin'` cho user đầu tiên.
- Sau đó admin đó dùng Admin console để cấp quyền cho người khác.

## 6. Vai trò trong-game vs nền tảng (làm rõ ranh giới)
| Khái niệm | Cấp | Quản bởi |
| :--- | :--- | :--- |
| user / admin | Nền tảng | Hub (Supabase `app_metadata`) |
| Host của phòng | Trong game | Từng game (khóa theo `sub`) |
| Vai trò ván đấu (Sói, Dân, Tiên Tri...) | Trong game | Từng game |

Game chỉ nhận `sub` (+ tùy chọn `role` nền tảng); mọi vai trò trong-game do game tự cấp phát và lưu trong DB riêng của game.

## 7. Mô hình tài khoản Admin (một danh tính, không tách biệt)

Admin **không phải** một loại tài khoản/hệ đăng nhập riêng. Đó vẫn là một user đăng nhập qua Supabase (IdP) như mọi người, chỉ khác ở claim `role=admin` trong `app_metadata` (mục 2) — không có "cổng đăng nhập admin" riêng, không có mật khẩu/luồng auth thứ hai.

- **Admin vẫn chơi game bình thường:** claim `role` chỉ ảnh hưởng quyền gọi `/api/v1/admin/*` ở Hub. Với bất kỳ game nào, admin cũng chỉ là 1 `sub` như mọi người chơi khác (mục 6) — game không biết và không cần biết ai đang có quyền admin nền tảng.
- **Vì sao không tách tài khoản riêng:** tách riêng nghĩa là phải tự dựng thêm một luồng auth thứ hai, vi phạm nguyên tắc "chỉ Supabase làm auth" (`vision.md` mục 4.2, `architecture.md` mục 3) và tạo ra 2 nguồn danh tính phải đồng bộ thủ công — rủi ro lệch dữ liệu, tăng bề mặt tấn công.
- Một người có thể vừa là admin (quản trị nền tảng) vừa là user bình thường (chơi cùng nhóm bạn) trên **cùng một tài khoản**, cùng `user_id`/nickname (xem [`user-identity.md`](user-identity.md)).
