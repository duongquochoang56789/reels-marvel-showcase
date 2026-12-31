# Kế Hoạch Nâng Cấp — Reels Vector Studio v2 (Tối ưu cho Apple M2 · 16 GB RAM)

> Tài liệu này đề xuất lộ trình nâng cấp dây chuyền sản xuất video dọc `9:16` (`reels-vector-studio`) từ bản MVP hiện tại (2 tập mẫu đã render: **Rune King Thor** và **Iron Man**) lên hệ thống sản xuất kênh Facebook Reels ổn định, chi phí gần như `0₫` AI video credits.

---

## 1. Giải thích ngắn: Quy trình hiện tại đang chạy bằng gì?

- **Bộ xử lý chính là chip Apple M2 cục bộ (`16 GB RAM`)** — không phải render trên cloud:
  - **Giọng đọc tiếng Việt (`VieNeu-TTS v3 Nano`):** chạy hoàn toàn local trên daemon `127.0.0.1:5180` (cache theo hash nội dung để câu trùng không phải đọc lại).
  - **Đồ họa & Animation (`Remotion` + Chromium Headless):** dùng CPU/GPU máy M2 để vẽ từng khung hình React/SVG (`1080×1920`, `30 fps`).
  - **Trộn âm thanh & mã hóa (`FFmpeg`):** chạy local, chuẩn hóa âm lượng `-14 LUFS`, tự động giảm nhạc nền khi có giọng nói (*sidechain ducking*).
- **Phần duy nhất dùng token AI:** lúc lên ý tưởng và viết file kịch bản `script.json` (~vài KB text mỗi tập).
- **Vì sao thấy "tiêu hao tài nguyên" khi render:** lúc Remotion mở Chromium với `concurrency=4` để chụp PNG cho 1.600–1.800 frame, CPU M2 và RAM 16 GB sẽ tăng tải trong ~60–90 giây rồi tự giải phóng.

---

## 2. Tiềm năng thực tế khi xây dựng kênh Facebook Reels

| Lợi thế | Tác động thực tế cho kênh |
| :--- | :--- |
| **Không bị đóng nhãn `Nội dung AI`** | Đồ họa vector sinh bằng code tránh rủi ro bóp reach như clip hoạt hình AI (so sánh trực tiếp trên kênh mẫu *Marvel CineX*: clip mới dạng vector đạt 12K–15K views, sạch nhãn AI). |
| **Chi phí lặp lại gần như 0₫** | Sau khi có bộ template, mỗi tập mới chỉ cần JSON kịch bản + giọng local → sản xuất đều 1–2 clip/ngày không tốn tiền thuê tool video AI. |
| **Nhận diện thương hiệu đồng nhất** | Khóa cứng Safe Zone (`TOP=160px`, `BOTTOM=400px`, `X=72px`), 1 font `Be Vietnam Pro` không lỗi dấu, 1 giọng đọc riêng → người xem lướt qua nhận ra kênh ngay. |
| **Mở rộng đa ngách + Affiliate** | Bộ 5 khuôn hình (`hero-rune`, `vs-compare`, `timeline-nodes`, `power-diagram`, `outro-cta`) tái sử dụng cho Marvel, AI/công nghệ, kinh doanh, lịch sử; có thể gắn giỏ hàng Shopee/affiliate như kênh mẫu. |

---

## 3. Lộ trình nâng cấp theo 3 giai đoạn (80/20)

### Giai đoạn P0 — Tăng giữ chân người xem (Retention) *(Ưu tiên làm ngay)*
1. **Phụ đề Karaoke sáng từng từ (`mlx-whisper` tối ưu Apple M2):**
   - Cài `mlx-whisper` cục bộ để bóc timestamp từng từ từ các file `.wav` đã cache → chữ sáng vàng đúng âm tiết đang đọc thay vì hiện nguyên cả câu.
2. **Hiệu ứng âm thanh chuyển cảnh (SFX Layer):**
   - Bổ sung 4 file SFX nhẹ (`whoosh`, `impact`, `spark`, `ding`) tự động gắn tại điểm chuyển chương và khi nút CTA đỏ bật lên — tăng độ "đã tai" trong 3 giây đầu.
3. **Hook 3 giây mạnh hơn + thanh tiến trình giữ chân:**
   - Thêm frame mở đầu động (zoom/glitch nhẹ + headline đập mắt ngay frame 0) để chặn cú lướt tay trên Facebook Reels.

### Giai đoạn P1 — Tăng tốc render & giảm tải M2 (16 GB RAM)
1. **Chuyển `imageFormat` sang `jpeg` (chất lượng 92) + tối ưu `concurrency=2`:**
   - Giảm tải RAM đáng kể khi đang chạy song song nhiều app/tab trình duyệt mà chất lượng H.264 đầu ra gần như không đổi.
2. **Tận dụng bộ mã hóa phần cứng VideoToolbox trên Apple M2 (`h264_videotoolbox`):**
   - Giảm nóng máy và rút thời gian render một tập 60 giây xuống nhanh hơn.
3. **Kho thư viện icon SVG mở rộng + theme preset theo series:**
   - Thêm `spiderman`, `wolverine`, `doctor-doom`, `ai-brain`, `money-chart`, `shield` và bộ template không liên quan Marvel để chạy song song kênh thương hiệu cá nhân (**DQH / ARC MAKE**).
4. **Dọn dẹp tự động `.cache/tts` & file trung gian `voice.wav`/`bgm.wav`:**
   - Giữ repo nhẹ, tránh phình ổ cứng sau 30–50 tập.

### Giai đoạn P2 — Tự động hóa quy trình đăng & đo lường
1. **Tự sinh 2 phiên bản A/B Thumbnail & 3 câu Hook khác nhau** cho mỗi tập để chọn bản CTR cao nhất.
2. **Lịch xuất bản bán tự động (`episodes/queue/` → `out/`):**
   - Gom 7 tập/tuần thành batch render qua đêm (lúc không dùng máy).
3. **Tích hợp kho bối cảnh chung (Obsidian + Muse AI):**
   - Biến ghi chú học được / dự án thật thành kịch bản `script.json` trong 1 bước; lưu chỉ số views/shares từng tập vào Obsidian để vòng sau tự ưu tiên công thức hút view nhất.

---

## 4. Chỉ số kiểm chứng sau nâng cấp
- **Thời gian render / tập 60s trên M2 (16 GB):** mục tiêu `< 45 giây`, không treo/swap RAM.
- **Tỷ lệ xem hết 3 giây đầu (3s Hold Rate):** mục tiêu `> 65%` nhờ Hook frame 0 + SFX.
- **Tỷ lệ lỗi font/dấu tiếng Việt & che chữ Safe Zone:** `0%` (kiểm tra tự động bằng 3 ảnh QA).
- **Tần suất xuất bản bền vững:** `5–7 video/tuần` với chi phí tạo video AI `= 0₫`.
