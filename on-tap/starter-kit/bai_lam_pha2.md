# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Thiếu quy tắc `.hero-img { width: 100%; }` ở phần gốc trước `@media (min-width: 768px)` (sau dòng 19, trước dòng 29) | Ở màn hình dưới `768px` (ví dụ `390px`), khối `.hero-inner` xếp dọc nhưng ảnh `.hero-img` vẫn giữ `width: 45%` từ Mục 4.6 nên bị nhỏ lại, không rộng hết `100%` khung chứa như yêu cầu | Thêm `.hero-img { width: 100%; }` ở phần gốc trước `@media (min-width: 768px)` và giữ `.hero-img { width: 45%; }` trong `@media (min-width: 768px)` |
| 2 | Dòng 25–27 (`.layout { flex-direction: column; }`) thiếu `align-items: stretch;` và chưa đặt lại `.sidebar` (`flex`, `width`, `position`) | Ở màn hình dưới `1024px` (ví dụ `390px`, `768px`), `.layout` vẫn kế thừa `align-items: flex-start;` từ Mục 4.6 nên `.sidebar` bị co hẹp theo nội dung, lệch sang trái và không rộng hết khung (đồng thời vẫn bị giữ `flex: 0 0 300px` theo chiều dọc và `position: sticky`) | Thêm `align-items: stretch;` vào `.layout` (dòng 25–27), đặt lại `.sidebar { position: static; flex: auto; width: 100%; }` ở phần gốc và khôi phục `.sidebar { position: sticky; top: 5.5rem; flex: 0 0 300px; width: auto; }` trong `@media (min-width: 1024px)` |
| 3 | Dòng 57–59 (`.movie-card { flex-basis: 33.33%; }` trong `@media (min-width: 1024px)`) | Ở màn hình từ `1024px` trở lên (ví dụ `1024px`, `1280px`), tổng 3 thẻ (`3 × 33.33% ≈ 100%`) cộng thêm 2 khoảng `gap: 1.5rem` (`48px`) của `.movie-list` vượt quá `100%` nên thẻ thứ 3 bị rớt xuống dòng, chỉ hiển thị 2 thẻ phim mỗi hàng thay vì 3 thẻ | Sửa dòng 58 từ `flex-basis: 33.33%;` thành `flex-basis: 30%;` theo đúng yêu cầu Mục 4.7 |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351px | Bên dưới | Không |
| 768px | 2 | 331.78px | Bên dưới | Không |
| 1280px | 3 | 246px | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Tất cả số đo ở 3 bề rộng (`390px`, `768px`, `1280px`) đều khớp yêu cầu Mục 4.7: số thẻ phim trên hàng đầu lần lượt là 1 / 2 / 3 thẻ, sidebar nằm bên dưới nội dung ở `390px` và `768px` rồi chuyển sang bên phải ở `1280px`, và trang không bị cuộn ngang.
