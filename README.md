# Edit Video Tự Động 9:16

Công cụ miễn phí cho shop Việt Nam: upload video/ảnh sản phẩm, cắt đoạn, resize dọc 9:16, chèn hook/giá/badge/CTA và xuất video WebM ngay trên trình duyệt.

**Dùng online:** https://jandj-glitch.github.io/edit-video-tu-dong/

## Tính năng
- Upload video hoặc ảnh (kéo thả/chọn file), file chỉ xử lý trên trình duyệt, không tải lên máy chủ
- Cắt từ–đến (giây), chỉnh tốc độ 0,75–1,5x, độ dài video từ ảnh
- Resize 720×1280 (9:16): phủ đầy crop / nền mờ / nguyên hình, dịch ngang dọc, zoom
- Chèn hook mở đầu, tên sản phẩm, giá cũ gạch ngang, giá mới, badge giảm giá, CTA, 5 màu chủ đạo
- Storyboard: chụp khung hình thành shot list, tải storyboard .txt (Hook → Demo → Giá → CTA)
- Xuất WebM bằng Canvas + MediaRecorder, giữ âm thanh gốc nếu trình duyệt cho phép

## Cách dùng
1. Chọn video/ảnh sản phẩm.
2. Chỉnh đoạn cắt, khung hình, chữ và giá.
3. Bấm **Xem trước**, chụp storyboard nếu cần.
4. Bấm **Xuất video WebM** và chờ tải xuống. Cần MP4 thì convert bằng CapCut.

## Lưu ý
- Chrome/Edge hỗ trợ MediaRecorder tốt nhất; Safari có thể không xuất được.
- Kiểm tra chữ/logo/giá trong video trước khi đăng bán.

## Nguồn cảm hứng & giấy phép
Mã nguồn nguyên bản tự viết (HTML/CSS/JavaScript thuần, Canvas API, MediaRecorder API), chỉ học ý tưởng workflow từ các dự án phổ biến, không sao chép mã:
- MoneyPrinterTurbo (MIT) — pipeline video ngắn tự động
- auto-editor (Unlicense) — ý tưởng cắt đoạn tự động
- FFmpeg (LGPL/GPL tùy bản build) — khái niệm trim/resize/overlay, không dùng mã
- Remotion (giấy phép riêng, không phải open-source) — chỉ tham khảo ý tưởng video-as-template

Thuộc bộ **Chibi Shop Studio** của Chibi Tỉnh Bơ: https://jandj-glitch.github.io/chibi-shop-studio/
Cần video sản phẩm làm sẵn? Trial video dài hơn 8 giây chỉ 4 USD — youtube.com/@chibitinhbo
