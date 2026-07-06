# GameHub — Kiến Trúc Hệ Thống & Hợp Đồng Tích Hợp

Tài liệu này mô tả cách nền tảng nhiều game ghép lại với nhau, và **hợp đồng (contract)** mà mỗi game con phải tuân theo. Đây là tài liệu tham chiếu cho cả repo `gamehub` lẫn mọi repo game (`masoi`, ...).

> **Tech stack đã chốt** (chi tiết [`tech-stack.md`](tech-stack.md)): subdomain mỗi game · **Supabase Auth** làm IdP · FE **Next.js + React Native** · BE **Node.js + TypeScript** · Docker trên GCP VM / AWS EC2 + Nginx · **Cloudflare** (DNS + WAF) · **Redis** (job queue + pub/sub) · **mỗi service một Postgres instance riêng**.

**Tài liệu chi tiết theo chủ đề** (chỉ mục đầy đủ: [`README.md`](README.md)): auth & refresh token → [`auth-flows.md`](auth-flows.md) · vai trò/quyền → [`roles-permissions.md`](roles-permissions.md) · định danh/tìm kiếm người dùng → [`user-identity.md`](user-identity.md) · dữ liệu → [`db-schema.md`](db-schema.md) · API → [`api-routes.md`](api-routes.md) · thiết kế → [`ui-ux.md`](ui-ux.md)/[`screens.md`](screens.md)/[`design-system.md`](design-system.md) · lộ trình → [`implementation-plan.md`](implementation-plan.md) · thư viện dùng chung → [`../lib/README.md`](../lib/README.md).

## 1. Tổng quan kiến trúc

```mermaid
graph TD
  Client["Trình duyệt / React Native app"]
  CF["Cloudflare — DNS · WAF · proxy TLS (*.example.com)"]
  NGINX["Nginx reverse proxy (VM) — route theo Host"]
  Hub["hub.example.com · GameHub<br/>FE Next (Vercel) · BE Node/TS<br/>Profile · Dashboard · Tìm kiếm người dùng · Postgres riêng"]
  Masoi["masoi.example.com · GAME MASOI<br/>FE Next · BE Node/TS · verify JWT<br/>game logic · Postgres riêng"]
  Other["&lt;game&gt;.example.com · GAME khác<br/>verify JWT · game logic · Postgres riêng"]
  Supa["Supabase Auth (IdP)<br/>phát hành JWT · JWKS"]
  Redis["Redis · BullMQ + pub/sub"]

  Client -->|HTTPS| CF --> NGINX
  NGINX --> Hub
  NGINX --> Masoi
  NGINX --> Other
  Hub -. verify JWT .-> Supa
  Masoi -. verify JWT .-> Supa
  Other -. verify JWT .-> Supa
  Masoi -. Hub Internal API .-> Hub
  Masoi -. jobs · realtime .-> Redis
```

Mỗi game là **service triển khai độc lập** (deploy riêng, scale riêng, DB riêng). Danh tính người dùng do **Supabase Auth** cấp; mọi service chỉ **verify JWT** của Supabase — không service nào tự làm login.

## 2. Định tuyến — Subdomain mỗi game (đã chốt)

| Vai trò | Host |
| :--- | :--- |
| Hub (dashboard, hồ sơ, tìm kiếm người dùng) | `hub.example.com` (hoặc apex `example.com`) |
| Đăng nhập tập trung | `hub.example.com/login` (nơi chạy Supabase OAuth) |
| Game Ma Sói | `masoi.example.com` |
| Game tiếp theo | `<game>.example.com` |

- **Cloudflare** giữ DNS (wildcard `*.example.com`) + WAF + proxy/TLS ở edge. Origin là VM chạy **Nginx** route theo `Host` header tới đúng container BE/FE.
- **FE** có thể deploy Vercel (mỗi subdomain một project) **hoặc** Docker trên VM sau Nginx — cả hai đều đứng sau Cloudflare.
- **CORS:** vì mỗi game là một origin riêng, BE mỗi game chỉ cần allow đúng origin FE của mình. API gọi bằng `Authorization: Bearer` (không dựa cookie cross-origin) nên CORS đơn giản.
- **Ngoại lệ — Hub User API cho tìm kiếm người chơi:** `GET /api/v1/users/search` (Hub) là API **duy nhất** được phép gọi cross-origin trực tiếp từ FE của bất kỳ game nào (kèm Bearer token của chính người dùng, không phải service-to-service), phục vụ tìm/mời người chơi vào room. Hub allowlist CORS theo domain khai báo trong `games` registry. Chi tiết: [`user-identity.md`](user-identity.md) mục 3.

## 3. Auth / SSO — Supabase Auth làm IdP (đã chốt)

**Nguồn danh tính là Supabase Auth**, không phải một OIDC server tự viết. GameHub là **app dựng trên Supabase Auth**, cộng thêm hồ sơ/dashboard/tìm kiếm người dùng. Game con là **resource server**: chỉ verify JWT do Supabase phát hành, **không bao giờ tự làm login**.

### 3.1. Vì sao Supabase & free tier có đủ không
- Free tier Supabase Auth: **~50,000 MAU** (monthly active users) — dư sức cho một app nhóm bạn/đồng nghiệp. ✅
- Lưu ý free tier: project **tự pause sau 7 ngày hoàn toàn không hoạt động** (có người dùng đều thì không pause); DB 500MB. Khi cần có thể lên Pro (~$25/tháng) sau. Với quy mô hiện tại, free tier ổn.

### 3.2. Bật khóa ký bất đối xứng (BẮT BUỘC cho kiến trúc nhiều service)
Mặc định cũ của Supabase ký JWT bằng HS256 (shared secret) — nếu dùng cách đó thì **mọi game phải giữ chung 1 secret** (rủi ro rò rỉ, khó xoay). Thay vào đó **bật "JWT Signing Keys" bất đối xứng (ECC P-256 / RS256)** trong Supabase:
- Supabase công bố public key tại JWKS: `https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json`.
- Mỗi game verify **offline** bằng public key (không cần biết secret, không gọi lại mỗi request), xoay khóa an toàn qua `kid`.

### 3.3. Luồng đăng nhập & "login 1 lần, chơi nhiều game" qua subdomain
Vấn đề: mỗi subdomain là một origin; Supabase mặc định lưu session ở `localStorage` **theo từng origin** → không tự chia sẻ. Giải pháp đã chốt:
1. Dùng **`@supabase/ssr`** với **lưu session ở cookie**, đặt **`domain=.example.com`** (cookie cha) → mọi subdomain (`hub`, `masoi`, ...) đọc **chung một phiên**.
2. Người dùng đăng nhập một lần tại `hub.example.com/login` (Supabase social OAuth). Cookie `.example.com` được set → mở `masoi.example.com` là đã có phiên.
3. Nếu người dùng vào thẳng `masoi.example.com` mà chưa có phiên → FE game redirect sang `hub.example.com/login?redirect=...`, xong quay lại.
4. FE gọi BE game kèm `Authorization: Bearer <access_token>`. Supabase client tự refresh token (không service nào tự gia hạn).

> **React Native:** không có cookie/subdomain — RN dùng Supabase client lưu session ở SecureStore/AsyncStorage, gửi Bearer token tới API game; OAuth qua deep-link redirect. Cùng một Supabase project ⇒ cùng danh tính với web.

### 3.4. Định dạng JWT (contract — đổi = breaking change cho mọi game)
JWT do Supabase phát hành, ký bất đối xứng (mục 3.2). Game phải kiểm:

| Claim | Ý nghĩa & cách dùng |
| :--- | :--- |
| `iss` | `https://<project-ref>.supabase.co/auth/v1` — kiểm đúng issuer |
| `sub` | **User UUID toàn cục** (ổn định) — **khóa người chơi** trong mọi DB game |
| `aud` | Thường `"authenticated"` — kiểm có mặt |
| `exp` / `iat` | Hết hạn / phát hành — kiểm còn hạn |
| `email`, `user_metadata` (name, avatar) | Chỉ để hiển thị, **không** làm khóa định danh |
| `app_metadata` / custom claims | Phân quyền (VD `admin`) — thêm qua **Supabase Auth Hook** (custom access token hook) nếu cần |

### 3.5. Game con KHÔNG được làm
- Không tự làm login form / lưu mật khẩu / tự phát hành JWT.
- Không tin `email`/`name`/`avatar` làm khóa — chỉ tin `sub`.
- Không giữ Supabase **service_role key** (chỉ GameHub backend giữ, dùng cho tác vụ admin).

## 4. Phân chia dữ liệu & trách nhiệm

| Thuộc GameHub | Thuộc từng Game |
| :--- | :--- |
| Danh tính (Supabase Auth) | Bảng người chơi trong game (khóa theo `sub`) |
| Hồ sơ mở rộng, định danh (`nickname`/`display_name`), danh hiệu tổng hợp | Toàn bộ trạng thái ván đấu, log game |
| Games registry (id, tên, subdomain, icon, trạng thái) | Điểm/kết quả **và bảng xếp hạng (BXH) riêng** trong game |
| Khung Push Notification (kênh, token thiết bị) | Nội dung sự kiện game cần bắn (gọi Hub API) |

> **BXH không thuộc Hub** (quyết định 2026-07-05): mỗi game tự thiết kế & lưu bảng xếp hạng của mình. Hub chỉ nhận `game_results` qua Internal API để phục vụ lịch sử/danh hiệu/rivalries — không cộng dồn điểm xuyên game (các game có bản chất "điểm" khác nhau, gộp lại không có ý nghĩa công bằng).

**Mỗi service một Postgres instance riêng** (đã chốt — xem mục 6): Hub một DB, mỗi game một DB. Không service nào truy cập DB của service khác; dữ liệu chung đi qua Hub Internal API (mục 5). Supabase Auth là nguồn danh tính; dữ liệu quan hệ của Hub (hồ sơ mở rộng, registry) nằm ở **Postgres riêng của Hub** để nhất quán nguyên tắc tách biệt.

## 5. Giao tiếp Game → Hub (Hub Internal API)
Game gọi API nội bộ của Hub (**service-to-service**, xác thực bằng client-credentials riêng — **không** dùng token người dùng) để:
- Báo kết quả mùa giải → Hub lưu lịch sử, cập nhật danh hiệu & rivalries (không dùng để tính BXH — BXH do từng game tự quản, xem mục 4).
- Yêu cầu gửi Push Notification ("đến lượt bạn", "Cán cân đảo chiều").
- Đọc metadata hồ sơ hiển thị.

Định nghĩa thành **Hub Internal API có version** (`/internal/v1/...`), tách khỏi API người dùng.

## 6. Hạ tầng (đã chốt)

| Thành phần | Lựa chọn |
| :--- | :--- |
| DNS / WAF / edge TLS | **Cloudflare** (wildcard `*.example.com`, proxy bật) |
| Reverse proxy origin | **Nginx** trên VM, route theo `Host` |
| Backend | **Docker** trên **GCP VM** hoặc **AWS EC2** |
| Frontend web | **Vercel** (mỗi subdomain 1 project) hoặc Docker trên VM — **mỗi FE (Hub và mọi game) là PWA**: mobile-first bắt buộc, installable, Web Push, Service Worker cache (`docs/ui-ux.md` mục 1-2, 8) |
| Frontend mobile | **React Native** — kênh song song/bổ sung, không phải điều kiện để web có trải nghiệm gần-native |
| Job queue / scheduler | **Redis + BullMQ** (delayed jobs chốt mốc thời gian) |
| Realtime fan-out | **Redis pub/sub** (cho game cần realtime) |
| Database | **Nhiều Postgres instance** (mỗi service một DB, có thể Docker trên VM) |

**Vì sao nhiều DB instance:** tách bạch để backup/restore độc lập, tránh nhầm lẫn dữ liệu giữa game, và **giới hạn bán kính sự cố** — một DB sập không kéo sập cả hệ thống. Đánh đổi: nhiều instance để vận hành/giám sát hơn (chấp nhận được ở quy mô này).

## 7. Chuẩn hóa & lưu ý xuyên suốt
- **Thời gian:** toàn hệ thống chuẩn hóa **UTC** ở backend/DB; chỉ hiển thị theo giờ người dùng ở FE. Quan trọng vì game Async chốt Turn theo lịch.
- **Versioning contract:** JWT claims (mục 3.4) và Hub Internal API (mục 5) phải version hóa; đổi phá vỡ phải báo mọi game.
- **Bí mật khóa:** `service_role` key và client-credentials chỉ nằm ở backend, không lộ ra FE/RN.
- **Cookie domain:** thống nhất `.example.com` cho auth cookie (mục 3.3) — đổi domain là đổi toàn bộ SSO.

## 8. Cấu trúc repo GameHub (dự kiến — monorepo)
```
gamehub/
├── docs/                 # toàn bộ tài liệu (chỉ mục: docs/README.md)
├── lib/                  # thư viện dùng chung cho Hub & mọi game (verify-JWT, types, Internal API client)
├── apps/
│   ├── web/              # (chưa có) Next.js — dashboard, hồ sơ, tìm kiếm người dùng, admin
│   ├── backend/          # (chưa có) Node/TS — User/Admin API + Internal API
│   └── mobile/           # (chưa có) React Native
└── packages/             # (tùy chọn) package nội bộ khác
```
> `lib/` là **chủ hợp đồng nền tảng** (auth + Internal API) — game ở repo khác import lib này (cách phân phối: [`../lib/README.md`](../lib/README.md) mục 5).

## 9. Việc cần làm tiếp
Lộ trình chi tiết theo giai đoạn ở [`implementation-plan.md`](implementation-plan.md). Tóm tắt xương sống: Supabase (asymmetric JWT) → `lib` verify-JWT → Auth web+BE (cookie `.example.com`) → Profile/Dashboard → Internal API → Danh hiệu/Push → tích hợp Ma Sói → Admin → hardening.
