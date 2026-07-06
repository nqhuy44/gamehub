# GameHub — Design System

Hệ thống thiết kế **token-based**, dùng chung web (Next) và mobile (React Native). Đây là **điểm khởi đầu trung tính** — thay bảng màu/brand khi có nhận diện thương hiệu. Nguyên tắc UX: [`ui-ux.md`](ui-ux.md).

## 1. Nguyên tắc
- **Token trước, component sau:** mọi màu/khoảng cách/typography khai báo qua design tokens (biến), không hardcode → đổi theme dễ, đồng bộ web/mobile.
- **Light & Dark ngang hàng:** thiết kế cả 2 theme từ đầu (theo hệ thống + toggle ở Cài đặt).
- **Tối giản, nhiều khoảng thở:** ưu tiên khoảng trắng, phân cấp bằng cỡ chữ & màu nền, hạn chế viền/nét rối.
- **Mobile-first bắt buộc khi viết CSS** — không phải tuỳ chọn, xem mục 2 (bổ sung cách làm cụ thể, đi kèm nguyên tắc đã nêu ở `ui-ux.md` mục 1).

## 2. Mobile-first — cách viết CSS (áp cho Hub và mọi game con)
- Viết style **mặc định cho màn hình nhỏ trước** (~360-390px), rồi dùng `min-width` media query để **thêm** bố cục desktop (sidebar, layout nhiều cột, hover state...). **Không** viết style desktop trước rồi `max-width` override xuống mobile — thứ tự đó luôn cho ra bản mobile là "bản desktop bị nén".
- Test mọi màn hình mới **ở viewport 360px trước**, desktop sau — đảo ngược thói quen thường gặp.
- Mọi trạng thái quan trọng phải có biểu hiện khi **chạm**, không chỉ khi *rê chuột* (không có hover trên mobile).
- Cỡ chạm tối thiểu **44px** (`ui-ux.md` mục 5) áp dụng nghiêm ngặt — đặc biệt cho danh sách dài (danh sách game, danh sách người dùng ở Admin).

## 3. Design tokens (giá trị khởi điểm, chỉnh sau)

### 2.1. Màu (semantic, không đặt tên theo màu thô)
| Token | Light | Dark | Dùng cho |
| :--- | :--- | :--- | :--- |
| `bg` | `#FFFFFF` | `#0B0E14` | nền trang |
| `surface` | `#F5F6F8` | `#151A23` | thẻ, panel |
| `text` | `#111418` | `#E6E8EC` | chữ chính |
| `text-muted` | `#5B6470` | `#9AA4B2` | chữ phụ |
| `border` | `#E4E7EC` | `#242B36` | đường kẻ |
| `primary` | `#4F46E5` | `#7C79FF` | hành động chính, link |
| `primary-contrast` | `#FFFFFF` | `#0B0E14` | chữ trên nền primary |
| `success` | `#16A34A` | `#3DD68C` | thắng, tích cực |
| `warning` | `#D97706` | `#F5B547` | cảnh báo, "tới lượt" |
| `danger` | `#DC2626` | `#FF6B6B` | lỗi, thua |
| `accent` | `#0EA5E9` | `#38BDF8` | nhấn phụ, badge |

> Tất cả cặp text/nền phải đạt WCAG AA (≥ 4.5:1 cho chữ thường). Kiểm bằng công cụ contrast khi chốt brand.

### 2.2. Typography
- **Font:** một sans hiện đại, dễ đọc (VD Inter / hệ thống). Chữ số tabular cho BXH.
- **Thang cỡ (rem):** `xs 0.75` · `sm 0.875` · `base 1` · `lg 1.125` · `xl 1.25` · `2xl 1.5` · `3xl 1.875`.
- **Trọng lượng:** 400 (body), 500 (nhấn), 600-700 (tiêu đề).
- **Line-height:** 1.5 body, 1.2 tiêu đề.

### 2.3. Spacing (thang 4px)
`0,1(4),2(8),3(12),4(16),5(20),6(24),8(32),10(40),12(48)`. Dùng nhất quán cho padding/margin/gap.

### 2.4. Bo góc & đổ bóng
- Radius: `sm 6px` · `md 10px` · `lg 16px` · `full 9999px` (avatar, pill).
- Shadow: `sm` (thẻ), `md` (popover/modal). Dark theme giảm shadow, tăng độ tương phản surface.

### 2.5. Layout
- Breakpoints: `sm 640` · `md 768` · `lg 1024` · `xl 1280`.
- Container tối đa ~`1120px` ở desktop; mobile full-width, padding ngang `16px`.

## 4. Component nền tảng (inventory)
Nút (primary/secondary/ghost/danger, có trạng thái loading/disabled) · Input/Textarea/Select · Avatar (+ nhóm) · Badge/Tag (trạng thái game, "tới lượt") · Card (thẻ game, thẻ hồ sơ) · List/Table (BXH — có highlight hàng của tôi) · Tabs · Modal/Sheet (mobile dùng bottom sheet) · Toast/Notification item · Skeleton (loading) · Empty state · Bottom tab bar (mobile) / Sidebar (desktop) · Theme toggle.

Mỗi component định nghĩa đủ trạng thái: default · hover/pressed · focus · disabled · loading · error.

## 5. Chia sẻ token web ↔ mobile
- Khai báo token ở **một nguồn** (VD file JSON/TS trong `lib/` hoặc package `tokens`) → web map sang CSS variables/Tailwind theme, RN map sang theme object. Tránh định nghĩa hai nơi.
- Icon: một bộ (VD Lucide) dùng cho cả hai nền tảng.

## 6. Biểu tượng trạng thái game (gợi ý)
- **Tới lượt bạn:** chấm/`badge` màu `warning`.
- **Đang diễn ra:** nhãn `accent`.
- **Bảo trì:** thẻ mờ + nhãn `text-muted`.
- **Thắng/Thua:** `success`/`danger` ở lịch sử & danh hiệu.

## 7. PWA — tài sản cần chuẩn bị (Hub; game con tự có bộ riêng)
- **Icon:** 192×192 và 512×512, nền theo token `primary` hiện tại.
- **`theme_color`** trong manifest = giá trị `primary` của theme đang active lúc cài.
- **Splash screen tối giản:** logo + tên "GameHub" trên nền `bg`.
- Hành vi (xin quyền push đúng lúc, cache offline...) đã mô tả ở [`ui-ux.md`](ui-ux.md) mục 8 — đây chỉ là danh sách tài sản hình ảnh/token.

## 8. Việc cần làm khi có brand
- [ ] Thay `primary/accent` + font theo nhận diện.
- [ ] Chạy kiểm contrast lại toàn bộ cặp màu.
- [ ] Chốt bộ icon & minh họa empty-state.
