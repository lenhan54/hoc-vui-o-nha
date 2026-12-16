# Học vui ở nhà

App web học ở nhà cho bé, web-first trên GitHub Pages:
https://lenhan54.github.io/hoc-vui-o-nha/

Prototype một buổi học 15 phút, 5 trạm:

1. Ôn màu sắc (nghe tiếng Anh, chạm đáp án)
2. Đếm số và hình học
3. Phonics âm S
4. Đọc truyện ngắn, chạm từng từ để nghe
5. Nói theo câu mẫu

Hướng dẫn bằng tiếng Việt, nội dung đích tiếng Anh. Giọng đọc dùng
Web Speech API của trình duyệt. Tiến độ chỉ lưu trên máy học
(localStorage), không tài khoản, không gửi dữ liệu đi đâu.
Chạy ngoại tuyến sau lần mở đầu nhờ service worker.

Kiểu hoạt động tham khảo kho bài của các app mã nguồn mở đông
người dùng (GCompris, YaraReads, Buzzphonics); nội dung và mã
prototype viết riêng cho bé học ở nhà, không thương mại.

## Nguồn tham khảo đã đối chiếu

- Trạm màu: bộ dữ liệu Level 1 của hoạt động Colors trong
  GCompris (`src/activities/colors/colors.js`): vịt vàng, đen,
  xanh lá, đỏ, trắng, xanh dương, câu lệnh "Find the ... duck".
- Phonics: thứ tự âm Phase 2 s-a-t-p-i-n như Buzzphonics.
- Truyện ngắn viết riêng theo âm đã học, chạm từng từ để nghe,
  nút "Con đọc" nhận giọng nói và ghi âm nghe lại trên máy.
