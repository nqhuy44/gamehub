# GameHub — Database Schema

Schema **Postgres riêng của Hub** (tách khỏi Supabase Auth và khỏi DB của game). Danh tính do Supabase quản; ở đây chỉ tham chiếu người dùng qua `user_id = sub` (UUID Supabase), **không FK cứng xuyên hệ thống**.

> DDL dưới đây là **phác thảo để bàn**, chưa phải migration cuối. Dùng Drizzle/Prisma sinh migration khi code. Thời gian: `timestamptz` chuẩn UTC.

## 1. Sơ đồ quan hệ (mức khái niệm)
```mermaid
erDiagram
  profiles ||--o{ user_achievements : "có"
  achievements ||--o{ user_achievements : "được cấp"
  profiles ||--o{ push_tokens : "đăng ký"
  profiles ||--o{ game_results : "tham gia"
  games ||--o{ game_results : "sinh ra"
  games ||--o{ achievements : "định nghĩa (nullable)"
  profiles ||--o{ rivalries : "dẫn xuất/cache"

  profiles {
    uuid user_id PK "= Supabase sub"
    text nickname "unique, đổi được — tìm/mời"
    text display_name
    text avatar_url
  }
  games {
    text id PK "slug, VD masoi"
    text url
    text status "active|maintenance|hidden"
  }
  game_results {
    uuid id PK
    text game_id FK
    text season_id
    uuid user_id
    text outcome
    int points
  }
  leaderboard_snapshots {
    text scope PK "global | game_id"
    uuid user_id PK
    int total_points
  }
  audit_logs {
    uuid id PK
    uuid actor_id "admin"
    text action
  }
```
> `audit_logs` đứng độc lập (không FK người dùng cứng). Quan hệ trên là **logic** — không có FK xuyên DB tới `auth.users` (mục 3). **Không có bảng leaderboard ở Hub** — BXH thuộc từng game (mục 3, xem `architecture.md` mục 4).

## 2. Bảng

### 2.1. `profiles` — hồ sơ mở rộng của người dùng
```sql
CREATE TABLE profiles (
  user_id      uuid PRIMARY KEY,              -- = Supabase auth sub
  nickname     text NOT NULL,                 -- định danh tìm kiếm/mời, xem user-identity.md
  display_name text NOT NULL,
  avatar_url   text,
  bio          text,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT nickname_format CHECK (nickname ~ '^[a-z0-9_.]{3,20}$')
);
CREATE UNIQUE INDEX ON profiles (lower(nickname));
```
- Tạo (upsert) lần đầu khi user đăng nhập (từ thông tin Supabase). `display_name`/`avatar` có thể seed từ social rồi cho sửa; `nickname` seed tự động (VD từ email) rồi bắt đổi nếu trùng.
- `nickname` duy nhất không phân biệt hoa/thường (index theo `lower()`), người dùng đổi được bất kỳ lúc nào qua `PATCH /me` — chi tiết quy tắc & lý do tách khỏi `display_name`: [`user-identity.md`](user-identity.md).

### 2.2. `games` — registry game trong hệ sinh thái
```sql
CREATE TABLE games (
  id          text PRIMARY KEY,               -- slug ổn định, VD 'masoi'
  name        text NOT NULL,
  description text,
  icon_url    text,
  url         text NOT NULL,                   -- 'https://masoi.example.com'
  status      text NOT NULL DEFAULT 'active',  -- active | maintenance | hidden
  sort_order  int  NOT NULL DEFAULT 0,
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
```
- Admin CRUD. Dashboard đọc bảng này để render lưới game.

### 2.3. `game_results` — kết quả mùa giải do game báo về (Internal API)
```sql
CREATE TABLE game_results (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  game_id     text NOT NULL REFERENCES games(id),
  season_id   text NOT NULL,                   -- id mùa giải phía game
  user_id     uuid NOT NULL,                   -- người chơi (sub)
  outcome     text NOT NULL,                   -- win | lose | draw
  placement   int,                             -- hạng trong mùa (nếu có, chỉ để hiển thị lịch sử)
  points      int  NOT NULL DEFAULT 0,         -- điểm tự do do game định nghĩa (lịch sử/hiển thị)
  metadata    jsonb NOT NULL DEFAULT '{}',     -- tuỳ game (vai trò, danh hiệu...)
  created_at  timestamptz NOT NULL DEFAULT now(),
  UNIQUE (game_id, season_id, user_id)         -- idempotent khi game gửi lại
);
CREATE INDEX ON game_results (user_id);
CREATE INDEX ON game_results (game_id, season_id);
```
- **Idempotent:** `UNIQUE(game_id, season_id, user_id)` + upsert để game gửi lại không nhân đôi.
- **Dùng để làm gì:** phục vụ `/me/results` (lịch sử của tôi), tính `user_achievements`/`rivalries` — **không** dùng để Hub xếp hạng xuyên game. `points`/`placement` chỉ là dữ liệu tự do game gửi kèm (đơn vị mỗi game có thể khác bản chất), Hub không cộng dồn thành BXH. Nếu game muốn có BXH, tự lưu & tính trong DB riêng của game (xem `architecture.md` mục 4).

### 2.4. `achievements` & `user_achievements` — danh hiệu / Hall of Fame
```sql
CREATE TABLE achievements (
  code        text PRIMARY KEY,                -- 'great_deceiver', 'unlucky_saint'...
  name        text NOT NULL,
  description text,
  icon_url    text,
  game_id     text REFERENCES games(id)        -- NULL = danh hiệu cấp nền tảng
);

CREATE TABLE user_achievements (
  user_id     uuid NOT NULL,
  code        text NOT NULL REFERENCES achievements(code),
  game_id     text REFERENCES games(id),
  awarded_at  timestamptz NOT NULL DEFAULT now(),
  metadata    jsonb NOT NULL DEFAULT '{}',
  PRIMARY KEY (user_id, code, awarded_at)
);
```

### 2.5. `push_tokens` — kênh nhận thông báo
```sql
CREATE TABLE push_tokens (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     uuid NOT NULL,
  channel     text NOT NULL,                   -- web | expo | telegram | discord
  token       text NOT NULL,                   -- endpoint/token/chat_id
  device_info jsonb NOT NULL DEFAULT '{}',
  created_at  timestamptz NOT NULL DEFAULT now(),
  last_seen_at timestamptz,
  UNIQUE (user_id, channel, token)
);
```

### 2.6. `rivalries` — "Kẻ thù truyền kiếp" / "Cạ cứng" (cache dẫn xuất)
```sql
CREATE TABLE rivalries (
  user_id       uuid NOT NULL,
  other_user_id uuid NOT NULL,
  kind          text NOT NULL,                 -- nemesis | ally
  score         int  NOT NULL DEFAULT 0,       -- số lần đối đầu/đồng minh
  updated_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, other_user_id, kind)
);
```
- Tính từ dữ liệu game gửi về (metadata trong `game_results` hoặc event riêng). Là cache, có thể tính lại.

### 2.7. `audit_logs` — nhật ký hành động admin
```sql
CREATE TABLE audit_logs (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  actor_id    uuid NOT NULL,                   -- admin thực hiện
  action      text NOT NULL,                   -- 'game.update', 'role.grant'...
  target      text,                            -- id đối tượng bị tác động
  detail      jsonb NOT NULL DEFAULT '{}',
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

## 3. Ghi chú thiết kế
- **Không FK tới `auth.users`:** danh tính ở Supabase (DB khác). `user_id` chỉ là UUID tham chiếu logic; toàn vẹn tham chiếu người dùng đảm bảo ở tầng ứng dụng.
- **`role` không nằm ở đây:** nguồn chân lý `role` là Supabase `app_metadata` (xem [`roles-permissions.md`](roles-permissions.md)). Không lưu trùng ở Hub DB để tránh lệch.
- **Vì sao DB Hub riêng:** nhất quán nguyên tắc "mỗi service một DB" (architecture mục 6) — backup/restore độc lập, hạn chế bán kính sự cố.
- **Dữ liệu game không bao giờ vào đây** trừ bản tóm tắt kết quả (`game_results`) do game chủ động đẩy qua Internal API.
- **Không có BXH ở Hub:** đã bỏ bảng `leaderboard_snapshots` — mỗi game tự thiết kế & lưu bảng xếp hạng của mình (quyết định 2026-07-05, xem `architecture.md` mục 4). `game_results` ở đây chỉ phục vụ lịch sử/danh hiệu/rivalries.
- **`nickname` unique không phân biệt hoa/thường:** enforce bằng `UNIQUE INDEX (lower(nickname))`, không phải `UNIQUE` trực tiếp trên cột — tránh 2 nickname chỉ khác hoa/thường (VD `Huy` vs `huy`) cùng tồn tại.
