# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Nguyễn Hoàng Trí Nhân
- **Lớp:** CNTT2
- **Link repository:** https://github.com/nhanhoang14052008/HN-K26-CNTT2_GDweb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/e3aa35f8-8c98-459b-a722-3a686f84ef96

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` (dòng 2–5) | Ở mọi bề rộng, ảnh cao cố định 300px còn chiều rộng đổi theo khung nên bị méo khi khung khác 450px (ảnh gốc tỉ lệ 3:2). Ví dụ khung ảnh rộng khoảng 350px (điện thoại) thì ảnh trông bị bóp ngang. Ảnh nhỏ hơn khung còn bị kéo giãn. | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 768)` (dòng 15) | Thiếu đơn vị `px` nên điều kiện không hợp lệ, khối bên trong không bao giờ chạy. Từ 768px trở lên `flex-basis: 48%` không được áp dụng, thẻ không chuyển sang 2 thẻ mỗi hàng theo yêu cầu. | `@media (min-width: 768px)` |
| 3 | `.layout { flex-direction: row; }` (dòng 7–9) và `.layout { flex-direction: column; }` trong `@media (min-width: 1024px)` (dòng 22–24) | Hướng bố cục bị đảo ngược. Dưới 1024px cột bên nằm cùng hàng, làm nội dung bị ép hẹp (rõ nhất ở 320–390px, có thể cuộn ngang). Từ 1024px cột bên rộng 280px lại rơi xuống dưới nội dung. | Quy tắc gốc dùng `flex-direction: column` và `.sidebar { width: 100%; }`; trong `@media (min-width: 1024px)` dùng `flex-direction: row` và `.sidebar { width: 280px; }` |
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 390 | Không |
| 768px | 2 | 369 | Không |
| 1280px | 2 | 468 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo khớp yêu cầu Mục 4.7: 1 thẻ mỗi hàng ở 390px, 2 thẻ ở 768px và 1280px, không cuộn ngang. Số đo lấy bằng trình duyệt Chromium tự động (Playwright) với ảnh thay thế 600×400, khi các phần Pha 1 trong style.css chưa hoàn thiện.

