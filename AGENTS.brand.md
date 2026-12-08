<!-- semi-brand:start -->
## Brand: Semi (`@semi/brand`)

This product belongs to the **Semi** brand: colours, fonts, logo and voice come only from `@semi/brand`. Full guideline: `node_modules/@semi/brand/BRAND.md` or `semi_brand`.

- Colour: primary only; do not add a secondary.
- Fonts: Inter + Plus Jakarta Sans, loaded with `next/font` in the root layout (`--font-inter`, `--font-plus-jakarta-sans`).
- **Voice (UI text)** — Trung tính. Address the user as “bạn”; the brand says “chúng tôi”. Emoji: none. UI text in the product's language (Vietnamese unless it says otherwise).
  - Don't: Dùng thuật ngữ kỹ thuật hoặc tiếng Anh khi đã có từ tiếng Việt quen thuộc
  - Don't: Hứa hẹn quá đà hay dùng dấu chấm than liên tục
  - Do: Nói thẳng điều người dùng cần làm, câu ngắn, động từ đứng đầu
  - Do: Khi có lỗi, nói rõ chuyện gì xảy ra và cách sửa
  - Example (button): “Lưu thay đổi” · “Tạo dự án” · “Thử lại”
  - Example (error): “Không lưu được thay đổi vì mất kết nối. Kiểm tra mạng rồi bấm Thử lại.”
  - Example (empty): “Chưa có dự án nào. Tạo dự án đầu tiên để bắt đầu.”
  - Ngắn, rõ, đúng sự việc
  - Không cảm thán, không đùa
  - Thuật ngữ nhất quán: một khái niệm, một từ
  - Nút: động từ + đối tượng, tối đa 3 từ, viết hoa chữ đầu (Lưu, Tạo đơn hàng), không "OK" / "Xác nhận" chung chung
  - Lỗi: chuyện gì xảy ra + cách sửa, không đổ lỗi cho người dùng, không mã lỗi trần
  - Trạng thái trống: vì sao trống + một hành động để bắt đầu
  - Không phụ đề dưới tiêu đề trang; nhãn ngắn, icon đi trước chữ
- For: Mọi người dùng: dân văn phòng trên máy tính và người dùng phổ thông trên điện thoại; personality: nhanh, rõ ràng, đáng tin.
- **Sample content**: main list “Dự án”; items “Đặt lịch khám”, “App giao hàng”, “Đối soát hoá đơn”; main figure “Dự án đang chạy” (12).
- Imagery: Ảnh chụp màn hình sản phẩm thật và minh hoạ phẳng đơn giản; tránh ảnh stock người cười trước laptop.

A change to the brand happens in the brand repo (`/semi-brand`), then `/semi-sync` here.
<!-- semi-brand:end -->
