# lib — Thư viện dùng chung (GameHub Platform SDK)

Thư mục này chứa **thư viện dùng chung** cho GameHub **và mọi game** (masoi, ...). Mục tiêu: **một nguồn** cho những thứ phải giống nhau xuyên nền tảng — đặc biệt là **verify-JWT** và **hợp đồng Internal API** — để các repo không tự viết lệch nhau.

> Đây là nơi **dev thư viện vào**. Hiện đang giai đoạn docs, chưa có code; tài liệu này định nghĩa phạm vi & cấu trúc trước khi code (xem [`../docs/implementation-plan.md`](../docs/implementation-plan.md) Giai đoạn 1).

## 1. Vì sao cần lib dùng chung
- **Không lệch hợp đồng auth:** Hub và mọi game verify JWT **giống hệt nhau** (cùng cách đọc JWKS, kiểm `iss/aud/exp`, lấy `sub`/`role`). Viết một lần, dùng mọi nơi.
- **Types dùng chung:** JWT claims, DTO của Hub Internal API (request/response) — FE, BE, game import cùng type.
- **Tiện ích chung:** thời gian UTC, helper gọi Internal API, cấu hình domain.

## 2. Phạm vi (modules dự kiến)
| Module | Nội dung |
| :--- | :--- |
| `auth/verify-jwt` | Lấy & cache JWKS Supabase, verify chữ ký (chọn theo `kid`), kiểm `iss/aud/exp`, trả `{ sub, role, ... }`. Có adapter cho Node BE và (nếu cần) edge/middleware. |
| `auth/types` | Kiểu `JwtClaims`, `PlatformRole = 'user' \| 'admin'`. |
| `internal-api/client` | Client gọi Hub Internal API (`results`, `achievements`, `notifications`, `profiles`) + xác thực client-credentials. Dùng bởi **game**. |
| `internal-api/types` | DTO request/response cho `/internal/v1/*` (định nghĩa bằng Zod, export type). |
| `internal-api/server` | (tùy chọn) helper phía Hub để validate payload Internal API (cùng Zod schema). |
| `time` | Helper UTC (parse/format, mốc Turn) dùng chung. |
| `tokens` (tùy chọn) | Design tokens dùng chung web/mobile (xem [`../docs/design-system.md`](../docs/design-system.md) mục 5). |

## 3. Cấu trúc thư mục (dự kiến)
```
lib/
├── README.md            # (file này)
├── package.json         # (chưa có) tên package nội bộ, VD @gamehub/platform-sdk
├── src/
│   ├── auth/
│   │   ├── verify-jwt.ts
│   │   └── types.ts
│   ├── internal-api/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── types.ts
│   └── time.ts
└── tests/
```

## 4. Nguyên tắc
- **TypeScript thuần, không phụ thuộc framework** (không Next/Fastify-specific ở lõi) để cả FE, BE, game dùng được.
- **Không chứa secret**; nhận cấu hình (JWKS URL, issuer, client-credentials) qua tham số/env của bên gọi.
- **Không phụ thuộc DB**; chỉ là logic + kiểu.
- Verify-JWT phải **offline** (cache JWKS), không gọi mạng mỗi request ngoài việc refresh JWKS theo `kid`.

## 5. Cách các repo game dùng lib
Vì game nằm ở **repo khác**, chọn một cách phân phối (chốt ở Giai đoạn 1):
1. **Publish package nội bộ** (npm private / GitHub Packages) — sạch nhất, version rõ ràng. *(khuyến nghị)*
2. **Git submodule** — game nhúng lib như submodule.
3. **Copy có kiểm soát** — chỉ khi 1-2 module nhỏ; dễ lệch, không khuyến khích.

Dù cách nào, **version hóa** lib; thay đổi phá vỡ hợp đồng JWT/Internal API phải tăng major và thông báo mọi game (đồng bộ [`../docs/api-routes.md`](../docs/api-routes.md) mục 5).

## 6. Ghi chú
Lib đặt trong repo `gamehub` vì Hub là "chủ" hợp đồng nền tảng. Nếu sau này nhiều game, cân nhắc tách lib ra repo/registry riêng để game không phải phụ thuộc toàn bộ repo Hub.
