# GameHub — Auth Flows (SSO · Đăng nhập · Refresh Token · Logout)

Tài liệu chi tiết về xác thực. Bối cảnh kiến trúc: [`architecture.md`](architecture.md) mục 3. Vai trò/quyền: [`roles-permissions.md`](roles-permissions.md).

## 0. Nguyên tắc nền
- **IdP = Supabase Auth.** GameHub và mọi game **không tự làm login**, chỉ verify JWT.
- **Access token** = JWT ngắn hạn, ký **bất đối xứng** (RS256/ES256), verify offline qua **JWKS**.
- **Refresh token** = dài hạn, **xoay vòng (rotation)**, dùng để lấy access token mới → giữ đăng nhập lâu **không cần đăng nhập lại**.
- **Phiên chia sẻ xuyên subdomain** nhờ cookie scope `.example.com` (`@supabase/ssr`).
- Nguồn định danh duy nhất trong hệ thống: claim **`sub`** (UUID Supabase).

## 1. Vòng đời token

| Token | Do ai cấp | Sống bao lâu | Lưu ở đâu | Dùng làm gì |
| :--- | :--- | :--- | :--- | :--- |
| **Access (JWT)** | Supabase | Ngắn (mặc định ~1h, có thể chỉnh 15–60') | Cookie `.example.com` (SSR) / SecureStore (RN) | Gửi `Authorization: Bearer` tới BE Hub & game |
| **Refresh** | Supabase | Dài, **rotating** (mỗi lần dùng cấp cái mới) | Cookie httpOnly `.example.com` / SecureStore (RN) | Đổi lấy access token mới khi hết hạn |

**Cấu hình Supabase để "đăng nhập lâu":** bật **Refresh Token Rotation** + đặt **Reuse Interval** hợp lý; **Session timebox** để rất dài hoặc tắt; **Inactivity timeout** đặt dài (VD nhiều tuần) tùy mức an toàn mong muốn. Kết quả: người dùng chỉ cần đăng nhập lại khi (a) hết inactivity timeout, (b) đăng xuất, hoặc (c) phát hiện tái sử dụng refresh token (nghi bị lộ).

## 2. Flow A — Đăng nhập lần đầu (SSO social qua Supabase, OAuth2 + PKCE)

```mermaid
sequenceDiagram
  actor User
  participant FE as Hub FE (hub.example.com)
  participant Supa as Supabase Auth
  participant Google as Social (Google)

  User->>FE: mở /login
  FE->>Supa: signInWithOAuth(google)
  Supa->>Google: redirect
  User->>Google: đăng nhập & đồng ý
  Google-->>Supa: quay lại
  Supa-->>FE: redirect /auth/callback?code=...
  FE->>Supa: exchangeCodeForSession(code)
  Supa-->>FE: access token + refresh token
  FE->>FE: set cookie session (domain=.example.com)
  FE-->>User: redirect về ?redirect (dashboard hoặc game)
```

- Trang `/login` gọi `supabase.auth.signInWithOAuth({ provider, options: { redirectTo: hub/auth/callback } })`.
- `/auth/callback` (route Next) đổi `code` lấy session (PKCE), **set cookie session với `domain=.example.com`**, rồi redirect về `redirect` param.
- Từ đây mọi subdomain (`masoi.example.com`...) đọc được phiên.

## 3. Flow B — SSO xuyên subdomain (login-once, chơi nhiều game)

```mermaid
flowchart TD
  A["User vào masoi.example.com"] --> B["masoi FE khởi tạo Supabase client<br/>(cùng cookie .example.com)"]
  B --> C{"getSession()<br/>có phiên hợp lệ?"}
  C -->|CÓ| D["Dùng luôn → gọi masoi BE với Bearer"]
  C -->|KHÔNG| E["Redirect: hub.example.com/login?redirect=...<br/>(chạy Flow A, xong quay lại)"]
```

Vì cookie phiên ở domain cha `.example.com`, khi đã login ở Hub thì mở game **không phải đăng nhập lại**. Nếu vào thẳng game khi chưa có phiên → chỉ lần đó bị đẩy sang Hub login.

## 4. Flow C — Silent refresh (giữ đăng nhập lâu, không gián đoạn)

```mermaid
sequenceDiagram
  participant FE as FE (Supabase client)
  participant Supa as Supabase Auth
  Note over FE: access token sắp hết hạn<br/>(client tự lên lịch refresh trước exp)
  FE->>Supa: refresh_token
  Supa-->>FE: access token MỚI + refresh MỚI
  Note over Supa: rotation — refresh cũ bị vô hiệu
  FE->>FE: cập nhật cookie / SecureStore
  Note over FE: request tiếp theo dùng token mới → không gián đoạn
```

- **Client tự động:** `@supabase/supabase-js` tự refresh trước khi access token hết hạn (`autoRefreshToken: true`), người dùng không thấy gián đoạn.
- **SSR (Next):** dùng `@supabase/ssr` + **middleware** để refresh phiên trên mỗi request server và ghi cookie mới (quan trọng để SSR không phục vụ token hết hạn).
- **Game BE không tham gia refresh** — chỉ verify access token; hết hạn thì FE tự refresh rồi gọi lại.
- **Rotation & reuse detection:** mỗi refresh cấp refresh token mới; nếu một refresh token cũ bị dùng lại (dấu hiệu lộ) → Supabase thu hồi cả họ token, buộc đăng nhập lại (an toàn).

## 5. Flow D — Verify request ở backend (Hub & game giống nhau)

```mermaid
flowchart TD
  A["Request kèm Authorization: Bearer &lt;access JWT&gt;"] --> B["Thư viện verify-JWT chung (lib/)<br/>lấy JWKS Supabase, cache theo kid"]
  B --> C["Verify chữ ký +<br/>kiểm iss / aud / exp"]
  C -->|OK| D["Gắn ctx.user = { sub, role, ... }"]
  C -->|FAIL| E["401 Unauthorized"]
```

- Verify **offline**, không gọi Supabase mỗi request. Cache JWKS, chọn key theo `kid`, tự cập nhật khi Supabase xoay khóa.
- `role` (user/admin) đọc từ custom claim trong JWT (xem [`roles-permissions.md`](roles-permissions.md)).

## 6. Flow E — Đăng xuất
- **Local sign out:** xóa phiên ở thiết bị hiện tại (`supabase.auth.signOut({ scope: 'local' })`) → xóa cookie/SecureStore.
- **Global sign out:** `signOut({ scope: 'global' })` thu hồi mọi refresh token của user → đăng xuất mọi thiết bị. Dùng cho "đăng xuất tất cả thiết bị".
- Vì cookie ở `.example.com`, sign out ở Hub áp cho mọi subdomain.

## 7. React Native (khác biệt)
- Không có cookie/subdomain: Supabase client lưu session ở **SecureStore/AsyncStorage**, tự refresh (`autoRefreshToken`), lưu ý gọi `startAutoRefresh/stopAutoRefresh` theo app state (foreground/background).
- OAuth social qua **deep link** (`myapp://auth-callback`) thay redirect web.
- Gọi API game/Hub bằng `Authorization: Bearer` như web. Cùng Supabase project ⇒ cùng `sub`.

## 8. Bảo mật & lưu ý
- Access token đặt ở cookie **có thể đọc** để FE gắn Bearer khi gọi BE game khác origin; refresh token nên **httpOnly**. Với `@supabase/ssr` theo hướng dẫn chuẩn, quản lý chunk cookie tự động — tuân theo mẫu chính thức.
- **CSRF:** vì API xác thực bằng Bearer header (không phải cookie ambient), rủi ro CSRF thấp; vẫn đặt cookie `SameSite=Lax`, `Secure`.
- **Đổi domain cookie = phá vỡ SSO** — `.example.com` là hằng số cấu hình toàn hệ.
- **Không đưa `service_role` key ra FE/RN** — chỉ backend Hub giữ (tác vụ admin).
- **Đồng hồ:** verify `exp`/`iat` theo UTC; cho phép lệch nhỏ (clock skew ~60s).

## 9. Checklist cấu hình Supabase (cho implementation)
- [ ] Bật **JWT Signing Keys** bất đối xứng (RS256/ES256), lấy JWKS URL.
- [ ] Cấu hình **social providers** (Google...) + **redirect URLs**: `https://hub.example.com/auth/callback` (và deep link RN).
- [ ] Bật **Refresh Token Rotation** + Reuse Interval.
- [ ] Đặt **Session inactivity timeout** dài (giữ đăng nhập lâu) + timebox theo nhu cầu.
- [ ] (Nếu cần `role`) tạo **Custom Access Token Hook** thêm claim `role` từ `app_metadata`.
- [ ] Cấu hình cookie `domain=.example.com` trong `@supabase/ssr`.
- [ ] **Dev/staging only:** bật thêm Email/Password provider để giả lập user không cần tài khoản Google thật — xem [`dev-environment.md`](dev-environment.md). Xác nhận provider này **tắt** ở project `production` trước mỗi lần go-live.
