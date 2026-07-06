# GameHub — Chỉ mục tài liệu

Bộ tài liệu thiết kế nền tảng GameHub. Đọc theo thứ tự này nếu bạn mới vào:

## Nền tảng & sản phẩm
1. [`vision.md`](vision.md) — Tầm nhìn & **tôn chỉ nền tảng** (nguyên tắc bắt buộc cho MỌI game). Nguồn chân lý cấp cao nhất.
2. [`product-overview.md`](product-overview.md) — GameHub là sản phẩm gì: tính năng, phạm vi MVP, personas, giá trị.

## Kỹ thuật — kiến trúc & hợp đồng
3. [`tech-stack.md`](tech-stack.md) — Toàn bộ công nghệ đã chốt + lý do.
4. [`architecture.md`](architecture.md) — Kiến trúc hệ thống, routing subdomain, phân chia dữ liệu, hạ tầng.
5. [`auth-flows.md`](auth-flows.md) — **SSO, đăng nhập, refresh token** (giữ đăng nhập lâu), logout — kèm sequence diagram.
6. [`roles-permissions.md`](roles-permissions.md) — Vai trò user/admin, ma trận quyền, nguồn chân lý của `role`, mô hình tài khoản admin.
7. [`user-identity.md`](user-identity.md) — Định danh người dùng (`user_id`/nickname/display_name), tìm kiếm & mời vào room.

## Kỹ thuật — dữ liệu & API
8. [`db-schema.md`](db-schema.md) — Schema Postgres của Hub (DDL phác thảo).
9. [`api-routes.md`](api-routes.md) — API người dùng, API admin, **Hub Internal API** (service-to-service).

## Thiết kế trải nghiệm
10. [`ui-ux.md`](ui-ux.md) — Nguyên tắc UX, IA, điều hướng, trạng thái, responsive/accessibility.
11. [`screens.md`](screens.md) — Danh mục màn hình + thành phần + trạng thái.
12. [`design-system.md`](design-system.md) — Design tokens, màu, typography, component, light/dark.

## Triển khai
13. [`implementation-plan.md`](implementation-plan.md) — Kế hoạch theo giai đoạn, cột mốc, thứ tự phụ thuộc.
14. [`dev-environment.md`](dev-environment.md) — Giả lập user ở dev/staging (username/password), seed test user, E2E login.

## Thư viện dùng chung
- [`../lib/README.md`](../lib/README.md) — Thư viện dùng chung cho Hub & mọi game (verify-JWT, types, Hub Internal API client).

---
> Quy ước: domain placeholder là `example.com` (thay bằng domain thật khi có). Thời gian chuẩn hóa **UTC** ở backend, hiển thị giờ local ở FE.
