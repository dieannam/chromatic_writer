# Chromatic Writer

Biến văn bản thành dải màu và họa tiết theo bảng mã **Xanh – Xám – Đỏ** trong giao diện Windows XP cổ điển, hỗ trợ xuất ảnh PNG độ phân giải cao và video animation có âm thanh trực tiếp trên trình duyệt.

🔗 **Dùng ngay:** [https://dieannam.github.io/chromatic_writer/](https://dieannam.github.io/chromatic_writer/)

## Tính năng chính

- **Mã hóa màu theo nhóm ký tự**
  - **Chữ cái (`a–z`):** tông xanh lam / cyan / indigo.
  - **Chữ số (`0–9`):** tông xám trung tính.
  - **Ký hiệu:** tông đỏ.
  - Hỗ trợ chuẩn hóa tiếng Việt Unicode NFC và hiển thị bảng màu tương tác.
- **Xuất ảnh PNG `2×` (5 mẫu bố cục)**
  - `Swiss Editorial`, `Dark Gallery`, `Blueprint Spec`, `Magazine Split`, `Pure Frame`.
  - Xem trước trực tiếp (thumbnail live) bằng chính văn bản đang nhập.
  - Tùy chọn bật/tắt bảng chú giải và độ phân giải 7 tỷ lệ (`16:10`, `16:9`, `4:3`, `1:1`, `4:5`, `3:4`, `9:16`).
- **Xuất video Animation `60fps` (5 mẫu loop mượt)**
  - `Editorial Split-Flap`, `Kinetic Domino`, `Optical Cipher Scan`, `Thermal Barcode`, `Aperture Iris`.
  - Tùy chỉnh nhịp độ, hiệu ứng lật, tỷ lệ khung và xuất trực tiếp `.mp4` / `.webm` bằng `MediaRecorder`.
- **Âm thanh tổng hợp (Web Audio API)**
  - Tổng hợp trực tiếp 100% không dùng file ngoài, tùy chọn nhiều chất âm mộc (lật giấy, phím cơ, pop mềm, felt piano, kalimba...).
  - Chỉnh được âm lượng, cao độ, độ ấm, độ vang phòng và đồng bộ với lúc ghi video.
- **Tùy chỉnh màu layout**
  - Có sẵn các bộ preset (`Swiss`, `Obsidian`, `Navy Cyan`, `Paper`, `Cream`, `Blueprint`) và chọn màu HEX tự do, tự động cân bằng độ tương phản chữ.
  - Đồng bộ màu giữa ảnh và video, lưu tự động trong `localStorage`.

## Cách sử dụng

1. Mở [Chromatic Writer](https://dieannam.github.io/chromatic_writer/) (không cần cài đặt, chạy hoàn toàn phía client).
2. Nhập văn bản vào ô bên dưới hoặc bấm **Bảng màu** để chọn nhanh ký tự.
3. Chọn **Lưu PNG** hoặc **▶ Video** để xem trước mẫu, chỉnh tỷ lệ / màu layout / âm thanh rồi tải về.

## Công nghệ

- HTML5 / CSS3 / JavaScript thuần (1 file độc lập).
- Canvas 2D API, SVG vector pattern, `MediaRecorder` API và Web Audio API.

## Tác giả

Made by **[@diean.nam](https://dieannam.github.io/)** — Diệp Anh Nam