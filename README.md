# QuizFlow PWA — Hướng dẫn đưa lên mạng & cài thành ứng dụng

## Cấu trúc thư mục
- `index.html` — Ứng dụng QuizFlow (đã tích hợp Sao lưu / Khôi phục file `.json` & hỗ trợ cài đặt PWA).
- `manifest.json` — Thông tin ứng dụng, màu chủ đạo và icon khi cài ra màn hình chính.
- `sw.js` — Service Worker lưu bộ nhớ đệm giúp mở ứng dụng cả khi không có mạng.
- `icon-192.png`, `icon-512.png`, `icon.svg` — Biểu tượng ứng dụng.

## Cách host miễn phí (chỉ mất 1 phút)
### Cách 1: Netlify Drop (dễ nhất)
1. Giải nén file `quizflow-pwa.zip`.
2. Truy cập `https://app.netlify.com/drop` và đăng nhập miễn phí.
3. Kéo thả toàn bộ thư mục đã giải nén vào trang Netlify Drop.
4. Nhận đường link `https://...netlify.app` để mở trên điện thoại và máy tính.

### Cách 2: GitHub Pages
1. Tạo một repository mới trên GitHub và tải tất cả các file trong thư mục này lên nhánh `main`.
2. Vào **Settings → Pages → Branch: `main` / `(root)` → Save**.
3. Đợi vài giây để nhận đường link `https://<ten-tai-khoan>.github.io/<ten-repo>/`.

## Cách cài đặt như app thật
- **Android (Chrome):** Mở link → bấm nút **Cài app** ở góc trên (hoặc dấu 3 chấm → *Cài đặt ứng dụng*).
- **iPhone / iPad (Safari):** Mở link → bấm nút **Chia sẻ** → *Thêm vào MH chính*.
- **Máy tính (Chrome / Edge):** Bấm biểu tượng **Cài đặt** ở cuối thanh địa chỉ.

## Cách sao lưu & đồng bộ giữa các máy
- Trong trang **Thư viện**, bấm **Sao lưu (.json)** để tải về toàn bộ bộ thẻ, tiến độ Đã thuộc / Cần ôn, thẻ gắn sao và kỷ lục Ghép thẻ.
- Sang máy khác, bấm **Khôi phục (.json)** và chọn file đó để đồng bộ (có lựa chọn **Gộp thêm** hoặc **Thay thế toàn bộ**).
