# GameHub — UI/UX Design

Nguyên tắc trải nghiệm cho cổng GameHub. Danh mục màn hình: [`screens.md`](screens.md). Token & component: [`design-system.md`](design-system.md).

## 1. Nguyên tắc cốt lõi (bám [`vision.md`](vision.md))
1. **Mobile-first tuyệt đối — ưu tiên số 1, áp cho toàn bộ Hub và mọi game con (không phải một tiêu chí trong nhiều tiêu chí).** Toàn bộ luồng chính (Dashboard, Hồ sơ, Thông báo) phải **thiết kế & code từ màn hình nhỏ (~360px) trở lên**, desktop chỉ là mở rộng bố cục (sidebar thay bottom-tab), không phải bản gốc thu nhỏ lại. Lý do: phần lớn người chơi vào bằng điện thoại lúc rảnh (5-15 phút/ngày) — bất kỳ thao tác nào cần 2 tay hoặc màn hình rộng đều phá trải nghiệm cốt lõi. Chi tiết kỹ thuật (CSS mobile-first): [`design-system.md`](design-system.md) mục 2.
2. **PWA — coi trọng ngang một nền tảng, không phải "web thường có thêm manifest".** Web app (Hub + mọi game con) phải: cài được vào màn hình chính (installable, manifest + icon), nhận **Web Push** ngay cả khi không mở tab (đến lượt/thông báo lớn là mạch máu của trải nghiệm Async — mục 5), và **đọc lại được Dashboard/Hồ sơ gần nhất khi mất mạng tạm thời** (Service Worker cache). React Native là kênh song song/bổ sung sau, **không phải điều kiện để có trải nghiệm "gần-native" trên web** — PWA phải tự đứng được ngay từ bản đầu. Checklist tài sản: [`design-system.md`](design-system.md) mục 7.
3. **Frictionless** — từ mở app tới vào game ≤ 2 chạm. Đăng nhập 1 lần, không hỏi lại.
4. **5-15 phút/ngày** — ưu tiên "xem nhanh trạng thái + hành động 1 lượt". Không bắt đọc dài.
5. **Async-aware** — luôn trả lời được 3 câu: *Tới lượt tôi chưa? Hôm qua có gì? Tôi đang đứng đâu?*
6. **Thông báo là mạch máu** — push kéo người dùng quay lại đúng lúc; mọi biến động lớn đều có điểm vào sâu (deep link).
7. **Tối giản, lướt là hiểu** — hạn chế chữ, ưu tiên icon + trạng thái trực quan.

> **Áp dụng toàn hệ sinh thái:** nguyên tắc mobile-first (điểm 1) và PWA (điểm 2) là yêu cầu chung cho **cả Hub lẫn mọi game con** — không chỉ Hub. Game con cụ thể hoá thêm ở docs riêng (VD `masoi/docs/ui-ux.md` mục 1-2, 7).

## 2. Kiến trúc thông tin (IA)
```mermaid
flowchart TD
  Hub["GameHub"]
  Hub --> Dash["Dashboard (trang chủ)<br/>lưới game + tiếp tục chơi"]
  Hub --> Game["Game → điều hướng subdomain"]
  Hub --> Profile["Hồ sơ"]
  Profile --> Mine["Của tôi (thành tích, danh hiệu, lịch sử)"]
  Profile --> Public["Công khai (người khác)"]
  Hub --> Notif["Thông báo (trung tâm + cài đặt push)"]
  Hub --> Settings["Cài đặt (tài khoản, đăng xuất, thiết bị)"]
  Hub --> Admin["Admin — chỉ admin<br/>Games · Users · Stats"]
```
Điều hướng chính: **bottom tab (mobile)** / **sidebar (desktop)**: Dashboard · Thông báo · Hồ sơ. Admin là mục ẩn, chỉ hiện với `role=admin`. **Không có tab BXH ở Hub** — bảng xếp hạng thuộc từng game, xem trong subdomain game (mục 3).

## 3. Điều hướng Hub ↔ Game
- Mở game = điều hướng sang `<game>.example.com` (mở tab/ền webview). Nhờ SSO cookie `.example.com`, không cần đăng nhập lại.
- Mỗi game **tự lo UI trong game**, kể cả **Bảng Xếp Hạng (BXH)** riêng của mình; Hub chỉ là điểm khởi hành + tổng hợp danh hiệu/hồ sơ. Không nhúng luật game hay BXH vào Hub.
- Cần có đường "quay lại Hub" nhất quán (game FE nên có link về `hub.example.com`).

## 4. Trạng thái bắt buộc cho mọi màn hình dữ liệu
Mỗi list/section phải thiết kế đủ 4 trạng thái: **Loading** (skeleton), **Empty** (gợi ý hành động), **Error** (thử lại), **Loaded**. Async ⇒ dữ liệu có thể trễ; ưu tiên optimistic UI cho hành động của người dùng.

## 5. Accessibility & responsive
- Tương phản đạt WCAG AA; hỗ trợ **light/dark** (theo hệ thống + toggle).
- Cỡ chạm ≥ 44px; focus ring rõ; điều hướng bàn phím.
- Chữ dùng đơn vị tương đối; layout flex/grid; không cuộn ngang ngoài ý muốn.
- Ngôn ngữ: tiếng Việt trước; chuẩn bị i18n (tách chuỗi) để mở rộng.

## 6. Thông báo (UX)
- Xin quyền push **đúng lúc có giá trị** (sau khi tham gia game đầu tiên), không hỏi ngay lần mở đầu.
- Mỗi thông báo có tiêu đề ngắn + deep link tới đúng ngữ cảnh (phòng/mùa/lượt).
- Trung tâm thông báo lưu lịch sử; cho tắt theo loại (đến lượt / biến động lớn / kết thúc mùa / hệ thống).

## 7. Tông & giọng
Vui, thân mật, khuyến khích "cà khịa" lành mạnh (đúng mục tiêu Social Bonding). Danh hiệu/thông báo có thể hài hước. Tránh nghiêm trọng hóa thắng thua.

## 8. PWA — checklist thiết kế (không phải sau này mới làm)
- **Manifest:** tên "GameHub", icon 192/512, `display: standalone`, `theme_color` lấy từ token `primary` (`design-system.md` mục 2.1).
- **Service Worker:** cache Dashboard/Hồ sơ của phiên gần nhất → mở lại được khi mất mạng tạm thời (chỉ đọc; các hành động ghi vẫn cần mạng — Hub không có state realtime cần đồng bộ như game).
- **Web Push:** xin quyền **đúng lúc có giá trị** (sau khi tham gia game đầu tiên, không hỏi ngay lần mở đầu — mục 6), nội dung theo `product-overview.md`/`api-routes.md` Internal API `notifications`.
- **Cài đặt (Add to Home Screen):** gợi ý đúng lúc (sau khi chơi xong ≥1 mùa đầu tiên ở một game), không chặn popup ngay lần đầu mở Hub.
- Game con áp checklist tương tự cho riêng mình (VD `masoi/docs/ui-ux.md` mục 7) — không dùng chung 1 Service Worker/manifest với Hub vì mỗi service là 1 origin riêng (subdomain, `architecture.md` mục 2).
