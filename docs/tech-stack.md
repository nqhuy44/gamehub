# GameHub — Tech Stack

Toàn bộ công nghệ đã chốt cho nền tảng. Game con dùng lại stack này để nhất quán (xem `masoi/docs/architecture.md`).

## 1. Bảng tổng hợp

| Lớp | Công nghệ | Ghi chú |
| :--- | :--- | :--- |
| **Auth / IdP** | **Supabase Auth** | Nguồn danh tính duy nhất; bật JWT signing keys bất đối xứng (JWKS) |
| **Frontend web** | **Next.js** (App Router) + TypeScript, **PWA bắt buộc** (installable, Web Push, Service Worker cache) | Deploy Vercel hoặc Docker trên VM — chi tiết `docs/ui-ux.md` mục 2, 8 |
| **Frontend mobile** | **React Native** (Expo khuyến nghị) | Dùng chung API/logic với web qua `lib` |
| **Backend** | **Node.js + TypeScript** | REST API + Hub Internal API |
| **DB** | **PostgreSQL** — instance riêng cho Hub | Mỗi service một DB (xem architecture mục 6) |
| **Cache / Queue / PubSub** | **Redis** | BullMQ (job) + pub/sub (realtime cho game) |
| **Reverse proxy** | **Nginx** (trên VM) | Route theo `Host` header |
| **Edge / DNS / WAF** | **Cloudflare** | Wildcard `*.example.com`, TLS edge, WAF |
| **Container** | **Docker** | BE (+ DB tùy chọn) chạy container trên GCP VM / AWS EC2 |
| **CI/CD** | (đề xuất) GitHub Actions | Build/test/deploy |

## 2. Lựa chọn công cụ dev (đề xuất, chốt khi khởi tạo code)
- **Monorepo:** pnpm workspaces (+ Turborepo tùy chọn) để chia `apps/*` và `packages/*`. Áp cho cả Hub lẫn game.
- **Ngôn ngữ:** TypeScript strict mode toàn bộ.
- **Backend framework:** Fastify (nhẹ, nhanh, TS tốt) hoặc NestJS (nếu muốn cấu trúc opinionated). — chốt ở implementation-plan giai đoạn 1.
- **Validation:** Zod (dùng chung schema FE/BE, sinh type).
- **DB access:** Drizzle ORM hoặc Prisma (Postgres). Drizzle nhẹ + SQL-first hợp với migration rõ ràng.
- **Testing:** Vitest (unit/integration), Playwright (e2e web).
- **Lint/format:** ESLint + Prettier.
- **Auth SDK:** `@supabase/supabase-js` + `@supabase/ssr` (cookie SSR xuyên subdomain).
- **Realtime (game):** Socket.IO + `@socket.io/redis-adapter`.
- **Job queue:** BullMQ trên Redis.

## 3. Vì sao các lựa chọn quan trọng
- **Supabase Auth:** free tier ~50k MAU đủ dùng; lo phần khó nhất (OAuth social, refresh token, session) thay vì tự viết IdP. Bật **asymmetric JWT** để game verify offline qua JWKS mà không chia sẻ secret.
- **Next + React Native + Node/TS:** một ngôn ngữ (TypeScript) xuyên suốt FE web, mobile, backend, và **thư viện dùng chung** (`lib/`) → chia sẻ types/logic, giảm lệch hợp đồng.
- **Postgres riêng mỗi service:** tách bạch backup/restore, giới hạn bán kính sự cố (architecture mục 6).
- **Redis:** một hạ tầng phục vụ cả **scheduler** (BullMQ chốt Turn game) lẫn **realtime fan-out** (pub/sub) — không cần thêm broker riêng.
- **Cloudflare + Nginx:** Cloudflare lo edge/WAF/DNS/TLS; Nginx lo route nội bộ theo Host tới container.

## 4. Môi trường & cấu hình
- **Envs:** `local` → `staging` → `production`. Mỗi env một Supabase project riêng (hoặc tối thiểu tách staging/prod).
- **Biến bí mật** (chỉ ở backend, không lộ FE/RN): Supabase `service_role` key, JWT verify config, DB connection string, Redis URL, client-credentials của Hub Internal API.
- **Biến công khai FE:** Supabase URL + anon key, domain cấu hình (`.example.com`).
- **Quản lý secret:** biến môi trường qua Docker/hosting; cân nhắc Doppler/1Password/GCP Secret Manager khi lên prod.

## 5. Thư viện dùng chung (`lib/`)
Xem [`../lib/README.md`](../lib/README.md). Chứa: verify-JWT (JWKS Supabase), types dùng chung (JWT claims, DTO Internal API), client gọi Hub Internal API, tiện ích thời gian (UTC). Publish dạng package nội bộ để các repo game import (mục 5 của lib README).
