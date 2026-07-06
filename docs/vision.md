# GameHub — Tầm Nhìn & Nền Tảng Cốt Lõi

> Đây là **nguồn chân lý (source of truth)** về tôn chỉ nền tảng. Mọi game con phải bám theo các nguyên tắc ở mục 4. Khi thiết kế một game mới, đọc tài liệu này trước.

## 1. Ý tưởng cốt lõi
Nền tảng Web-game mini đa nền tảng cho các nhóm bạn thân / đồng nghiệp (có thể ở nhiều nơi khác nhau) cùng chơi. Thiết kế xoay quanh mô hình **Async (bất đồng bộ)**, diễn biến theo ngày thực tế. Mục tiêu: duy trì kết nối, tạo không khí đấu trí vui vẻ **hoàn toàn không gây áp lực thời gian**. Vận hành theo **Mùa giải (Season)** ngắn (5-7 ngày) để luôn tươi mới.

## 2. Mục tiêu dự án
- **Kích thích tương tác (Social Bonding):** tạo "cái cớ" hợp lý để mọi người nhắc tên, chú ý, "cà khịa" nhau mỗi ngày; cung cấp chủ đề để bàn luận trên group chat của nhóm.
- **Tối ưu quỹ thời gian:** chỉ cần 5-15 phút/ngày, vào lúc rảnh bất kỳ.
- **Tự thỏa thuận phần thưởng:** không tiền ảo/cày cuốc; chỉ cung cấp **Bảng Xếp Hạng** minh bạch (do từng game tự thiết kế — mục 5) để nhóm tự "deal kèo" (ai chót bảng mời cà phê...).
- **Tiếp cận không rào cản:** chạy trực tiếp trên Web/Mobile Web, đăng nhập nhanh qua invite link hoặc tài khoản mạng xã hội (SSO).

## 3. Đối tượng người chơi
Nhóm bạn/đồng nghiệp/hội bạn cũ; người đi làm bận rộn, remote/hybrid, khó online cùng lúc; người thích thể loại suy luận (deduction), nhập vai, ma sói nhưng không có 1-2 tiếng liên tục cho một ván board game truyền thống.

## 4. Nguyên tắc bắt buộc của mọi game trên nền tảng

### 4.1. Lối chơi & trải nghiệm
- **Async Turn-based:** tuyệt đối không yêu cầu online cùng lúc. Vận hành theo Lượt (Turn) 12/24/48h đời thực.
- **Đơn giản & dễ tiếp cận:** giao diện tối giản, luật tường minh, hệ thống tự gợi ý hành động. Lướt qua là hiểu.
- **Kỹ năng & chiến thuật, hạn chế may rủi:** thắng thua do đọc vị, tính toán tài nguyên, thao túng tâm lý — không "đổ xúc xắc".
- **Không áp lực Streak (Catch-up):** lỡ 1-2 ngày thì hệ thống tự thực hiện bước đi an toàn (Auto-pass) hoặc tích lũy lượt, tránh bị ngộp/bỏ rơi.
- **Không loại sớm (Non-elimination):** dù bị "giết"/thua sớm, người chơi vẫn ở trong game với trạng thái mới (bị nguyền, thành hồn ma, giảm quyền lực) thay vì bị loại hẳn.
- **Suy luận qua Dữ liệu:** hạn chế cãi vã bằng chat trong game. Mọi hành động hợp lệ sinh **Log hệ thống** (công khai/bán công khai); người chơi lần theo "dấu vết điện tử" để tìm sự thật.

### 4.2. Hệ thống & tính năng nền tảng
- **Nhóm/Phòng chơi linh hoạt:** tự tạo phòng riêng, chia sẻ qua link; Host tùy chỉnh số người, cấu hình vai trò, độ dài Turn.
- **Sự kiện ngẫu nhiên cấp phòng:** thỉnh thoảng "thả" sự kiện xoay chuyển cục diện (VD "Bão từ" ẩn toàn bộ Log 1 ngày; "Hỗ trợ khẩn cấp" thêm 1 lượt).
- **Thông báo & nhắc nhở (Push):** vì Async, nhắc đến lượt là tối quan trọng — Web Push / bot Telegram-Discord, báo khi có biến động lớn hoặc chuyển ngày.
- **Hồ sơ & Vinh danh:** lưu thành tích, tỉ lệ thắng, danh hiệu vui ("Kẻ lừa gạt vĩ đại", "Thánh nhọ"); tự thống kê "Kẻ thù truyền kiếp", "Cạ cứng" để tăng "cà khịa".

## 5. Ranh giới Hub ↔ Game
Những tính năng ở mục 4.2 chia trách nhiệm giữa nền tảng và game con — chi tiết kỹ thuật ở `architecture.md`. Nguyên tắc: **danh tính, hồ sơ (gồm định danh tìm kiếm/mời — xem `user-identity.md`), khung thông báo** thuộc Hub; **luật chơi, trạng thái ván, log game, sự kiện trong ván, và Bảng Xếp Hạng (BXH)** thuộc từng game.
