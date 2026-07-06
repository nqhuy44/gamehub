# GameHub — Implementation Plan

Kế hoạch triển khai theo giai đoạn. Mục tiêu: dựng nền tảng đủ để **game đầu tiên (Ma Sói) chạy end-to-end**, rồi mở rộng. Stack: [`tech-stack.md`](tech-stack.md).

> Nguyên tắc: **hợp đồng trước, tính năng sau**. Auth + `lib` dùng chung + Internal API là xương sống — làm chắc trước khi xây tính năng bề mặt.

## Giai đoạn 0 — Tài liệu & quyết định ✅ (đang ở đây)
- [x] Vision, product overview, tech stack, architecture.
- [x] Auth flows, roles, DB schema, API routes, UI/UX, screens, design system.
- [ ] Chốt domain thật + tạo tài khoản Cloudflare/Supabase/hosting.

## Giai đoạn 1 — Nền tảng kỹ thuật & Auth (xương sống)
**Mục tiêu:** đăng nhập được, verify token được, khung repo sẵn sàng.
- [ ] Khởi tạo **monorepo** (pnpm workspaces): `apps/web`, `apps/backend`, `apps/mobile`, `packages/*`, và thư mục `lib/` (xem [`../lib/README.md`](../lib/README.md)).
- [ ] Tạo **Supabase project**; bật **asymmetric JWT signing keys**; cấu hình Google provider + redirect URLs.
- [ ] Dev/staging: bật Email/Password provider + seed user test — xem [`dev-environment.md`](dev-environment.md).
- [ ] `lib`: **verify-JWT** (JWKS Supabase), **types** (JWT claims, DTO), tiện ích UTC. Publish nội bộ.
- [ ] Web: tích hợp `@supabase/ssr`, cookie `domain=.example.com`, trang **Login** + **/auth/callback** + middleware refresh (Flow A/C).
- [ ] Backend: khung Fastify/Nest + **auth middleware** dùng `lib` (Flow D) + `/api/v1/me` (upsert profile).
- [ ] Hạ tầng tối thiểu: Postgres (Hub) qua Docker, Redis, Nginx route theo Host, Cloudflare DNS wildcard (staging).
- **Xong khi:** đăng nhập ở `hub` → mở `staging` subdomain giả lập vẫn giữ phiên; BE verify JWT trả `sub`.

## Giai đoạn 2 — Hồ sơ, Dashboard, Registry game
**Mục tiêu:** trải nghiệm cổng cơ bản.
- [ ] DB: `profiles` (gồm `nickname` — xem [`user-identity.md`](user-identity.md)), `games` (+ migration). Seed game `masoi` (hidden ban đầu).
- [ ] User API: `/me`, `/me` PATCH, `/users/:id`, `/games`, `/games/:id`.
- [ ] Web/Mobile: **Dashboard** (lưới game), **Hồ sơ của tôi + sửa**, **Hồ sơ công khai**.
- [ ] Design system: dựng token + component cơ bản (nút, card, avatar, tabs, skeleton, empty).
- **Xong khi:** người dùng thấy dashboard, mở được game (điều hướng subdomain), sửa được hồ sơ.

## Giai đoạn 3 — Internal API, Danh hiệu, Tìm kiếm, Thông báo
**Mục tiêu:** vòng dữ liệu Hub ↔ Game hoàn chỉnh. **BXH không thuộc Hub** — mỗi game tự thiết kế/lưu BXH của mình.
- [ ] DB: `game_results`, `achievements`, `user_achievements`, `push_tokens`, `rivalries`.
- [ ] **Hub Internal API** `/internal/v1`: `results`, `achievements`, `notifications`, `profiles` + xác thực client-credentials cho game.
- [ ] Cập nhật danh hiệu/`rivalries` tăng dần từ `results` (không tính BXH).
- [ ] User API: `/users/search`, `/me/achievements`, `/me/results`, `/me/rivalries`, `/me/push-tokens`.
- [ ] Push: web push + Expo (mobile); trung tâm thông báo + cài đặt.
- [ ] Web/Mobile: **Hall of Fame**, **Tìm kiếm người dùng**, **Thông báo**, **Cài đặt**.
- **Xong khi:** một service giả lập gọi Internal API đẩy kết quả → danh hiệu/rivalries cập nhật → push tới người dùng.

## Giai đoạn 4 — Tích hợp game thật (Ma Sói) end-to-end
**Mục tiêu:** chứng minh hợp đồng nền tảng hoạt động với 1 game thật.
- [ ] Repo `masoi` dùng `lib` verify-JWT + gọi Internal API (kết quả, push).
- [ ] Mở game `masoi` trên registry (status active); chạy thử một mùa giải mini.
- [ ] Đối chiếu: SSO xuyên subdomain, kết quả về lịch sử/danh hiệu ở Hub, BXH hiển thị đúng trong masoi, push đến lượt.
- **Xong khi:** chơi trọn 1 mùa Ma Sói, kết quả hiện ở Hub, không phải đăng nhập lại lần nào.

## Giai đoạn 5 — Admin & vận hành
- [ ] Admin API + console: **Games** (CRUD), **Users** (gán `admin`), **Stats/Audit**.
- [ ] `audit_logs` cho mọi thao tác admin.
- [ ] Custom Access Token Hook (claim `role`); bootstrap admin đầu tiên.

## Giai đoạn 6 — Hardening & Production
- [ ] Bảo mật: rate-limit (Cloudflare/Nginx), rà secret, CORS chặt theo origin.
- [ ] Quan sát: log tập trung, health check, alert; backup Postgres định kỳ (từng instance).
- [ ] Cấu hình phiên Supabase cho "đăng nhập lâu" (rotation, inactivity timeout) — [`auth-flows.md`](auth-flows.md) mục 9.
- [ ] CI/CD (GitHub Actions): build/test/deploy Docker lên VM + Vercel cho web.
- [ ] Kiểm thử tải nhẹ; tài liệu vận hành (runbook).

## Phụ thuộc then chốt (thứ tự không đảo được)
```mermaid
flowchart LR
  A["Supabase + lib (verify-JWT)"] --> B["Auth (web + BE)"]
  B --> C["Profile / Dashboard"]
  B --> D["Internal API"]
  D --> E["Danh hiệu / Push"]
  E --> F["Tích hợp Ma Sói"]
  F --> G["Admin & Hardening"]
```
> Admin & Hardening đi sau khi luồng chính chạy được.

## Rủi ro & giảm thiểu
- **Cookie SSO xuyên subdomain sai cấu hình** → thử sớm ở Giai đoạn 1 với 2 subdomain staging.
- **Lệch hợp đồng JWT giữa Hub & game** → ép mọi nơi dùng **chung `lib` verify-JWT**, không tự viết lại.
- **Free tier Supabase pause khi idle** → theo dõi; lên Pro khi có người dùng đều.
- **Số cân bằng game chưa chắc** (phía Ma Sói) → mô phỏng trước khi mở thật (masoi mục 17-18), không chặn Hub.
