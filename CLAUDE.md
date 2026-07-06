# GameHub — CLAUDE.md

Hướng dẫn cho Claude Code khi làm việc trong repo này.

## Repo này là gì
GameHub là **nền tảng trung tâm (Platform Hub)** của một hệ sinh thái nhiều mini-game Async chơi cho nhóm bạn/đồng nghiệp. Nó **KHÔNG chứa logic game**. Nó chịu trách nhiệm:
- **Auth / SSO** — là Identity Provider (OIDC/OAuth2). Người dùng đăng nhập **một lần** ở đây, mọi game con dùng chung phiên.
- **User Profile** — hồ sơ, nickname/định danh tìm-mời, avatar, thành tích, danh hiệu (Hall of Fame) tổng hợp từ mọi game.
- **Dashboard game** — trang chủ liệt kê các game, điểm vào từng game.
- **Tìm kiếm người dùng** — theo `user_id`/nickname, phục vụ mời vào room ở game (`docs/user-identity.md`).

> **BXH (Bảng Xếp Hạng) KHÔNG thuộc Hub** — mỗi game tự thiết kế & lưu BXH của mình. Đừng thêm bảng/route leaderboard xuyên game vào Hub; xem `docs/architecture.md` mục 4.

Mỗi game (VD `masoi`) là **một repo riêng, backend + frontend riêng**, chỉ tin vào token do GameHub phát hành. Xem `docs/architecture.md`.

## Cấu trúc repo (dự kiến — monorepo)
```
gamehub/
├── docs/                 # Tài liệu (chỉ mục: docs/README.md) — ĐỌC TRƯỚC KHI CODE
│   ├── vision.md · product-overview.md · tech-stack.md · architecture.md
│   ├── auth-flows.md · roles-permissions.md · user-identity.md · db-schema.md · api-routes.md
│   ├── ui-ux.md · screens.md · design-system.md · implementation-plan.md
├── lib/                  # Thư viện dùng chung (verify-JWT, types, Internal API client) — lib/README.md
├── apps/{web,backend,mobile}/   # (chưa có) Next · Node/TS · React Native
└── packages/             # (tùy chọn)
```
> Đang ở **giai đoạn docs, CHƯA code** (implementation-plan Giai đoạn 0). Hoàn thiện tài liệu trước.

## Tech stack (đã chốt — chi tiết ở `docs/architecture.md`)
Subdomain mỗi game · **Supabase Auth** làm IdP (verify JWT qua JWKS, ký bất đối xứng) · FE **Next.js + React Native** · BE **Node.js + TypeScript** · Docker trên GCP VM / AWS EC2 + **Nginx** · **Cloudflare** (DNS + WAF) · **Redis** (BullMQ job queue + pub/sub) · **mỗi service một Postgres instance riêng**.

## Nguyên tắc khi code ở đây
- **Ranh giới rõ ràng:** đừng đưa luật/logic của bất kỳ game cụ thể nào vào đây. Hub chỉ biết "có những game nào" ở mức metadata (id, tên, subdomain, icon), không biết luật chơi.
- **Auth là hợp đồng công khai:** Supabase phát hành JWT; mọi thay đổi về format token/claim → là **breaking change** với tất cả game con. Cập nhật `docs/architecture.md` và version hóa cẩn thận.
- **Cookie SSO scope `.example.com`** để login-once chạy xuyên subdomain (`@supabase/ssr`, cookie cha) — đổi domain là đổi toàn bộ SSO.
- **UTC** ở backend/DB, chỉ hiển thị giờ local ở FE.
- **Mobile-first & PWA là yêu cầu cứng, áp cho cả Hub lẫn mọi game con** (`docs/ui-ux.md` mục 1-2, 8): viết CSS mobile trước (`min-width` mở rộng desktop), web phải là PWA installable + Web Push + cache offline tự đứng được, không chờ RN app.

## Tài liệu liên quan (repo khác)
- Game Ma Sói: repo `masoi` (thư mục cạnh repo này), `docs/game-design.md` + `docs/architecture.md`.

## Quy ước chung
- Tài liệu thiết kế viết bằng tiếng Việt (đối tượng người dùng VN).
- Commit/push chỉ khi được yêu cầu. Nhánh mặc định: xem `git branch`.
