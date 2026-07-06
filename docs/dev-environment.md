# GameHub — Môi trường Dev: Đăng nhập Username/Password (giả lập user)

Tài liệu này mô tả cách giả lập nhiều người dùng ở môi trường **dev/local/staging** mà không cần tài khoản Google thật, trong khi **production vẫn chỉ dùng Supabase Auth qua Google OAuth** như đã chốt ở [`architecture.md`](architecture.md) mục 3. Định danh người dùng: [`user-identity.md`](user-identity.md). Vai trò: [`roles-permissions.md`](roles-permissions.md).

## 1. Vấn đề & nguyên tắc

Prod chỉ có 1 cách đăng nhập: Google OAuth qua Supabase. Dev/test cần tạo & đăng nhập nhanh nhiều user (nhóm bạn giả lập, admin test...) mà không phụ thuộc tài khoản Google thật hay luồng OAuth (khó tự động hoá, Google chặn bot).

**Giải pháp vẫn tuân thủ nguyên tắc "chỉ Supabase làm auth"** (`vision.md` mục 4.2): không tự viết hệ auth riêng, chỉ **bật thêm 1 provider có sẵn của chính Supabase** (Email/Password) — và **chỉ ở Supabase project của môi trường dev/staging**, tách biệt hoàn toàn với project production (mỗi env 1 Supabase project riêng, đã chốt ở `tech-stack.md` mục 4).

## 2. Kiến trúc: username → email giả lập

Supabase Auth (GoTrue) không có khái niệm "username" gốc — chỉ nhận email hoặc phone cho luồng password. Quy ước:

- Mỗi "username" dev map sang một email giả: **`<username>@dev.local`** (domain cấu hình qua env `DEV_AUTH_EMAIL_DOMAIN`, mặc định `dev.local`).
- `username` dùng **đúng format `nickname`** đã định nghĩa ở [`user-identity.md`](user-identity.md) mục 2 (`^[a-z0-9_.]{3,20}$`, unique) — nhờ vậy mỗi user dev seed ra cũng tự nhiên có sẵn `nickname` hợp lệ trên Hub, không cần thêm khái niệm/field nào mới trong schema.

**Luồng đăng nhập dev:**
```mermaid
sequenceDiagram
  actor Dev as Dev/QA
  participant FE as Hub FE (dev, /login)
  participant Supa as Supabase Auth (project dev/staging)

  Dev->>FE: nhập username + password
  FE->>FE: email = `${username}@${DEV_AUTH_EMAIL_DOMAIN}`
  FE->>Supa: signInWithPassword({ email, password })
  Supa-->>FE: access token + refresh token (giống hệt luồng Google)
  FE->>FE: set cookie session (domain=.example.com) — y hệt Flow A
```
Từ bước có session trở đi, **mọi thứ giống hệt luồng Google OAuth thật** ([`auth-flows.md`](auth-flows.md) Flow A/B/C) — SSO xuyên subdomain, refresh, logout đều dùng chung cơ chế Supabase session, không có code nhánh riêng ở BE/game. Dev-login chỉ thay **cách lấy session ban đầu**, không đổi bất kỳ điều gì phía sau.

## 3. Seed user test

Script `scripts/seed-dev-users.ts` (chạy bằng `service_role` key — **chỉ chạy local/CI, không bao giờ đóng gói vào image/app chạy ở môi trường có thể public**):

```ts
const { data, error } = await supabaseAdmin.auth.admin.createUser({
  email: `${username}@dev.local`,
  password,               // từ env DEV_SEED_PASSWORD
  email_confirm: true,    // auto-confirm — khỏi cần bắt mail (Inbucket)
  app_metadata: { role }, // 'user' | 'admin' — xem roles-permissions.md
});
```
Sau khi có `user_id` (= `sub`) trả về, **upsert tương ứng vào Hub `profiles`** (`user_id`, `nickname = username`, `display_name`, avatar placeholder) để user hiện đủ trên Dashboard/tìm kiếm/mời (`user-identity.md` mục 3) — nếu không, user đăng nhập được nhưng "vô hình" với các user khác.

Script phải **idempotent** (chạy lại nhiều lần không lỗi — kiểm tồn tại trước khi tạo, hoặc bắt lỗi "already registered" rồi bỏ qua).

Bộ user test đề xuất:

| username | role | Mục đích |
| :--- | :--- | :--- |
| `dev_user1` … `dev_user5` | user | Nhóm bạn giả lập — đủ để test mời vào room, BXH riêng của game, rivalries |
| `dev_admin` | admin | Test Admin console — admin vẫn chơi được game bình thường ([`roles-permissions.md`](roles-permissions.md) mục 7) |

Password seed dùng chung 1 giá trị qua env `DEV_SEED_PASSWORD` (không phải bí mật thật vì chỉ tồn tại ở dev, nhưng vẫn để trong `.env` không commit — theo quy ước secret chung, `tech-stack.md` mục 4).

## 4. Màn hình đăng nhập dev

- Route `/login` ở Hub: nếu `NEXT_PUBLIC_ENABLE_DEV_LOGIN=true` → hiện thêm form **Username/Password** bên dưới nút "Đăng nhập với Google", có nhãn rõ "Chỉ Dev". Không thay thế nút Google — giữ cả 2 để test được cả hai luồng khi cần.
- Form gọi thẳng `supabase.auth.signInWithPassword` bằng SDK ở client — **không** qua route/API riêng của BE Hub (không tạo thêm bề mặt auth).

## 5. Chặn tuyệt đối ở Production — 2 lớp độc lập

1. **Lớp Supabase project (lớp chắn thật sự):** Email/Password provider chỉ bật ở Supabase project của `local`/`staging`; **project `production` tắt hẳn provider này** (chỉ còn Google). Dù code/flag lỡ lọt vào bản build prod, gọi `signInWithPassword` vào project prod vẫn bị Supabase từ chối vì provider bị tắt ở tầng IdP.
2. **Lớp application:** `NEXT_PUBLIC_ENABLE_DEV_LOGIN` phải là hằng số build-time `false`/không set ở bản build prod — **không** làm thành toggle runtime từ DB/admin panel (tránh bật nhầm bằng thao tác vận hành).

Hai lớp độc lập nhau — mất 1 lớp vẫn còn lớp kia chặn.

## 6. Dùng cho E2E test (Playwright) — bỏ qua UI hoàn toàn

Test helper gọi thẳng `supabase.auth.signInWithPassword` (hoặc admin API `generateLink` để lấy token không cần nhớ password) → `page.evaluate(() => supabase.auth.setSession(...))` bơm thẳng session vào browser context → cookie `.example.com` được set → test tiếp tục như đã login. **Không** tự động hoá việc bấm nút Google (chậm, dễ flaky, và Google chủ động chặn hành vi bot trên OAuth thật).

## 7. Việc cần làm tiếp
- [ ] Bật Email provider ở Supabase project `local`/`staging`; đặt "Confirm email" = tắt (auto-confirm) chỉ cho các project này.
- [ ] Viết `scripts/seed-dev-users.ts` (service_role, idempotent) theo mục 3.
- [ ] Thêm form Username/Password vào `/login` sau cờ `NEXT_PUBLIC_ENABLE_DEV_LOGIN` (mục 4).
- [ ] Viết Playwright helper `loginAsDevUser(username)` dùng cho test E2E xuyên subdomain (mục 6).
- [ ] Checklist release: xác nhận Supabase project `production` **không** bật Email/Password provider trước mỗi lần go-live (mục 5).
