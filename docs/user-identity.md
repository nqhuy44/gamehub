# GameHub — Định danh người dùng (User ID · Nickname · Tìm kiếm & Mời)

Tài liệu này mô tả cách một người chơi được định danh trên nền tảng, và cách game (VD `masoi`) tra cứu người chơi để mời vào phòng. Vai trò/quyền: [`roles-permissions.md`](roles-permissions.md). Schema: [`db-schema.md`](db-schema.md) bảng `profiles`. API: [`api-routes.md`](api-routes.md).

## 1. Ba lớp định danh của một user

| Lớp | Do ai đặt | Đổi được? | Duy nhất? | Dùng để làm gì |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | Hệ thống (= Supabase `sub`, UUID) | Không | Có (tuyệt đối) | Khóa chính xuyên hệ thống — mọi bảng (Hub + mọi game) tham chiếu người chơi qua đây. Không tự nhập/gõ tay, dùng khi đã có sẵn (copy link, response API). |
| `nickname` | Người dùng tự đặt (đổi được) | Có | Có (unique, không phân biệt hoa/thường) | Tìm kiếm & mời vào room — cái người khác **gõ tay** để tìm ra bạn. |
| `display_name` | Người dùng tự đặt (đổi được) | Có | **Không** | Chỉ để hiển thị (avatar, tên trên BXH riêng của game, hồ sơ...). Không dùng để tra cứu vì có thể trùng nhiều người. |

**Vì sao tách `nickname` khỏi `display_name`:** `display_name` là tên hiển thị tự do (VD "Huy 🐺", có thể trùng, có emoji) — hợp cho hiển thị nhưng không hợp để tìm kiếm/mời chính xác. `nickname` bị ràng buộc chặt hơn (mục 2) để đảm bảo tìm đúng người, không nhầm.

## 2. Quy tắc `nickname`

- Charset: chỉ chữ thường `a-z`, số `0-9`, `_` và `.` — **không** khoảng trắng, không ký tự đặc biệt/emoji/Unicode có dấu.
- Độ dài: 3–20 ký tự.
- **Duy nhất, không phân biệt hoa/thường** (so khớp theo `lower(nickname)` — xem index ở `db-schema.md`).
- Có thể đổi bất kỳ lúc nào qua `PATCH /me` (mục 3), miễn còn trống. Đổi nickname **không** ảnh hưởng `user_id` — mọi liên kết trong game vẫn nguyên vẹn vì chúng khóa theo `user_id`, không theo `nickname`.
- Validate 2 nơi: Zod ở API (mục 3) và `CHECK` constraint ở DB (đồng bộ regex, chống ghi trực tiếp sai định dạng).

## 3. Tìm kiếm & mời vào room

Việc tạo/mời vào room là **của từng game** (Hub không quản lý room/invite — đúng ranh giới đã chốt ở `vision.md` mục 5). Nhưng danh tính người chơi (profile) thuộc Hub, nên Hub cung cấp **một API tra cứu công khai, rút gọn** để FE của bất kỳ game nào gọi khi cần tìm người mời:

```
GET /api/v1/users/search?q=<user_id_hoặc_nickname>&limit=
```
- Cần JWT hợp lệ (User API bình thường).
- Khớp **chính xác** nếu `q` là `user_id` (UUID); khớp **tiền tố** (prefix, không phân biệt hoa/thường) nếu `q` là nickname. Yêu cầu `q` tối thiểu 2 ký tự khi tìm theo nickname (chống liệt kê toàn bộ danh sách người dùng).
- Trả về danh sách rút gọn: `{ user_id, nickname, display_name, avatar_url }[]` — không có field riêng tư.
- **CORS:** đây là API **duy nhất của Hub được phép gọi cross-origin trực tiếp từ FE game** (kèm Bearer token của chính người dùng, không phải service-to-service) — Hub allowlist origin của các game đã đăng ký trong registry. Chi tiết ngoại lệ CORS: `architecture.md` mục 2.

**Luồng mời điển hình (VD trong `masoi`):** Host mở màn hình tạo/quản lý phòng trong game → gõ nickname bạn muốn mời → FE game gọi thẳng `GET hub.example.com/api/v1/users/search?q=...` → chọn người → game **tự lưu** lời mời/thành viên phòng trong DB riêng của game (khóa theo `user_id` trả về) → Hub không biết và không cần biết về room này.

## 4. Mô hình tài khoản Admin

Xem chi tiết & lý do ở [`roles-permissions.md`](roles-permissions.md) mục 7. Tóm tắt: **admin không phải loại tài khoản riêng** — vẫn là một `user_id`/nickname/display_name bình thường qua Supabase, chỉ khác claim `role=admin`. Admin chơi game bình thường như mọi người chơi (game chỉ thấy `sub`, không biết ai là admin nền tảng).

## 5. Việc cần làm tiếp
- [ ] Thêm cột `nickname` vào migration `profiles` (đã phác thảo ở `db-schema.md`).
- [ ] `PATCH /me` validate nickname bằng Zod (regex mục 2) + xử lý lỗi trùng (409).
- [ ] Cấu hình CORS allowlist ở Hub backend cho `/api/v1/users/search` theo domain trong bảng `games`.
- [ ] (Tuỳ chọn, không chặn MVP) rate-limit endpoint search để chống dò quét nickname hàng loạt.
