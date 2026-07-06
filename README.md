# GameHub

Nền tảng trung tâm cho hệ sinh thái mini-game Async chơi theo nhóm. **Login một lần (SSO), chơi nhiều game.**

GameHub lo **danh tính (Auth/SSO), hồ sơ người dùng, dashboard game, và tìm kiếm/mời người chơi**. Mỗi game là một service độc lập (repo riêng, BE + FE riêng) chỉ cần verify token do GameHub phát hành — không tự làm đăng nhập. **Bảng xếp hạng (BXH) do từng game tự thiết kế & hiển thị**, không phải tính năng của Hub.

## Tài liệu
Chỉ mục đầy đủ: [`docs/README.md`](docs/README.md). Các tài liệu chính:
- Sản phẩm: [`vision.md`](docs/vision.md) · [`product-overview.md`](docs/product-overview.md)
- Kỹ thuật: [`tech-stack.md`](docs/tech-stack.md) · [`architecture.md`](docs/architecture.md) · [`auth-flows.md`](docs/auth-flows.md) · [`roles-permissions.md`](docs/roles-permissions.md) · [`user-identity.md`](docs/user-identity.md)
- Dữ liệu & API: [`db-schema.md`](docs/db-schema.md) · [`api-routes.md`](docs/api-routes.md)
- Thiết kế: [`ui-ux.md`](docs/ui-ux.md) · [`screens.md`](docs/screens.md) · [`design-system.md`](docs/design-system.md)
- Triển khai: [`implementation-plan.md`](docs/implementation-plan.md) · [`dev-environment.md`](docs/dev-environment.md)
- Thư viện dùng chung: [`lib/README.md`](lib/README.md)

## Game trong hệ sinh thái
| Game | Repo | Trạng thái |
| :--- | :--- | :--- |
| Ma Sói Async (Làng Quỷ Ám) | `masoi` | Đang thiết kế |

## Trạng thái
Giai đoạn tài liệu/thiết kế. Chưa có mã nguồn. Tech stack đã chốt (Supabase Auth · Next + React Native · Node/TS · Cloudflare + Nginx trên VM · Redis · Postgres riêng mỗi service) — xem `docs/architecture.md`.
