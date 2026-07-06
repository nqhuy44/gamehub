# GameHub — API Routes

Ba nhóm API tách biệt: **User API** (FE gọi), **Admin API** (FE admin gọi), **Hub Internal API** (game gọi service-to-service). Tất cả prefix `/api/v1` (user/admin) và `/internal/v1` (service). Xác thực & vai trò: [`auth-flows.md`](auth-flows.md), [`roles-permissions.md`](roles-permissions.md).

Quy ước: JSON, `snake_case` field, thời gian ISO-8601 UTC. Lỗi dạng `{ error: { code, message } }`. Phân trang `?limit=&cursor=`.

## 1. Auth (Next route handlers, không phải REST thuần)
| Method | Path | Mô tả |
| :--- | :--- | :--- |
| GET | `/auth/callback` | Nhận `code` OAuth, đổi lấy session, set cookie `.example.com`, redirect về `redirect` param |
| POST | `/auth/logout` | Đăng xuất (scope local/global), xóa cookie |
> Bản thân việc đăng nhập do Supabase SDK xử lý ở client (`signInWithOAuth`); Hub chỉ cần callback + logout helper.

## 2. User API (`/api/v1`) — cần JWT hợp lệ

| Method | Path | Mô tả | Ghi chú |
| :--- | :--- | :--- | :--- |
| GET | `/me` | Hồ sơ người dùng hiện tại | Tạo profile nếu chưa có (upsert từ `sub`) |
| PATCH | `/me` | Cập nhật `nickname`, `display_name`, `avatar_url`, `bio` | Chỉ chính chủ; đổi `nickname` validate format + unique (409 nếu trùng) — xem [`user-identity.md`](user-identity.md) mục 2 |
| GET | `/me/achievements` | Danh hiệu của mình | |
| GET | `/me/results?game=&limit=&cursor=` | Lịch sử kết quả của mình | Từ `game_results` |
| GET | `/me/rivalries` | "Kẻ thù truyền kiếp"/"Cạ cứng" | |
| POST | `/me/push-tokens` | Đăng ký kênh nhận push | body: `{ channel, token, device_info }` |
| DELETE | `/me/push-tokens/:id` | Gỡ kênh | |
| GET | `/users/:id` | Hồ sơ **công khai** người khác | Ẩn field riêng tư |
| GET | `/users/search?q=&limit=` | Tìm người dùng theo `user_id` (khớp chính xác) hoặc `nickname` (khớp tiền tố) | Trả rút gọn `{user_id, nickname, display_name, avatar_url}[]`; dùng để mời vào room ở game — chi tiết & ngoại lệ CORS: [`user-identity.md`](user-identity.md) mục 3 |
| GET | `/games` | Danh sách game hiển thị | status `active/maintenance`, ẩn `hidden` |
| GET | `/games/:id` | Chi tiết 1 game | |

## 3. Admin API (`/api/v1/admin`) — cần JWT + `role=admin` (403 nếu thiếu)

| Method | Path | Mô tả |
| :--- | :--- | :--- |
| GET | `/admin/games` | Liệt kê tất cả game (kể cả hidden) |
| POST | `/admin/games` | Thêm game vào registry |
| PATCH | `/admin/games/:id` | Sửa (tên, url, icon, `status`, `sort_order`) |
| DELETE | `/admin/games/:id` | Gỡ/ẩn game |
| GET | `/admin/users?query=&limit=&cursor=` | Tìm/liệt kê người dùng |
| PATCH | `/admin/users/:id/role` | Gán/thu hồi `admin` (ghi Supabase `app_metadata` qua service_role) |
| GET | `/admin/stats` | Thống kê vận hành (MAU, game active...) |
| GET | `/admin/audit-logs?limit=&cursor=` | Nhật ký hành động admin |

Mọi thao tác ghi của admin sinh 1 dòng `audit_logs`.

## 4. Hub Internal API (`/internal/v1`) — service-to-service

Game gọi bằng **client-credentials** riêng (không dùng JWT người dùng). Mỗi game có `client_id`/`client_secret` cấp bởi Hub; xác thực qua `Authorization: Bearer <service_token>` (JWT client-credentials) hoặc HMAC ký request. **Không bao giờ để lộ ra FE.**

| Method | Path | Mô tả | Idempotency |
| :--- | :--- | :--- | :--- |
| POST | `/internal/v1/results` | Game báo kết quả mùa giải (batch danh sách người chơi) — phục vụ lịch sử/danh hiệu/rivalries, **không** dùng để Hub tính BXH | Upsert theo `(game_id, season_id, user_id)` |
| POST | `/internal/v1/achievements` | Cấp danh hiệu cho người chơi | Theo `Idempotency-Key` |
| POST | `/internal/v1/notifications` | Yêu cầu gửi push tới 1+ user | body: `{ user_ids[], title, body, data }` |
| GET | `/internal/v1/profiles?ids=a,b,c` | Lấy hồ sơ hiển thị hàng loạt (tên, avatar) | |

**Ví dụ `POST /internal/v1/results`:**
```json
{
  "game_id": "masoi",
  "season_id": "2026-s12-roomABC",
  "results": [
    { "user_id": "uuid-1", "outcome": "win",  "points": 30, "metadata": {"role":"seer"} },
    { "user_id": "uuid-2", "outcome": "lose", "points": 5,  "metadata": {"role":"wolf"} }
  ]
}
```
Hub: upsert `game_results` (lịch sử) → cập nhật `user_achievements`/`rivalries` từ metadata nếu có → 200. Hub **không** tính BXH — nếu game muốn hiển thị bảng xếp hạng, tự lưu & tính trong DB riêng của game.

## 5. Contract & versioning
- **User/Admin API** và **Internal API** version độc lập (`/v1`). Thay đổi phá vỡ → tăng version, thông báo mọi game.
- Định nghĩa schema request/response bằng **Zod** (dùng chung FE/BE, export types sang `lib/`).
- Rate-limit ở Cloudflare/Nginx cho API công khai; Internal API giới hạn theo `client_id`.

## 6. Điều game **không** gọi được
- Không có endpoint nào cho game đọc/sửa dữ liệu người dùng ngoài phạm vi hiển thị (`/internal/v1/profiles`).
- Game không đổi được `role`, không đọc được DB Hub trực tiếp — chỉ qua Internal API.
